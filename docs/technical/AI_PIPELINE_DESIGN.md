# Thiết kế các bước AI

Đây là **quy trình cố định gồm 7 bước**, không phải agent tự quyết định việc cần làm. Lý do: thứ tự các bước luôn giống nhau, cố định thì dễ kiểm và dễ sửa hơn. Agent nằm ở phần của bạn cùng nhóm: Đức trong WorkSim trò chuyện với người học rồi gọi xưởng.

## 1. Tổng quan

```mermaid
flowchart LR
  T["transcribe"] --> E["extract"] --> D["design"] --> S["script"] --> R["render"] --> A["assess"] --> V["verify"]
```

| Bước | Dùng gì | Nhận | Trả | Người xen vào |
|---|---|---|---|---|
| `transcribe` | Nhận dạng giọng nói | Video hoặc phụ đề | Các đoạn lời thoại | |
| `extract` | LLM | Lời thoại, chữ trên slide | Chương, ý chính, câu gốc | |
| `design` | LLM + code | Ý chính, vai trò, thời lượng | Mục tiêu, ý được chọn | Sửa mục tiêu |
| `script` | LLM + code | Mục tiêu, ý, thuật ngữ | Các cảnh | Sửa lời |
| `render` | Giọng đọc + code | Các cảnh | Video, phụ đề, thời lượng thật | |
| `assess` | LLM + code | Mục tiêu, ý, các cảnh | Câu hỏi, tài liệu | Sửa câu hỏi |
| `verify` | Code + LLM | Mọi nội dung và nguồn | Kết quả kiểm từng mục | Người duyệt |

Ở lần chạy đầu, 7 bước chạy liền để người soạn thấy ngay một bài hoàn chỉnh, rồi mới sửa.

**Hai luồng dùng chung 7 bước này.** Bài tự hỏi khác ở hai đầu: thêm bước chuẩn bị nguồn ở trước ([mục 6](#6-chuẩn-bị-nguồn-cho-bài-tự-hỏi)), và cuối cùng máy tự quyết định đạt hay không thay vì chờ người duyệt.

## 2. Chi tiết từng bước

### transcribe
- Bỏ đoạn rỗng; mốc giây phải tăng dần.
- Không có lời nói: dừng với mã `no_speech`.
- Lưu theo mã băm của video để bài sau dùng lại.
- Nhiều video thì chạy riêng từng video.
- Video YouTube **[chờ chốt]**: dịch vụ AI đọc qua link và trả lời thoại kèm mốc giây. Kết quả này do AI viết ra nên có thể sai chữ hoặc lệch giây; chỉ dùng khi đạt ngưỡng ở [TEST_PLAN mục 4](../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung).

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
- LLM không có quyền gọi công cụ, đọc file hay truy cập mạng.
- Đầu ra phải qua kiểm định dạng và kiểm nguồn; bài được giao còn phải qua người duyệt.

## 5. So với cách đơn giản

Bản đối chứng: đưa cả lời thoại vào **một prompt** và yêu cầu trả kịch bản, câu hỏi. Quy trình 7 bước chỉ được giữ nếu tốt hơn theo [TEST_PLAN mục 4](../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung). Nếu không, bỏ bớt bước.

## 6. Chuẩn bị nguồn cho bài tự hỏi

```mermaid
flowchart TD
  Q["Câu hỏi đã lọc"] --> K{"Tìm trong kho"}
  K -->|"đủ"| R["Trả bài có sẵn"]
  K -->|"một phần"| M["Chỉ lấy phần còn thiếu"]
  K -->|"không có"| T["Viết từ khóa,<br/>tìm YouTube"]
  M --> T
  T --> C{"Có video đạt?"}
  C -->|"không"| N["no_good_source"]
  C -->|"1–3 video"| P["Bảy bước"]
```

**Tìm trong kho.** Code lọc bài theo phòng ban, vai trò, không bị ẩn. LLM so câu hỏi với danh sách câu hỏi mỗi bài trả lời được, rồi trả `full`, `partial` kèm phần còn thiếu, hoặc `none`. Trùng chủ đề mà không trả lời được câu hỏi thì là `none`. Không chắc thì chọn mức thấp hơn.

**Chọn video.** Hệ thống tự chọn, người học không phải chọn.

| Tiêu chí | Ai xét | Loại khi |
|---|---|---|
| Quyền sử dụng hợp lệ theo BR-01 | Code | Không hợp lệ |
| Công khai, có lời nói, dài 3–60 phút | Code | Không đạt |
| Tiêu đề, mô tả khớp câu hỏi | LLM chấm 1–5 | Dưới 3 |
| Còn mới so với chủ đề (phiên bản công cụ, thư viện) | LLM ghi lý do | Lỗi thời rõ ràng |
| Đã đọc nội dung: trả lời được câu hỏi | LLM, sau `extract` | Không có ý nào liên quan |

- Bắt đầu với **một** video tốt nhất. Chỉ thêm video thứ hai, thứ ba khi video đầu chưa trả lời hết câu hỏi.
- Khoảng 3–60 phút và mức 3 là giá trị khởi điểm, chỉnh sau khi thử.
- Lượt xem và lượt thích không phải tiêu chí: video phổ biến chưa chắc đúng.
- Lưu mọi video đã xét kèm lý do, để người duyệt biết vì sao hệ thống chọn nguồn đó.

**Ai gọi mạng?** Code gọi YouTube. LLM chỉ viết từ khóa và chấm danh sách trả về, vẫn không có quyền tự truy cập mạng (mục 4). Tiêu đề và mô tả video cũng là dữ liệu không tin cậy như lời thoại.
