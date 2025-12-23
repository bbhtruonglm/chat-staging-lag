# Tổng quan Dự án App Chat (Retion Chat)

## 1. Giới thiệu

Dự án Retion Chat là một ứng dụng Front-end lớn được xây dựng dựa trên Vue 3 và TypeScript, phục vụ việc quản lý hội thoại, chăm sóc khách hàng đa kênh (Omnichannel) và quản lý tổ chức (Organization).

App cung cấp giao diện tập trung để nhân viên có thể chat với khách hàng từ nhiều nguồn khác nhau (Facebook, Zalo, Instagram, Tiktok, v.v.), tích hợp các công cụ quản lý đơn hàng, thanh toán và cấu hình hệ thống.

## 2. Luồng người dùng (User Journey)

Ứng dụng được thiết kế theo luồng đi từ ngoài vào trong:

**`AUTH` -> `DASHBOARD` -> `CORE CHAT`**

```mermaid
graph LR
    A[User Visits App] --> B{Logged In?}
    B -- No --> C[Auth Module /oauth]
    C --> C1[Login/Register]
    C1 --> B
    B -- Yes --> D[Dashboard /dashboard]
    D --> E{Select Workspace}
    E --> F[Select Org]
    E --> G[Select Page/Platform]
    G --> H[Core Chat Module /]
    H --> I[Chat Interface]
```

1.  **AUTH (`/oauth`)**:

    - Người dùng bắt đầu từ màn hình Đăng nhập/Đăng ký.
    - Thực hiện xác thực (Social/Email).
    - Nếu là user mới -> Onboarding.

2.  **DASHBOARD (`/dashboard`)**:

    - Sau khi login, user được chuyển đến Dashboard.
    - Tại đây, user chọn **Tổ chức (Org)** và **Page/Account** muốn làm việc.
    - Cấu hình hệ thống, thanh toán, kết nối kênh.

3.  **CORE CHAT (`/`)**:
    - Đây là "nhân" của ứng dụng.
    - Sau khi chọn Page xong, user vào giao diện Chat chính để tương tác với khách hàng.

## 3. Công nghệ sử dụng

- **Core**: Vue 3 (Composition API)
- **Language**: TypeScript
- **Styling**: Tailwind CSS / SCSS
- **Routing**: Vue Router
- **State Management**: Pinia
- **Build Tool**: Vite

## 4. Cấu trúc thư mục chính

- `src/views/ChatWarper`: Module Chat chính (Core feature).
- `src/views/Dashboard`: Module quản lý (Dashboard).
- `src/views/OAuth`: Module xác thực.
- `src/router`: Định nghĩa luồng route.

## 5. Quy tắc phát triển (Convention)

Tuân thủ các quy tắc trong `MEMORY[user_global]`:

- Naming: `SNAKE_CASE_UPPER` (const), `snake_case_lower` (let/state), `PascalCase` (function/class).
- Component: Vue 3 + TypeScript.
- Comment: Đầy đủ JSDoc tiếng Việt.
