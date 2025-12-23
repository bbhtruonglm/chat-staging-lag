# Hệ thống Widget Plugin (Cột phải)

## 1. Kiến trúc

Cột phải (`RightBar`) của màn hình Chat được thiết kế theo kiến trúc **Mở (Pluggable)**. Thay vì hard-code các tính năng, App cho phép nhúng các ứng dụng con (Widget) thông qua `Iframe`.

File quản lý: `src/views/ChatWarper/Chat/RightBar.vue`.

## 2. Cơ chế hoạt động

### 2.1. Khởi tạo (Initialization)

1.  Khi load Page, App gọi API lấy danh sách Widget đã cài đặt (`InstalledWidget`).
2.  Mỗi Widget có thông tin: `url` (Link iframe), `app_id`, `permissions`.
3.  Render danh sách Iframe tương ứng (chế độ ẩn/hiện tùy cấu hình).

### 2.2. Handshaking & Authentication

Để Widget (bên thứ 3) biết được context hiện tại là gì (Đang chat với khách hàng nào, Page nào), App thực hiện quy trình Handshake:

1.  **Generate Token**: App gọi API `create_token_app_installed` để tạo một mã truy cập ngắn hạn (Short-lived Token).
    - Payload của Token chứa: `page_id`, `staff_id`, `client_id` (nếu có context).
2.  **Pass to Iframe**:
    - Cách 1 (URL Param): Gắn token vào query string của URL Iframe (`...?token=xyz`).
    - Cách 2 (Post Message): Gửi message type `RELOAD` kèm payload token.

### 2.3. Context Switching

Khi user click chọn hội thoại khác (chuyển từ Khách A sang Khách B):

1.  `RightBar` detect sự thay đổi `conversationStore.select_conversation`.
2.  Tạo Token mới cho Context Khách B.
3.  Gửi sự kiện `postMessage` tới tất cả Widget Iframe đang active.
    - Message: `{ type: 'RELOAD', payload: { client_id: 'B', token: 'new_token' } }`.
4.  Widget bên trong Iframe lắng nghe sự kiện, reload dữ liệu nội bộ để hiển thị thông tin của Khách B.

```mermaid
sequenceDiagram
    participant App as Parent App (ChatWarper)
    participant API as Retion API
    participant Iframe as Widget Iframe

    Note over App: Switching Client...
    App->>API: create_token_app_installed (PageID, ClientID...)
    API-->>App: Return Temporary Token

    rect rgb(240, 255, 240)
    Note over App, Iframe: Handshake / Reload
    App->>Iframe: postMessage({type: 'RELOAD', payload: {token, client_id}})
    Iframe->>Iframe: Verify Event Origin
    Iframe->>Iframe: Use Token to fetch Client Data
    Iframe-->>App: (Optional) Ready Event
    end
```

## 3. Widget Sorting & Visibility

User có quyền tùy biến layout cột phải:

- **Visibility**:
  - `ALWAYS`: Luôn hiển thị (ví dụ: Widget Tra cứu đơn hàng).
  - `AUTO`: Chỉ hiển thị khi click mở.
- **Sorting**: Sắp xếp thứ tự trên dưới (`WidgetSorting.vue`).
- **Lưu cấu hình**: Preference của user được lưu vào `LocalStorage` (`default_visible_widgets`), giúp ghi nhớ trạng thái giữa các lần đăng nhập.
