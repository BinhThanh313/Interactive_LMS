# Ghép xưởng với phòng IT ảo

Dành cho bạn cùng nhóm làm WorkSim. Bạn **không cần** biết xưởng hoạt động thế nào, chỉ cần đọc gói khóa học và gọi vài API.

`WorkSim_docs/` đang được chỉnh sửa, nên tài liệu này **không trích mã hay chức năng cụ thể** của bên đó. Chỗ ghi **[chờ chốt]** cần hai bên thống nhất. "FR", "BR" ở đây là của xưởng.

## 1. Ai lo phần nào

```mermaid
flowchart LR
  subgraph X["Xưởng: phía người quản lý"]
    Q["Người quản lý"] --> K[("Kho khóa học<br/>đã duyệt")]
    T["Ticket"] --> Q
  end
  subgraph W["WorkSim: phía người học"]
    A["Các agent"] <--> H["Người học"]
  end
  K -->|"khóa học: E25–E27"| W
  A -->|"tìm câu trả lời: E28"| K
  A -->|"gửi ticket: E29"| T
  K -->|"có câu trả lời: E33"| A
```

| Việc | Xưởng | WorkSim |
|---|---|---|
| Nội dung khóa, câu hỏi, đáp án | Làm | |
| Tìm đoạn trả lời trong kho | Làm | Gọi API |
| Trò chuyện, viết câu trả lời cho người học | | Làm, chỉ dùng đoạn xưởng trả về |
| Giao việc, giao khóa, khóa nào bắt buộc | | Làm **[chờ chốt]** |
| Phát video, dừng để hỏi, chấm trắc nghiệm | | Làm **[chờ chốt]** |
| Đề kiểm tra cuối khóa, đáp án, ngưỡng đạt | Làm | |
| Rút câu, chấm bài kiểm tra cuối khóa, lưu lượt làm và điểm | | Làm **[chờ chốt]** |
| Lưu tiến độ, lịch sử học | | Làm **[chờ chốt]** |
| Mời gửi ticket, cho người học xem trước | | Làm |
| Xử lý ticket, làm nội dung mới | Làm | |
| Báo cho người học | Cấp sự kiện | Hiện thông báo |
| Task công việc, đánh giá đạt hay chưa | | Làm |

Backend của WorkSim gọi API của xưởng, trình duyệt không gọi thẳng. Chi tiết: [API_CONTRACTS](../requirement-engineering/4-uiux/API_CONTRACTS.md).

## 2. Bắt đầu ngay, không cần chờ xưởng

1. Lấy [gói mẫu](contracts/example/course.json): một khóa, hai bài và [bài kiểm tra cuối khóa](contracts/example/kiem-tra.json) ([bai-01](contracts/example/bai-01/lesson.json), [bai-02](contracts/example/bai-02/lesson.json)). Nội dung viết tay để minh họa, chưa kèm video, phụ đề, tài liệu.
2. Dùng một MP4 bất kỳ đặt tên `video.mp4` để thử trình phát.
3. Kiểm dữ liệu bằng [course.schema.json](contracts/course.schema.json), [lesson.schema.json](contracts/lesson.schema.json) và [exam.schema.json](contracts/exam.schema.json).

Khi chưa có API, tôi gửi gói dưới dạng thư mục.

## 3. Trong gói có gì

```
course.json             mục lục khóa, các bài theo thứ tự học
kiem-tra.json           bài kiểm tra cuối khóa: ngân hàng câu hỏi, ngưỡng đạt
bai-01/
  lesson.json           cảnh, câu hỏi, đáp án, nguồn
  video.mp4             video ngắn, có tiếng và phụ đề trong hình
  video.vi.vtt          phụ đề rời
  tai-lieu.md           tài liệu một trang
bai-02/ ...
```

**`course.json`**

| Trường | Ý nghĩa | Dùng để |
|---|---|---|
| `course_id`, `version` | Khóa nào, bản nào | Lưu tiến độ, lấy file |
| `goals`, `skills` | Học xong làm được gì | Giới thiệu, chọn khóa để giao |
| `lessons[]` | Các bài theo thứ tự học | Danh sách bài |
| `exam` | File đề, ngưỡng đạt, số câu mỗi lượt | Mở bài kiểm tra khi học hết các bài |
| `lessons[].path` | Thư mục của bài **trong phiên bản này** | Lấy file. Đừng dùng làm mã bài |

**`lesson.json`**

| Trường | Ý nghĩa | Dùng để |
|---|---|---|
| `lesson_id`, `lesson_version` | Bài nào, bản nào | Lưu tiến độ |
| `objectives` | Điều người học làm được | Giới thiệu bài, nhận xét |
| `video.scenes` | Từng cảnh, lời giảng, mốc giây | Nhảy tới cảnh |
| `questions[].ask_at_s` | Lúc dừng video để hỏi | `null` thì hỏi cuối bài |
| `questions[].answer_id`, `explanation` | Đáp án, giải thích | Chấm và phản hồi |
| `questions[].review_at_s` | Chỗ cần xem lại trong video mới | Nút "Xem lại" khi trả lời sai |
| `source_videos`, `sources[]` | Video gốc, câu gốc | Phần "Nguồn" cuối bài |

**`kiem-tra.json`**

| Trường | Ý nghĩa | Dùng để |
|---|---|---|
| `pass_percent` | Ngưỡng đạt | Số câu đúng / số câu của lượt, từ ngưỡng trở lên là đạt |
| `draw_per_objective` | Số câu rút cho mỗi mục tiêu | Tạo một lượt làm; ưu tiên câu người học chưa gặp |
| `questions[].lesson_id`, `objective_id` | Câu này kiểm bài nào, mục tiêu nào | Báo bài cần học lại |
| `questions[].review_at_s` | Đoạn cần xem lại, tính trong video của bài đó | Nút "Học lại đoạn này" |

`ask_at_s`, `review_at_s` là mốc của video **mới**. `sources` là mốc của video **gốc**. Đừng dùng lẫn.

## 4. Khi người học hỏi agent

```mermaid
flowchart TD
  H["Người học hỏi"] --> E28["E28, kèm khóa và bài đang học"]
  E28 --> M{"match"}
  M -->|"full"| A["Trả lời ngắn,<br/>chỉ chỗ mở lại"]
  M -->|"partial"| P["Trả lời phần có,<br/>mời gửi ticket cho phần thiếu"]
  M -->|"none"| N["Nói là chưa có,<br/>đưa ticket soạn sẵn"]
  M -->|"out_of_scope"| O["Nói là ngoài phạm vi"]
  P --> T["Người học xem, sửa, bấm gửi: E29"]
  N --> T
  T --> EV["E33 mỗi phút: accepted, rejected, resolved"]
  EV --> R["Báo người học"]
```

| Trả về | Agent nên làm |
|---|---|
| `scope: current_lesson`, `earlier_lesson` | "Phần này có ở bài 2, phút 1:20", kèm trả lời |
| `scope: later_lesson` | Trả lời ngắn, thêm "phần này học kỹ ở bài 5" |
| `scope: other_course` | Trả lời ngắn, nói rõ từ khóa nào, nút **"Lưu để học sau"**, rồi quay về bài đang học |
| `mode: exam_locked` | "Bạn làm xong bài kiểm tra rồi mình giải đáp nhé." |
| `mode: hint_only` | Chỉ gợi ý và chỉ chỗ xem lại, không đưa đáp án |
| Lỗi 503, quá giờ | "Mình chưa tra được, thử lại sau." **Không** nói là kho không có |

- **Hỏi không làm đổi lộ trình.** Đọc câu trả lời từ khóa khác không tính là đã học khóa đó, cũng không tự đăng ký.
- Người học đang làm **task công việc** thì chỉ WorkSim biết. Agent phải tự giữ luật không đưa đáp án task; xưởng chỉ biết câu trắc nghiệm trong bài.
- Agent chỉ dùng `passages`. Không có thì nói chưa có, đừng tự bịa.

## 5. Người học nhìn thấy gì

| Lúc | Hiện |
|---|---|
| Đang học | Danh sách bài, video, phụ đề, cảnh, câu hỏi, tài liệu, nguồn |
| Học hết các bài | Mời làm bài kiểm tra: số câu, ngưỡng đạt, làm lại được |
| Kiểm tra không đạt | Điểm, các bài cần học lại, nút mở đúng đoạn. **Không hiện đáp án** |
| Kiểm tra đạt | Điểm, đáp án, giải thích; khóa được đánh dấu hoàn thành |
| Kho chưa có | "Kho chưa có phần này. Mình soạn sẵn yêu cầu, bạn xem rồi gửi nhé?" + nội dung sẽ gửi, sửa được |
| Đã gửi | "Đã gửi. Có câu trả lời mình sẽ báo, bạn cứ làm việc khác." Không hứa thời gian |
| Được nhận | "Yêu cầu của bạn đang được làm thành bài học." |
| Bị từ chối | Câu hỏi và lý do của người quản lý |
| Có câu trả lời | Như khung bên dưới |

```
Câu hỏi của bạn đã có câu trả lời
Bạn hỏi:  Vì sao database hay bị hết kết nối?
Trả lời:  Vì kết nối không được trả lại sau khi dùng xong.

[Xem đoạn trả lời]  mở đúng bài, đúng giây
[Xem cả khóa]       "Xử lý sự cố", 6 bài, không bắt buộc

[Đã rõ]  [Chưa đúng ý]
```

Nút chính là **đoạn trả lời**, không phải cả khóa: người học hỏi một câu thì phải nhận câu trả lời, không phải đi tìm trong 6 bài.

Cách phát một khóa:

```mermaid
flowchart TD
  B["Giới thiệu mục tiêu"] --> C["Phát video"]
  C --> D{"Tới ask_at_s?"}
  D -->|"có"| E["Dừng, hỏi, giải thích"] --> C
  D -->|"hết video"| F["Hỏi các câu còn lại"]
  F --> G{"Trả lời sai?"}
  G -->|"có"| I["Mời xem lại từ review_at_s"] --> F
  G -->|"không"| J["Xong bài"] --> N{"Còn bài?"}
  N -->|"còn"| B
  N -->|"hết"| K["Bài kiểm tra cuối khóa"] --> L{"Đủ ngưỡng?"}
  L -->|"chưa"| O["Học lại bài còn yếu"] --> K
  L -->|"đủ"| Z["Hoàn thành khóa"]
```

Trang xem thử của xưởng (M8) làm đúng luồng này, có thể dùng làm mẫu.

## 6. Kỹ năng

Mã kỹ năng dùng chung **[chờ chốt, Q11]**. Xưởng gắn vào khóa và bài; WorkSim dùng để chọn khóa cần giao.

| Mã | Kỹ năng | Ví dụ dùng trong bài |
|---|---|---|
| `clarify_requirements` | Làm rõ yêu cầu còn thiếu | Quy tắc đăng ký tài khoản |
| `boundary_testing` | Kiểm thử giá trị biên | Tuổi tối thiểu 18 |
| `impact_analysis` | Báo tác động khi đổi yêu cầu | Đổi độ dài mật khẩu |
| `condition_order` | Thứ tự xét điều kiện | Xếp loại học lực |
| `root_cause` | Tìm nguyên nhân sai lệch | Dịch vụ hết kết nối database |
| `estimate_and_report` | Ước lượng, báo sớm khi có nguy cơ trễ | Việc viết tài liệu API |
| `result_contract` | Trả kết quả rõ nghĩa cho nơi khác dùng | Tìm sách: không có quyền xem khác với không có sách |

**Danh sách ví dụ cấm** (BR-10): để bài học không lộ đáp án của task, WorkSim gửi xưởng các tình huống đang dùng trong task. Hiện có: chính sách hủy phòng, phí giao hàng. Đổi task thì báo để cập nhật.

## 7. Quy tắc

- **Không gửi `answer_id` xuống trình duyệt** trước khi người học trả lời. Với bài kiểm tra cuối khóa: trước khi đạt.
- Gửi `is_in_exam: true` trong E28 khi người học đang làm bài kiểm tra.
- Đạt bài kiểm tra chỉ có nghĩa là nắm kiến thức của khóa. Đạt kỳ thực tập hay không do WorkSim quyết định bằng task.
- `requester_ref` là mã bạn tự cấp và tự biết là ai. Đừng gửi tên, email, code hay nội dung task.
- Nhớ `last_event_id` sau khi đã báo xong. Gọi lại E33 từ số đó thì không sót và không báo hai lần.
- Người đang học dở phiên bản 1 thì học tiếp phiên bản 1, hoặc chuyển sang bản mới ở lần mở sau. Bài có cùng `lesson_id` **và** `lesson_version` thì giữ tiến độ.
- Khóa hoặc bài bị ẩn (mã 410): dừng và báo đã bị gỡ.
- Bỏ qua trường lạ thay vì báo lỗi.

## 8. Phiên bản

| Loại | Tăng khi | Bạn cần làm |
|---|---|---|
| `version` của khóa | Mỗi lần phát hành | Không cần sửa code |
| `lesson_version` | Nội dung bài đó đổi | Coi như bài mới sửa; tiến độ cũ tùy bạn |
| `exam_version` | Đề hoặc ngưỡng đạt đổi | Người đang làm dở thì làm hết đề cũ; người đã đạt giữ kết quả (đề xuất) |
| `schema_version` 0.x → 0.y | Thêm trường | Thường không cần sửa |
| `schema_version` 0.x → 1.0 | Đổi hoặc bỏ trường | Sửa code; tôi báo trước khi đổi |

**0.2 → 0.3 là ngoại lệ, có đổi và bỏ trường:** thêm `course.json` và `kiem-tra.json`; `version` của bài thành `lesson_version`; bỏ `origin`, `review_status`, `department`, `role` khỏi `lesson.json`; mỗi video gốc có thêm `author`. Đổi lúc này vì chưa bên nào có code. Nếu bạn đã viết theo 0.2 thì báo tôi.

## 9. Cần bạn trả lời

1. WorkSim có chỗ cho người học xem khóa học video không, và làm ở giai đoạn nào? (Q10)
2. `course.json` và `lesson.json` 0.3 đã đủ để phát khóa chưa? (Q5)
3. Bảng mã kỹ năng ở mục 6 dùng được chưa? (Q11)
4. Các việc ghi [chờ chốt] ở mục 1 bạn nhận chứ?
5. Agent gọi E28 trước khi trả lời câu hỏi kiến thức, và đọc E33 mỗi phút, có vướng gì không? (Q14)
6. WorkSim rút câu, chấm và lưu kết quả bài kiểm tra cuối khóa được chứ? (Q16)
