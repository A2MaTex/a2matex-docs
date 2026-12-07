# 2. Kiến trúc tổng thể

## Overview

Sử dụng Electron + React/TypeScript trên Linux và Windows để đồng nhất với Studio.
React hiển thị sản phẩm, cấu hình và kết quả; Electron main sở hữu Runtime con,
gọi Backend để lấy/renew authorization và chuyển dữ liệu an toàn cho UI. Runtime
xác minh authorization cục bộ và thực thi Android; không tự gọi Backend để renew.

**Bắt đầu triển khai tại [Protected Product execution](../a2matex-runtime/integration/runtime_product_execution.md).**
Đây là hướng dẫn hiện hành cho API, IPC, lifecycle và acceptance. Các ví dụ cũ
trong tài liệu trách nhiệm/user flow/draft không thay thế hợp đồng này.

```mermaid
flowchart TB
    UI["React Renderer"]
    PRE["Electron Preload"]
    MAIN["Electron Main Process"]
    BE["A2MaTeX Backend"]
    RT["Runtime Agent"]
    OS["OS secure credential storage"]
    FS["Local Package Store"]

    UI <--> PRE
    PRE <--> MAIN
    MAIN <--> BE
    MAIN <--> RT
    MAIN --> OS
    MAIN --> FS
    RT --> LD["Android devices and emulators via ADB"]
    MAIN -->|Owner exits| STOP["Stop owned Runtime"]
    RT -.-> LATER["Deferred: fresh-session reauthorization"]
```

## Renderer Process

Chỉ xử lý UI:

- Library sản phẩm.
- Device Manager.
- Run configuration.
- Execution monitor.
- Settings.

Renderer không được:

- đọc token trực tiếp;
- truy cập filesystem tùy ý;
- tạo subprocess;
- gọi ADB;
- giải mã package.

## Preload Layer

Cung cấp API giới hạn cho React:

```ts
window.a2matex.auth.login();
window.a2matex.products.list();
window.a2matex.devices.list();
window.a2matex.runs.start();
window.a2matex.runs.cancel();
window.a2matex.events.subscribe();
```

## Main Process

Thực hiện các tác vụ nhạy cảm:

- backend API;
- lưu access/refresh token;
- download package;
- filesystem;
- Runtime Agent lifecycle;
- local IPC;
- execution authorization: gọi Backend, sau đó gửi grant cho Runtime;
- một Product SSE observer, bounded run-message state và control reconciliation;
- shutdown Runtime khi Launcher thoát, kể cả khi execution đang chạy hoặc pause.

Minimize không đồng nghĩa với thoát app. Runtime không được tiếp tục như daemon
sau khi owner đóng. Pause/Resume/Cancel execution không đóng Runtime. Runtime
crash/restart không tiếp tục execution cũ; dữ liệu chưa hoàn thành được đánh dấu
INTERRUPTED khi mở store lại. System tray, chạy nền và auto-update thuộc thiết kế
sau, không phải điều kiện để tích hợp execution hiện tại.
