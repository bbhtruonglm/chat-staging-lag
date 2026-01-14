# Nghiệp vụ: Lựa chọn & Quản lý Trang (Select Page)

## 1. Mục đích

Màn hình `SelectPage` đóng vai trò là "Phòng chờ" (Lobby), nơi người dùng chọn **Workspace** cụ thể để làm việc. Hệ thống hỗ trợ gom nhóm trang theo nền tảng (Facebook, Zalo, Website) để dễ quản lý.

## 2. Logic Hiển thị & Sắp xếp

File: `src/views/Dashboard/SelectPage.vue` và `GroupPage.vue`.

### 2.1. Phân loại

Trang được chia thành các tab (Group) dựa trên `platform_type` của Page:

- **Facebook**: Bao gồm Fanpage (`FB_PAGE`) xử lý tin nhắn (`FB_MESS`) và bình luận (`FB_COMMENT`).
- **Zalo**: Bao gồm Zalo OA (`ZALO_OA`) và Zalo Cá nhân (`ZALO_PERSONAL`).
- **Instragram**: Tài khoản Instagram Business.
- **Website**: Các widget chat nhúng trên web.

### 2.2. Trạng thái trang (Page Status)

Mỗi item trang hiển thị các thông tin quan trọng:

- **Avatar & Name**: Định danh trang.
- **Unread Count**: Số tin nhắn chưa đọc (Realtime).
- **Connection Status**:
  - `ACTIVE`: Kết nối bình thường.
  - `DISCONNECTED`: Token hết hạn hoặc sai quyền -> Yêu cầu user kết nối lại (`Reconnect`).
  - `EXPIRING_SOON`: Sắp hết hạn (cảnh báo).

## 3. Quy trình Login Without Page

Để hỗ trợ trải nghiệm người dùng (UX) tốt hơn khi mới đăng ký nhưng chưa kết nối trang nào:

```mermaid
flowchart TD
    A[User Login Success] --> B[Get List Pages]
    B --> C{List Empty?}
    C -- No --> D[Show Select Page UI]
    C -- Yes --> E[handleLoginWithoutPage]
    E --> F[Check Session Flag]
    F -- Flag Not Set --> G[Trigger Welcome Message]
    G --> H[Show Connect Page Modal]
    G --> I[Set Session Flag = True]
    F -- Flag Set --> H
```

1.  **Trigger**: Khi user vào Dashboard -> API trả về danh sách page rỗng.
2.  **Action**: Hệ thống kích hoạt `handleLoginWithoutPage()`.
3.  **Behavior**:
    - Gọi API gửi tin nhắn chào mừng (Welcome Message) từ Bot hệ thống tới User.
    - Hướng dẫn user thực hiện kết nối (`ConnectPage`).
    - Set cờ `session_storage` để không spam tin nhắn này nếu F5 trang.

## 4. Deep Link Connect

Hỗ trợ mở popup kết nối ngay lập tức thông qua URL Query:

- URL: `.../dashboard/select-page?connect_page=FB`
- Xử lý: Component `SelectPage` mounted -> Đọc query -> Mở Modal Login Facebook.
