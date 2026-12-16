# Product & Technical Blueprint: TikTok Auto-Publish AI Agent

## 1. Tổng quan kiến trúc & Nguyên tắc thiết kế

Hệ thống được xây dựng theo triết lý **Hybrid AI Architecture (Kiến trúc Lai)**:
* **Deterministic Workflows (Luồng xử lý tất định):** Sử dụng cho các tác vụ đòi hỏi độ chính xác tuyệt đối, tốc độ cao, chi phí thấp và tuân thủ quy tắc cứng (xử lý file media, cắt ghép khung hình, hàng đợi, gọi API, retry).
* **Probabilistic AI Models (Mô hình AI):** Chỉ sử dụng ở những điểm cần sự thấu hiểu ngữ nghĩa, nhận diện giọng nói, xử lý ngôn ngữ tự nhiên và sáng tạo nội dung theo ngữ cảnh.

---

## 2. Phân rã chi tiết: Thành phần dùng AI Model vs. Thành phần dùng Workflow

### Bảng tổng hợp phân bổ trách nhiệm

| Giai đoạn (Stage) | Tác vụ cụ thể | Cơ chế thực thi | Công nghệ / Model đề xuất | Lý do lựa chọn |
| :--- | :--- | :--- | :--- | :--- |
| **1. Ingestion** | Nhận video thô từ Telegram / Google Drive | **Workflow** | Webhook / Polling + S3/R2 Storage | Tác vụ I/O mạng thuần túy, không cần suy luận. |
| **1. Ingestion** | Chuẩn hóa định dạng video đầu vào (CFR, độ phân giải) | **Workflow** | FFmpeg CLI (`-r 30 -vf scale=1080:1920`) | Tránh lỗi lệch tiếng (desync) khi cắt ghép ở các bước sau. |
| **2. Audio & Vision** | Bóc băng giọng nói kèm mốc thời gian từng từ (Word-level) | **AI Model (ASR)** | `Faster-Whisper (large-v3)` hoặc `OpenAI Whisper API` | Cần độ chính xác cao với tiếng Việt và từ lóng. |
| **2. Audio & Vision** | Phân tích ngữ nghĩa để lọc câu nói vấp, lặp ý | **AI Model (LLM)** | `Gemini 2.5 Flash` / `Claude 3.5 Haiku` (Structured Output) | Cần hiểu ngữ cảnh để phân biệt "lặp để nhấn mạnh" và "nói nhịu/nói lại". |
| **2. Audio & Vision** | Tìm tọa độ khoảng lặng dài (> 0.4s) | **Workflow** | Python Script + FFmpeg `silencedetect` | Tính toán toán học dựa trên dB và timestamp từ Whisper, nhanh và miễn phí. |
| **2. Video Editing** | Cắt ghép các đoạn video sạch & nối lại | **Workflow** | FFmpeg `trim` + `atrim` + `concat` filter | Thao tác xử lý tín hiệu media chính xác đến từng mili-giây. |
| **2. Video Editing** | Tạo file phụ đề động (`.ass`) highlight theo từng từ | **Workflow** | Python Script (tính toán từ JSON word-timestamps) | Định dạng style, màu sắc, vị trí Safe Zone theo quy tắc cố định. |
| **2. Video Editing** | Gắn phụ đề cứng (Burn-in) & Chèn B-Roll (nếu có) | **Workflow** | FFmpeg (`ass` filter & `overlay` filter) | Render đồ họa ổn định, không bị biến dạng khuôn mặt như Gen-AI. |
| **3. Enrichment** | Truy xuất phong cách kênh (Brand Voice) & từ điển sửa lỗi | **Workflow + Vector DB** | PostgreSQL (`pgvector`) / Qdrant | Tìm kiếm tương đồng ngữ nghĩa nhanh từ lịch sử kênh. |
| **3. Enrichment** | Sinh Hook (3s đầu), Caption chuẩn SEO & Hashtag | **AI Model (LLM)** | `Gemini 2.5 Flash` / `GPT-4o-mini` | Sáng tạo nội dung dựa trên transcript và công thức Hook-Story-Offer. |
| **4. Approval & Post**| Gửi bản nháp duyệt 1 chạm (Human-in-the-Loop) | **Workflow** | Telegram Bot API (Inline Keyboard) | Đảm bảo an toàn nội dung, tránh vi phạm chính sách cộng đồng. |
| **4. Approval & Post**| Đẩy video lên TikTok (Draft hoặc Direct Post) | **Workflow** | TikTok Content Posting API (REST / Chunked Upload) | Giao thức truyền tải file nhị phân và xác thực OAuth2. |

---

## 3. Luồng dữ liệu chi tiết (End-to-End State Machine)

Hệ thống quản lý trạng thái từng video thông qua **State Machine** lưu trong Database (PostgreSQL/Redis) để đảm bảo khả năng phục hồi khi gặp sự cố:

1. `UPLOADED`: Người dùng gửi video thô qua Telegram/Drive. Workflow tải file về Storage tạm và đẩy Job vào hàng đợi (Redis Queue / Celery).
2. `PREPROCESSED`: Workflow dùng FFmpeg chuyển đổi video về chuẩn `1080x1920`, `30fps` (Constant Frame Rate), tách riêng file âm thanh `.wav` (16kHz, mono) để tối ưu tốc độ nhận diện giọng nói.
3. `TRANSCRIBED`: **AI Model (Whisper)** xử lý file `.wav`, trả về mảng JSON chứa từng từ và mốc thời gian `[word, start_time, end_time]`.
4. `EDL_GENERATED` *(Edit Decision List)*:
   * **AI Model (LLM)** đọc toàn bộ transcript, đánh dấu index của các từ/câu bị nói vấp hoặc dư thừa.
   * **Workflow (Python)** loại bỏ các index bị đánh dấu, đồng thời gộp các khoảng lặng vượt ngưỡng cấu hình (ví dụ `> 0.4s`), xuất ra danh sách các đoạn thời gian hợp lệ `[[start_1, end_1], [start_2, end_2], ...]`.
5. `RENDERED`:
   * **Workflow (Python)** ánh xạ lại timestamp của phụ đề theo dòng thời gian mới sau khi cắt, sinh file `.ass` nằm trong vùng an toàn (Safe Zone: cách đáy ít nhất `25%`, cách lề phải `15%`).
   * **Workflow (FFmpeg)** thực hiện cắt nối và burn phụ đề trong một pipeline duy nhất.
6. `ENRICHED`: **AI Model (LLM)** nhận transcript sạch + Brand Voice của kênh -> trả về JSON gồm: `hook_text`, `caption`, `hashtags`, `suggested_cover_time`.
7. `PENDING_APPROVAL`: **Workflow (Telegram Bot)** gửi video thành phẩm kèm caption về cho người dùng với các nút bấm tương tác.
8. `PUBLISHED` / `DRAFTED`: Sau khi người dùng bấm duyệt, **Workflow** gọi TikTok API để tải video lên và cập nhật trạng thái hoàn tất.

---

## 4. Cấu trúc Prompt chuẩn cho AI Model (LLM Modules)

### 4.1. Prompt lọc câu nói vấp (Semantic Deduplication)
* **Input:** Danh sách các câu/từ kèm `id` và `timestamp`.
* **System Instruction:**
  > Bạn là biên tập viên video chuyên nghiệp. Nhiệm vụ của bạn là phân tích bản ghi âm thô của một người đang tự quay video. Hãy xác định các đoạn người nói bị vấp, nói nhịu, hoặc nói lặp lại cùng một ý do chưa ưng ý ở lần nói trước. Chỉ giữ lại lần diễn đạt hoàn chỉnh và tự nhiên nhất cuối cùng. Tuyệt đối không xóa các câu lặp lại có chủ đích tu từ để nhấn mạnh. Trả về kết quả dưới dạng JSON chứa danh sách `removed_word_ids`.

### 4.2. Prompt sinh Metadata chuẩn chuyển đổi (Enrichment)
* **Input:** Transcript sạch + Thông tin ngành hàng/Kênh + Công thức (Hook - Story - Offer).
* **System Instruction:**
  > Bạn là chuyên gia tối ưu nội dung TikTok. Dựa trên nội dung video đã cắt, hãy tạo:
  > 1. `overlay_hook`: Câu tiêu đề hiển thị trên màn hình trong 3 giây đầu (tối đa 8 từ, đánh trúng nỗi đau hoặc sự tò mò).
  > 2. `caption`: Mô tả ngắn gọn dưới 150 ký tự, chứa từ khóa chính tự nhiên và 1 câu kêu gọi hành động (CTA) hướng về giỏ hàng/bình luận.
  > 3. `hashtags`: Gồm 3 hashtag ngách + 2 hashtag mở rộng (không dùng hashtag rác như #xuhuong).

---

## 5. Yêu cầu hạ tầng & Tối ưu chi phí

* **Compute (Worker):** VPS có ít nhất 4 vCPU, 8GB RAM (nếu dùng Whisper API) hoặc GPU tầm trung (T4 / RTX 3060) nếu tự host `Faster-Whisper` để giảm chi phí xuống gần 0đ/video.
* **Storage:** S3-compatible (Cloudflare R2 miễn phí egress) kết hợp Lifecycle Policy tự động xóa video thô và video tạm sau **24 giờ**.
* **Concurrency Control:** Giới hạn tối đa 2 tiến trình FFmpeg chạy song song trên mỗi node để tránh nghẽn CPU/RAM.