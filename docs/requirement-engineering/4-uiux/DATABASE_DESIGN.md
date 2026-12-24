# Thiết kế database

Dùng ở giai đoạn 2 (PostgreSQL). Giai đoạn 1 lưu cùng cấu trúc này trong các file JSON.

## 1. Sơ đồ quan hệ

Ba nhóm: **nguồn** (dùng lại được giữa các khóa), **khóa đang soạn**, **bản đã phát hành và ticket**.

```mermaid
erDiagram
  videos ||--o{ transcript_segments : "có"
  videos ||--o{ key_points : "có ý"
  videos ||--o{ course_videos : ""
  courses ||--|{ course_videos : "dùng"
  courses ||--o{ course_points : "gộp thành"
  course_points ||--|{ course_point_sources : "dẫn về"
  key_points ||--o{ course_point_sources : ""
  courses ||--o{ lessons : "gồm"
  lessons ||--o{ objectives : "có"
  objectives |o--o{ course_points : "cần"
  lessons ||--o{ scenes : "gồm"
  lessons ||--o{ questions : "có"
  lessons ||--o{ document_sections : "có"
  scenes }o--o{ course_points : "dựa trên"
  questions }o--o{ course_points : "dựa trên"
  document_sections }o--o{ course_points : "dựa trên"
  courses ||--o| exams : "kết thúc bằng"
  exams ||--o{ exam_questions : "gồm"
  objectives ||--o{ exam_questions : "được kiểm"
  exam_questions }o--o{ course_points : "dựa trên"
  lessons ||--o{ reviews : "được duyệt"
  courses ||--o{ course_versions : "phát hành"
  course_versions }o--|{ lesson_versions : "chứa"
  lessons ||--o{ lesson_versions : "có bản"
  courses |o--o{ tickets : "trả lời"
  tickets ||--|{ ticket_requesters : "có người chờ"
  tickets ||--o{ ticket_events : "báo"
  tickets |o--o{ source_suggestions : "được gợi ý"
  lessons ||--o{ lesson_reports : "bị báo"
```

`run_steps` không vẽ ở trên: mỗi dòng gắn với một khóa, và một video hoặc một bài nếu có.

## 2. Nguồn

Bảng nào cũng có `id uuid` làm khóa chính, trừ các bảng nối. Cột có dấu `?` được phép rỗng.

### videos
| Cột | Kiểu | Ghi chú |
|---|---|---|
| kind | text | `file`, `youtube` |
| sha256 | text? | Duy nhất; tải trùng thì dùng lại. Rỗng với `youtube` |
| youtube_id | text? | Duy nhất. Rỗng với `file` |
| title, author, source_ref | text | Để ghi nguồn |
| license | text | `internal`, `permitted`, `cc_by`, `public_link` (BR-01) |
| language | text | |
| transcript_origin | text? | `ai_listened`, `asr`, `subtitles` |
| storage_uri | text? | Rỗng sau khi xóa, và luôn rỗng với `youtube` |
| deleted_at | timestamptz? | Lúc xóa video gốc; tải lại đúng file thì về rỗng |
| duration_s | float | > 0 |
| created_at | timestamptz | |

### transcript_segments
`video_id`, `position` (duy nhất theo video), `start_s < end_s`, `content` (ngôn ngữ gốc).

### key_points
Ý chính của **một video**, không thuộc khóa nào, nên khóa khác dùng lại được.

| Cột | Kiểu | Ghi chú |
|---|---|---|
| video_id, position | uuid, int | Cặp duy nhất |
| chapter, kind, content | text | |
| quote | text | Nguyên văn từ lời thoại |
| start_s, end_s | float | Mốc trong video gốc |

### source_suggestions
| Cột | Kiểu | Ghi chú |
|---|---|---|
| topic, department, role | text | Chủ đề đã lọc |
| ticket_id | uuid? | |
| status | text | `running`, `done`, `failed` |
| stopped_by | text? | `enough`, `no_good_source`, `limit` |
| queries, candidates | json | Từ khóa đã dùng; video đã xét, điểm, lý do chọn hoặc loại |
| usage | json? | Số lượt tìm, số video đã đọc, token, chi phí |
| created_at, finished_at | timestamptz, timestamptz? | |

## 3. Khóa đang soạn

### courses
| Cột | Kiểu | Ghi chú |
|---|---|---|
| title, description, department, role | text | |
| brief | text? | Mong muốn của người quản lý |
| goals, skills | text[] | |
| lesson_minutes | int | 3, 4, 5 |
| status | text | `analyzing`, `outline_review`, `generating`, `content_review`, `published`, `failed` |
| revision | int | Tăng mỗi lần sửa khai báo, đề cương hoặc nội dung bài |
| is_outline_edited | bool | Chặn lập lại đề cương âm thầm |
| missing_topics | text[] | Phần mong muốn mà video chưa nói tới |
| check_result | json? | Cảnh báo của `course_check` |
| checked_revision | int? | Khác `revision` nghĩa là kết quả kiểm đã cũ |
| is_hidden, hidden_reason | bool, text? | Ẩn thì phải có lý do |
| created_at, updated_at | timestamptz | |

### course_videos
Khóa chính (`course_id`, `video_id`), thêm `position`.

### course_points, course_point_sources
Ý **của khóa**, sau khi gộp.

| Cột của `course_points` | Kiểu | Ghi chú |
|---|---|---|
| course_id | uuid | |
| objective_id | uuid? | Rỗng: ý chưa dùng |
| content | text | |
| importance | int | 1–5 |
| conflict_group, conflict_note | int?, text? | Các ý cùng số là ý trái nhau |
| is_conflict_resolved, is_excluded | bool | Người quản lý đã chọn; ý bị bỏ |

`course_point_sources` nối (`course_point_id`, `key_point_id`): hai video nói cùng một ý thì một ý có hai dòng, không mất nguồn nào.

### lessons
| Cột | Kiểu | Ghi chú |
|---|---|---|
| course_id, position | uuid, int | Cặp duy nhất |
| title | text | |
| skills, answers | text[] | `answers`: các câu hỏi bài trả lời được, dùng cho FR-32 |
| answers_ticket_ids | uuid[] | Ticket mà bài này trả lời |
| status | text | `planned`, `generating`, `ready`, `approved`, `failed` |
| revision | int | Chống ghi đè lẫn nhau |
| video_uri, subtitles_uri | text? | Lần dựng gần nhất |
| is_video_stale | bool | Kịch bản đổi sau lần dựng cuối |
| is_hidden, hidden_reason | bool, text? | |

### objectives
`lesson_id`, `position` (cặp duy nhất, 1–3 dòng mỗi bài), `content`.

### scenes
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, position | uuid, int | Cặp duy nhất |
| kind | text | `content`, `transition` |
| template, visual | text, json | Mã ở [DESIGN_SYSTEM mục 4](DESIGN_SYSTEM.md#4-mẫu-cảnh) |
| narration | text | |
| start_s, end_s | float? | Mốc trong video mới, có sau khi dựng |
| is_edited | bool | |
| check_status, check_note | text, text? | `unchecked`, `ok`, `missing`, `mismatch`, `forbidden` |

### questions
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, position | uuid, int | Cặp duy nhất |
| objective_id | uuid | |
| prompt, explanation | text | |
| options, answer_id | json, text | 2–4 mục `{id, text}`; `answer_id` phải có trong `options` |
| ask_after_scene_id | uuid? | Rỗng: hỏi cuối bài |
| review_scene_id | uuid | Cảnh để xem lại |
| is_edited, check_status, check_note | | Như `scenes` |

Lưu **cảnh** thay vì số giây, nên dựng lại video không làm sai mốc.

### document_sections
`lesson_id`, `position`, `kind` (`summary`, `terms`, `credits`), `heading`, `body_md`, `is_edited`, `check_status`, `check_note`. Mục `credits` không cần nguồn.

### scene_points, question_points, section_points
Khóa chính là cặp (mã mục, `course_point_id`).

### exams, exam_questions
| Bảng | Cột | Ghi chú |
|---|---|---|
| exams | course_id (duy nhất), pass_percent, draw_per_objective, status, revision | `status` như của `lessons`. Mặc định 80 và 1 |
| exam_questions | exam_id, position, objective_id, prompt, options, answer_id, explanation, review_scene_id, is_edited, check_status, check_note | Như `questions`; bài được suy ra từ `objective_id`. `check_status` có thêm `duplicate` |
| exam_question_points | exam_question_id, course_point_id | Khóa chính cả hai cột |

Xưởng **không** lưu lượt làm và điểm của người học; phần đó thuộc WorkSim.

### reviews
`course_id`, `target` (`outline`, `lesson`, `exam`), `lesson_id?`, `reviewer`, `decision` (`approved`, `changes_requested`), `note?`, `item_notes`, `acknowledged` (json), `created_at`.

### run_steps
| Cột | Kiểu | Ghi chú |
|---|---|---|
| course_id | uuid | |
| video_id, lesson_id | uuid? | Có nhiều nhất một; rỗng cả hai là bước cấp khóa |
| name | text | Một trong 10 bước |
| status | text | `pending`, `running`, `done`, `failed` |
| error_code, error_message | text? | |
| attempts | int | |
| started_at, finished_at | timestamptz? | |
| usage | json? | Mô hình, phiên bản prompt, token, chi phí |

Checkpoint của LangGraph nằm ở bảng riêng do thư viện tạo, chỉ để chạy tiếp khi bị ngắt, xóa được khi lần chạy kết thúc. `run_steps` mới là nơi giao diện đọc.

## 4. Bản đã phát hành

### lesson_versions
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, version | uuid, int | Cặp duy nhất. Chỉ tăng khi nội dung bài đổi |
| content | json | Nguyên văn `lesson.json`, không sửa |
| answers | text[] | Chép lúc phát hành, dùng để tìm |
| storage_uri | text | Thư mục file của bài |
| content_hash | text | So để biết bài có đổi không |

### course_versions
| Cột | Kiểu | Ghi chú |
|---|---|---|
| course_id, version | uuid, int | Cặp duy nhất |
| content, exam_content | json | Nguyên văn `course.json` và `kiem-tra.json`, không sửa |
| exam_version | int | Chỉ tăng khi đề hoặc ngưỡng đổi |
| reviewer | text | |
| published_at | timestamptz | |

Bảng nối `course_version_lessons` (`course_version_id`, `lesson_version_id`, `position`).

**Tìm trong kho chỉ đọc hai bảng này**, lấy phiên bản mới nhất và không bị ẩn, trừ `exam_content` (BR-15). Nhờ vậy bản nháp không bao giờ lọt tới người học (BR-02).

## 5. Ticket

### tickets
| Cột | Kiểu | Ghi chú |
|---|---|---|
| question, note | text, text? | Đã lọc (BR-13) |
| missing | text[] | Phần kho chưa trả lời được |
| department, role, skill | text, text, text? | |
| status | text | `open`, `accepted`, `rejected`, `merged`, `resolved` |
| course_id | uuid? | Khóa đang làm để trả lời |
| merged_into_id | uuid? | |
| reject_reason | text? | Bắt buộc khi `rejected` |
| answer_lesson_id, answer_scene_id, answer_text | uuid?, uuid?, text? | Bắt buộc khi `resolved` |
| created_at, updated_at | timestamptz | |

### ticket_requesters
| Cột | Kiểu | Ghi chú |
|---|---|---|
| ticket_id, requester_ref | uuid, text | Cặp duy nhất. Mã do WorkSim cấp; không có tên, email |
| client_request_id | text | Duy nhất, chống gửi trùng |
| state | text | `waiting`, `answered`, `clear`, `not_clear` |
| feedback_note | text? | |

### ticket_events
| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | bigserial | Tăng dần, WorkSim đọc tiếp từ số đã nhận |
| ticket_id, kind | uuid, text | `accepted`, `rejected`, `resolved` |
| requester_refs | text[] | Chỉ người đang `waiting` |
| payload | json | Lý do hoặc câu trả lời, chép tại thời điểm báo |
| created_at | timestamptz | |

### lesson_reports
`lesson_id`, `lesson_version`, `item_type?`, `item_id?`, `note?`, `handled_at?`, `created_at`.

Bảng `glossary_terms` (US-21) và `slides` (US-25) thêm khi làm story tương ứng.

## 6. Ràng buộc và chỉ mục

- Cảnh, câu hỏi, mục tài liệu chỉ được nối với ý **của cùng khóa**; kiểm ở lõi và có test.
- Đóng gói, đổi trạng thái khóa, chuyển ticket sang `resolved` và ghi `ticket_events` nằm trong một giao dịch.
- Lời thoại YouTube giữ tới khi khóa phát hành và không còn khóa nào đang soạn dùng video đó, rồi xóa. Câu gốc đã trích vẫn nằm trong `key_points`. Muốn rút ý lại thì đọc lại link.
- Xóa bài khỏi đề cương thì xóa nội dung đang soạn; `lesson_versions` vẫn giữ. Không xóa được khóa đã phát hành, chỉ ẩn.
- Xóa video gốc: xóa file, `transcript_segments`, đặt `deleted_at`; **không** xóa dòng `videos` và `key_points`.
- `requester_ref` trong `ticket_requesters` và `ticket_events` xóa sau khi ticket đóng 30 ngày (đề xuất).
- Bản đầu tìm bằng cách lọc phòng ban, vai trò rồi cho LLM so câu hỏi với `answers`. Chỉ thêm tìm kiếm vector khi kho lớn tới mức cách này chậm hoặc sai (NFR-10).
- Chỉ mục: `courses(status, updated_at)`, `lessons(course_id, position)`, `course_points(course_id)`, `run_steps(course_id, status)`, `tickets(status, updated_at)`, `tickets(course_id)`, `transcript_segments(video_id, position)`.
- File lớn nằm ở kho file; database chỉ giữ đường dẫn.
