# Hợp đồng API

Dùng ở giai đoạn 2. Tiền tố `/v1`, dữ liệu JSON, thời gian ISO 8601 theo UTC, mốc trong video tính bằng giây.

## 1. Danh sách

| Mã | Phương thức và đường dẫn | Việc | Thành công |
|---|---|---|---|
| **Video** | | | |
| E01 | `POST /v1/videos` | Thêm một video, khai báo nguồn | 201, hoặc 200 nếu đã có |
| E02 | `GET /v1/videos/{id}/file` | Phát video gốc khi đối chiếu, hỗ trợ `Range` | 200, 206 |
| E03 | `GET /v1/videos/{id}/transcript` | Lời thoại có mốc giây | 200 |
| E04 | `DELETE /v1/videos/{id}` | Xóa video gốc và dữ liệu tạm (Should) | 204 |
| E05 | `POST /v1/source-suggestions` | Nhờ agent gợi ý video | 202 |
| E06 | `GET /v1/source-suggestions/{id}` | Kết quả gợi ý | 200 |
| **Khóa học** | | | |
| E07 | `POST /v1/courses` | Tạo khóa, bắt đầu đọc video | 202 |
| E08 | `GET /v1/courses` | Danh sách khóa | 200 |
| E09 | `GET /v1/courses/{id}` | Khóa, tiến độ, đề cương, kết quả kiểm | 200 |
| E10 | `PATCH /v1/courses/{id}` | Sửa khai báo, thêm hoặc bỏ video | 200 |
| E11 | `PUT /v1/courses/{id}/outline` | Lưu đề cương đã sửa | 200 |
| E12 | `POST /v1/courses/{id}/outline-approvals` | Duyệt đề cương, bắt đầu sinh bài | 202 |
| E13 | `POST /v1/courses/{id}/runs` | Chạy lại từ một bước cấp khóa hoặc cấp video | 202 |
| **Bài** | | | |
| E14 | `GET /v1/lessons/{id}` | Toàn bộ nội dung một bài | 200 |
| E15 | `PATCH /v1/lessons/{id}` | Sửa tên, kỹ năng, câu hỏi bài trả lời được | 200 |
| E16 | `PATCH /v1/lessons/{id}/{items}/{item_id}` | Sửa một mục; `items` là `scenes`, `questions`, `document-sections` | 200 |
| E17 | `POST /v1/lessons/{id}/questions` | Thêm câu hỏi | 201 |
| E18 | `DELETE /v1/lessons/{id}/questions/{item_id}` | Xóa câu hỏi | 200 |
| E19 | `POST /v1/lessons/{id}/regenerations` | Sinh lại một mục, cả bài, hoặc dựng lại video | 202 |
| E20 | `GET /v1/courses/{id}/preview/{path}` | Gói thử của bản nháp, ví dụ `course.json`, `bai-01/video.mp4` | 200, 206 |
| E21 | `POST /v1/lessons/{id}/reviews` | Duyệt hoặc trả lại một bài | 201 |
| **Bài kiểm tra cuối khóa** | | | |
| E37 | `GET /v1/courses/{id}/exam` | Ngân hàng câu hỏi, ngưỡng, trạng thái | 200 |
| E38 | `PUT /v1/courses/{id}/exam` | Lưu câu hỏi và ngưỡng đã sửa | 200 |
| E39 | `POST /v1/courses/{id}/exam/reviews` | Duyệt hoặc trả lại | 201 |
| E40 | `POST /v1/courses/{id}/exam/regenerations` | Sinh lại một câu, các câu của một bài, hoặc cả đề | 202 |
| **Phát hành** | | | |
| E22 | `POST /v1/courses/{id}/versions` | Phát hành phiên bản mới | 201 |
| E23 | `GET /v1/courses/{id}/versions` | Danh sách phiên bản | 200 |
| E24 | `PATCH /v1/courses/{id}/visibility` | Ẩn hoặc hiện lại khóa, bài (Should) | 200 |
| E25 | `GET /v1/published-courses` | Tìm khóa đã phát hành (Should) | 200 |
| E26 | `GET /v1/published-courses/{id}` | Lấy `course.json` | 200 |
| E27 | `GET /v1/published-courses/{id}/versions/{version}/files/{path}` | Lấy file trong gói, ví dụ `bai-01/lesson.json` | 200, 206 |
| **Hỏi đáp, ticket** | | | |
| E28 | `POST /v1/knowledge-searches` | Tìm đoạn trả lời một câu hỏi (Should) | 200 |
| E29 | `POST /v1/tickets` | Gửi ticket (Should) | 201, hoặc 200 nếu vào ticket đã có |
| E30 | `GET /v1/tickets` | Danh sách ticket (Should) | 200 |
| E31 | `GET /v1/tickets/{id}` | Chi tiết ticket (Should) | 200 |
| E32 | `POST /v1/tickets/{id}/decisions` | Từ chối, gộp, gỡ khỏi khóa (Should) | 201 |
| E33 | `GET /v1/ticket-events` | Sự kiện cần báo cho người học (Should) | 200 |
| E34 | `POST /v1/tickets/{id}/feedback` | "Đã rõ" hoặc "Chưa đúng ý" (Should) | 201 |
| E35 | `POST /v1/lesson-reports` | Báo nội dung sai (Should) | 201 |
| **Khác** | | | |
| E36 | `GET`, `PUT /v1/glossaries/{department}` | Thuật ngữ (Should) | 200 |

**Dành cho WorkSim:** E25–E29, E33–E35. Còn lại dành cho giao diện xưởng.

## 2. Lỗi

```json
{ "error": { "code": "missing_sources", "message": "Còn 2 mục chưa có nguồn.", "details": [{ "lesson_id": "…", "item_type": "scene", "item_id": "…" }] } }
```

| HTTP | `code` | Khi nào |
|---|---|---|
| 404 | `not_found` | Mã không tồn tại, hoặc khóa chưa phát hành (E26, E27) |
| 409 | `revision_conflict` | Đã được sửa ở nơi khác |
| 409 | `invalid_status` | Thao tác không hợp với trạng thái hiện tại |
| 409 | `would_overwrite_edits` | Chạy lại sẽ bỏ phần người đã sửa |
| 409 | `unresolved_conflict` | Duyệt đề cương khi còn ý trái nhau chưa chọn |
| 409 | `outline_incomplete` | Duyệt đề cương khi có bài thiếu mục tiêu hoặc ý |
| 409 | `ticket_unanswered` | Duyệt đề cương hoặc phát hành khi ticket gắn với khóa chưa có bài, đoạn trả lời |
| 409 | `missing_sources` | Duyệt bài khi còn mục thiếu nguồn |
| 409 | `forbidden_example` | Duyệt bài khi còn ví dụ bị cấm |
| 409 | `unacknowledged_mismatch` | Duyệt bài khi còn mục "không khớp" chưa xác nhận |
| 409 | `objective_without_question` | Duyệt bài khi có mục tiêu chưa có câu hỏi |
| 409 | `video_stale` | Duyệt bài khi video cũ hơn kịch bản, hoặc chưa dựng |
| 409 | `lessons_not_approved` | Phát hành khi có bài chưa duyệt |
| 409 | `exam_incomplete` | Duyệt bài kiểm tra khi có mục tiêu dưới 2 câu, câu thiếu nguồn, hoặc câu bị đánh dấu chưa xác nhận |
| 409 | `exam_not_approved` | Phát hành khi bài kiểm tra cuối khóa chưa duyệt |
| 409 | `check_stale` | Phát hành khi nội dung đổi sau lần kiểm cả khóa |
| 409 | `unacknowledged_warnings` | Phát hành khi còn cảnh báo của khóa chưa xác nhận |
| 409 | `video_in_use` | Xóa video khi có khóa đang xử lý hoặc chờ duyệt |
| 409 | `source_deleted` | Thao tác cần lời thoại hoặc file đã bị xóa |
| 410 | `course_hidden`, `lesson_hidden` | Lấy khóa hoặc bài đã bị ẩn |
| 413 | `video_too_large` | Vượt dung lượng |
| 415 | `unsupported_video` | Không phải MP4 |
| 422 | `video_not_public` | Link YouTube riêng tư, không công khai hoặc không tồn tại |
| 422 | `ticket_not_needed` | Gửi ticket cho câu kho đã trả lời đủ, hoặc ngoài phạm vi |
| 422 | `validation_error` | Thiếu hoặc sai trường; `details` nêu từng trường |
| 503 | `search_unavailable` | Tìm trong kho bị lỗi hoặc quá giờ. **Khác** với `match: none` |

Lỗi khi **xử lý** nằm trong `error` của từng bước (E09), không phải lỗi HTTP: `no_speech`, `transcript_unreadable`, `video_gone`, `not_enough_content`, `provider_error`.

## 3. Video

### E01. Thêm video

`multipart/form-data`: `file`, `title`, `author`, `source_ref`, `license` (`internal`, `permitted`, `cc_by`), `language`, `subtitles` (Should).

YouTube: gửi JSON `{ "youtube_url": "…", "license": "public_link", "language": "en" }`; `title`, `author`, `source_ref` tự lấy nếu bỏ trống. Chỉ lưu link và thông tin video. `public_link` chỉ dùng được với YouTube (BR-01).

```json
{ "video_id": "0b7e…", "title": "…", "author": "…", "duration_s": 1834.2, "is_already_read": false }
```

E02 không dùng cho YouTube; giao diện mở trình phát nhúng tại đúng giây.

### E03. Lời thoại

```json
{ "origin": "ai_listened", "segments": [{ "position": 118, "start_s": 754.2, "end_s": 761.8, "content": "Restarting wipes the state you need to debug." }] }
```

`origin`: `ai_listened` (YouTube), `asr` (file), `subtitles`. Rỗng khi `transcribe` chưa xong. Đã xóa thì 409 `source_deleted`.

### E05, E06. Gợi ý video

```json
{ "topic": "Vì sao kết nối database không được trả lại", "ticket_id": null, "department": "it", "role": "backend", "exclude_video_ids": [] }
```

```json
{
  "status": "done",
  "items": [{ "youtube_url": "…", "title": "…", "author": "…", "duration_s": 1263, "published_on": "2025-03-01", "is_recommended": true, "reason": "Giải thích đúng phần còn thiếu", "relevant_at_s": [312.0] }],
  "stopped_by": "enough", "queries": ["database connection leak explained"]
}
```

- `status`: `running`, `done`, `failed`. `stopped_by`: `enough`, `no_good_source`, `limit`.
- Trả cả video bị loại (`is_recommended: false`) kèm lý do.
- Đưa vào khóa vẫn phải gọi E01 rồi E07 hoặc E10. Endpoint này không tự thêm gì.

## 4. Khóa học

### E07. Tạo khóa

```json
{ "title": "Xử lý sự cố cho Backend mới", "department": "it", "role": "backend", "skills": ["root_cause"], "brief": "Học xong tự tìm được nguyên nhân", "lesson_minutes": 4, "video_ids": ["…", "…", "…"], "ticket_ids": [] }
```

Trả `{ "course_id": "…", "status": "analyzing" }`. `video_ids` có 1–20 mã. Ticket trong `ticket_ids` chuyển sang `accepted` và người hỏi được báo.

### E08. Danh sách

Tham số: `status`, `department`, `q`, `limit` (mặc định 20, tối đa 100), `cursor`. Mỗi dòng: `course_id`, `title`, `status`, `lesson_count`, `items_to_review`, `latest_version`, `updated_at`.

### E09. Chi tiết khóa

```json
{
  "course_id": "…", "title": "…", "status": "outline_review", "revision": 4, "latest_version": null, "is_hidden": false,
  "department": "it", "role": "backend", "skills": ["root_cause"], "brief": "…", "goals": ["…"], "lesson_minutes": 4,
  "videos": [{ "video_id": "…", "title": "…", "author": "…", "kind": "youtube", "ref": "…", "steps": [{ "name": "transcribe", "status": "done", "error": null }] }],
  "steps": [{ "name": "merge", "status": "done", "error": null }],
  "points": [{ "id": "p1", "content": "…", "importance": 5, "conflict_group": null, "conflict_note": null, "is_excluded": false, "lesson_id": "…", "objective_id": "…",
    "sources": [{ "video_id": "…", "start_s": 754.2, "end_s": 761.8, "quote": "…" }] }],
  "lessons": [{ "lesson_id": "…", "position": 1, "title": "…", "status": "planned", "estimated_s": 236, "items_to_review": 0, "objectives": [{ "id": "o1", "content": "…" }], "steps": [] }],
  "missing_topics": ["Viết báo cáo sau sự cố"],
  "tickets": [{ "ticket_id": "…", "question": "…", "waiting_count": 5, "answer_lesson_id": "…", "answer_scene_id": null, "answer_text": null }],
  "check": { "is_stale": false, "warnings": [{ "id": "w1", "kind": "duplicate", "lesson_ids": ["…", "…"], "note": "…" }] }
}
```

Ý có `lesson_id` là `null` nghĩa là chưa dùng. `warnings[].kind`: `duplicate`, `missing_point`, `wrong_order`.

### E10. Sửa khai báo

Gửi `revision` và trường cần đổi: `title`, `description`, `brief`, `goals`, `skills`, `video_ids`, `ticket_ids`. Đổi `video_ids` thì khóa về `analyzing`: đọc video mới, gộp ý và đề xuất bài **mới**; bài đã có giữ nguyên. Thêm `ticket_ids` thì như E07.

### E11, E12. Đề cương

E11 gửi **cả** đề cương:

```json
{
  "revision": 4,
  "lessons": [{ "lesson_id": "…", "title": "…", "answers_ticket_ids": [], "objectives": [{ "id": "o1", "content": "…", "point_ids": ["p1", "p4"] }] }],
  "conflicts": [{ "conflict_group": 1, "keep_point_ids": ["p7"], "note": null }]
}
```

- Thứ tự trong mảng là thứ tự học. Bài mới thì bỏ trống `lesson_id`. Bài không có trong mảng là bị xóa khỏi khóa.
- Giữ cả hai ý trái nhau: `keep_point_ids` có cả hai và `note` nói khi nào dùng ý nào.
- Dùng khi khóa ở `outline_review`, `content_review`, `published`; hai trạng thái sau thì khóa về `outline_review`.
- E12 gửi `{ "revision": 5, "reviewer": "…" }`. Chỉ sinh bài mới và bài có mục tiêu hoặc ý đã đổi. Bài không đổi giữ nguyên, kể cả trạng thái `approved`.

### E13. Chạy lại

```json
{ "from_step": "outline", "video_id": null, "discard_edits": false }
```

`from_step`: `transcribe`, `extract` (cần `video_id`), `merge`, `outline`, `final_exam`, `course_check`. Đề cương đã sửa tay mà chạy lại `merge` hoặc `outline`: 409 `would_overwrite_edits`, trừ khi `discard_edits` là `true`. Bài đã có nội dung không bao giờ bị xóa bởi E13.

## 5. Bài

### E14. Chi tiết

```json
{
  "lesson_id": "…", "course_id": "…", "title": "…", "status": "ready", "revision": 7, "lesson_version": null,
  "skills": ["root_cause"], "answers": ["Vì sao không nên restart ngay?"], "has_video": true, "is_video_stale": false,
  "objectives": [{ "id": "o1", "content": "…" }],
  "scenes": [{ "id": "…", "position": 1, "kind": "content", "template": "warning", "visual": {}, "narration": "…", "start_s": 0, "end_s": 14.2, "point_ids": ["p1"], "is_edited": false, "check_status": "ok", "check_note": null }],
  "questions": [], "document_sections": [], "last_review": null
}
```

`check_status`: `unchecked`, `ok`, `missing` (thiếu nguồn), `mismatch` (không khớp), `forbidden` (ví dụ bị cấm). `start_s`, `end_s` là mốc trong video **mới**, `null` khi chưa dựng.

### E15–E18. Sửa

```json
{ "revision": 7, "narration": "Restart có thể làm mất dấu vết của lỗi.", "point_ids": ["p1"] }
```

- Trả mục đã sửa và `revision` mới. `revision` cũ: 409 `revision_conflict`.
- Mục vừa sửa về `unchecked`, hoặc `missing` nếu không còn nguồn. Mục `unchecked` được `verify` tự kiểm ngay sau đó.
- Sửa cảnh làm `is_video_stale` thành `true`. Bài `approved` về `ready`; khóa `published` về `content_review`.
- E17 gửi `objective_id`, `prompt`, `options`, `answer_id`, `explanation`, `review_scene_id`, `ask_after_scene_id`, `point_ids`. E18 nhận `?revision=7`.

### E19. Sinh lại

`{ "target": "scene", "item_id": "…", "instruction": "Dùng ví dụ về kho hàng", "discard_edits": false }`

`target`: `scene`, `question`, `document_section`, `lesson`, `render`. `item_id` chỉ cần với ba loại đầu. `instruction` tối đa 300 ký tự.

### E20. Gói thử

Cùng cấu trúc với gói thật, dựng từ bản nháp mới nhất; dùng cho thẻ Video ở M5 và trang M8. Bài chưa dựng video thì không có `video.mp4`. `lesson.json` trả về **không có** `answer_id` và `explanation`; M8 gửi lựa chọn lên `POST /v1/courses/{id}/preview/answers` với `lesson_id`, `question_id`, `option_id` để nhận kết quả. Chỉ dành cho giao diện xưởng.

### E21. Duyệt hoặc trả lại

```json
{ "revision": 9, "reviewer": "…", "decision": "approved", "acknowledged": [{ "item_type": "scene", "item_id": "…" }] }
```

Trả lại: `"decision": "changes_requested"`, cần `note` hoặc ít nhất một `item_notes`.

### E37–E40. Bài kiểm tra cuối khóa

```json
{
  "revision": 3, "status": "ready", "pass_percent": 80, "draw_per_objective": 1,
  "questions": [{ "id": "…", "lesson_id": "…", "objective_id": "o2", "prompt": "…", "options": [{ "id": "a", "text": "…" }, { "id": "b", "text": "…" }], "answer_id": "b", "explanation": "…", "review_scene_id": "…", "point_ids": ["p4"], "is_edited": false, "check_status": "ok", "check_note": null }]
}
```

- E38 gửi `revision`, `pass_percent` và cả danh sách câu, như đề cương. Câu mới thì bỏ trống `id`.
- `check_status` có thêm `duplicate`: gần giống một câu hỏi trong bài.
- E39 như E21. E40: `{ "question_id": null, "lesson_id": "…", "instruction": "…", "discard_edits": false }`; bỏ trống cả hai mã thì sinh lại cả đề.
- Đổi mục tiêu hoặc ý của một bài thì các câu kiểm bài đó về `unchecked` và bài kiểm tra `approved` về `ready`.

## 6. Phát hành

### E22. Phát hành

```json
{
  "revision": 12, "reviewer": "…", "acknowledged_warnings": ["w1"],
  "ticket_answers": [{ "ticket_id": "…", "lesson_id": "…", "scene_id": "…", "answer_text": "Vì kết nối không được trả lại sau khi dùng xong." }]
}
```

Trả `{ "version": 2 }`. Mọi ticket gắn với khóa phải có trong `ticket_answers`, hoặc đã được gỡ bằng E32. Đóng gói, đổi trạng thái ticket và tạo sự kiện báo người học nằm trong **một** giao dịch.

### E24. Ẩn, hiện lại

`{ "lesson_id": null, "is_hidden": true, "reason": "Nguồn đã lỗi thời" }`. Có `lesson_id` thì chỉ ẩn bài đó. Ẩn phải có `reason`.

### E25–E27. Lấy khóa

- E25 nhận `department`, `role`, `skill`; trả `course_id`, `title`, `description`, `skills`, `version`, `lesson_count`, `duration_s`, `published_at`.
- E26 nhận `version` tùy chọn, bỏ trống là mới nhất. Nội dung theo [course.schema.json](../../integration/contracts/course.schema.json).
- `kiem-tra.json` theo [exam.schema.json](../../integration/contracts/exam.schema.json), `lesson.json` theo [lesson.schema.json](../../integration/contracts/lesson.schema.json). Cả hai **có đáp án**, nên chỉ backend của WorkSim được gọi.

## 7. Hỏi đáp và ticket

### E28. Tìm trong kho

```json
{
  "question": "Vì sao database hay bị hết kết nối?", "department": "it", "role": "backend",
  "context": { "course_id": "…", "lesson_id": "…", "open_question_id": null, "is_in_exam": false },
  "allowed_course_ids": null
}
```

```json
{
  "search_id": "…", "match": "partial", "mode": "answer",
  "passages": [{
    "scope": "other_course", "course_id": "…", "course_title": "…", "lesson_id": "…", "lesson_title": "Khi production gặp sự cố", "lesson_version": 1, "lesson_position": 2,
    "kind": "scene", "text": "Khi log báo hết kết nối, hãy xem ai đang giữ nhiều kết nối nhất.", "start_s": 41, "end_s": 62
  }],
  "missing": ["Vì sao kết nối không được trả lại"]
}
```

| Trường | Giá trị |
|---|---|
| `match` | `full`, `partial`, `none`, `out_of_scope` |
| `mode` | `answer`, hoặc `hint_only` khi hỏi trúng câu đang mở: `passages` chỉ còn chỗ xem lại, không có `text`. `exam_locked` khi `is_in_exam` là `true` và câu hỏi thuộc kiến thức của khóa: `passages` rỗng |
| `scope` | `current_lesson`, `earlier_lesson`, `later_lesson`, `other_course` |
| `kind` | `scene`, hoặc `document` (khi đó `start_s`, `end_s` là `null`) |

- Tối đa 3 đoạn, khóa đang học đứng trước. `context` tùy chọn.
- `allowed_course_ids` là `null` thì tìm mọi khóa của phòng ban và vai trò đó.
- **Không bao giờ** trả đáp án hay giải thích của câu hỏi trắc nghiệm, và không trả bất cứ gì từ bài kiểm tra cuối khóa.
- Endpoint này chỉ tìm. Agent của WorkSim viết câu trả lời, và chỉ được dùng `passages`.

### E29. Gửi ticket

```json
{ "client_request_id": "…", "search_id": "…", "question": "…", "note": "Đang học bài về sự cố", "requester_ref": "u_7f3a", "department": "it", "role": "backend", "skill": null }
```

Trả `{ "ticket_id": "…", "status": "open", "question": "…", "is_joined": false }`.

- `question` trả về là bản **đã lọc**; hiện lại cho người học thấy. `question` và `note` tối đa 500 ký tự.
- `is_joined: true` khi đã có ticket cùng ý đang mở; người này được thêm vào danh sách chờ.
- `requester_ref` là mã do WorkSim cấp, không phải tên hay email. Gửi lại cùng `client_request_id` thì trả ticket cũ.

### E30–E32. Xử lý

- E30 nhận `status`, `sort` (mặc định `attention`), `limit`, `cursor`. E31 trả thêm: đoạn gần nhất trong kho, phần còn thiếu, `suggestion_id`, lịch sử quyết định, ghi chú "chưa đúng ý". Không trả `requester_ref`, chỉ trả `requester_count`.
- Lần đầu mở E31 thì xưởng tự chạy E05 cho ticket đó.
- **Nhận** ticket thì không dùng E32 mà gắn nó vào khóa: E07 (tạo khóa mới) hoặc E10 (thêm bài vào khóa có sẵn) với `ticket_ids`.

| `decision` | Cần thêm | Kết quả |
|---|---|---|
| `reject` | `reason` | `rejected`, báo người hỏi |
| `merge` | `into_ticket_id` | `merged`; người hỏi chuyển sang ticket kia |
| `detach` | | `accepted` về `open` |

### E33. Sự kiện cần báo

`GET /v1/ticket-events?after=1042&limit=100`

```json
{
  "items": [{ "event_id": 1043, "kind": "resolved", "ticket_id": "…", "question": "…", "requester_refs": ["u_7f3a", "u_91bc"],
    "reason": null, "answer": { "text": "…", "course_id": "…", "course_title": "…", "lesson_count": 6, "lesson_id": "…", "start_s": 41 } }],
  "last_event_id": 1043
}
```

`kind`: `accepted`, `rejected` (có `reason`), `resolved` (có `answer`). WorkSim gọi định kỳ và nhớ `last_event_id`, nên mất mạng cũng không sót và không báo hai lần.

### E34, E35. Phản hồi

- E34: `{ "requester_ref": "u_7f3a", "verdict": "not_what_i_asked", "note": "…" }`; `verdict` còn có `clear`. "Chưa đúng ý" thì ticket về `open` và chỉ người này phải chờ tiếp.
- E35: `{ "lesson_id": "…", "lesson_version": 1, "item_type": "scene", "item_id": "s3", "note": "…" }`. Báo sai không tự ẩn bài.

### E36. Thuật ngữ

`{ "terms": [{ "source": "production", "display": "production", "spoken": "prờ-đắc-sần", "note": "Giữ nguyên" }] }`. `PUT` thay toàn bộ danh sách của phòng ban.

## 8. Quyền truy cập

Bản đầu chưa có đăng nhập, chỉ chạy nội bộ; `reviewer` là chữ tự khai. Trước khi mở ra ngoài phải có đăng nhập cho người quản lý và khóa riêng cho WorkSim, chỉ mở các endpoint dành cho WorkSim.
