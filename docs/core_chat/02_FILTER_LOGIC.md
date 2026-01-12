# Logic Bộ lọc & Tìm kiếm (RightBar Filter)

## 1. Vấn đề

Hệ thống cần lọc danh sách hội thoại dựa trên rất nhiều tiêu chí kết hợp (AND/OR logic), đặc biệt là với số lượng hội thoại lớn.

File xử lý chính: `src/views/ChatWarper/ChatWarper.vue` -> function `validateConversation`.

## 2. Tiêu chí lọc

Bộ lọc hoạt động Client-side (với các hội thoại đã load) và Server-side (khi load thêm).

### 2.1. Logic Validate (Client-side)

Khi một socket event (tin nhắn mới) bay về, hệ thống chạy qua `validateConversation()` để quyết định có thêm hội thoại đó vào danh sách hiển thị hay không.

Các điều kiện check (theo thứ tự ưu tiên):

1.  **Loại hội thoại (Context)**:
    - Nếu đang ở tab `INBOX`: Chặn tin nhắn kiểu `POST/COMMENT`.
    - Nếu đang ở tab `COMMENT`: Chặn tin nhắn kiểu `MESSAGE`.
    - `GROUP` vs `PRIVATE`: Lọc chat nhóm hoặc chat cá nhân.
2.  **Search Text**:
    - Regex matching: `client_name`, `client_phone`, `client_email`.
    - Mode: Case-insensitive.
3.  **Số điện thoại**:
    - `YES`: Bắt buộc phải có `client_phone` (Length > 0).
    - `NO`: Bắt buộc `client_phone` rỗng.
4.  **Thời gian (Time Range)**:
    - So sánh `last_message_time` với khoảng `[START, END]`.
5.  **Nhãn (Tags)**:
    - **Intersection (OR)**: Có ít nhất 1 nhãn trong list chọn.
    - **Contain (AND)**: Phải có đủ tất cả nhãn đã chọn.
    - **Exclude (NOT)**: Không được chứa nhãn bị loại trừ.
6.  **Nhân viên (Assignee)**:
    - Chỉ hiện hội thoại được gán cho Staff ID cụ thể.

## 3. Quick Filter (Bộ lọc nhanh)

UI `LeftBar/Header.vue` cung cấp các shortcut:

- **Chưa đọc**: `unread_message === 'true'`.
- **Chưa trả lời**: `not_response_client === 'true'` (Tin nhắn cuối là của khách).
- **Có SĐT**: `have_phone === 'YES'`.

## 4. UI Feedback

Khi bộ lọc đang Active:

- Hiển thị thanh status bar màu xám dưới thanh search.
- Liệt kê dạng text các tiêu chí đang áp dụng (Ví dụ: "Nhãn: KH VIP, Thời gian: Hôm nay").
- Nút "Clear All" để reset về default.
