# Hợp đồng API dự kiến · v0.3

[OpenAPI 3.0.3 · bản nháp](openapi.yaml) mô tả các thao tác trong hai bảng bên dưới. Phiên bản sản phẩm là v0.3. Tiền tố `/api/v1`. JSON UTF-8. Định danh UUID. Dùng cookie đăng nhập mờ, HttpOnly, SameSite=Lax, Secure khi dùng HTTPS. Cùng origin qua proxy. Kiểm tra Origin và CSRF cho thao tác ghi đã đăng nhập. Sau đăng xuất thu hồi trên server. Đặc tả chưa phải endpoint đang chạy.

## Cách dùng hợp đồng

- Trước khi có ứng dụng, mở tệp YAML bằng công cụ đọc OpenAPI hoặc Swagger UI cục bộ. So request, response, mã lỗi và quyền ở từng thao tác. Bản nháp dùng URL tương đối và không chứa thông tin đăng nhập.
- Tên cookie `worksim_session`, header `X-CSRF-Token`, tên trường và các cấu trúc phản hồi chi tiết chưa có trong bảng là đề xuất cho D02. Khi có FastAPI, đối chiếu đặc tả sinh từ ứng dụng với tệp này trên các mốc đã triển khai. Không ghi đè đặc tả để bỏ qua khác biệt.
- Với thay đổi HTTP, cập nhật cả bảng, YAML và kiểm thử hợp đồng của ca liên quan. Quy tắc nghiệp vụ, quyền, đồng ý và kiểm tra phiên bản vẫn được backend áp dụng ngay cả khi dữ liệu hợp lệ theo schema.

## Quy ước chung

- GET không tạo công việc. Khi mở phiên, đọc `revision` và `active_operation` nếu có. Lệnh tạo phiên, bắt đầu, hỏi, nộp và phản biện dùng `Idempotency-Key` mới cho mỗi ý định. Các lệnh vào phiên hiện hữu gửi `If-Match` chứa revision dạng `"3"`. Thử lại dùng khóa và số attempt của tác vụ gốc.
- Kiểm tra quyền trước. Phát lại cùng khóa và cùng phương thức, đường dẫn, payload chuẩn hóa trả mã tài nguyên đã tạo cùng trạng thái hiện tại. Khác nội dung trả 409. Lệnh mới dùng revision cũ trả 412, tải lại trước khi quyết định.
- S là `/sessions/{id}`. Mọi truy cập con của phiên đi qua S và được kiểm tra thuộc cùng chủ. Khi phiên gắn với task phải kiểm cả kỳ và trạng thái cha. Danh sách phiên trả items và next_cursor, mặc định 20 dòng, sắp updated_at rồi id giảm dần.

| Phương thức và đường dẫn | Dữ liệu gửi | Kết quả thành công |
|---|---|---|
| POST /auth/login | username, password | 200, user, csrf_token và cookie |
| POST /auth/logout | Rỗng | 204, hủy cookie và thu hồi đăng nhập |
| GET /me | — | 200, user và csrf_token cho trang tải lại |
| GET /simulations | — | 200, danh sách code, version, title, duration_minutes |
| POST /sessions | template_code, template_version cho BE-101 độc lập | 201, id, state, revision, ticket |
| GET /sessions | cursor tùy chọn | 200, lịch sử riêng |
| GET S | — | 200, id, state, revision, ticket, cases_schema, next_actions, latest_version nếu có và active_operation kèm operation_id khi đang xử lý hoặc cho thử lại |
| POST S/start | Rỗng | 200, IN_PROGRESS và revision |
| GET S/messages | — | 200, các lượt công khai theo thứ tự |
| POST S/messages | text | 202, operation_id và message_id |
| POST S/submissions | code, cases | 202, operation_id, version, IN_REVIEW |
| GET S/submissions/{version} | — | 200, bản đã nộp, review nếu có và các lượt phản biện |
| POST S/submissions/{version}/defenses | answer | 202, operation_id và defense_id |
| GET S/operations/{op} | — | 200, operation_id, revision, status, attempt, deadline, retry_key cho chủ khi được thử lại, error_code nếu có |
| POST S/operations/{op}/retry | attempt, khóa tác vụ cũ | 202, cùng ID và attempt mới khi RETRYABLE |
| GET S/report | — | 200, evidence theo từng R, changes, next_step khi COMPLETED |

### Revision và thao tác lặp

Lấy revision từ tài nguyên đang thao tác trước khi gửi If-Match. Các ghi con dùng revision của phiên, kỳ, task hoặc buổi luyện tương ứng. Với thay đổi, phiếu, kênh và đánh giá, dùng revision của chính đối tượng đó. Thao tác cấp tài khoản dùng revision từ GET /me hoặc hồ sơ tương ứng. Tạo mới độc lập dùng khóa chống trùng. Khi hết quyền hoặc revision cũ, không tự tạo lệnh mới. Các lệnh thử lại dùng revision và retry_key trả từ tài nguyên tác vụ cùng attempt hiện tại.

## Ví dụ nộp một bản chưa đủ test để hoàn thành

```json
{
  "code": "int refundPercent(String status, int minutes) { return minutes > 1440 ? 100 : 50; }",
  "cases": [{"status":"CONFIRMED","minutes":1440,"expected":100}]
}
```

Ví dụ này thuộc BE-101. Giá trị minutes và expected là số nguyên. Từng phiên trả thêm cases_schema công khai theo phiên bản, chỉ gồm kiểu, trường và giới hạn của đầu vào, đầu ra. Không trả đáp án. BE-106 dùng expected dạng đối tượng. Kiểm tra đủ trường khi nộp. Chính sách sai vẫn nhận để phản biện. Không cho phép code trắng hoặc cases rỗng. Response minh họa sau khi đã ghi v1.

```json
{"operation_id":"5e5939d1-26ac-4667-83bd-621b622b9f18","version":1,"state":"IN_REVIEW","revision":4}
```

Khi tải lại, dùng active_operation.operation_id từ GET S để đọc GET S/operations/{op}. Với tác vụ ở cấp kỳ hoặc Practice, lấy ID từ GET I hoặc GET P rồi đọc GET /operations/{op}. Client theo dõi mỗi 1–2 giây khi còn PENDING, dừng khi hoàn tất, lỗi hoặc rời trang. Sau SUCCEEDED tải lại S và tài nguyên tương ứng. RETRYABLE hiện thử lại. Retry cùng attempt đã tiếp nhận chỉ trả trạng thái, không khởi chạy lần nữa. Không phát lại lệnh nộp mới để xin review.

## Lỗi

| HTTP | Mã ví dụ | Cách xử lý |
|---|---|---|
| 401 | LOGIN_REQUIRED | Đăng nhập lại |
| 403 | INVALID_ORIGIN | Từ chối ghi, tải lại từ ứng dụng |
| 404 | RESOURCE_NOT_FOUND | Dùng chung khi không tồn tại hay không thuộc chủ |
| 409 | INVALID_STATE, KEY_REUSED, BUSY, NO_CHANGE | Hiện lý do và thao tác hợp lệ |
| 412 | STALE_REVISION | Đồng bộ lại phiên trước khi ghi |
| 422 | INVALID_INPUT | Chỉ rõ trường cần sửa, giữ mẫu nhập |
| 503 | TEMPORARILY_UNAVAILABLE | Gửi lại cùng mã nếu chưa biết giao dịch thành công |

```json
{"error":{"code":"INVALID_INPUT","field":"cases","message":"Thêm ít nhất một ví dụ kiểm thử.","request_id":"demo-001"}}
```

Lỗi LLM sau 202 nằm ở tài nguyên tác vụ với AI_TIMEOUT hoặc INVALID_EVIDENCE. Không trả stack trace, prompt hoặc dữ liệu nội bộ. Khi triển khai, kiểm tra tài liệu tự sinh với bảng trên và ghi lại sai khác trước khi đổi client.

## Hợp đồng bổ sung v0.3

Ký hiệu I là `/internships/{id}`, T là `I/tasks/{task_id}`, P là `/practice/{run_id}`. Mọi ID do server cấp. Lệnh tạo trả 201, đọc và cập nhật đồng bộ trả 200 trừ khi nêu khác. Lệnh cần sinh phản hồi trả 202 với operation_id. Áp dụng kiểm tra đăng nhập, CSRF, chủ sở hữu và phiên bản như trên. Lệnh thay đổi dữ liệu nghiệp vụ dùng Idempotency-Key và If-Match của tài nguyên cha đã tồn tại. Đăng ký và đăng nhập kiểm tra origin, đầu vào và không công bố thông tin tài khoản khác.

| Nhóm | Đường dẫn | Đầu vào và kết quả chính |
|---|---|---|
| Tài khoản | POST /auth/register, GET và PATCH /me/profile, POST /me/intake | username, password hoặc goals, experience, answers theo lệnh. Trả tài khoản công khai, hồ sơ hay gợi ý hỗ trợ riêng. |
| Công ty và kỳ | GET /projects/{version}, GET và POST /internships, GET I | Danh mục công khai. Tạo theo project_version, days, support_level, goal. Trả id, state, revision, roster, checklist, clock, next_actions. |
| Tiếp nhận | POST I/onboarding, GET I/dashboard, POST I/clock | item_code hoặc heartbeat, advance_day có xác nhận. Server tính tick. Dashboard tổng hợp việc, hạn, trở ngại, số tin mới. |
| Kế hoạch | GET I/sprints, GET I/tasks, GET T, POST T/assign, POST T/estimates, POST T/blockers | Ưu tiên, phụ thuộc, đề nghị nhận việc, estimate, impact, tiến độ. Backend kiểm luật phân công. Trả session_id duy nhất khi mở việc. Dùng S để nộp và phản biện. |
| Trao đổi | GET I/channels, GET và POST I/channels/{channel_id}/posts, POST I/channels/{channel_id}/read, GET và POST I/meetings, GET I/meetings/{meeting_id} | Kênh, người nhận được phép, text, task_id, last_read_post_id, loại cuộc họp và biên bản. Server chọn vai và scope. Giữ S/messages cho BA theo phiên. |
| Tài liệu | GET I/assets, GET I/assets/{asset_id}, POST S/imports/preview, POST S/imports/{import_id}/confirm | Chọn repo_ref, commit_sha và paths theo quyền. Xem trước, xác nhận và gắn import_id cùng cases vào POST S/submissions thay code nhập tay. Không nhập từ URL tùy ý. |
| Sự kiện | GET I/events, GET I/notifications, POST I/notifications/{notification_id}/read | Chỉ sự kiện công khai theo quyền, không xuất toàn bộ điều kiện trigger. Đánh dấu đọc lặp không đổi số đếm. |
| Thay đổi | GET I/changes, POST T/changes, POST I/changes/{change_id}/impact, POST I/changes/{change_id}/respond | Nhu cầu, phân tích ảnh hưởng, lựa chọn. Backend đối chiếu nhánh duyệt và ghi revision, task liên quan, hạn mới nếu có. |
| Lỗi | GET I/issues, GET I/issues/{issue_id}, POST I/issues/{issue_id}/fixes, POST I/issues/{issue_id}/recheck | Chọn submission_version thuộc task liên quan, giải thích và test. Phiếu chỉ được bộ điều phối tạo với nguồn hợp lệ. |
| Sprint | GET và POST I/sprints/{sprint_id}/summary | Tự báo cáo, xác nhận công việc dở cuối lịch và đề nghị chốt. Backend kiểm tra điều kiện chuyển sprint hoặc vào FINAL_REVIEW. Trả nháp hoặc bản chốt theo điều kiện. |
| Supervisor | POST I/check-ins, GET I/evaluations, POST I/evaluations, GET I/evaluations/{evaluation_id}, POST I/evaluations/{evaluation_id}/responses | stage, self_review, source_refs được phép và giải trình. Lệnh tạo với intent=draft hoặc finalize để yêu cầu tổng hợp hoặc chốt sau giải trình. Kết quả và trạng thái do backend cấp. |
| Luyện tập | GET /practice/exercises, GET và POST /practice, GET P, POST P/turns, POST P/finish | kind là guided, exercise hoặc interview. Nhận topic, exercise_id nếu có, mô tả đã duyệt, câu trả lời. Trả trạng thái, gợi ý hoặc báo cáo riêng. |
| Replay | GET và POST I/checkpoints, POST /practice/replay, GET P/comparison | Tạo mốc ổn định. Gửi checkpoint_id và lựa chọn khác, trả run_id, branch_id và phần hệ quả công khai. |
| Tiến bộ | GET và POST /me/consents, DELETE /me/consents/{consent_id}, DELETE /me/memory, GET /me/skills, GET /me/progress, GET /me/recommendations, POST /me/recommendations/{id}/respond | Mục đích, nguồn được chọn, đồng ý hoặc từ chối. Xóa trả 202, chặn đọc ngay. Trả lý do, nhãn nguồn, so sánh nếu cùng rubric. |
| Tác vụ | GET /operations/{op}, POST /operations/{op}/retry | Dùng chung hợp đồng S/operations sau kiểm quyền đối tượng gốc. Cấp retry_key cho chính chủ sau tải lại. Retry dùng khóa gốc + attempt, xử lý như lệnh thử lại riêng, không so payload với lệnh tạo. |

Ví dụ tạo kỳ khi người dùng đã chọn lịch và mục tiêu.

```json
{"project_version":"NT-HOTEL@1","days":5,"support_level":"standard","goal":"Làm rõ thay đổi yêu cầu"}
```

Ví dụ mở Practice độc lập.

```json
{"kind":"guided","topic":"Kiểm thử biên","description":"Tôi cần luyện cách chọn hai phía của một ngưỡng."}
```

Không nhận trường tự gán owner_id, quyền, kết quả hoặc trạng thái. Trả 404 cho ID khác chủ kể cả nguồn review, bản ghi nhớ và checkpoint. Trả 409 nếu mốc chưa ổn định hoặc kỳ đã khóa, 412 nếu revision cũ, 422 nếu sai giới hạn lịch hay tham chiếu không phù hợp. Không đính kèm nội dung nhạy cảm trong lỗi.
