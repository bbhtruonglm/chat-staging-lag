# Nghiệp vụ: Tích hợp Webhook

## 1. Tổng quan

Webhook cho phép Retion Chat đẩy dữ liệu realtime sang hệ thống bên thứ 3 (CRM, ERP, Google Sheet) mỗi khi có sự kiện phát sinh.

File cấu hình: `src/views/Dashboard/Org/Webhook.vue`

## 2. Cấu hình

- **Endpoint URL**: Đường dẫn server nhận dữ liệu của khách hàng.
- **Status**: Enable/Disable.
- **Secret Key** (Optional): Để xác thực request (HMAC Signature).

## 3. Các sự kiện (Trigger Events)

Hệ thống hỗ trợ bắn webhook cho các sự kiện:

1.  **New Message**: Có tin nhắn mới từ khách hàng.
    - Payload: `sender_id`, `message_text`, `attachments`, `timestamp`.
2.  **New Comment**: Có bình luận mới.
    - Payload: `post_id`, `comment_id`, `message`, `user_info`.
3.  **Order Change**: Trạng thái đơn hàng thay đổi (nếu có module Order).

## 4. Cơ chế Retry & Logs

```mermaid
sequenceDiagram
    participant EventSystem as Retion Chat System
    participant WebhookService
    participant ClientServer as Client Endpoint

    EventSystem->>WebhookService: Event Occurs (New Msg)
    WebhookService->>WebhookService: Prepare Payload
    loop Retry Logic (Max 3)
        WebhookService->>ClientServer: POST /webhook (HMAC Signature)
        alt Success (200 OK)
            ClientServer-->>WebhookService: 200 OK
            WebhookService->>WebhookService: Log Success
        else Failure (4xx, 5xx)
            ClientServer-->>WebhookService: Error / Timeout
            WebhookService->>WebhookService: Wait (Exponential Backoff)
            WebhookService->>WebhookService: Log Error & Retry
        end
    end
```

- **Retry**: Nếu endpoint của khách hàng trả về lỗi (khác 200 OK), hệ thống sẽ thử lại (Exponential backoff) tối đa 3 lần.
- **History Logs**:
  - User có thể xem lại lịch sử các request đã gửi trong tab **Lịch sử cuộc gọi**.
  - Hiển thị đầy đủ: Thời gian, Payload gửi đi, HTTP Status Code trả về.
  - Giúp debug dễ dàng khi tích hợp.

## 5. Security

- Để đảm bảo request đến từ Retion Chat, khuyến nghị verify `X-Hub-Signature` trong header (nếu có implement).
- Endpoint của khách hàng bắt buộc phải hỗ trợ `HTTPS`.
