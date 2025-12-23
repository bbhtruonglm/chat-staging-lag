# Tài liệu nghiệp vụ Retion Chat

Hệ thống tài liệu được tổ chức theo module chức năng:

## 1. Tổng quan

- **[Overview](./01_OVERVIEW.md)**: Kiến trúc tổng quan, công nghệ và luồng User Journey.
- **[Authentication](./02_AUTH.md)**: Quy trình đăng nhập, đăng ký và tích hợp OAuth.

## 2. Dashboard (Quản trị)

- **[Overview Dashboard](./03_DASHBOARD.md)**: Tổng quan các chức năng quản lý.
- **Chi tiết**:
  - **[Select Page](./dashboard/01_SELECT_PAGE.md)**: Logic lựa chọn workspace, xử lý login without page.
  - **[Organization & Staff](./dashboard/02_ORG_AND_MEMBERS.md)**: Quản lý tổ chức, nhân sự, phân quyền (RBAC), chia hội thoại.
  - **[Webhook Integration](./dashboard/03_WEBHOOK_INTEGRATION.md)**: Cấu hình và debug Webhook.

## 3. Core Chat (Hội thoại)

- **[Overview Chat](./04_CORE_CHAT.md)**: Tổng quan layout 3 cột và luồng tin nhắn.
- **Chi tiết**:
  - **[Data Store (State)](./core_chat/01_DATA_STORE.md)**: Cách quản lý dữ liệu tập trung (Pinia), Socket event flow.
  - **[Conversation Filter](./core_chat/02_FILTER_LOGIC.md)**: Logic bộ lọc danh sách hội thoại phức tạp.
  - **[Widget System](./core_chat/03_WIDGET_SYSTEM.md)**: Kiến trúc Iframe Widget, cơ chế auth và giao tiếp (Bridge).
