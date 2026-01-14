# Nghiệp vụ Core Chat

## 1. Cấu trúc tổng quan

Module Chat (tại `src/views/ChatWarper`) là trái tim của ứng dụng, nơi diễn ra các hoạt động tương tác với khách hàng.

**Entry Component**: `src/views/ChatWarper.vue`

```mermaid
graph TD
    ChatWarper[ChatWarper.vue] --> Menu[Menu (Left Nav)]
    ChatWarper --> Layout[Layout 3 Cols]

    Layout --> LeftBar[LeftBar: List Conversation]
    LeftBar --> Header[Header: Filter/Search]
    LeftBar --> InfiniteScroll[Conversation List]

    Layout --> Center[CenterContent: Message Thread]
    Center --> Banner[UserInfo Header]
    Center --> MsgList[MessageList]
    Center --> Input[InputChat]

    Layout --> RightBar[RightBar: Widgets/Info]
    RightBar --> PostMode[PostRightBar]
    RightBar --> ChatMode[Widgets + CustomerInfo]
```

## 2. Các thành phần chính

### 2.1. Menu Điều hướng (`src/views/ChatWarper/Menu`)

- **Vai trò**: Thanh điều hướng chính bên trái cùng của ứng dụng khi ở chế độ Chat.
- **Chức năng**:
  - Chuyển đổi giữa các workspace hoặc các module con trong chat.
  - Truy cập nhanh vào trang cá nhân user (`UserInfo`).
  - Hiển thị danh sách Fanpage/Account đang active.

### 2.2. Khu vực Chat (Chat Layout)

Được chia thành layout 3 cột chính trong `src/views/ChatWarper/Chat`:

#### a. Left Bar - Danh sách hội thoại (`src/views/ChatWarper/Chat/LeftBar`)

Nơi quản lý luồng hội thoại đến.

- **Header (`Header.vue`)**:
  - **Bộ lọc loại hội thoại**: Toggle giữa **Chat** (Tin nhắn) và **Post** (Bình luận).
  - **Search**: Tìm kiếm hội thoại theo Tên, Số điện thoại.
  - **Filter Nâng cao**: Lọc theo Chưa đọc, Chưa trả lời, Có SĐT, Theo nhãn (Tag), Theo nhân viên, Theo khoảng thời gian.
  - **Quick Actions**: Tạo nhóm Zalo, Thêm khách hàng Zalo mới.
- **Conversation List (`Conversation.vue`)**:
  - Danh sách cuộn vô tận (Infinite scroll).
  - Hiển thị realtime trạng thái: Online/Offline, Typing sent, Last message status (Sent/Delivered/Read).

#### b. Center Content - Khung chat chính (`src/views/ChatWarper/Chat/CenterContent`)

Nơi nội dung hội thoại được hiển thị và tương tác.

- **Header (`UserInfo`)**: Hiển thị tên khách hàng, avatar, trạng thái online.
- **Message List (`MessageList/`)**:
  - Hiển thị bong bóng chat (Text, Image, Video, File).
  - **MessageTemplate**: Xử lý các tin nhắn mẫu, tin nhắn từ Bot/AI.
  - **Attachments**: Hỗ trợ xem trước ảnh/video (Lightbox).
  - **System Message**: Thông báo hệ thống (ví dụ: "Đã giao cho nhân viên A").
- **Input Area (`InputChat/`)**:
  - **MainInput**: Ô nhập liệu chính (Textarea auto-resize).
  - **Reply Context**: Hiển thị tin nhắn/bình luận đang được Reply.
  - **Quick Actions**: Gửi ảnh, file, sticker.
  - **ScrollToBottom**: Nút cuộn nhanh xuống tin nhắn mới nhất.

#### c. Right Bar - Thông tin & Tiện ích (`src/views/ChatWarper/Chat/RightBar`)

Khu vực dynamic, thay đổi nội dung tùy theo ngữ cảnh hội thoại.

- **Chế độ Post (`PostRightBar`)**:
  - Hiển thị bài viết gốc (Original Post).
  - Các công cụ quản lý bình luận (Ẩn/Hiện, Xóa).
- **Chế độ Chat (Mặc định)**:
  - **AiJourney**: Widget hành trình khách hàng hoặc gợi ý từ AI.
  - **Dynamic Widgets**:
    - Hệ thống Widget hoạt động dựa trên `Iframe`.
    - Mỗi widget là một app mở rộng (ví dụ: Tạo đơn hàng, Tra cứu vận đơn).
    - **Quản lý Widget**: User có thể Bật/Tắt, Sắp xếp thứ tự (`WidgetSorting`), Cấu hình chế độ hiển thị (Luôn hiện / Tự động).
  - **Customer Profile**: Thông tin CRM (Tên, SĐT, Email, Nhãn, Ghi chú).

## 3. Luồng dữ liệu (Data Flow)

- **Init**: Khi vào `ChatWarper`, app gọi API lấy danh sách hội thoại và danh sách Widget của Page.
- **Realtime (WebSocket)**: Hệ thống lắng nghe sự kiện từ Socket (`ChatWarper.vue:handleSocketEvent`):
  - `message`: Có tin nhắn mới -> Push vào `MessageStore` -> UI `MessageList` update -> Phát âm thanh/Notification.
  - `conversation`: Cập nhật trạng thái hội thoại (Read/Unread) bên `LeftBar`.
- **Widget Communication**:
  - App giao tiếp với Widget (Iframe) thông qua `postMessage`.
  - Token và Context (Page ID, Client ID) được gửi vào Iframe để Widget biết đang phục vụ khách hàng nào.

## 4. Các file quan trọng

- `ChatWarper.vue`: Root component, khởi tạo Socket, xử lý sự kiện global (Focus tab, Notification).
- `LeftBar/Header.vue`: Logic bộ lọc phức tạp.
- `RightBar.vue`: Logic render và quản lý state của các Iframe Widget.
