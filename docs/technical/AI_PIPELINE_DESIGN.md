# Thiết kế agent và các bước AI

Xưởng là một **agent có workflow**, theo yêu cầu của mentor:
- **Agent tìm nguồn** tự quyết định: tìm từ khóa nào, đọc video nào, đã đủ ý chưa, tìm tiếp hay dừng ([mục 6](#6-agent-tìm-nguồn)).
- **Workflow 7 bước** sinh bài theo thứ tự cố định. Phần này không để agent tự quyết, vì thứ tự luôn giống nhau và cố định thì dễ kiểm hơn.

Đức trong WorkSim là agent khác, của bạn cùng nhóm: trò chuyện với người học rồi gọi xưởng.

## 1. Tổng quan

```mermaid
flowchart TD
  H["Bài tự hỏi:<br/>câu hỏi của người học"] --> K{"Tìm trong kho"}
  K -->|"đủ"| R0["Trả bài có sẵn"]
  K -->|"thiếu, chưa có"| AG
  subgraph AG["Agent tìm nguồn (tự quyết định)"]
    N["Nghĩ: còn thiếu ý nào?"] --> C{"Chọn công cụ"}
    C -->|"tìm YouTube"| N
    C -->|"đọc video"| N
  end
  AG -->|"không có nguồn tốt"| X["no_good_source"]
  G["Bài được giao:<br/>người soạn chọn video"] --> T
  AG -->|"đủ nguồn"| T
  subgraph WF["Workflow 7 bước (cố định)"]
    T["transcribe"] --> E["extract"] --> D["design"] --> S["script"] --> R["render"] --> A["assess"] --> V{"verify"}
  end
  V -->|"bài tự hỏi, chưa đạt:<br/>sinh lại, tối đa 2 lần"| S
  V -->|"bài tự hỏi, đạt"| P["Vào kho,<br/>nhãn chưa duyệt"]
  V -->|"bài được giao"| B["Bản nháp,<br/>chờ người duyệt"]
```

**Dựng bằng LangGraph (đề xuất).** Sơ đồ trên là một graph: mỗi bước là một nút, agent tìm nguồn là một graph con có vòng lặp.

| Được gì | Giá phải trả |
|---|---|
| Lưu trạng thái sau từng nút, bị ngắt thì chạy tiếp (NFR-05) | Phải học khái niệm graph, state, checkpoint |
| Rẽ nhánh, vòng lặp, giới hạn số vòng có sẵn | Thêm một thư viện phải theo phiên bản |
| Nhìn được agent đã đi qua nút nào, vì sao | Lỗi trong graph khó lần hơn hàm thường |

LangGraph **không** làm bài học hay hơn; chất lượng nằm ở prompt, nguồn và `verify`. Để không bị khóa vào nó:
- Mỗi nút là một hàm Python thường, nhận và trả dữ liệu, test được mà không cần LangGraph.
- LangGraph chỉ giữ trạng thái **của một lần chạy**. Trạng thái bài học (`draft`, `in_review`...) nằm trong database. Việc chờ người duyệt có thể kéo dài nhiều ngày nên không giữ graph chạy để chờ.

| Bước | Dùng gì | Nhận | Trả | Người xen vào |
|---|---|---|---|---|
| `transcribe` | AI đọc link YouTube; nhận dạng giọng nói với file | Link, file hoặc phụ đề | Các đoạn lời thoại | |
| `extract` | LLM | Lời thoại, chữ trên slide | Chương, ý chính, câu gốc | |
| `design` | LLM + code | Ý chính, vai trò, thời lượng | Mục tiêu, ý được chọn | Sửa mục tiêu |
| `script` | LLM + code | Mục tiêu, ý, thuật ngữ | Các cảnh | Sửa lời |
| `render` | Giọng đọc + code | Các cảnh | Video, phụ đề, thời lượng thật | |
| `assess` | LLM + code | Mục tiêu, ý, các cảnh | Câu hỏi, tài liệu | Sửa câu hỏi |
| `verify` | Code + LLM | Mọi nội dung và nguồn | Kết quả kiểm từng mục | Người duyệt |

Ở lần chạy đầu, 7 bước chạy liền để người soạn thấy ngay một bài hoàn chỉnh, rồi mới sửa.

**Hai luồng dùng chung 7 bước này.** Bài tự hỏi khác ở hai đầu: agent tìm nguồn chạy ở trước ([mục 6](#6-agent-tìm-nguồn)), và cuối cùng máy tự quyết định đạt hay không thay vì chờ người duyệt.

## 2. Chi tiết từng bước

### transcribe
- Bỏ đoạn rỗng; mốc giây phải tăng dần.
- Không có lời nói: dừng với mã `no_speech`.
- Lưu theo mã băm của file, hoặc mã video YouTube, để không đọc lại trong cùng một lần chạy.
- Nhiều video thì chạy riêng từng video.

Có ba cách lấy nội dung một video YouTube. Xưởng dùng **cách 1**:

| | 1. Gửi link cho AI | 2. Tải video về rồi xử lý | 3. Lấy phụ đề có sẵn |
|---|---|---|---|
| Cách làm | Gửi link, dịch vụ AI tự mở video, nghe và xem hình, trả kết quả | Tải MP4 về máy, chạy Whisper, tự cắt hình slide | Chỉ lấy chữ, không nghe và không xem hình |
| Điều khoản YouTube | Không tải file về | Cấm tải khi chưa được phép | API chính thức chỉ cho tải phụ đề của video mình có quyền sửa |
| Độ đúng câu, mốc giây | Do AI viết ra, có thể sai; mốc theo từng giây | Tốt hơn, kiểm lại được trên file | Tùy phụ đề; phụ đề tự động hay sai từ chuyên môn |
| Thấy slide, code trên hình | Có, nhưng hình lấy mẫu thưa (mặc định khoảng 1 hình mỗi giây) | Có, tự chọn hình | Không |
| Tốn | Phí theo độ dài video; giới hạn giờ mỗi ngày ở gói miễn phí | Ổ đĩa, máy chạy Whisper | Gần như không |

- Cách 1 chỉ được dùng khi đạt ngưỡng ở [TEST_PLAN mục 4](../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung).
- Cách 2 dành cho file mình có quyền giữ (FR-01). Hai cách trả về **cùng một định dạng lời thoại**, nên từ `extract` trở đi không cần biết nguồn là gì.

### extract
- Đưa lời thoại theo từng đoạn có đánh số. LLM trả **số đoạn**, code tự lấy câu gốc và mốc giây từ số đoạn đó. Nhờ vậy LLM không thể bịa câu gốc.
- Mỗi ý có loại: khái niệm, cách làm, cảnh báo, ví dụ.
- Lời thoại dài hơn giới hạn thì chia theo chương, rút ý từng phần, rồi gộp ý trùng.
- Nhiều video thì rút ý riêng từng video; mỗi ý ghi rõ thuộc video nào.

```json
{ "chapter": "Vì sao không vội restart", "kind": "warning", "content": "Restart làm mất trạng thái lúc lỗi", "segment_ids": [118, 119] }
```

### design
- Nhiều video: trước hết **gộp ý**. LLM ghép các ý cùng nội dung (giữ mọi câu gốc) và đánh dấu các cặp trái nhau kèm lý do; code chỉ nhận mã ý có thật.
- Ý trái nhau: bài được giao chờ người soạn chọn; bài tự hỏi giữ cả hai và kịch bản phải nói rõ là hai nguồn khác nhau.
- Bài tự hỏi: ít nhất một mục tiêu phải trả lời thẳng câu hỏi của người học.
- Đề xuất kỹ năng từ danh sách chung, và 3–8 câu hỏi mà bài trả lời được (dùng cho FR-28).
- LLM đề xuất 3–5 mục tiêu theo vai trò, rồi gán mỗi ý vào tối đa một mục tiêu và chấm mức cần thiết 1–5.
- Code chọn: mỗi mục tiêu lấy ý cần nhất trước, sau đó thêm ý theo mức cần thiết cho tới khi đủ thời lượng.
- Mục tiêu không có ý nào thì bỏ hoặc sinh lại; dưới 3 mục tiêu thì `failed` với mã `not_enough_content`.
- Mục tiêu người dùng đã sửa được giữ nguyên.

### script
- LLM nhận: ý đã chọn, danh sách mẫu cảnh và giới hạn chữ, bảng thuật ngữ, giọng văn.
- Mỗi cảnh trả về `kind`, `template`, `visual`, `narration`, `key_point_ids`.
- Code kiểm: mẫu cảnh có thật, chữ trong giới hạn, `key_point_ids` tồn tại, cảnh nội dung có nguồn, ý đã chọn nào cũng được dùng.
- Thời lượng ước tính = số âm tiết / tốc độ đọc. Tốc độ đọc `TBD`, đo từ giọng đã chọn.

### render
- Tạo âm thanh từng cảnh, đo độ dài thật, rồi mới xếp thời gian cho hình và phụ đề.
- Giữ âm thanh theo mã băm của lời giảng; sửa một cảnh chỉ tạo lại âm thanh cảnh đó.

### assess
- Mỗi mục tiêu ít nhất một câu, hỏi **cách xử lý** hơn là hỏi thuộc lòng.
- Đáp án sai phải hợp lý, lấy từ lỗi hay gặp trong nguồn nếu có.
- Code xáo thứ tự lựa chọn để đáp án đúng không dồn vào một vị trí.
- Câu hỏi trỏ tới cảnh cần xem lại, không lưu số giây; số giây được tính khi đóng gói.

### verify

| Kiểm | Bằng | Kết quả |
|---|---|---|
| Có nguồn không? | Code | `missing` nếu không |
| Nguồn có nói điều này không? | LLM, một lượt gọi riêng, chỉ nhận nội dung và câu gốc | `ok` hoặc `mismatch` kèm lý do |
| Số liệu, tên riêng có trong nguồn không? | Code so chuỗi | `mismatch` nếu không thấy |
| Cảnh chuyển tiếp có chứa kiến thức không? | LLM | `mismatch` nếu có |

LLM kiểm cũng có thể sai, nên `ok` chỉ giúp người duyệt ưu tiên, **không thay** người duyệt.

**Bài tự hỏi:** mục `missing` hoặc `mismatch` được sinh lại tối đa 2 lần. Hết lần mà còn thì cả bài `failed` với mã `verify_failed`. Đạt hết thì đóng gói `unreviewed`. Vì máy kiểm vẫn có thể sót, bài luôn mang nhãn chưa duyệt.

## 3. Quy tắc gọi LLM

- Đầu ra luôn theo JSON schema; sai thì gửi lại kèm lỗi cụ thể, tối đa 2 lần.
- Mỗi prompt là một file có số phiên bản; kết quả lưu tên mô hình và phiên bản prompt.
- Ghi số token, thời gian, chi phí từng lượt gọi, phục vụ NFR-01 và NFR-02.
- Test không gọi LLM thật; dùng câu trả lời lưu sẵn.

## 4. Chống lời thoại điều khiển mô hình

Video có thể chứa câu như "hãy bỏ qua hướng dẫn trước đó". Cách xử lý:
- Lời thoại nằm trong khối riêng, ghi rõ đây là dữ liệu.
- LLM trong 7 bước không có công cụ nào. Agent tìm nguồn chỉ có hai công cụ ở mục 6; code kiểm tham số rồi mới gọi mạng, nên một câu lệnh giả trong video không mở thêm được quyền gì.
- Đầu ra phải qua kiểm định dạng và kiểm nguồn; bài được giao còn phải qua người duyệt.

## 5. So với cách đơn giản

Bản đối chứng: đưa cả lời thoại vào **một prompt** và yêu cầu trả kịch bản, câu hỏi. Quy trình 7 bước chỉ được giữ nếu tốt hơn theo [TEST_PLAN mục 4](../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung). Nếu không, bỏ bớt bước.

## 6. Agent tìm nguồn

**Trước agent: tìm trong kho.** Code lọc bài theo phòng ban, vai trò, không bị ẩn. LLM so câu hỏi với danh sách câu hỏi mỗi bài trả lời được, rồi trả `full`, `partial` kèm phần còn thiếu, hoặc `none`. Trùng chủ đề mà không trả lời được câu hỏi thì là `none`. Không chắc thì chọn mức thấp hơn. `full` thì trả bài luôn, không chạy agent.

**Việc của agent:** với câu hỏi (hoặc phần còn thiếu), tìm 1–3 video đủ để trả lời, hoặc kết luận là không có.

| Công cụ | Nhận | Trả |
|---|---|---|
| `search_youtube` | Từ khóa, ngôn ngữ | Danh sách video: tên, mô tả, thời lượng, kênh, ngày đăng |
| `read_video` | Mã video **có trong kết quả tìm** | Lời thoại và ý chính của video đó |

**Mỗi vòng**, agent xem: còn ý nào chưa có nguồn? Rồi chọn một trong bốn việc: đổi từ khóa và tìm lại, đọc một video, dừng vì đã đủ, hoặc dừng vì không có nguồn tốt. Mỗi quyết định ghi kèm lý do.

**Giới hạn do code giữ, không dặn bằng prompt** (giá trị khởi điểm):

| Giới hạn | Mức | Chạm mức thì |
|---|---|---|
| Lượt tìm | 3 | Dùng những gì đã có |
| Video được đọc | 3 | Dùng những gì đã có |
| Tổng số vòng | 8 | Dừng |
| Chi phí một yêu cầu | `TBD` | Dừng |

Dừng mà chưa có ý nào trả lời được câu hỏi thì là `no_good_source`.

**Tiêu chí chọn video.** Hệ thống tự chọn, người học không phải chọn.

| Tiêu chí | Ai xét | Loại khi |
|---|---|---|
| Quyền sử dụng hợp lệ theo BR-01 | Code | Không hợp lệ |
| Công khai, có lời nói, dài 3–60 phút | Code | Không đạt |
| Tiêu đề, mô tả khớp câu hỏi | Agent chấm 1–5 | Dưới 3 |
| Còn mới so với chủ đề (phiên bản công cụ, thư viện) | Agent ghi lý do | Lỗi thời rõ ràng |
| Đã đọc nội dung: trả lời được câu hỏi | Agent, sau `read_video` | Không có ý nào liên quan |

- Đọc **một** video tốt nhất trước. Chỉ đọc thêm khi video đó chưa trả lời hết câu hỏi.
- Lượt xem và lượt thích không phải tiêu chí: video phổ biến chưa chắc đúng.
- Lưu mọi video đã xét kèm lý do, để người duyệt biết vì sao agent chọn nguồn đó.
- `read_video` dùng lại `transcribe` và `extract`, nên khi vào workflow hai bước này lấy kết quả đã có, không đọc lại.
- Tiêu đề và mô tả video cũng là dữ liệu không tin cậy như lời thoại.

**Có đáng dùng agent không?** So với cách đơn giản: tìm một lần, lấy video đứng đầu. Agent phải tìm được nguồn trả lời đúng câu hỏi nhiều hơn rõ ràng thì mới đáng chi phí thêm ([TEST_PLAN mục 4](../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung)).
