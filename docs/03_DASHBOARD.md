# Nghiệp vụ Dashboard & Quản lý

## 1. Tổng quan

Dashboard (`src/views/Dashboard`) là trung tâm điều hành hệ thống.

**Entry Point**: `src/views/Dashboard.vue` sử dụng `DashboardLayout` kèm `Menu`.

```mermaid
graph TD
    Dashboard[Dashboard View] --> Layout[DashboardLayout]
    Layout --> Menu[Sidebar Menu]
    Layout --> Content[Main Content Area]

    Menu --> Link1[Select Org/Page]
    Menu --> Link2[Config Setting]
    Menu --> Link3[Billing/Pay]
    Menu --> Link4[Connect/Integration]

    Content --> SelectPage[View: SelectPage]
    Content --> Setting[View: Org/Setting]
    Content --> Webhook[View: Org/Webhook]
```

## 2. Các phân hệ chính

### 2.1. Chọn Trang (Select Page) - `src/views/Dashboard/SelectPage.vue`

Màn hình đầu tiên sau khi đăng nhập.

- **Top Bar**: Search Page, Select Org (Chuyển đổi công ty), Assign Group (Phân quyền nhóm).
- **Page Listing (`GroupPage`)**:
  - Danh sách page được gom nhóm theo Platform: **Facebook Message**, **Website**, **Instagram**, **Zalo**.
  - Mục **Recent**: Các page vừa truy cập gần đây.
  - **State**: Hiển thị trạng thái kết nối, tin nhắn chưa đọc.
- **Logic đặc biệt**:
  - Xử lý `LoginWithoutPage`: Tự động gửi trigger message nếu user đăng nhập mà chưa có page nào.
  - Hỗ trợ Deeplink kết nối platform thông qua URL query.

### 2.2. Quản lý Tổ chức (Organization) - `src/views/Dashboard/Org`

Quản lý toàn diện về cấu hình công ty. Dữ liệu được chia thành các tab con trong `Setting.vue`:

#### a. Cấu hình (`Setting.vue`)

- **General**: Thông tin chung (Tên, Logo).
- **Page**: Quản lý danh sách fanpage, đồng bộ lại page từ Facebook/Zalo.
- **Staff**: Quản lý nhân viên, mời nhân viên mới vào Org, phân quyền.
- **Group**: Quản lý nhóm phân quyền (Role & Permission).
- **Conversation**: Cấu hình quy tắc chia hội thoại (Auto Assign), CSKH.
- **CustomerInfo**: Cấu hình các trường thông tin khách hàng (Custom Fields).

#### b. Tích hợp (Integration)

- **Webhook (`Webhook.vue`)**:
  - Cấu hình URL Callback để nhận dữ liệu từ Retion Chat đẩy ra ngoài.
  - Tính năng `Test Webhook` và xem **Lịch sử gọi API (`History`)** (Payload, Response).
- **Api (`Api.vue`)**: Tạo và quản lý API Access Token cho bên thứ 3.

#### c. Thanh toán (`Pay/`)

- Màn hình nạp tiền (`ReCharge`), xem lịch sử trừ tiền, thông tin gói cước.

### 2.3. Trung tâm Widget & Chợ ứng dụng

- **Market**: Nơi người dùng tìm kiếm và cài đặt các Widget (Mini-app) vào khung Chat.
- **InstalledWidget**: Quản lý các widget đã cài đặt (Xóa, Tạm ngưng, Cấu hình riêng).

## 3. Luồng nghiệp vụ Dashboard

1.  **Flow vào Chat**: Login -> Dashboard -> SelectPage (Lọc theo Platform) -> Click Page Item -> Route sang `/chat`.
2.  **Flow Cấu hình Webhook**:
    - Dashboard -> Org -> Webhook.
    - Nhập URL -> Save.
    - Hệ thống lưu config và bắt đầu bắn data khi có sự kiện (Message, Order).
    - User có thể check log ngay tại bảng bên dưới nếu integration lỗi.
