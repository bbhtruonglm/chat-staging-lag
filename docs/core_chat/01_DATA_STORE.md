# Kiến trúc Dữ liệu Chat (Data Store)

## 1. Overview

Để quản lý hàng nghìn hội thoại và tin nhắn realtime, App sử dụng **Pinia** để quản lý state tập trung.

## 2. Conversation Store (`src/stores/conversation.ts`)

Quản lý danh sách hội thoại bên cột trái (`LeftBar`).

### State chính

- `conversation_list`: Hash Map lưu trữ toàn bộ hội thoại đã load.
  - Key: `page_id + client_id` (đảm bảo unique).
  - Value: Object `ConversationInfo` (Last message, snippets, unread count).
- `select_conversation`: Hội thoại đang được chọn (Active).
- `option_filter_page_data`: Các điều kiện lọc hiện tại (Search text, Filter tag, Filter time...).

### Actions quan trọng

- `loadListConversation()`: Gọi API phân trang (Cursor-based pagination) để lấy danh sách hội thoại.
- `updateConversation()`: Cập nhật 1 hội thoại khi có Socket event (Tin nhắn mới đến -> Đẩy lên đầu danh sách).
- `setSelectConversation()`: Chuyển đổi hội thoại, trigger việc load Message List.

## 3. Message Store (`src/stores/message.ts`)

Quản lý chi tiết nội dung tin nhắn của hội thoại đang chọn (`CenterContent`).

### State chính

- `message_list`: Mảng các tin nhắn trong hội thoại hiện tại.
- `reply_message`: Tin nhắn đang được chọn để trả lời (Quote).
- `reply_comment`: Bình luận đang được chọn để trả lời.

### Actions quan trọng

- `loadMessage()`: Lấy lịch sử tin nhắn.
- `sendMessage()`:
  - **Optimistic UI**: Hiển thị tin nhắn ngay lập tức lên UI (trạng thái `SENDING`).
  - Gọi API background.
  - Update trạng thái `SENT` hoặc `ERROR` khi có kết quả.
- `receiveSocketMessage()`: Nhận tin từ socket -> Push vào `message_list` -> Scroll to bottom (nếu user đang ở dưới cùng).

```mermaid
sequenceDiagram
    participant User
    participant UI as Chat UI
    participant Store as MessageStore
    participant API as Backend API
    participant Socket

    %% Send Message Flow
    rect rgb(240, 248, 255)
    note right of User: Gửi tin nhắn
    User->>UI: Type & Enter
    UI->>Store: sendMessage(text)
    Store->>Store: Add temp msg (SENDING)
    Store->>API: POST /send
    API-->>Store: Return Real Message ID
    Store->>Store: Update temp -> properties (SENT)
    end

    %% Receive Message Flow
    rect rgb(255, 250, 240)
    note right of User: Nhận tin nhắn
    Socket->>Store: Event 'message'
    Store->>Store: Validate & Push to message_list
    Store-->>UI: Reactive Update
    UI->>User: Play Sound / Notification
    end
```

## 4. Page Store (`src/stores/page.ts`) & User Store

- `pageStore`: Lưu thông tin các Page đang active, danh sách Widget (`market_widgets`), danh sách Staff của Page.
- `chatbotUserStore`: Lưu thông tin User hiện tại (Staff Profile).
