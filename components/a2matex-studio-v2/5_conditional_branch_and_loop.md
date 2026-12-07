# 7. Conditional branch, vòng lặp và merge

## 7.1. If

`If` nhận một boolean hoặc phép so sánh:

```text
If account.isPremium == true
├── true  → Continue
└── false → Handle Additional Screen
```

Đối với người không biết code, Inspector nên hỗ trợ condition builder:

```text
[Node output] [Element Exists.found] [is equal to] [true]
```

Advanced mode mới cho phép expression.

## 7.2. Switch

Dùng khi có nhiều trường hợp:

```text
Switch currentScreen
├── HOME
├── LOGIN
├── ERROR
└── DEFAULT
```

Mỗi case có:

- giá trị;
- toán tử;
- thứ tự ưu tiên;
- output port tương ứng.

Luôn nên có `default`.

## 7.3. Domain node có branch riêng

Một số node có thể trả branch trực tiếp để giảm số node:

```text
Wait For Element
├── found
├── timeout
└── error
```

Tuy vậy không nên cho mọi node có quá nhiều output. Chỉ tạo branch khi kết quả đó thực sự thay đổi control flow.

## 7.4. Loop

MVP hiện tại dùng node `flow.switch` và cạnh quay lại. Không thêm Loop Controller,
Repeat End hay trường `maxIterations`/`maxDuration` bắt buộc. Đặc tả triển khai cho
Studio là [T10 — Studio controlled-loop authoring](../../workflow_automation_improvements/t10_studio_loop_authoring.md);
phần này thay thế đề xuất Loop Controller có giới hạn trước đây.

Studio đã triển khai quy tắc nối/reconnect và validation cục bộ này, kèm kiểm thử
binding, undo/redo và lưu/mở project. Runtime đóng gói mặc định là 0.2.0; kiểm tra
khởi động có quản lý trên Linux đã xác nhận version này. Kiểm thử thao tác UI,
thiết bị thật, Windows native và chạy qua đêm vẫn cần nghiệm thu riêng.

```mermaid
flowchart LR
    S[Start] --> C[Switch]
    C -->|Rule đúng| A[Action body]
    A --> C
    C -->|Default| E[End]
```

- Mọi chu trình phải đi qua ít nhất một Switch. Loại Switch và các cạnh nối với
  Switch khỏi đồ thị thì phần còn lại không được có chu trình.
- Không cho phép self-edge, kể cả Switch nối vào chính nó, cạnh quay vào Start
  hoặc cạnh đi ra từ End. Giữ các quy tắc port, errorPolicy và End có thể đi tới.
- While: Switch đọc điều kiện hiện tại từ nguồn binding đã được hỗ trợ. Body có
  thể dùng Set Variable để đổi điều kiện trước khi quay lại Switch.
- Forever: Switch dùng giá trị LITERAL boolean `true` và rule `IS_TRUE`; vẫn nối
  default tới End để bảo đảm cấu trúc. Không cần chứng minh nhánh End sẽ được chọn.
- Dùng form Switch, thao tác nối/reconnect, undo/redo và lưu/mở project hiện có.
  Không unroll vòng lặp hoặc tạo RunGroup mới cho mỗi lượt.

Runtime 0.2.0 đã hỗ trợ thực thi lặp. Mỗi attempt có UUID mới và sequence của
thiết bị tăng dần; lượt ghé node mới bắt đầu lại attemptNumber=1, khác với retry.
Không thêm iteration field hoặc bảng lưu vòng lặp. Output hiện tại và biến vẫn
thuộc các phạm vi RAM hiện có; Pause/Resume giữ chúng trong cùng execution.
Cancel, đóng Runtime owner hoặc hết quyền chạy sẽ chặn công việc tiếp theo theo
quy tắc lifecycle hiện có. Không tự tiếp tục execution cũ sau khi Runtime crash.

Các dạng Repeat N Times, For Each và bộ đếm vòng lặp riêng là công việc tương lai,
không phải node cần bổ sung để triển khai MVP này. Runtime giữ version 0.2.0 trong
mốc triển khai và kiểm thử vòng lặp hiện tại.

## 7.5. Merge

Vì MVP không có parallel branch tổng quát, Merge chủ yếu dùng để hợp nhất các nhánh loại trừ nhau:

```text
If
├── true  → Path A ──┐
└── false → Path B ──┴──> Merge → Continue
```

Chỉ một nhánh đi tới Merge trong mỗi execution. Vì thế Merge không cần chờ nhiều input.
