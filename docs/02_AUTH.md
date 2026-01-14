# Authentication & Integrations

## 1. Authentication (Xác thực)

Module `src/views/OAuth` xử lý toàn bộ quy trình định danh người dùng.

### 1.1. Các màn hình chính

- **Login (`Login.vue` / `LoginEmail.vue`)**: Đăng nhập bằng Social hoặc Email/Pass.
- **Register (`Register.vue` / `RegisterDetail.vue`)**: Đăng ký tài khoản mới và cập nhật thông tin ban đầu.
- **Password Recovery**:
  - `ForgotPassword.vue`: Yêu cầu gửi mail reset.
  - `ResetPassword.vue`: Đặt lại mật khẩu mới từ token trong mail.

### 1.2. Luồng xử lý

```mermaid
sequenceDiagram
    participant User
    participant LoginView
    participant API
    participant Store

    User->>LoginView: Input Email/Pass or Click Social
    LoginView->>API: Call Login API
    API-->>LoginView: Return Access Token + User Info
    LoginView->>Store: Save Token (LocalStorage/Cookie)
    Store->>API: Set Default Header (Authorization)
    LoginView->>User: Redirect to Dashboard
```

- **Layout**: Sử dụng `OAuthV2.vue` làm layout cha (có thể chia split screen: 1 bên ảnh/intro, 1 bên form).
- **Token**: Sau khi login thành công, Token (JWT) được lưu vào LocalStorage/Cookie và set vào header của Axios instance.

## 2. Integrations & Redirects

App đóng vai trò là Hub kết nối nhiều nền tảng, do đó có các màn hình xử lý Redirect URI riêng biệt.

### 2.1. Social Platform Redirects

Các file này tiếp nhận callback từ provider sau khi user thực hiện OAuth flow:

- `InstagramRedirectUri.vue`: Xử lý callback từ Facebook/Instagram.
- `TiktokRedirectUri.vue`: Xử lý callback từ Tiktok Shop/Tiktok Social.
- Logic:
  1.  Lấy `code` từ URL query.
  2.  Gọi API gửi `code` về Backend để đổi lấy Access Token.
  3.  Lưu thông tin xác thực/kết nối.
  4.  Redirect người dùng về Dashboard hoặc trang Connect thành công.

### 2.2. Zalo Personal Core (`ZaloPeronalCore.vue`)

- Đây là một module đặc biệt dành riêng cho tích hợp Zalo Cá Nhân (Zalo Personal).
- Xử lý luồng login qua QR Code riêng biệt của Zalo.

### 2.3. Embeds / Iframes

- `PostAnalyticIframe.vue`: Trang dùng để nhúng (embed) vào 1 hệ thống khác hoặc hiển thị Iframe phân tích bài viết.
- `Template.vue`: Template kết nối với các nền tảng

## 3. Onboarding (`Onboarding.vue`)

- Quy trình chào mừng người dùng mới.
- Thu thập thông tin doanh nghiệp, nhu cầu sử dụng để setup workspace phù hợp.
