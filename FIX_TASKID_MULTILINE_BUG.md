# Fix Bug: TaskID Progress Hiển Thị Trên Nhiều Dòng

## Mô tả lỗi

Khi chạy lệnh (ví dụ `moro.ba`) trên Visual Studio 2022, dòng progress hiển thị đúng — cập nhật tại chỗ trên 1 dòng duy nhất:

```
Type command:                                              [TaskID = 5: 3/5000   remaining time:00d 02h:07m:18s]
```

Nhưng khi chạy trên VS Code 2026, mỗi lần progress cập nhật (mỗi 2 giây) lại tạo thêm 1 dòng mới, kèm nhiều dòng trống xen giữa:

```
[TaskID = 5: 3/5000      remaining time:00d 02h:07m:18s]



[TaskID = 5: 4/5000      remaining time:00d 02h:15m:48s]



[TaskID = 5: 5/5000      remaining time:00d 02h:21m:09s]
```

---

## Nguyên nhân gốc (Root Cause)

Code gốc (commit `13d8336`) dùng 2 API của Windows Console để hiển thị progress:

### 1. `Console.SetCursorPosition(col, row)` — định vị con trỏ theo tọa độ tuyệt đối trong buffer

```csharp
// Code gốc trong ShowProgess() — ConsoleUser.cs
saveCursor();
string progress = buffer.PadRight(Math.Max(BufferWith - buffer.Length, 0));
lock (this)
{
    Console.SetCursorPosition(PromptLeft + IndicatorTop, Messageline + 1);
    Console.Write(progress, null);
    restoreCursor();
}
```

- `PromptLeft + IndicatorTop` = `0 + 80` = cột 80 trên dòng prompt
- `Messageline + 1` = dòng ngay dưới message cuối cùng (dòng prompt)
- `saveCursor()` / `restoreCursor()` = lưu và khôi phục vị trí con trỏ bằng `Console.CursorLeft` / `Console.CursorTop`

### 2. `Console.BufferWidth = 300` — buffer rộng 300 ký tự

```csharp
// Code gốc trong constructor — ConsoleUser.cs
Console.BufferHeight = Int16.MaxValue - 1;  // 32766 dòng
Console.BufferWidth = Math.Max(Console.WindowWidth, 300);  // tối thiểu 300 cột
```

### Tại sao chạy đúng trên VS 2022

VS 2022 dùng Windows Console gốc (conhost.exe). Các API Console hoạt động đúng:

- `Console.SetCursorPosition(80, 32700)` → đặt con trỏ ở buffer row 32700, cột 80 → đúng vị trí
- Buffer 32766 dòng → cửa sổ console chỉ hiện 40 dòng cuối, nhưng buffer đủ lớn để chứa tất cả output
- `PadRight(300)` → 300 ký tự vừa khít 1 dòng buffer (buffer width = 300) → không wrap

### Tại sao lỗi trên VS Code 2026

VS Code 2026 dùng ConPTY (pseudo-terminal). Các API Console bị ảnh hưởng:

**Vấn đề 1: `Console.SetCursorPosition` không đúng vị trí**

ConPTY dịch lệnh `SetCursorPosition(80, 32700)` thành ANSI escape `\x1B[32701;81H`. Terminal VS Code chỉ có ~40 dòng visible → row 32701 không tồn tại → con trỏ nhảy sai vị trí → progress ghi ở dòng sai.

**Vấn đề 2: `PadRight(300)` gây wrap dòng**

Terminal VS Code rộng ~120 ký tự. Khi progress được pad đến 300 ký tự:
- 300 ÷ 120 = 2.5 dòng visual
- Mỗi lần ghi progress → 3 dòng visual (progress text + padding trắng wrap sang 2 dòng tiếp)
- Đó là lý do có **nhiều dòng trống** giữa các progress update

---

## Cách fix

### Thay đổi trong `ConsoleUser.cs`

#### ShowProgess() — thay toàn bộ block ghi progress

**Code gốc:**
```csharp
saveCursor();
string progress = buffer.PadRight(Math.Max(BufferWith - buffer.Length, 0));
lock (this)
{
    Console.SetCursorPosition(PromptLeft + IndicatorTop, Messageline + 1);
    Console.Write(progress, null);
    restoreCursor();
}
```

**Code mới:**
```csharp
lock (LockedObj)
{
    Console.Write("\r" + buffer + "\x1B[K");
}
```

Giải thích:
- `\r` = Carriage Return — đưa con trỏ về **cột 0 của dòng hiện tại**
- `buffer` = nội dung progress (~60 ký tự, KHÔNG pad đến 300)
- `\x1B[K` = ANSI Erase in Line — xóa từ con trỏ đến cuối dòng (dọn sạch ký tự thừa của lần trước)

Tại sao đúng:
- `\r` luôn về cột 0 của **cùng 1 dòng** → nếu không có message xen vào, progress ghi đè tại chỗ
- Không dùng `SetCursorPosition` → không phụ thuộc buffer row number → hoạt động trong mọi terminal
- Không `PadRight` → không wrap → chỉ 1 dòng

#### MessageToUser() — xóa dòng progress trước khi in message

**Code gốc:**
```csharp
lock (LockedObj)
{
    foreach (string s in lineStrings)
    {
        int currentLine = Interlocked.Increment(ref Messageline);
        Console.SetCursorPosition(PromptLeft, currentLine);
        Buffer = s;
        Console.Write(Buffer.PadRight(Math.Max(BufferWith - Buffer.Length, 0)));
    }
}
GoToPrompt();
```

**Code mới:**
```csharp
lock (LockedObj)
{
    Console.Write("\r\x1B[2K");  // xóa dòng hiện tại (có thể đang chứa progress)
    foreach (string s in lineStrings)
    {
        Interlocked.Increment(ref Messageline);
        Console.WriteLine(s);
    }
}
```

Giải thích:
- `\r\x1B[2K` = về đầu dòng + xóa toàn bộ dòng (xóa progress nếu đang hiển thị)
- `Console.WriteLine(s)` = ghi message rồi xuống dòng mới (đơn giản, tương thích mọi terminal)
- Không dùng `SetCursorPosition` → không lỗi trên VS Code 2026
- Không gọi `GoToPrompt()` ở cuối → tránh ghi đè prompt lên message

#### GoToPrompt() — đơn giản hóa

**Code gốc:**
```csharp
lock (LockedObj)
{
    const string Cmd = "Type command:";
    EraseLine(Messageline + 1);
    Console.SetCursorPosition(PromptLeft, Messageline + 1);
    Console.Write(Cmd.PadRight(Math.Max(BufferWith - Cmd.Length, 0)));
    Console.SetCursorPosition(PromptLeft + 13, Messageline + 1);
}
```

**Code mới:**
```csharp
lock (LockedObj)
{
    const string Cmd = "Type command:";
    Console.Write("\r\x1B[2K" + Cmd + " ");
}
```

#### MessageToUserColor() — tương tự MessageToUser

Cùng pattern: thêm `\r\x1B[2K` trước khi ghi, dùng `Console.WriteLine()` thay vì `SetCursorPosition`.

### Thay đổi trong `ConsoleTool.cs`

Thêm method `EnableVTProcessing()` để bật ANSI escape sequence trên Windows Console:

```csharp
[DllImport("kernel32.dll", SetLastError = true)]
static extern IntPtr GetStdHandle(int nStdHandle);
[DllImport("kernel32.dll", SetLastError = true)]
static extern bool GetConsoleMode(IntPtr hConsoleHandle, out uint lpMode);
[DllImport("kernel32.dll", SetLastError = true)]
static extern bool SetConsoleMode(IntPtr hConsoleHandle, uint dwMode);

private const int STD_OUTPUT_HANDLE = -11;
private const uint ENABLE_VIRTUAL_TERMINAL_PROCESSING = 0x0004;

public static void EnableVTProcessing()
{
    try
    {
        IntPtr stdout = GetStdHandle(STD_OUTPUT_HANDLE);
        uint mode = 0;
        if (GetConsoleMode(stdout, out mode))
            SetConsoleMode(stdout, mode | ENABLE_VIRTUAL_TERMINAL_PROCESSING);
    }
    catch { }
}
```

Cần thiết để `\x1B[K` và `\x1B[2K` hoạt động trên Windows Console gốc (VS 2022).

---

## Tóm tắt thay đổi

| Thành phần | Code gốc | Code mới |
|---|---|---|
| **ShowProgess** | `SetCursorPosition(80, row)` + `PadRight(300)` | `\r` + buffer + `\x1B[K]` |
| **MessageToUser** | `SetCursorPosition(0, row)` + `PadRight(300)` + `GoToPrompt()` | `\r\x1B[2K` + `Console.WriteLine()` |
| **GoToPrompt** | `EraseLine()` + `SetCursorPosition` x2 | `\r\x1B[2K` + prompt text |
| **MessageToUserColor** | `SetCursorPosition(0, row)` + `PadRight(300)` | `\r\x1B[2K` + `Console.WriteLine()` |
| **ConsoleTool** | (không thay đổi) | Thêm `EnableVTProcessing()` |
| **Constructor** | Trực tiếp gọi API Console | Thêm `try-catch`, gọi `EnableVTProcessing()` |

## ANSI Escape Codes được sử dụng

| Code | Tên | Ý nghĩa |
|---|---|---|
| `\r` | Carriage Return | Đưa con trỏ về cột 0 của dòng hiện tại |
| `\x1B[K` | Erase in Line (to end) | Xóa từ con trỏ đến cuối dòng |
| `\x1B[2K` | Erase Entire Line | Xóa toàn bộ dòng hiện tại |

## Files thay đổi

- `NetConsole/ConsoleUser.cs` — sửa ShowProgess, MessageToUser, MessageToUserColor, GoToPrompt, constructor
- `NetConsole/ConsoleTool.cs` — thêm EnableVTProcessing()
