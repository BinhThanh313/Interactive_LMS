# Thiết kế database

Dùng ở giai đoạn 2 (PostgreSQL). Giai đoạn 1 lưu cùng cấu trúc này trong các file JSON.

## 1. Sơ đồ quan hệ

Ba bảng nối nguồn (`scene_sources`, `question_sources`, `section_sources`) có cùng dạng; sơ đồ chỉ hiện khóa chính và khóa ngoại.

```mermaid
erDiagram
  videos ||--o{ transcript_segments : "có"
  lessons ||--|{ lesson_videos : "dùng 1–3"
  videos ||--o{ lesson_videos : ""
  videos ||--o{ key_points : "có câu gốc"
  lessons ||--|{ lesson_skills : "dạy"
  lessons ||--o{ lesson_answers : "trả lời"
  lessons ||--o{ lesson_reports : "bị báo"
  lessons |o--o{ lesson_requests : "đáp ứng"
  lessons ||--o{ lesson_steps : "chạy qua"
  lessons ||--o{ objectives : "có"
  lessons ||--o{ key_points : "có"
  lessons ||--o{ scenes : "gồm"
  lessons ||--o{ questions : "có"
  lessons ||--o{ document_sections : "có"
  lessons ||--o{ reviews : "được duyệt"
  lessons ||--o{ lesson_packages : "phát hành"
  objectives |o--o{ key_points : "cần"
  objectives ||--o{ questions : "được kiểm bởi"
  scenes ||--o{ scene_sources : ""
  key_points ||--o{ scene_sources : ""
  questions ||--o{ question_sources : ""
  key_points ||--o{ question_sources : ""
  document_sections ||--o{ section_sources : ""
  key_points ||--o{ section_sources : ""
  videos {
    uuid id PK
    string sha256 UK
  }
  transcript_segments {
    uuid id PK
    uuid video_id FK
  }
  lessons {
    uuid id PK
    uuid parent_lesson_id FK
  }
  lesson_videos {
    uuid lesson_id PK, FK
    uuid video_id PK, FK
  }
  lesson_skills {
    uuid lesson_id PK, FK
    string skill PK
  }
  lesson_answers {
    uuid id PK
    uuid lesson_id FK
  }
  lesson_requests {
    uuid id PK
    uuid lesson_id FK
  }
  lesson_reports {
    uuid id PK
    uuid lesson_id FK
  }
  lesson_steps {
    uuid id PK
    uuid lesson_id FK
  }
  objectives {
    uuid id PK
    uuid lesson_id FK
  }
  key_points {
    uuid id PK
    uuid lesson_id FK
    uuid video_id FK
    uuid objective_id FK
  }
  scenes {
    uuid id PK
    uuid lesson_id FK
  }
  questions {
    uuid id PK
    uuid lesson_id FK
    uuid objective_id FK
    uuid ask_after_scene_id FK
    uuid review_scene_id FK
  }
  document_sections {
    uuid id PK
    uuid lesson_id FK
  }
  reviews {
    uuid id PK
    uuid lesson_id FK
  }
  lesson_packages {
    uuid id PK
    uuid lesson_id FK
  }
```

## 2. Các bảng

Bảng nào cũng có `id uuid` làm khóa chính, trừ các bảng nối. Cột có dấu `?` được phép rỗng.

### videos
| Cột | Kiểu | Ghi chú |
|---|---|---|
| kind | text | `file`, `youtube` |
| sha256 | text? | Duy nhất; tải trùng thì dùng lại. Rỗng với `youtube` |
| youtube_id | text? | Duy nhất. Rỗng với `file` |
| title, source_ref | text | |
| license | text | `internal`, `permitted`, `cc_by`, `public_link` (BR-01) |
| language | text | |
| storage_uri | text? | Rỗng sau khi xóa video gốc, và luôn rỗng với `youtube` |
| deleted_at | timestamptz? | Lúc xóa video gốc; tải lại đúng file thì về rỗng |
| duration_s | float | > 0 |
| created_at | timestamptz | |

### transcript_segments
| Cột | Kiểu | Ghi chú |
|---|---|---|
| video_id | uuid | |
| position | int | Duy nhất theo video |
| start_s, end_s | float | `start_s < end_s` |
| content | text | Ngôn ngữ gốc |

### lessons
| Cột | Kiểu | Ghi chú |
|---|---|---|
| origin | text | `assigned`, `on_demand` |
| parent_lesson_id | uuid? | Bài mà bài này bổ sung, khi kho chỉ trả lời được một phần |
| is_hidden, hidden_reason | bool, text? | Ẩn thì phải có lý do |
| ask_count | int | Số lần được đưa ra để trả lời câu hỏi; dùng xếp thứ tự ở M8 |
| title, department, role | text | |
| target_minutes | int | 3, 4, 5 |
| status | text | `processing`, `failed`, `draft`, `available`, `in_review`, `published`. `available` chỉ khi `origin` là `on_demand` |
| revision | int | Tăng mỗi lần sửa, chống ghi đè lẫn nhau |
| video_uri, subtitles_uri | text? | |
| is_video_stale | bool | Kịch bản đổi sau lần dựng cuối |
| is_submitting | bool | `processing` do gửi duyệt: `verify` xong thì sang `in_review`, lỗi thì về `draft` |
| created_at, updated_at | timestamptz | |

### lesson_videos, lesson_skills, lesson_answers
| Bảng | Cột | Ghi chú |
|---|---|---|
| lesson_videos | lesson_id, video_id, position | Khóa chính (lesson_id, video_id); 1–3 dòng mỗi bài |
| lesson_skills | lesson_id, skill | Khóa chính cả hai cột; `skill` lấy từ danh sách chung với WorkSim |
| lesson_answers | lesson_id, content, start_scene_id? | Một câu hỏi mà bài trả lời được, và cảnh nên mở. FR-28 so câu hỏi của người học với bảng này |

### lesson_requests
| Cột | Kiểu | Ghi chú |
|---|---|---|
| client_request_id | text | Duy nhất, chống gửi trùng |
| question, goal | text | Đã lọc; **không** lưu người hỏi là ai |
| department, role, skill | text, text, text? | |
| status | text | `searching`, `generating`, `ready`, `failed` |
| lesson_id | uuid? | Có khi bắt đầu sinh bài |
| candidates | json | Video đã xét, điểm từng tiêu chí, lý do chọn hoặc loại |
| error_code | text? | |
| created_at, finished_at | timestamptz, timestamptz? | |

### lesson_reports
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, version | uuid, int | |
| reason | text | `not_what_i_asked`, `wrong_content` |
| item_type, item_id, note | text? | |
| created_at | timestamptz | |

### lesson_steps
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, name | uuid, text | Cặp duy nhất; `name` là một trong 7 bước |
| status | text | `pending`, `running`, `done`, `failed` |
| error_code, error_message | text? | |
| attempts | int | |
| started_at, finished_at | timestamptz? | |
| usage | json? | Mô hình, phiên bản prompt, token, chi phí |

### objectives
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, position | uuid, int | Cặp duy nhất |
| content | text | |
| is_edited | bool | Giữ nguyên khi thiết kế lại |

### key_points
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id | uuid | |
| video_id | uuid | Video chứa câu gốc; phải nằm trong `lesson_videos` của bài |
| objective_id | uuid? | Rỗng khi chưa thiết kế hoặc không thuộc mục tiêu nào |
| chapter, kind, content | text | |
| quote | text | Nguyên văn từ lời thoại |
| start_s, end_s | float | Mốc trong video gốc |
| importance | int? | 1–5 |
| conflict_group | int? | Các ý cùng số là ý trái nhau |
| is_conflict_resolved | bool | Người soạn đã chọn, hoặc giữ cả hai |
| is_selected | bool | |

### scenes
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, position | uuid, int | Cặp duy nhất |
| kind | text | `content`, `transition` |
| template | text | Mã ở [DESIGN_SYSTEM mục 4](DESIGN_SYSTEM.md#4-mẫu-cảnh) |
| visual | json | |
| narration | text | |
| start_s, end_s | float? | Mốc trong video mới, có sau khi dựng |
| is_edited | bool | |
| source_status, source_note | text, text? | |

### questions
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, position | uuid, int | Cặp duy nhất |
| objective_id | uuid | |
| prompt, explanation | text | |
| options | json | 2–4 mục `{id, text}` |
| answer_id | text | Phải có trong `options` |
| ask_after_scene_id | uuid? | Rỗng: hỏi cuối bài |
| review_scene_id | uuid | Cảnh để xem lại |
| is_edited, source_status, source_note | | Như `scenes` |

Lưu **cảnh** thay vì số giây, nên dựng lại video không làm sai mốc.

### document_sections
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, position | uuid, int | Cặp duy nhất |
| kind | text | `summary`, `terms`, `credits` |
| heading, body_md | text | |
| is_edited, source_status, source_note | | `credits` không cần nguồn |

### scene_sources, question_sources, section_sources
Khóa chính là cặp (mã mục, `key_point_id`).

### reviews
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id | uuid | |
| reviewer | text | |
| decision | text | `approved`, `changes_requested` |
| note | text? | |
| item_notes, acknowledged | json | |
| created_at | timestamptz | |

### lesson_packages
| Cột | Kiểu | Ghi chú |
|---|---|---|
| lesson_id, version | uuid, int | Cặp duy nhất |
| review_status | text | `approved`, `unreviewed` |
| review_id | uuid? | Lần duyệt tạo ra gói; cho biết người duyệt ở M6. Rỗng khi và chỉ khi `unreviewed` |
| content | json | Nguyên văn `lesson.json`, không sửa |
| storage_uri | text | Thư mục file của gói |
| published_at | timestamptz | |

Bảng `glossary_terms` (US-10) và `slides` (US-15) thêm khi làm story tương ứng.

## 3. Ràng buộc và chỉ mục

- Cảnh, câu hỏi, mục tài liệu chỉ được nối với ý chính **của cùng bài**; kiểm ở lõi và có test.
- Bài `assigned` không bao giờ có gói `unreviewed`; ràng buộc ở lõi và có test.
- Hai ý ở hai video được gộp làm một thì giữ một dòng `key_points` cho mỗi câu gốc và cùng nối vào cảnh, để không mất nguồn nào.
- Lời thoại của video YouTube xóa sau khi bài thành `available` hoặc `published`; câu gốc đã trích vẫn nằm trong `key_points`.
- Bản đầu tìm bằng cách lọc theo phòng ban, vai trò, kỹ năng rồi cho LLM so với `lesson_answers`. Chỉ thêm tìm kiếm vector khi kho lớn tới mức cách này chậm hoặc sai.
- Xóa bài thì xóa nội dung theo; **không** xóa được bài đã có gói.
- Xóa video gốc: xóa file, `transcript_segments` và đặt `deleted_at`; **không** xóa dòng `videos` vì bài và phần ghi nguồn còn dùng.
- Chỉ mục: `lesson_skills(skill)`, `lesson_requests(status)`, `lessons(status, updated_at)`, `lessons(department, role)`, `transcript_segments(video_id, position)`.
- Đóng gói và đổi trạng thái nằm trong một giao dịch.
- File lớn nằm ở kho file; database chỉ giữ đường dẫn.
