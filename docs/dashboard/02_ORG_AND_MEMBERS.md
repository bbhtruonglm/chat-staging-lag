# Nghiệp vụ: Cấu hình Tổ chức & Phân quyền

## 1. Tổ chức (Organization)

Tổ chức là unit cao nhất để quản lý tài nguyên (Pages, Users, Billing).

- **Store**: `orgStore` (`src/stores/dashboard.ts`).
- **Switch Org**: User có thể thuộc nhiều Org khác nhau. Khi switch Org, toàn bộ data (Page List, Staff List) sẽ được reload.

## 2. Nhân sự (Staff) & Phân quyền (RBAC)

File: `src/views/Dashboard/Org/Setting/Staff.vue`

### 2.1. Quản lý nhân sự

- **Invite**: Mời nhân viên vào Org qua Email.
- **Role**:
  - `ADMIN`: Full quyền (Billing, Config, Manage User).
  - `MEMBER`: Quyền hạn bị giới hạn theo Nhóm (Group).
- **Status**: `ACTIVE` (Hoạt động) | `PENDING` (Đang chờ accept) | `INACTIVE` (Đã khóa).

### 2.2. Nhóm quyền (Group Permission)

File: `src/views/Dashboard/Org/Setting/Group.vue`
Hệ thống sử dụng cơ chế gom nhóm để gán quyền cho nhân viên.

- **Cấu trúc Group**:

  - `Tên nhóm`: Ví dụ "CSKH Fulltime", "Sales part-time".
  - `Danh sách Page`: Nhóm này được phép truy cập những Page nào.
  - `Chức năng`: Nhóm này được làm gì (Xem report, Reply tin nhắn, Delete tin nhắn...).

- **Luồng phân quyền**:
  1.  Tạo Group (ví dụ: "Sale Team").
  2.  Chọn Page ("Fanpage A", "Fanpage B").
  3.  Chọn Staff ("Nhân viên X", "Nhân viên Y").
  4.  Assign Staff vào Group -> Staff X sẽ thấy Fanpage A, B trong Dashboard của họ.

## 3. Auto Assign (Chia hội thoại tự động)

File: `src/views/Dashboard/Org/Setting/Conversation.vue`

- **Mục đích**: Tự động chia đều khách hàng cho nhân viên trực để tránh quá tải hoặc tranh giành khách.
- **Cơ chế**:
  - **Round Robin**: Chia xoay vòng (A -> B -> C -> A).
  - **Load Balancing**: Chia dựa trên số lượng hội thoại đang active của nhân viên.
- **Quy tắc**:
  - Chỉ chia cho nhân viên có trạng thái `ONLINE`.
  - Có thể cấu hình chia lại khi khách hàng chat lại sau X ngày.
