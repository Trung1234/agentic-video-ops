# Hướng dẫn Tích hợp TikTok Content Posting API

Tài liệu này mô tả chi tiết luồng xác thực, các endpoints cần thiết, cấu trúc payload và cơ chế xử lý lỗi để hệ thống AI Agent tự động đẩy video lên tài khoản TikTok của người dùng một cách hợp pháp và an toàn.

---

## 1. Điều kiện tiên quyết & Thiết lập TikTok Developer App

1. Đăng ký tài khoản tại [TikTok for Developers](https://developers.tiktok.com/).
2. Tạo một ứng dụng mới (App) và kích hoạt sản phẩm **Content Posting API**.
3. Khai báo các quyền (Scopes) bắt buộc trong phần cấu hình OAuth:
   * `user.info.basic`: Lấy thông tin cơ bản (tên, avatar) để hiển thị trên giao diện quản lý kênh.
   * `video.upload`: Cho phép đẩy video lên mục **Nháp (Inbox / Drafts)** của người dùng *(Khuyên dùng cho giai đoạn đầu)*.
   * `video.publish`: Cho phép đăng công khai trực tiếp (**Direct Post**) lên tường của người dùng *(Yêu cầu App phải qua quy trình Audit của TikTok; nếu chưa Audit, video đăng qua Direct Post sẽ tự động chuyển về chế độ `SELF_ONLY` - Chỉ mình tôi)*.

---

## 2. Luồng xác thực người dùng (OAuth 2.0)

Hệ thống cần lưu trữ `access_token` và `refresh_token` cho từng kênh TikTok của người dùng:

1. **Tạo URL ủy quyền:** Chuyển hướng người dùng tới:
   `https://www.tiktok.com/v2/auth/authorize/?client_key={CLIENT_KEY}&scope=user.info.basic,video.upload,video.publish&response_type=code&redirect_uri={REDIRECT_URI}&state={CSRF_TOKEN}`
2. **Đổi Authorization Code lấy Token:**
   * **Endpoint:** `POST https://open.tiktokapis.com/v2/oauth/token/`
   * **Header:** `Content-Type: application/x-www-form-urlencoded`
   * **Body:** `client_key`, `client_secret`, `code`, `grant_type=authorization_code`, `redirect_uri`
3. **Cơ chế tự động làm mới Token (Token Refresh Workflow):**
   * `access_token` có thời hạn ngắn (thường 24 giờ), trong khi `refresh_token` kéo dài tới 365 ngày.
   * Thiết lập Cronjob hoặc kiểm tra trước mỗi lần đăng: nếu `expires_in < 3600` giây, gọi lại endpoint `/v2/oauth/token/` với `grant_type=refresh_token` để cập nhật token mới vào Database.

---

## 3. Hai chế độ đăng tải Video (Posting Modes)

### Chế độ A: Đẩy vào mục Nháp (Upload to Inbox / Drafts) — *Khuyên dùng*
Người dùng nhận được thông báo trên ứng dụng TikTok điện thoại, vào mục Thông báo hệ thống để chọn nhạc trending, gắn link sản phẩm TikTok Shop và bấm đăng thủ công. Cách này giúp video đạt tương tác tự nhiên cao nhất và tránh bị đánh dấu spam.

* **Bước 1: Khởi tạo phiên tải lên (Initialize Upload)**
  * **Endpoint:** `POST https://open.tiktokapis.com/v2/post/publish/inbox/video/init/`
  * **Headers:**
    ```http
    Authorization: Bearer {access_token}
    Content-Type: application/json; charset=UTF-8
    ```
  * **Request Body:**
    ```json
    {
      "source_info": {
        "source": "FILE_UPLOAD",
        "video_size": 15728640,
        "chunk_size": 15728640,
        "total_chunk_count": 1
      }
    }
    ```
  * **Response:** Trả về `publish_id` và `upload_url`.

---

### Chế độ B: Đăng trực tiếp lên kênh (Direct Post)
Phù hợp cho việc lên lịch đăng tự động hoàn toàn không cần thao tác trên điện thoại.

* **Bước 0: Truy vấn thông tin cài đặt của Creator (Bắt buộc theo chính sách TikTok)**
  * **Endpoint:** `POST https://open.tiktokapis.com/v2/post/publish/creator_info/query/`
  * Mục đích: Kiểm tra giới hạn đăng bài trong ngày (`max_video_post_duration_sec`), các chế độ riêng tư được phép (`privacy_level_options`), và trạng thái cho phép bình luận/duet/stitch.

* **Bước 1: Khởi tạo phiên đăng trực tiếp**
  * **Endpoint:** `POST https://open.tiktokapis.com/v2/post/publish/video/init/`
  * **Request Body:**
    ```json
    {
      "post_info": {
        "title": "Bí quyết giữ lớp nền căng bóng cả ngày #makeup #reviewlamdep",
        "privacy_level": "PUBLIC_TO_EVERYONE",
        "disable_duet": false,
        "disable_comment": false,
        "disable_stitch": false,
        "video_cover_timestamp_ms": 1500
      },
      "source_info": {
        "source": "FILE_UPLOAD",
        "video_size": 15728640,
        "chunk_size": 15728640,
        "total_chunk_count": 1
      }
    }
    ```

---

## 4. Tải dữ liệu Video (Binary Upload) & Kiểm tra trạng thái

Sau khi có `upload_url` từ Bước 1 (của Chế độ A hoặc B), Workflow thực hiện đẩy file `.mp4` lên server TikTok:

### Bước 2: Upload file `.mp4`
* **Method:** `PUT {upload_url}`
* **Headers:**
  ```http
  Content-Type: video/mp4
  Content-Length: 15728640
  Content-Range: bytes 0-15728639/15728640
  ```
* **Body:** Dữ liệu nhị phân (Binary stream) của file video.
* *(Lưu ý: Với video dưới 64MB, nên gửi 1 chunk duy nhất `total_chunk_count = 1` để đơn giản hóa luồng xử lý. Nếu lớn hơn, chia nhỏ mỗi chunk từ 5MB đến 64MB).*

### Bước 3: Kiểm tra trạng thái xử lý (Polling Status)
TikTok cần vài giây đến vài phút để mã hóa lại video trên hệ thống của họ.
* **Endpoint:** `POST https://open.tiktokapis.com/v2/post/publish/status/fetch/`
* **Body:** `{"publish_id": "{publish_id}"}`
* **Các trạng thái trả về (`status`):**
  * `PROCESSING_UPLOAD` / `PROCESSING_DOWNLOAD`: Đang xử lý, chờ 5–10 giây và gọi lại.
  * `SEND_TO_USER_INBOX`: Đã gửi vào mục Nháp của người dùng thành công (Chế độ A).
  * `PUBLISH_COMPLETE`: Đã đăng công khai lên kênh thành công (Chế độ B).
  * `FAILED`: Thất bại (kiểm tra trường `fail_reason` để log lỗi và báo cho người dùng qua Telegram).

---

## 5. Ràng buộc kỹ thuật & Mã lỗi thường gặp (Guardrails)

* **Thông số video bắt buộc:**
  * Định dạng: `.mp4` (H.264) hoặc `.webm`.
  * Kích thước tối thiểu: Chiều rộng/cao tối thiểu `360px`, tối đa `4096px`.
  * Thời lượng: Tối thiểu `3 giây`, tối đa theo giới hạn của từng tài khoản (thường là 10 phút).
  * Dung lượng tối đa: `4GB`.
* **Xử lý Rate Limit & Lỗi phổ biến:**
  * `spam_risk_too_many_posts`: Tài khoản vượt giới hạn đăng bài trong ngày của TikTok -> Workflow cần chặn lịch đăng tiếp theo trong 24h và thông báo cho người dùng.
  * `unaudited_client_can_only_post_to_private_accounts`: Ứng dụng chưa được TikTok duyệt (Audit) nhưng lại truyền `PUBLIC_TO_EVERYONE` -> Cần gửi hồ sơ xin Audit App trên Developer Portal (kèm video quay màn hình luồng hoạt động của hệ thống).
  * `access_token_invalid`: Token hết hạn hoặc người dùng đã thu hồi quyền trên app TikTok -> Gửi link yêu cầu người dùng kết nối lại OAuth qua Telegram.