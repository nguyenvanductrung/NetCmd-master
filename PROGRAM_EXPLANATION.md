# NetCmd — Giải Thích Chương Trình

## Tổng quan

**NetCmd** là một ứng dụng console (dòng lệnh) viết bằng C# dùng để **phân tích mạng (network analysis)**. Chương trình cho phép người dùng nhập lệnh để thực hiện các phép tính trên mạng lưới (graphs/networks), bao gồm tính modularity, robustness, centrality, community detection, v.v.

**Tác giả:**
- Tien-Dzung Tran (1,2)
- Yung-Keun Kwon (1)

**Liên kết:**
1. Complex System Computing Lab, School of Electrical Engineering, University of Ulsan, South Korea
2. Faculty of Information Technology, Hanoi University of Industry, Vietnam

---

## Cấu trúc Solution

Solution `NetworkRobustness.sln` gồm 3 project:

```
NetworkRobustness.sln
├── NetConsole/              ← Entry point (Console application)
├── NetworkRobustness/       ← Core library (thuật toán phân tích mạng)
└── MathLib/                 ← Thư viện toán học hỗ trợ
```

### 1. NetConsole — Giao diện dòng lệnh

Đây là project chính (startup project), chứa logic tương tác với người dùng qua terminal.

| File | Chức năng |
|---|---|
| `Program.cs` | Hàm `Main()` — khởi tạo console, vòng lặp đọc lệnh, xử lý lệnh hệ thống |
| `ConsoleUser.cs` | Hiển thị text, progress, prompt; quản lý cursor; threading cho progress indicator |
| `ConsoleTool.cs` | Tiện ích console: phóng to cửa sổ, tắt nút Close, bật ANSI escape sequences |
| `TextCommand.cs` | Định nghĩa lệnh (command name + handler function) cho project Console |
| `CreateGraphTool.cs` | Công cụ tạo đồ thị mẫu |
| `Testing.cs` | Code test nội bộ |

### 2. NetworkRobustness — Thư viện phân tích mạng

Chứa toàn bộ thuật toán và logic phân tích mạng:

| Thư mục/File | Chức năng |
|---|---|
| `Lib/CommandFunction.cs` | Đăng ký tất cả lệnh phân tích (>30 lệnh) và hàm xử lý tương ứng |
| `Lib/TextCommand.cs` | Lớp `TextCommand` — quản lý lệnh, tham số, chạy lệnh trên thread riêng |
| `BasicNetwork/` | Cấu trúc dữ liệu mạng cơ bản (Node, Interaction/Arc, BasicNetwork) |
| `Networks/` | Các loại mạng cụ thể (BooleanNetwork, signaling network) |
| `Examination/` | Các nghiên cứu/phân tích cụ thể (SignalingStudy, GeoNet, v.v.) |
| `GUI/` | Giao diện đồ họa (Windows Forms — tùy chọn) |

### 3. MathLib — Thư viện toán

Các hàm toán học hỗ trợ tính toán (thống kê, đại số tuyến tính, v.v.)

---

## Luồng hoạt động chính

```
Khởi động
    │
    ▼
Program.Main()
    ├── ConsoleTool.EnableCloseButton(false)   // Tắt nút X
    ├── ConsoleTool.MaximizeConsoleWindow()     // Phóng to cửa sổ
    ├── new ConsoleUser()                       // Khởi tạo console + progress thread
    │       ├── EnableVTProcessing()            // Bật ANSI escape codes
    │       ├── Clear() → ShowHelloText()       // Hiển thị banner + danh sách lệnh
    │       └── InitalizeProgressor()           // Khởi tạo thread hiển thị progress
    │
    └── while (!IsQuit)                         // Vòng lặp chính
            ├── Console.ReadLine()              // Đợi người dùng nhập lệnh
            ├── ProcessCommand(cmd)             // Xử lý lệnh
            │       ├── Nếu là số → lấy lệnh thứ N
            │       └── Nếu là tên → tìm lệnh theo tên
            │               └── TextCommand.DoCommand()
            │                       ├── Hỏi tham số (AskUserAnValue)
            │                       └── Chạy trên thread mới (WorkManager)
            │                               ├── ShowWaitIndicator()  ← cập nhật progress
            │                               ├── f(params)            ← thực thi hàm phân tích
            │                               └── MessageToUser()      ← in kết quả
            │
            └── GoToPrompt()                    // Hiển thị lại "Type command:"
```

---

## Hệ thống lệnh

### Lệnh hệ thống (System commands)

| # | Lệnh | Mô tả |
|---|---|---|
| 1 | `test` | Chạy test nội bộ |
| 2 | `help` | Hiển thị danh sách lệnh |
| 3 | `quit` | Thoát chương trình |
| 4 | `clear` | Xóa màn hình |
| 5 | `task` | Hiển thị danh sách task đang chạy |
| 6 | `kill` | Dừng task theo TaskID (-1 = dừng tất cả) |
| 7 | `lock` | Khóa/mở khóa hiển thị message trên màn hình |

### Lệnh phân tích mạng (Application commands)

| # | Lệnh | Mô tả |
|---|---|---|
| 1 | `checknetwork` | Kiểm tra tính hợp lệ của file mạng |
| 2 | `rewire` | Xáo trộn cạnh mạng có hướng, giữ nguyên bậc nút |
| 3 | `moro.ba` | Phân tích mối quan hệ modularity-robustness trên RBN (mô hình Barabási-Albert) |
| 4 | `multimutation.ba` | Modularity-robustness với nhiều đột biến |
| 5 | `morohc.ba` | Modularity, robustness, HC entropy trên mô hình BA |
| 6 | `moro.density` | Modularity-robustness theo mật độ mạng |
| 7 | `disease.net` | Tạo mạng bệnh từ dữ liệu gene-module-disease |
| 8 | `moro.bench` | Modularity-robustness trên benchmark networks |
| 9 | `comp.bench` | So sánh 3 hàm modularity trên benchmark |
| 10 | `comp.modularity` | So sánh 3 hàm modularity trên RBN |
| 11 | `robustnesspvalue` | Tính p-value của robustness |
| 12 | `gen.bench` | Tạo benchmark graph cho community detection |
| 13 | `gen.ba` | Tạo mạng scale-free bằng mô hình Barabási |
| 14 | `cal.net` | Tính modularity, robustness, controllability, density |
| 15 | `module` | Phát hiện modules (cộng đồng) trong mạng |
| 16 | `rewire.analysis` | Phân tích Mo & Ro với mạng rewired |
| 17 | `mo.folder` | Tính modularity cho tất cả file trong thư mục |
| 18 | `avghc.folder` | Tính average HC cho tất cả file trong thư mục |
| 19 | `hcentropy.folder` | Tính HC entropy cho tất cả file trong thư mục |
| 20 | `parse Kegg xml` | Parse file KEGG XML thành file mạng |
| 21 | `degree` | Phân tích phân phối in-degree và out-degree |
| 22 | `node.analysis` | Tính centrality và ModuleID của các nút |
| 23 | `core.decomposition` | Phân rã K-/R-core |
| 24 | `cen.rbn` | Phân tích centrality layers trên mạng ngẫu nhiên |
| 25 | `competitors` | Tìm người ủng hộ trong mạng cạnh tranh |
| 26 | `competitiveranking` | Phân tích competitive centrality |
| 27 | `loyalmatrix` | Tính điểm trung thành (loyal points) |
| 28 | `loyal` | Tính loyal points với leader cụ thể |
| 29 | `Total support` | Tính tổng hỗ trợ của tất cả nút |
| 30 | `network.foci` | Xác định số foci (triadic closure) |
| 31 | `network.balance` | Cân bằng mạng với quan hệ positive/negative |
| 32 | `Scc.InNetwork` | Phân rã mạng có hướng thành 6 phần (SCC, Input, Output, Tube, Tendrils, Disconnected) |
| 33 | `gateKeeper.check` | Xác định gatekeeper trong mạng |
| 34 | `find driver nodes` | Tìm driver nodes trong mạng |
| 35 | `mDiSC network simulation` | Mô phỏng mạng scale-free có hướng với chiến lược DiSC |
| 36 | `optimum.branching` | Tìm optimum branchings |

---

## Cách sử dụng

1. **Mở chương trình**: Build solution rồi chạy `NetConsole.exe`
2. **Xem danh sách lệnh**: Danh sách hiện sẵn khi khởi động, hoặc gõ `help`
3. **Chạy lệnh**: Gõ số thứ tự hoặc tên lệnh (ví dụ: `10` hoặc `moro.ba`)
4. **Nhập tham số**: Chương trình hỏi từng tham số, nhấn Enter để dùng giá trị mặc định
5. **Theo dõi progress**: Dòng `[TaskID = X: Y/Z remaining time:...]` hiển thị tiến độ
6. **Xem task đang chạy**: Gõ `task`
7. **Dừng task**: Gõ `kill` rồi nhập TaskID (hoặc -1 để dừng tất cả)
8. **File đầu vào**: Đặt trong thư mục `InPut/`
9. **File kết quả**: Xuất ra thư mục `Output/`

---

## Hệ thống đa luồng (Multi-threading)

NetCmd hỗ trợ chạy nhiều lệnh phân tích đồng thời trên các thread riêng biệt:

- **`WorkManager<TKey, TValue>`**: Quản lý thread pool, tạo và theo dõi worker threads
- **`TextCommand.threadManager`**: WorkManager toàn cục cho tất cả lệnh phân tích
- **`ConsoleUser.taskManager`**: WorkManager riêng cho progress indicator
- **`ConcurrentDictionary<Thread, KeyValuePair<int, int>>`**: Lưu trạng thái progress của từng thread (step hiện tại, tổng steps)
- **Progress indicator**: Thread chạy nền, mỗi 2 giây đọc trạng thái từ `ProgressManager` và hiển thị trên console

### Luồng hiển thị progress

```
Worker thread:                    Progress thread (mỗi 2s):
    │                                     │
    ├── ShowWaitIndicator(0, -1)          │
    │   → ProgressManager[thread]         │
    │     = (0, -1)                       │
    │                                     ├── Đọc ProgressManager
    ├── ... tính toán ...                 ├── Tạo buffer: "[TaskID=5: running...]"
    │                                     ├── Console.Write("\r" + buffer + "\x1B[K")
    ├── ShowWaitIndicator(1, 5000)        │     (ghi đè tại chỗ trên 1 dòng)
    │   → ProgressManager[thread]         │
    │     = (1, 5000)                     ├── Sleep(2000)
    │                                     │
    ├── ShowWaitIndicator(2, 5000)        ├── Đọc ProgressManager
    │   → ProgressManager[thread]         ├── Tạo buffer: "[TaskID=5: 2/5000 ...]"
    │     = (2, 5000)                     ├── Console.Write("\r" + buffer + "\x1B[K")
    │                                     │     (ghi đè tại chỗ → 1 dòng cố định)
    ├── ... tiếp tục ...                  ├── Sleep(2000)
    │                                     │
    ▼                                     ▼
```

---

## Dữ liệu đầu vào (Input)

Các file mạng thường là **file text** với format:
- **Edge list**: mỗi dòng 2-3 cột `Start End [Weight]`
- **Matrix**: ma trận kề
- **KEGG XML**: file XML từ database KEGG

Các file mẫu trong thư mục `InPut/`:
- `karate.txt` — Zachary's Karate Club (mạng xã hội kinh điển)
- `Breast.xml` — Mạng tín hiệu ung thư vú (KEGG format)
- `LargestHGRN.txt` — Mạng lớn
- `balancemanglon.txt`, `socialmangnho.txt`, ... — Các mạng test

---

## Các khái niệm chính

| Khái niệm | Giải thích |
|---|---|
| **Modularity (Mo)** | Mức độ phân chia mạng thành các module/cộng đồng riêng biệt. Giá trị cao = cấu trúc module rõ ràng |
| **Robustness (Ro)** | Khả năng chống chịu đột biến (mutation) — mạng vẫn hoạt động khi một số nút bị thay đổi |
| **Centrality** | Độ quan trọng của nút trong mạng (betweenness, closeness, HC entropy, ...) |
| **HC Entropy** | Hierarchical Closeness Entropy — đo mức phân bố đều của thông tin trong cấu trúc phân cấp |
| **RBN** | Random Boolean Network — mạng Boolean ngẫu nhiên dùng để mô phỏng |
| **BA Model** | Barabási–Albert model — mô hình tạo mạng scale-free |
| **Scale-free Network** | Mạng có phân phối bậc tuân theo luật lũy thừa (power-law) |
| **Community Detection** | Phát hiện cộng đồng/nhóm trong mạng |
| **K-core / R-core** | Lớp phân rã mạng theo bậc (k-core) hoặc reaching (r-core) |
| **Driver Nodes** | Nút điều khiển — số nút tối thiểu cần kiểm soát để điều khiển toàn mạng |
| **Gatekeeper** | Nút "giữ cổng" — nút mà khi loại bỏ sẽ chia mạng thành nhiều phần |
| **SCC** | Strongly Connected Component — thành phần liên thông mạnh |

---

## Yêu cầu hệ thống

- **.NET Framework** (C# project, x86 target)
- **Windows** (sử dụng Windows Console API, P/Invoke user32.dll và kernel32.dll)
- **Visual Studio 2022** hoặc **VS Code 2026** (đã fix tương thích terminal)
