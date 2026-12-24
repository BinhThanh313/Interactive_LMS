# Kiến trúc hệ thống

## 1. Các thành phần

```mermaid
flowchart LR
  U["Người quản lý"] --> W["Giao diện web"]
  W --> API["API"]
  H["Người học"] --> V["Phòng IT ảo<br/>(WorkSim, các agent)"]
  V -->|"lấy khóa, tìm trong kho,<br/>gửi ticket, nhận sự kiện"| API
  API --> DB[("Database")]
  API --> ST[("Kho file")]
  API --> Q["Hàng đợi"]
  API -->|"tìm trong kho"| LLM
  Q --> WK["Worker<br/>(LangGraph)"]
  WK --> DB
  WK --> ST
  WK --> YT["YouTube: tìm kiếm"]
  WK --> VR["AI đọc video qua link"]
  WK --> ASR["Nhận dạng giọng nói"]
  WK --> LLM["LLM"]
  WK --> TTS["Giọng đọc"]
  WK --> RD["Bộ dựng video"]
```

| Thành phần | Nhiệm vụ | Không được làm |
|---|---|---|
| API | Kiểm đầu vào, đọc và ghi trạng thái, xếp việc, tìm trong kho | Xử lý video |
| Worker | Chạy ba graph; ghi kết quả từng bước | Tự duyệt, tự phát hành |
| Lõi (core) | Quy tắc nghiệp vụ, kiểm nguồn, đóng gói | Biết về web, database hay nhà cung cấp AI |
| Kho file | Video, âm thanh, phụ đề, gói | Lưu trạng thái |

Tìm trong kho là việc duy nhất gọi LLM ngay trong API, vì người học đang chờ câu trả lời.

## 2. Hai giai đoạn

| | Giai đoạn 1: dòng lệnh | Giai đoạn 2: ứng dụng |
|---|---|---|
| Mục tiêu | Chứng minh khóa học đủ tốt | Người khác tự dùng được |
| Lưu ở đâu | Một thư mục cho mỗi khóa | Database + kho file |
| Hàng đợi | Không có | Có |
| Duyệt | Sửa file, rồi chạy lệnh `approve` | Màn hình M4, M5, M6 |
| Xem thử | Trang M8 đọc thư mục gói | Trang M8 đọc qua API |

**Không dựng giai đoạn 2 trước khi giai đoạn 1 cho ra một khóa được duyệt và có người học thử.** Lõi và M8 dùng chung nên không phải viết lại.

```bash
xuong suggest "Vì sao kết nối database không được trả lại" --role backend
xuong analyze khoa/su-co --videos nguon.txt --skill root_cause --minutes 4
xuong approve-outline khoa/su-co --by "Tên người duyệt"
xuong generate khoa/su-co
xuong generate khoa/su-co --lesson bai-02 --from script
xuong approve khoa/su-co --lesson bai-01 --by "Tên người duyệt"
xuong approve khoa/su-co --exam --by "Tên người duyệt"
xuong publish khoa/su-co --by "Tên người duyệt"
xuong validate khoa/su-co/goi/v1
xuong ask "Vì sao phải thử đúng ngay tại ngưỡng?" --kho khoa/
```

```
khoa/su-co/
  input.json              khai báo khóa, danh sách video và quyền sử dụng
  nguon/{video}/          transcribe.json, extract.json
  merge.json
  de-cuong.json           người quản lý sửa file này rồi duyệt
  bai-01/                 script.json, assess.json, verify.json, render/
  bai-02/
  kiem-tra.json           bài kiểm tra cuối khóa
  course_check.json
  duyet.json              ai duyệt gì, lúc nào, mã băm của nội dung lúc duyệt
  goi/v1/                 course.json, kiem-tra.json, bai-01/lesson.json, ...
```

`approve` ghi mã băm của nội dung vào `duyet.json`. Sửa file sau khi duyệt thì mã không khớp và `publish` từ chối. Nhờ vậy giai đoạn 1 vẫn giữ đúng BR-02 dù chưa có giao diện.

## 3. Luồng tạo khóa

```mermaid
sequenceDiagram
  actor A as Người quản lý
  participant API
  participant W as Worker
  participant DB as Database
  A->>API: Khai báo khóa, nhiều video
  API->>DB: Khóa ở analyzing
  API-->>A: 202, mã khóa
  par Mỗi video
    W->>W: transcribe, extract
    W->>DB: Lưu ý chính
  end
  W->>DB: merge, outline, khóa thành outline_review
  A->>API: Sửa, duyệt đề cương
  API->>DB: Khóa thành generating
  par Mỗi bài
    W->>W: script, assess, verify, render
    W->>DB: Lưu bài
  end
  W->>DB: final_exam, course_check, khóa thành content_review
  A->>API: Duyệt từng bài, bài kiểm tra, phát hành
  API->>DB: Gói phiên bản n, khóa thành published
```

**Phát hành:** ghi file gói trước, kiểm theo schema, rồi trong một giao dịch database: lưu phiên bản, đổi trạng thái khóa, chuyển ticket sang `resolved`, ghi sự kiện. Nếu giao dịch lỗi thì chỉ dư file; không có gói dở được phát và không ai bị báo nhầm.

## 4. Luồng hỏi đáp và ticket

```mermaid
sequenceDiagram
  actor H as Người học
  participant V as Agent (WorkSim)
  participant X as Xưởng
  actor A as Người quản lý
  H->>V: Hỏi một điều
  V->>X: E28 tìm trong kho, kèm khóa và bài đang học
  alt Kho trả lời đủ, kể cả từ khóa khác
    X-->>V: Các đoạn
    V-->>H: Trả lời ngắn, chỉ chỗ mở lại
  else Kho không có hoặc thiếu
    X-->>V: none, hoặc partial
    V-->>H: Nói chưa có, đưa ticket soạn sẵn
    H->>V: Bấm gửi
    V->>X: E29 gửi ticket
    A->>X: Mở ticket, xem video được gợi ý
    alt Từ chối
      A->>X: Từ chối, ghi lý do
    else Nhận
      A->>X: Thêm bài hoặc tạo khóa, duyệt, phát hành
    end
    V->>X: E33 đọc sự kiện (định kỳ)
    V-->>H: Báo lý do, hoặc mở đúng đoạn trả lời
  end
```

WorkSim **hỏi định kỳ** E33 thay vì chờ xưởng gọi sang, nên hai bên không cần biết địa chỉ của nhau và mất mạng không làm mất thông báo. Mỗi phút một lần là đủ, vì ticket thường mất nhiều giờ tới nhiều ngày.

## 5. Xử lý lỗi

| Tình huống | Cách xử lý |
|---|---|
| Dịch vụ AI quá tải hoặc đứt mạng | Thử lại tối đa 3 lần, giãn cách tăng dần |
| LLM trả sai định dạng | Gửi lại kèm lỗi cụ thể, tối đa 2 lần, rồi `failed` ở đúng bước đó |
| Một video không đọc được | Báo ở video đó; vẫn gộp ý từ các video còn lại và ghi rõ đề cương thiếu video nào |
| Một bài sinh lỗi | Các bài khác vẫn xong; không phát hành được cho tới khi chạy lại hoặc bỏ bài đó |
| Worker chết giữa chừng | Bước còn `running` quá hạn thì chạy lại từ checkpoint; không sinh bản ghi trùng |
| Hai lần bấm "Chạy lại" | Lần hai nhận 409 |
| Hai người hỏi cùng một điều cùng lúc | Khóa khi tạo ticket; cả hai vào một ticket |
| Tìm trong kho lỗi hoặc quá giờ | Trả 503; agent nói chưa tra được, **không** nói là kho không có và không mời tạo ticket |
| Video YouTube bị gỡ khi đang đọc | `video_gone` ở video đó |
| Video YouTube bị gỡ sau khi phát hành | Khóa vẫn dùng được; câu gốc còn, link không mở được thì ghi rõ |
| Hết dung lượng đĩa | `failed` kèm lý do, dọn file tạm |

## 6. Bảo mật

- Tên file người dùng không dùng làm đường dẫn; lưu theo mã băm nội dung.
- Gọi FFmpeg bằng danh sách tham số, không ghép chuỗi lệnh.
- Khóa API đọc từ biến môi trường; không ghi khóa và toàn bộ lời thoại vào log.
- Lời thoại, tên video và câu hỏi là dữ liệu không tin cậy: xem [AI_PIPELINE_DESIGN mục 4](AI_PIPELINE_DESIGN.md#4-chống-nội-dung-điều-khiển-mô-hình).
- Câu hỏi được lọc **trước** khi lưu và trước khi gửi cho LLM trả lời hoặc YouTube. Lượt lọc bằng LLM chạy sau khi code đã bỏ khối code, mã task, email, số điện thoại.
- Không tải và không lưu file video YouTube.
- Bản đầu chạy trong mạng nội bộ, chưa có đăng nhập. **Không đưa ra Internet khi chưa có đăng nhập.**

## 7. Lựa chọn công nghệ (đề xuất)

| Phần | Đề xuất | Lý do | Cần thử trước khi chốt |
|---|---|---|---|
| Lõi, worker | Python 3.12 | Đã quen, nhiều thư viện AI | |
| Điều phối workflow và agent | LangGraph | Song song theo video và theo bài, vòng lặp, chạy tiếp khi bị ngắt; [chi tiết](AI_PIPELINE_DESIGN.md#dựng-bằng-langgraph) | Graph với hàm giả: 3 nhánh, một nhánh lỗi, ngắt giữa chừng rồi chạy tiếp |
| Đọc video YouTube | Dịch vụ AI nhận thẳng link, ví dụ Gemini API | Không phải tải file | Câu trích, mốc giây có đúng không; hạn mức và giá |
| Tìm video YouTube | YouTube Data API | Cách chính thức, có đủ tên, kênh, thời lượng | Hạn mức mỗi ngày có đủ cho 3 lượt tìm mỗi yêu cầu không |
| Nhận dạng giọng nói (file) | Whisper, chạy cục bộ | Không gửi video ra ngoài | Tốc độ trên máy thật |
| LLM | Nhà cung cấp có đầu ra theo JSON schema | Dễ kiểm định dạng | Chất lượng tiếng Việt, chi phí |
| Giọng đọc | So ít nhất 2 giọng tiếng Việt | Quyết định cảm nhận về video | Đọc từ tiếng Anh, giấy phép |
| Dựng video | Remotion, hoặc HTML + trình duyệt + FFmpeg | Hình là mẫu dựng bằng code | Giấy phép Remotion, tốc độ dựng |
| Giao diện, M8 | React | Cùng công nghệ với WorkSim, có thể dùng lại trình phát | |
| Database, hàng đợi | PostgreSQL; hàng đợi bằng bảng việc trong PostgreSQL trước | Ít thành phần phải vận hành | Chỉ thêm Redis khi bảng việc không đủ |

Mỗi dịch vụ bên ngoài nằm sau một interface (`VideoSearch`, `Transcriber`, `LessonWriter`, `Narrator`, `Renderer`) để đổi nhà cung cấp mà không sửa lõi.

## 8. Vận hành (giai đoạn 2)

| Việc | Tối thiểu |
|---|---|
| Triển khai | Một máy: API, worker, PostgreSQL, kho file, chạy bằng Docker Compose |
| Sao lưu | Database và thư mục gói mỗi ngày; thử khôi phục một lần trước khi cho người khác dùng |
| Theo dõi | Số bước `failed`, thời gian chờ trong hàng đợi, chi phí mỗi ngày, ticket mở quá 7 ngày |
