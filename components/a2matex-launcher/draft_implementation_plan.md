# 10. MVP Launcher

## Overview

Launcher trên Linux và Windows quản lý package đã cài, thu thập input và điều khiển
Runtime con. Main gọi Backend để authorize/renew; Runtime kiểm tra grant cục bộ,
thực thi Android và cung cấp safe status/messages. Đóng Launcher phải dừng Runtime.

```mermaid
flowchart LR
    UI[Launcher UI] --> MAIN[Electron main owns Runtime]
    MAIN --> BE[Backend authorization and renewal]
    BE --> MAIN
    MAIN --> RT[Runtime verifies and executes]
    RT --> UI
    MAIN -->|Quit| STOP[Stop owned Runtime]
    RT -.-> LATER[Deferred expired-run reauthorization]
```

**Hướng dẫn triển khai hiện hành:** [Protected Product execution](../a2matex-runtime/integration/runtime_product_execution.md).
Đọc API inventory trước, rồi thực hiện theo implementation sequence trong file đó.
Các bản phác thảo cũ về packagePath/lease/devicePlans hoặc Runtime chạy độc lập
không phải request/lifecycle contract hiện hành.

## Bắt buộc

- Login/logout/refresh token.
- My Products.
- Download và verify package.
- Runtime Supervisor.
- Runtime handshake và compatibility check.
- Device list từ Runtime.
- Chọn các Android device/emulator READY; không áp đặt số lượng tối đa trong Launcher.
- Input form theo workflow schema.
- Gán input profile theo từng thiết bị.
- Request và renew execution lease.
- Gửi lease token xuống Runtime.
- Start run group.
- Reconnect observer vào execution của Runtime hiện tại; không resume execution cũ sau restart.
- Realtime execution monitor khi Launcher đang mở.
- Pause/resume/cancel execution.
- Hiển thị execution status, authorization state và connection state độc lập.
- Khi authorization EXPIRED: thông báo rõ, cho Cancel; chưa có same-run Reauthorize/Resume.
- Local settings.
- Run summary.
- Đóng Runtime khi owner thoát hoặc người dùng chọn Shut down Runtime, kể cả có execution hoạt động.

## Sau MVP

- System tray và tùy chọn chạy Launcher nền.
- Workflow scheduling.
- Auto-start LDPlayer instance.
- Bulk import account/profile.
- Remote monitoring.
- Multi-PC management.
- Automatic retry run.
- Cloud execution history chi tiết.
- Launcher self-update hoàn chỉnh.
- Device grouping.
- Run templates.
- Resource monitoring CPU/RAM.
- Fresh-session reauthorization sau expiry cần các hợp đồng/phase sau; chưa có trong build hiện tại.
- Resume execution sau Runtime crash không được hỗ trợ trong thiết kế MVP.

# 11. Các quyết định nên chốt

1. Launcher là Electron + React application trên Linux và Windows.
2. Launcher không gọi ADB trực tiếp.
3. Runtime Agent là source of truth cho execution.
4. Launcher chỉ lấy device list qua Runtime Agent.
5. Package Manager thuộc Launcher, nhưng Runtime xác minh lại package trước khi chạy.
6. Mỗi device có thể được gán input profile riêng.
7. Launcher main yêu cầu/renew lease với Backend rồi gửi sang Runtime; Runtime xác minh chữ ký/binding cục bộ và không tự gọi Backend.
8. Lease token chỉ được giữ tạm trong RAM của Launcher và Runtime.
9. Đóng Launcher dừng Runtime do chính Launcher sở hữu; active run có lựa chọn Stop and exit / Stay open.
10. Minimize giữ main/Runtime hoạt động; không ngầm chuyển sang daemon khi app thoát.
11. Runtime được đóng cùng Launcher ở mọi trạng thái; grace phải đủ cho shutdown_timeout trong YAML.
12. Mở lại tạo child/session mới; có thể đọc lịch sử an toàn nhưng không phục hồi authority hay tự chạy tiếp execution cũ.
13. Một device execution lỗi không làm dừng các device khác theo mặc định.
14. Studio và Launcher dùng chung Runtime Agent codebase nhưng khác execution policy: `development` và `production`.
15. MVP không bắt buộc Launcher chạy system tray hoặc chạy nền.
