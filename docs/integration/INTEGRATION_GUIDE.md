# Ghép xưởng với WorkSim

Tài liệu này dành cho bạn cùng nhóm làm WorkSim. Bạn **không cần** biết xưởng hoạt động thế nào, chỉ cần đọc gói bài học và gọi vài API.

Viết theo `WorkSim_docs/` v0.3. Mọi thay đổi phía WorkSim ở đây là **đề nghị [chờ chốt]**, chưa sửa gì trong tài liệu của bạn. "FR", "BR" không ghi rõ là của xưởng.

## 1. Bài học nằm ở đâu trong WorkSim

| Chế độ | Trong WorkSim | Bài học xuất hiện thế nào |
|---|---|---|
| Học tập | Practice, với Đức là Mentor | Cả hai luồng bài học đều ở đây |
| Làm việc | Simulation, 6 task của kỳ mẫu | Không phát bài trong Simulation. Người học bấm sang Practice, rồi quay lại đúng task (BR-21 của WorkSim) |

```mermaid
flowchart TD
  T["Đang làm task<br/>hoặc học độc lập"] --> P["Practice với Đức"]
  P --> G["Đức giao bài<br/>theo kỹ năng"]
  P --> H["Người học hỏi Đức"]
  G --> E18["E18: bài đã duyệt"]
  H --> E25{"E25: kho trả lời được?"}
  E25 -->|"đủ"| HOC["Học bài, trả lời câu hỏi"]
  E25 -->|"một phần, chưa có"| E26["E26: sinh bài, chạy nền"]
  E26 --> TB["Thông báo khi xong"] --> HOC
  E18 --> HOC
  HOC --> LT["Bài tập có hướng dẫn<br/>với Đức"] --> T
```

Những điều xưởng giữ đúng theo luật của WorkSim:
- Kết quả bài học **không** dùng để xét đạt hay trượt kỳ (BR-23, BR-24 của WorkSim).
- Bài học không giải hộ task đang mở, và không dùng chính sách hủy phòng hay phí giao hàng làm ví dụ.
- Xưởng không nhận tên người học, code hay nội dung ticket.

## 2. Bắt đầu ngay, không cần chờ xưởng

1. Lấy hai file mẫu: [bài được giao](contracts/lesson.example.json) và [bài tự hỏi](contracts/lesson.on-demand.example.json). Nội dung viết tay để minh họa, chưa kèm file video.
2. Dùng một MP4 bất kỳ đặt tên `video.mp4` để thử trình phát.
3. Kiểm dữ liệu bằng [lesson.schema.json](contracts/lesson.schema.json).

## 3. Trong gói có gì

```
lesson.json       thông tin bài, cảnh, câu hỏi, đáp án
video.mp4         video mới, có tiếng và phụ đề trong hình
video.vi.vtt      phụ đề rời
tai-lieu.md       tài liệu một trang
```

| Trường | Ý nghĩa | Dùng để |
|---|---|---|
| `origin` | `assigned` (được giao) hoặc `on_demand` (tự hỏi) | Biết bài từ đâu ra |
| `review_status` | `approved` hoặc `unreviewed` | `unreviewed` thì **bắt buộc** hiện nhãn "AI tạo, chưa duyệt" và không được chủ động giao |
| `skills` | Kỹ năng bài dạy | Chọn bài theo task |
| `department`, `role` | Hiện luôn là `it`, `backend` | Lọc bài |
| `objectives` | Điều người học làm được | Đức giới thiệu bài, nhận xét |
| `video.scenes` | Từng cảnh, lời giảng, mốc giây | Nhảy tới cảnh |
| `questions[].ask_at_s` | Lúc dừng video để hỏi | `null` thì hỏi cuối bài |
| `questions[].answer_id`, `explanation` | Đáp án, giải thích | Chấm và phản hồi |
| `questions[].review_at_s` | Chỗ cần xem lại trong video mới | Nút "Xem lại" khi trả lời sai |
| `source_videos` | 1–3 video gốc | Phần "Nguồn" cuối bài |
| `sources[].source_id` | Câu gốc lấy từ video nào | Đức trả lời "điều này lấy từ đâu?" |

`ask_at_s`, `review_at_s` là mốc của video **mới**. `sources` là mốc của video **gốc**. Đừng dùng lẫn.

## 4. Đề nghị thêm vào WorkSim

Danh mục 47 chức năng hiện chưa có bài học video, và lộ trình ghi video chưa thuộc bản phát hành. Để ghép được cần thêm **một chức năng: "Bài học trong Practice"**.

| Chỗ sửa | Đề nghị |
|---|---|
| Danh mục chức năng, nhóm 8 | Thêm mã mới: Đức giao bài, tìm bài, yêu cầu sinh bài; người học xem bài và trả lời câu hỏi |
| Quyền của Đức ở Practice | Được gọi E18, E25, E26, E27, E28 qua backend. Ở vai Supervisor thì **không** |
| `POST /practice` | Thêm `lesson` vào `kind`, kèm `lesson_id`, `version` |
| `Recommendation` | Thêm `lesson_id` tùy chọn để gợi ý thẳng một bài |
| Thông báo (WS-45) | Thêm loại "bài học đã sẵn sàng" |
| Hạn 30 giây | Tìm trong kho nằm trong một lượt. Sinh bài thì **không**: nhận mã yêu cầu rồi hỏi lại E27, giống cách đang làm với `/operations/{op}` |
| Lịch | Practice đang ở P07. Muốn demo sớm thì kéo phần "xem một bài được giao" lên trước |

Backend của WorkSim gọi API của xưởng, trình duyệt không gọi thẳng. Chi tiết API: [API_CONTRACTS](../requirement-engineering/4-uiux/API_CONTRACTS.md).

**Bài được giao:** `GET /v1/published-lessons?role=backend&skill=boundary_testing` → `GET /v1/lessons/{id}/package` → tải file qua `GET /v1/lessons/{id}/packages/{version}/files/{name}`. Khi chưa có API, tôi gửi gói dưới dạng thư mục.

**Bài tự hỏi:** `POST /v1/lesson-searches` → đủ thì mở bài; chưa đủ thì `POST /v1/lesson-requests` → `GET /v1/lesson-requests/{id}` tới khi `ready` → lấy gói như trên.

## 5. Người học nhìn thấy gì

| Lúc | Hiện |
|---|---|
| Đức giao bài | Tên bài, vì sao nên học (kỹ năng nào, cho task nào), thời lượng, nút "Học" và "Để sau" |
| Trước khi gửi câu hỏi | Phần mô tả sẽ gửi đi, sửa được. Đã bỏ code và nội dung ticket |
| Kho có bài | Mở thẳng bài tại đoạn trả lời câu hỏi |
| Đang sinh bài | "Đức đang soạn bài này, bạn cứ làm việc khác. Có bài sẽ báo." Không hiện phần trăm giả |
| Không có nguồn tốt | Nói thẳng là chưa tìm được, gợi ý hỏi cụ thể hơn |
| Đang học | Video, phụ đề, danh sách cảnh, câu hỏi, tài liệu |
| Bài `unreviewed` | Nhãn "AI tạo, chưa duyệt", hiện suốt bài |
| Cuối bài | Nguồn kèm link và mốc giây; nút "Chưa đúng ý" và "Báo nội dung sai" |

Cách phát bài:

```mermaid
flowchart TD
  B["Đức giới thiệu mục tiêu"] --> C["Phát video"]
  C --> D{"Tới ask_at_s?"}
  D -->|"có"| E["Dừng, hỏi, giải thích"] --> C
  D -->|"hết video"| F["Hỏi các câu còn lại"]
  F --> G{"Trả lời sai?"}
  G -->|"có"| H["Mời xem lại từ review_at_s"] --> F
  G -->|"không"| I["Lưu vào lịch sử Practice"]
```

## 6. Kỹ năng và bài học cần có

Đề xuất mã kỹ năng dùng chung **[chờ chốt, Q11]**, lấy từ 6 task và 4 tình huống của kỳ mẫu:

| Mã | Kỹ năng | Task, tình huống cần tới | Ví dụ dùng trong bài (không trùng task) |
|---|---|---|---|
| `clarify_requirements` | Làm rõ yêu cầu còn thiếu | BE-101, E4 | Quy tắc đăng ký tài khoản |
| `boundary_testing` | Kiểm thử giá trị biên | BE-101, BE-102 | Tuổi tối thiểu 18 |
| `impact_analysis` | Báo tác động khi đổi yêu cầu | E1, BE-102 | Đổi độ dài mật khẩu |
| `condition_order` | Thứ tự xét điều kiện | BE-103 | Xếp loại học lực |
| `root_cause` | Tìm nguyên nhân sai lệch | E2, BE-104 | Dịch vụ hết kết nối database |
| `estimate_and_report` | Ước lượng, báo sớm khi có nguy cơ trễ | E3, BE-105 | Việc viết tài liệu API |
| `result_contract` | Trả kết quả rõ nghĩa cho nơi khác dùng | E4, BE-106 | Tìm sách: không có quyền xem khác với không có sách |

**Làm trước:** `boundary_testing`, vì cần ngay ở task đầu tiên. Mỗi kỹ năng có ít nhất một bài được giao thì người học không bị kẹt khi luồng tự hỏi chưa xong.

## 7. Quy tắc

- **Không gửi `answer_id` xuống trình duyệt** trước khi người học trả lời.
- Chỉ chủ động giao bài `approved`. E18 đã lọc sẵn.
- Đức chỉ dạy theo nội dung trong gói. Câu hỏi ngoài bài thì tìm trong kho, đừng tự bịa.
- Lưu lịch sử kèm `lesson_id` **và** `version`, vì câu hỏi có thể đổi ở phiên bản sau.
- Người đang học dở phiên bản 1 thì học tiếp phiên bản 1. Trừ khi bài bị ẩn (mã 410): dừng và báo bài đã bị gỡ.
- Bỏ qua trường lạ thay vì báo lỗi.

## 8. Phiên bản

| Loại | Tăng khi | Bạn cần làm |
|---|---|---|
| `version` | Nội dung bài đổi, hoặc bài tự hỏi được duyệt | Không cần sửa code |
| `schema_version` 0.x → 0.y | Thêm trường | Thường không cần sửa |
| `schema_version` 0.x → 1.0 | Đổi hoặc bỏ trường | Sửa code; tôi báo trước khi đổi |

**0.1 → 0.2 là ngoại lệ:** `source` được thay bằng `source_videos`, và mỗi câu gốc có thêm `source_id`. Đổi ngay lúc này vì `WorkSim_docs/` chưa dùng bản 0.1. Nếu bạn đã viết code theo 0.1 thì báo tôi.

## 9. Ai làm gì

| Việc | Xưởng | WorkSim |
|---|---|---|
| Nội dung, câu hỏi, đáp án đúng | Làm | |
| Tìm trong kho, tìm YouTube, sinh bài | Làm | Gọi API |
| Quyết định lúc nào giao bài nào | | Làm |
| Trò chuyện, hỏi lại cho rõ, lọc mô tả trước khi gửi | | Làm |
| Phát video, dừng để hỏi, chấm trắc nghiệm theo `answer_id` | | Làm **[chờ chốt]** |
| Lưu lịch sử học | | Làm **[chờ chốt]** |
| Bài tập có hướng dẫn, task, tình huống, đánh giá kỳ | | Làm |
| Duyệt, ẩn bài; sửa nội dung bị báo sai | Làm | Chuyển báo cáo qua E28 |

## 10. Cần bạn trả lời

1. Thêm chức năng "Bài học trong Practice" như mục 4 được không, và làm ở giai đoạn nào? (Q10)
2. Các trường của `lesson.json` 0.2 đã đủ để phát bài chưa? (Q5)
3. Bảng mã kỹ năng ở mục 6 dùng được chưa? (Q11)
4. Phần đánh dấu [chờ chốt] ở mục 9 bạn nhận chứ?
