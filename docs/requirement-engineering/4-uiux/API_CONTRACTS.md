# Hợp đồng API

Dùng ở giai đoạn 2. Tiền tố `/v1`, dữ liệu JSON, thời gian ISO 8601 theo UTC, mốc trong video tính bằng giây.

## 1. Danh sách

| Mã | Phương thức và đường dẫn | Việc | Thành công |
|---|---|---|---|
| E01 | `POST /v1/videos` | Tải video, khai báo nguồn | 201, hoặc 200 nếu đã có |
| E02 | `GET /v1/videos/{id}/file` | Phát video gốc khi duyệt, hỗ trợ `Range` | 200, 206 |
| E03 | `POST /v1/lessons` | Tạo bài, bắt đầu xử lý | 202 |
| E04 | `GET /v1/lessons` | Danh sách bài | 200 |
| E05 | `GET /v1/lessons/{id}` | Toàn bộ nội dung bài và tiến độ | 200 |
| E06 | `GET /v1/lessons/{id}/transcript` | Lời thoại có mốc giây | 200 |
| E07 | `POST /v1/lessons/{id}/runs` | Chạy lại một phần quy trình | 202 |
| E08 | `PATCH /v1/lessons/{id}/objectives/{item_id}` | Sửa mục tiêu | 200 |
| E09 | `PATCH /v1/lessons/{id}/key-points/{item_id}` | Chọn hoặc bỏ ý | 200 |
| E10 | `PATCH /v1/lessons/{id}/scenes/{item_id}` | Sửa cảnh | 200 |
| E11 | `PATCH /v1/lessons/{id}/questions/{item_id}` | Sửa câu hỏi | 200 |
| E12 | `PATCH /v1/lessons/{id}/document-sections/{item_id}` | Sửa mục tài liệu | 200 |
| E13 | `POST /v1/lessons/{id}/regenerate` | Sinh lại một cảnh hoặc câu hỏi (Should) | 202 |
| E14 | `POST /v1/lessons/{id}/submit` | Gửi duyệt | 202 |
| E15 | `POST /v1/lessons/{id}/reviews` | Duyệt hoặc trả lại | 201 |
| E16 | `GET /v1/lessons/{id}/package` | Lấy `lesson.json` | 200 |
| E17 | `GET /v1/lessons/{id}/packages/{version}/files/{name}` | Tải file trong gói | 200, 206 |
| E18 | `GET /v1/published-lessons` | Tìm bài đã duyệt để giao (Should) | 200 |
| E19 | `GET`, `PUT /v1/glossaries/{department}` | Thuật ngữ (Should) | 200 |
| E20 | `GET /v1/lessons/{id}/preview/{name}` | Phát video mới và phụ đề của bản nháp | 200, 206 |
| E21 | `GET /v1/lessons/{id}/packages` | Danh sách phiên bản gói | 200 |
| E22 | `POST /v1/lessons/{id}/questions` | Thêm câu hỏi | 201 |
| E23 | `DELETE /v1/lessons/{id}/questions/{item_id}` | Xóa câu hỏi | 200 |
| E24 | `DELETE /v1/videos/{id}` | Xóa video gốc và dữ liệu tạm (Should) | 204 |
| E25 | `POST /v1/lesson-searches` | Tìm trong kho bài trả lời một câu hỏi (Should) | 200 |
| E26 | `POST /v1/lesson-requests` | Yêu cầu sinh bài cho một câu hỏi (Should) | 202 |
| E27 | `GET /v1/lesson-requests/{id}` | Xem tiến độ yêu cầu (Should) | 200 |
| E28 | `POST /v1/lessons/{id}/reports` | Báo bài chưa đúng ý hoặc sai (Should) | 201 |
| E29 | `PATCH /v1/lessons/{id}/visibility` | Ẩn hoặc hiện lại bài (Should) | 200 |

E16, E17, E18, E25–E28 dành cho WorkSim; các endpoint còn lại dành cho giao diện xưởng.

## 2. Lỗi

```json
{ "error": { "code": "missing_sources", "message": "Còn 2 mục chưa có nguồn.", "details": [{ "item_type": "scene", "item_id": "…" }] } }
```

| HTTP | `code` | Khi nào |
|---|---|---|
| 404 | `not_found` | Mã không tồn tại |
| 409 | `revision_conflict` | Bài đã được sửa ở nơi khác |
| 409 | `invalid_status` | Thao tác không hợp với trạng thái hiện tại |
| 409 | `would_overwrite_edits` | Chạy lại sẽ bỏ phần người đã sửa |
| 409 | `missing_sources` | Gửi duyệt khi còn nội dung thiếu nguồn |
| 409 | `video_stale` | Gửi duyệt khi video cũ hơn kịch bản |
| 409 | `objective_without_question` | Gửi duyệt khi có mục tiêu chưa có câu hỏi |
| 409 | `unacknowledged_mismatch` | Duyệt khi còn mục "không khớp" chưa xác nhận |
| 409 | `unresolved_conflict` | Gửi duyệt khi còn hai ý trái nhau chưa chọn |
| 409 | `not_published` | Lấy gói của bài chưa có gói nào |
| 410 | `lesson_hidden` | Lấy gói của bài đã bị ẩn |
| 409 | `video_not_rendered` | Xem trước khi video mới chưa dựng lần nào |
| 409 | `video_in_use` | Xóa video gốc khi có bài đang `processing` hoặc `in_review`; `details` nêu các bài |
| 409 | `source_deleted` | Thao tác cần video gốc đã bị xóa |
| 413 | `video_too_large` | Vượt dung lượng |
| 415 | `unsupported_video` | Không phải MP4 |
| 422 | `video_not_public` | Link YouTube riêng tư, không công khai hoặc không tồn tại |
| 422 | `validation_error` | Thiếu hoặc sai trường; `details` nêu từng trường |

## 3. Chi tiết

### E01. Tải video

`multipart/form-data`: `file`, `title`, `source_ref` (link hoặc tên người giữ), `license` (`internal`, `permitted`, `cc_by`), `language` (`en`, `vi`…), `subtitles` (SRT hoặc VTT, tùy chọn, Should).

Video YouTube: gửi JSON `{ "youtube_url": "…", "license": "public_link", "language": "en" }` thay cho `file`; `title` và `source_ref` tự lấy từ YouTube nếu bỏ trống. Hệ thống chỉ lưu link và thông tin video, không lưu file. `public_link` chỉ dùng được với YouTube (BR-01). E02 không dùng cho video này; giao diện mở trình phát nhúng của YouTube tại đúng giây.

```json
{ "video_id": "0b7e…", "duration_s": 1834.2 }
```

### E03. Tạo bài

```json
{ "video_ids": ["0b7e…"], "title": "Khi production gặp sự cố", "department": "it", "role": "backend", "skills": ["root_cause"], "target_minutes": 4 }
```

Trả `{ "lesson_id": "…", "status": "processing" }`. `video_ids` có 1–3 mã (bản đầu nhận đúng 1). `target_minutes` là 3, 4 hoặc 5. Bài tạo qua E03 luôn có `origin` là `assigned`.

### E04. Danh sách

Tham số: `status`, `origin`, `department`, `q`, `sort` (`updated`, hoặc `attention` cho M8), `limit` (mặc định 20, tối đa 100), `cursor`.

```json
{ "items": [{ "lesson_id": "…", "title": "…", "status": "draft", "department": "it", "role": "backend", "latest_version": 1, "was_returned": true, "updated_at": "2026-01-05T08:00:00Z" }], "next_cursor": null }
```

### E05. Chi tiết bài

```json
{
  "lesson_id": "…", "origin": "assigned", "videos": [{ "id": "…", "kind": "file", "title": "…", "ref": "…", "is_deleted": false }], "title": "…", "status": "draft", "revision": 7, "latest_version": null,
  "skills": ["root_cause"], "answers": ["Vì sao không nên restart ngay?"], "is_hidden": false, "has_video": true, "is_video_stale": false,
  "steps": [{ "name": "transcribe", "status": "done", "runtime_ms": 81234, "error": null }],
  "objectives": [{ "id": "…", "position": 1, "content": "…", "is_edited": false }],
  "key_points": [{ "id": "…", "video_id": "…", "conflict_group": null, "objective_id": "…", "chapter": "…", "content": "…", "quote": "…", "start_s": 754.2, "end_s": 761.8, "is_selected": true }],
  "scenes": [{ "id": "…", "position": 1, "kind": "content", "template": "warning", "visual": {}, "narration": "…", "start_s": 0, "end_s": 14.2, "key_point_ids": ["…"], "source_status": "ok", "source_note": null }],
  "questions": [], "document_sections": [],
  "last_review": null
}
```

`source_status`: `unchecked`, `ok`, `missing`, `mismatch`.

- `videos[].id` dùng để mở video gốc qua E02; `kind` là `youtube` thì mở bằng `ref`.
- Các ý có cùng `conflict_group` là ý trái nhau. Chọn một bên bằng E09, hoặc gửi `"conflict_resolved": true` để giữ cả hai.
- `has_video` là `true` thì xem được video mới qua E20. `start_s`, `end_s` của cảnh là mốc trong video mới, `null` khi chưa dựng.

### E06. Lời thoại

```json
{ "segments": [{ "position": 118, "start_s": 754.2, "end_s": 761.8, "content": "Restarting wipes the state you need to debug." }] }
```

Có ngay khi bước `transcribe` xong; trước đó `segments` rỗng.

### E07. Chạy lại

```json
{ "from_step": "script", "to_step": "verify", "discard_edits": false }
```

- `to_step` bỏ trống là chạy tới hết. Dựng lại video: `render` → `render`.
- Chỉ dùng khi bài ở `draft` hoặc `failed`.
- Nếu sẽ mất phần đã sửa mà `discard_edits` là `false`: 409 `would_overwrite_edits`, `details` liệt kê các mục.
- Mục tiêu đã sửa luôn được giữ, kể cả khi `discard_edits` là `true`.

### E08–E12. Sửa nội dung

Gửi `revision` đang có và các trường cần đổi:

```json
{ "revision": 7, "narration": "Restart có thể làm mất dấu vết của lỗi.", "key_point_ids": ["…"] }
```

- Trả mục đã sửa và `revision` mới. `revision` cũ: 409 `revision_conflict`.
- Mục vừa sửa về `unchecked`, hoặc `missing` nếu không còn nguồn.
- Sửa cảnh làm `is_video_stale` thành `true`.
- Bài `published` chuyển về `draft`. Bài `processing`, `in_review`: 409 `invalid_status`.

### E13. Sinh lại một mục

`{ "item_type": "scene", "item_id": "…", "instruction": "Dùng ví dụ về kho hàng" }`. `instruction` tùy chọn, tối đa 300 ký tự.

### E14. Gửi duyệt

`{ "revision": 9 }`. Dùng cho bài `draft` và `available`. Kiểm ngay các điều kiện 409 ở mục 2. Đạt thì bài vào `processing` và chạy `verify` cho các mục `unchecked`:

- Chạy xong: bài sang `in_review`, kể cả khi có mục `mismatch`.
- Lỗi kỹ thuật sau khi hết lần thử: bài về `draft`, bước `verify` trong `steps` là `failed` kèm `error`. Gọi lại E14 để gửi lại.

### E15. Duyệt hoặc trả lại

```json
{ "reviewer": "Tên người duyệt", "decision": "approved", "acknowledged": [{ "item_type": "scene", "item_id": "…" }] }
```

```json
{ "reviewer": "Tên người duyệt", "decision": "changes_requested", "note": "Xem lại cảnh 4", "item_notes": [{ "item_type": "scene", "item_id": "…", "note": "Chỉ đúng với lỗi hết kết nối" }] }
```

Duyệt trả `{ "version": 1 }`. Trả lại cần `note` hoặc ít nhất một `item_notes`.

### E16. Lấy gói

Tham số `version` tùy chọn, bỏ trống là bản mới nhất. Nội dung theo [lesson.schema.json](../../integration/contracts/lesson.schema.json). Tên file trong gói tải qua E17.

### E18. Tìm bài đã duyệt

Tham số `department`, `role`, `skill`. Trả `lesson_id`, `title`, `department`, `role`, `skills`, `version`, `duration_s`, `published_at`. Chỉ có bài `approved` và không bị ẩn, nên mọi bài trả về đều được phép giao.

### E19. Thuật ngữ

```json
{ "terms": [{ "source": "production", "display": "production", "spoken": "prờ-đắc-sần", "note": "Giữ nguyên" }] }
```

`PUT` thay toàn bộ danh sách của phòng ban.

### E20. Xem trước video mới

`name` là `video.mp4` hoặc `video.vi.vtt`. Luôn trả lần dựng gần nhất; nếu `is_video_stale` là `true` thì video chưa khớp kịch bản. Chỉ dành cho giao diện xưởng; ứng dụng công ty ảo lấy file qua E17.

### E21. Danh sách phiên bản

```json
{ "items": [{ "version": 2, "reviewer": "Tên người duyệt", "published_at": "2026-01-05T08:00:00Z", "files": ["lesson.json", "video.mp4", "video.vi.vtt", "tai-lieu.md"] }] }
```

Mới nhất trước. Chưa có gói thì `items` rỗng, không phải lỗi. `lesson.json` lấy qua E16, các file khác qua E17.

### E22, E23. Thêm, xóa câu hỏi

```json
{ "revision": 7, "objective_id": "…", "prompt": "…", "options": [{ "id": "a", "text": "…" }, { "id": "b", "text": "…" }], "answer_id": "b", "explanation": "…", "review_scene_id": "…", "ask_after_scene_id": null, "key_point_ids": ["…"] }
```

- Câu mới nằm cuối danh sách và được tính là người đã sửa, nên chạy lại `assess` không âm thầm xóa nó.
- E23 nhận `revision` trên đường dẫn: `?revision=7`.
- Cả hai trả `revision` mới và theo cùng quy tắc trạng thái, xung đột như E08–E12.

### E24. Xóa video gốc

- Xóa file gốc, lời thoại, âm thanh và dữ liệu tạm. Giữ lại tên, nguồn, quyền sử dụng để ghi nguồn; giữ bài, câu gốc đã trích trong ý chính và mọi gói.
- Sau khi xóa, E02, E03, E06, E14 và E07 từ `transcribe` hoặc `extract` trả 409 `source_deleted`.
- Tải lại đúng file đó qua E01 thì dùng tiếp với `video_id` cũ. Lời thoại đã xóa nên lần chạy `extract` sau đó phải chạy lại `transcribe`.

### E25. Tìm trong kho

```json
{ "question": "Vì sao phải thử đúng ngay tại ngưỡng?", "department": "it", "role": "backend", "skill": "boundary_testing" }
```

```json
{
  "match": "partial",
  "items": [{ "lesson_id": "…", "version": 1, "title": "…", "review_status": "approved", "start_s": 21, "covers": "Ba giá trị quanh một ngưỡng" }],
  "missing": ["Làm gì khi quy tắc không nói rõ lúc đúng ngưỡng"]
}
```

- `match`: `full`, `partial`, `none`. Tối đa 3 bài, bài đã duyệt đứng trước.
- `start_s` là chỗ nên mở trong video mới, `null` nếu nên học từ đầu.
- `skill` tùy chọn. Endpoint này chỉ tìm, không tự sinh bài.

### E26. Yêu cầu sinh bài

```json
{ "client_request_id": "…", "question": "…", "goal": "Đang luyện viết test", "missing": ["…"], "exclude_lesson_ids": [], "department": "it", "role": "backend", "skill": "boundary_testing" }
```

Trả `{ "request_id": "…", "status": "searching" }`.

- Gửi lại cùng `client_request_id` thì trả yêu cầu cũ.
- Đã có yêu cầu tương đương đang chạy thì trả `request_id` của yêu cầu đó.
- `exclude_lesson_ids`: dùng khi người học bấm "Chưa đúng ý"; các video của những bài đó không được dùng lại.
- **Không gửi** tên người học, code hay nội dung ticket. `question` và `goal` tối đa 500 ký tự.

### E27. Tiến độ yêu cầu

```json
{ "request_id": "…", "status": "ready", "lesson_id": "…", "version": 1, "error": null }
```

`status`: `searching` → `generating` → `ready`, hoặc `failed` với `error.code`:

| `code` | Nghĩa | Đức nên nói |
|---|---|---|
| `no_good_source` | Không có video đạt tiêu chí | Chưa tìm được nguồn tốt, thử hỏi cụ thể hơn |
| `verify_failed` | Nội dung sinh ra không khớp nguồn | Chưa soạn được bài đủ tin cậy |
| `not_enough_content` | Nguồn không đủ cho 3 mục tiêu | Chưa đủ nội dung để soạn bài |
| `internal_error` | Lỗi kỹ thuật sau khi hết lần thử | Hệ thống lỗi, thử lại sau |

### E28. Báo bài

`{ "version": 1, "reason": "wrong_content", "item_type": "scene", "item_id": "s3", "note": "…" }`. `reason`: `not_what_i_asked` hoặc `wrong_content`. `item_type`, `item_id`, `note` tùy chọn. Báo cáo không tự ẩn bài.

### E29. Ẩn, hiện lại

`{ "is_hidden": true, "reason": "Nguồn đã lỗi thời" }`. Ẩn phải có `reason`. Bài bị ẩn: E18, E25 không trả nữa, E16 và E17 trả 410 `lesson_hidden`.

## 4. Quyền truy cập

Bản đầu chưa có đăng nhập, chỉ chạy nội bộ; `reviewer` là chữ tự khai. Trước khi mở ra ngoài phải có đăng nhập cho người dùng và khóa riêng cho ứng dụng công ty ảo.
