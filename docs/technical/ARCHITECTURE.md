# Kiến trúc hệ thống

## 1. Các thành phần

```mermaid
flowchart LR
  U["Người soạn, người duyệt"] --> W["Giao diện web"]
  W --> API["API"]
  V["WorkSim (Đức)"] -->|"lấy gói, tìm bài,<br/>yêu cầu sinh bài"| API
  API --> DB[("Database")]
  API --> ST[("Kho file")]
  API --> Q["Hàng đợi"]
  Q --> WK["Worker"]
  WK --> DB
  WK --> ST
  WK --> ASR["Nhận dạng giọng nói"]
  WK --> LLM["LLM"]
  WK --> TTS["Giọng đọc"]
  WK --> RD["Bộ dựng video"]
  WK --> YT["YouTube: tìm kiếm,<br/>đọc qua link"]
```

| Thành phần | Nhiệm vụ | Không được làm |
|---|---|---|
| API | Kiểm đầu vào, đọc và ghi trạng thái, xếp việc | Xử lý video, gọi LLM |
| Worker | Chạy graph: agent tìm nguồn và 7 bước; ghi kết quả từng bước | Tự phát hành bài |
| Lõi (core) | Quy tắc nghiệp vụ, kiểm nguồn, đóng gói | Biết về web, database hay nhà cung cấp AI |
| Kho file | Video, âm thanh, phụ đề, gói | Lưu trạng thái |

## 2. Hai giai đoạn

| | Giai đoạn 1: dòng lệnh | Giai đoạn 2: ứng dụng |
|---|---|---|
| Mục tiêu | Chứng minh bài học đủ tốt | Người khác tự dùng được |
| Lưu ở đâu | Một thư mục cho mỗi bài | Database + kho file |
| Hàng đợi | Không có, chạy tuần tự | Có |
| Duyệt | Sửa file JSON bằng tay | Màn hình M5 |

**Không dựng giai đoạn 2 trước khi giai đoạn 1 cho ra một bài được người duyệt chấp nhận.** Lõi dùng chung nên không phải viết lại.

```
xuong run video.mp4 --license internal --department it --role backend --skill root_cause --minutes 4 --out bai/su-co
xuong run "https://www.youtube.com/watch?v=..." --license public_link --department it --role backend --skill root_cause --out bai/su-co
xuong ask "Vì sao phải thử đúng ngay tại ngưỡng?" --skill boundary_testing --out bai/bien
xuong run --resume bai/su-co --from script
xuong validate bai/su-co/goi
```

```
bai/su-co/
  input.json          thông tin nguồn, phòng ban, vai trò, kỹ năng
  transcribe.json     kết quả từng bước, bước sau đọc file của bước trước
  extract.json
  design.json
  script.json
  render/             video.mp4, video.vi.vtt, âm thanh từng cảnh
  assess.json
  verify.json
  goi/                lesson.json, video.mp4, video.vi.vtt, tai-lieu.md
```

## 3. Luồng tạo bài

```mermaid
sequenceDiagram
  actor A as Người soạn
  participant API
  participant Q as Hàng đợi
  participant W as Worker
  participant DB as Database
  A->>API: Tải video, tạo bài
  API->>DB: Bài ở processing
  API->>Q: Xếp việc
  API-->>A: 202, mã bài
  Q->>W: Mã bài
  loop Từng bước
    W->>DB: Bước đang chạy
    W->>W: Xử lý, kiểm kết quả
    W->>DB: Lưu kết quả, bước xong
  end
  W->>DB: Bài thành draft
  A->>API: Hỏi trạng thái
  API-->>A: draft
```

## 4. Luồng duyệt và phát hành

```mermaid
sequenceDiagram
  actor B as Người duyệt
  participant API
  participant ST as Kho file
  participant DB as Database
  participant V as Ứng dụng công ty ảo
  B->>API: Duyệt
  API->>API: Kiểm mục không khớp đã xác nhận
  API->>ST: Ghi gói phiên bản n
  API->>API: Kiểm lesson.json theo schema
  API->>DB: Lưu gói và bài published trong một giao dịch
  API-->>B: Phiên bản n
  V->>API: Lấy gói
  API-->>V: lesson.json phiên bản n
```

Ghi file trước, lưu database sau. Nếu lưu database lỗi thì chỉ dư file, không có gói dở được phát.

### Luồng bài tự hỏi (Should)

```mermaid
sequenceDiagram
  actor H as Người học
  participant V as WorkSim (Đức)
  participant API
  participant W as Worker
  participant YT as YouTube
  H->>V: Hỏi một điều chưa hiểu
  V->>API: E25 tìm trong kho
  alt Kho trả lời đủ
    API-->>V: Bài và chỗ nên mở
    V-->>H: Mở bài
  else Thiếu một phần hoặc chưa có
    API-->>V: Phần có sẵn, phần còn thiếu
    V->>API: E26 yêu cầu sinh bài
    API-->>V: 202, mã yêu cầu
    V-->>H: Đang soạn, cứ làm việc khác
    loop Agent, trong giới hạn
      W->>YT: Tìm, đọc, xét đã đủ ý chưa
    end
    W->>W: Bảy bước, tự kiểm, đóng gói unreviewed
    loop Tới khi xong
      V->>API: E27 xem tiến độ
    end
    V-->>H: Bài đã sẵn sàng
  end
```

Sinh bài lâu hơn nhiều so với hạn 30 giây mỗi lượt AI của WorkSim, nên WorkSim **không chờ** trong một lượt trò chuyện mà hỏi lại E27 định kỳ. Trong hàng đợi, bài tự hỏi được ưu tiên vì có người đang chờ.

## 5. Xử lý lỗi

| Tình huống | Cách xử lý |
|---|---|
| Dịch vụ AI quá tải hoặc đứt mạng | Thử lại tối đa 3 lần, giãn cách tăng dần |
| LLM trả sai định dạng | Gửi lại kèm lỗi cụ thể, tối đa 2 lần, rồi `failed` |
| `verify` lỗi khi đang gửi duyệt | Hết lần thử thì bài về `draft`, không thành `failed`; người soạn gửi lại |
| Worker chết giữa chừng | Bước còn `running` quá hạn thì chạy lại; mỗi bước chạy lại cho cùng kết quả đích, không sinh bản ghi trùng |
| Hai lần bấm "Chạy lại" | Lần hai nhận 409 |
| Hai người hỏi cùng một điều cùng lúc | Dùng chung một yêu cầu, chỉ sinh một bài |
| Video YouTube bị gỡ khi đang sinh | Bỏ video đó, dùng nguồn còn lại; không còn nguồn thì `no_good_source` |
| Video YouTube bị gỡ sau khi có bài | Gói vẫn dùng được; câu gốc còn, link không mở được thì ghi rõ |
| Hết dung lượng đĩa | `failed` kèm lý do, dọn file tạm |

## 6. Bảo mật

- Tên file người dùng không dùng làm đường dẫn; lưu theo mã băm nội dung.
- Gọi FFmpeg bằng danh sách tham số, không ghép chuỗi lệnh.
- Khóa API đọc từ biến môi trường; không ghi khóa và toàn bộ lời thoại vào log.
- Lời thoại là dữ liệu không tin cậy: xem [AI_PIPELINE_DESIGN mục 4](AI_PIPELINE_DESIGN.md#4-chống-lời-thoại-điều-khiển-mô-hình).
- Từ khóa tìm YouTube do hệ thống viết lại từ câu hỏi đã lọc; không chứa tên người học, code hay nội dung ticket.
- Không tải và không lưu file video YouTube.
- Bản đầu chạy trong mạng nội bộ, chưa có đăng nhập. **Không đưa ra Internet khi chưa có đăng nhập.**

## 7. Lựa chọn công nghệ (đề xuất)

| Phần | Đề xuất | Lý do | Cần thử trước khi chốt |
|---|---|---|---|
| Lõi, worker | Python 3.12 | Đã quen, nhiều thư viện AI | |
| Nhận dạng giọng nói | Whisper (bản chạy cục bộ) | Không gửi video ra ngoài | Tốc độ trên máy thật |
| LLM | Nhà cung cấp có đầu ra theo JSON schema | Dễ kiểm định dạng | Chất lượng tiếng Việt, chi phí |
| Giọng đọc | So ít nhất 2 giọng tiếng Việt | Quyết định cảm nhận về video | Đọc từ tiếng Anh, giấy phép |
| Dựng video | Remotion, hoặc HTML + trình duyệt + FFmpeg | Remotion dùng React, cùng công nghệ giao diện với WorkSim | Giấy phép Remotion, tốc độ dựng |
| Database, hàng đợi | PostgreSQL, Redis | Chỉ dùng ở giai đoạn 2. WorkSim cũng dùng PostgreSQL và Python 3.12, nhưng không cần hàng đợi riêng | Có cần Redis không, hay dùng bảng việc trong PostgreSQL |
| Điều phối agent và workflow | LangGraph; mỗi nút là một hàm Python thường | Cần vòng lặp, rẽ nhánh và chạy tiếp khi bị ngắt; [so sánh được mất](AI_PIPELINE_DESIGN.md#1-tổng-quan). WorkSim cũng để LangGraph là lựa chọn mở | Dựng thử graph với hàm giả, ngắt giữa chừng rồi chạy tiếp |
| Đọc video YouTube | Dịch vụ AI nhận thẳng link, ví dụ Gemini API | Không phải tải file | Câu trích, mốc giây có đúng không; giới hạn và giá (tính năng còn thử nghiệm) |

Mỗi dịch vụ bên ngoài nằm sau một interface (`SourceFinder`, `Transcriber`, `LessonWriter`, `Narrator`, `Renderer`) để đổi nhà cung cấp mà không sửa lõi.
