# Lưu trữ và nhất quán dữ liệu · v0.3

PostgreSQL, khóa chính UUID do server cấp, thời gian có múi giờ và hiển thị theo múi giờ người dùng. Tên dưới đây là hợp đồng thiết kế. Khi có migration, kiểm tra lại từng ràng buộc với schema thực.

```mermaid
erDiagram
    USERS ||--o{ LOGINS : owns
    USERS ||--o{ SESSIONS : practices
    TEMPLATES ||--o{ SESSIONS : fixes
    SESSIONS ||--o{ MESSAGES : contains
    SESSIONS ||--o{ OPERATIONS : tracks
    SESSIONS ||--o{ SUBMISSIONS : versions
    SUBMISSIONS ||--o| REVIEWS : receives
    REVIEWS ||--o{ DEFENSES : prompts
    SESSIONS ||--o| REPORTS : closes
```

Đối chiếu [chuẩn hóa, chỉ mục và mô hình phân tích](data-modeling.md) khi thiết kế migration. ERD ở trên mô tả phiên xử lý. Quan hệ ở cấp dự án và Practice xem [ERD toàn kỳ](conceptual-erd.md).

## Từ điển cho phiên xử lý một task

Mỗi bảng có id và created_at. FK trỏ tới id cùng kiểu. Cột tùy chọn chỉ dùng khi dữ liệu đó chưa tồn tại ở bước hiện tại.

| Bảng | Cột trọng tâm | Ràng buộc và mục đích |
|---|---|---|
| users | username text, password_hash text, active boolean | username duy nhất, không lưu mật khẩu gốc |
| logins | user_id, token_digest text, expires_at, revoked_at tùy chọn | Digest duy nhất. Đăng xuất thu hồi phiên đăng nhập, không xóa phiên học |
| templates | code text, version int, public_ticket text, rules jsonb | Duy nhất (code, version), bản đã phát hành bất biến. Chỉ trả trường công khai |
| sessions | owner_id, template_id, task_id tùy chọn duy nhất, state text, revision int, updated_at | Sáu trạng thái BR-03. Chỉ mục (owner_id, updated_at). Mỗi thay đổi tăng revision |
| operations | owner_id, scope_type, scope_id, session_id tùy chọn, key text, payload_digest text, kind text, attempt int, status text, deadline, result_ref tùy chọn, error_code tùy chọn | Duy nhất (owner_id, key). Một PENDING mỗi phạm vi xử lý bằng chỉ mục duy nhất có điều kiện. Tăng attempt khi thử lại |
| messages | session_id, operation_id, role text, body text, turn int, rule_ids jsonb | Duy nhất (session_id, turn), (operation_id, role). Ticket, câu hỏi, câu trả lời. Không lưu prompt trong phần công khai |
| submissions | session_id, operation_id, version int, code text, cases jsonb | Duy nhất (session_id, version) và operation_id. Giữ từng bản bất biến |
| reviews | submission_id, findings jsonb, question text, prompt_version text | submission_id duy nhất. Ghi sau khi xác minh bằng chứng |
| defenses | review_id, operation_id, answer text, decision tùy chọn, reason tùy chọn | Mỗi lần bổ sung tạo dòng mới. operation_id duy nhất. Khi lỗi giữ câu trả lời |
| reports | session_id, final_submission_id, evidence jsonb, next_step text | Một báo cáo mỗi phiên. Kiểm tra chứng cứ trỏ đúng phiên và bản nộp |

## Giao dịch và cạnh tranh

- Tạo phiên cùng lệnh CREATE và tin giao việc (mẫu PM cho BE-101) trong một giao dịch. Chèn khóa lệnh duy nhất. Nếu xung đột, rollback và đọc lại lệnh đã commit của chính chủ tài khoản.
- Những lệnh tiếp theo khóa dòng phiên theo owner và ID. Kiểm tra phát lại trước khi kiểm tra revision để một lượt gửi lại hợp lệ sau khi trạng thái thay đổi. Lệnh khác với revision cũ bị từ chối. Cập nhật và ghi tác vụ trong cùng transaction.
- Không giữ khóa khi gọi mô hình. Ghi kết quả bằng điều kiện status=PENDING, attempt khớp, đúng phiên bản và chưa quá hạn. Cạnh tranh giữa hai writer phải chỉ tạo một review. Ghi báo cáo và COMPLETED nguyên tử.
- Đảm bảo tham chiếu cùng phiên qua FK ghép khi lưu cả session_id và ID con, hoặc truy vấn join và kiểm tra trong cùng giao dịch nếu chỉ lưu ID con. Trả DTO theo danh sách trường cho phép.

## Vòng đời

Seed hai tài khoản thử từ biến cục bộ và BE-101@1 một lần. Khi triển khai kỳ đầy đủ, seed thêm NT-HOTEL@1, tham chiếu lại BE-101@1. Tạo phiên bản template mới khi chính sách đổi. Không sửa bản cũ. Thống nhất hạn lưu với người thử trước khi thu dữ liệu. Khi kết thúc đợt thử, xóa hoặc ẩn danh bản sao theo thỏa thuận. Không đưa hội thoại hoặc mã nộp vào Git.

Bài độc lập cho phép task_id trống. Trong kỳ, task_instances quản lý kế hoạch và phụ thuộc. Từ thời điểm giao việc, sessions là nguồn duy nhất cho sáu trạng thái BR-03. Khi chưa giao, hiển thị LOCKED nếu còn phụ thuộc hoặc sẵn sàng phân công khi đã đủ điều kiện. Không sao chép trạng thái phiên sang kỳ.

## Dữ liệu mở rộng cho bản phát hành

Các nhóm dưới đây liệt kê trường tiêu biểu của nhiều bảng. Các bảng là thiết kế logic để lập migration theo giai đoạn, chưa phải schema đã cài. ID tham chiếu là FK, riêng tham chiếu đa loại phải kiểm tra khóa và phạm vi nguồn trong giao dịch.

| Nhóm bảng | Trường và liên kết chính | Ràng buộc |
|---|---|---|
| profiles, intake_attempts | user_id, goals, experience, support_level, result | Một hồ sơ cá nhân mỗi tài khoản, bài đầu vào không sinh bằng chứng công việc |
| project_versions, assets, role_specs | company, project, version, manifest, visibility, role_code, purpose, allowed_topics | Bản phát hành bất biến, duy nhất mã và phiên bản, tách tệp công khai khỏi cấu hình nội bộ |
| internships, onboarding_items | owner_id, project_version_id, rubric_version, days, state, revision, item_code, confirmed_at | days từ 3 đến 7, duy nhất một xác nhận cho mỗi mục trong kỳ |
| sprints, task_instances, dependencies | internship_id, sprint_id, ordinal, template_id, task_code, priority, due_tick, estimate, assigned_at, predecessor_id | Duy nhất mã task trong kỳ, không chu trình. Chỉ một sprint ACTIVE mỗi kỳ |
| clock_intervals, events, outbox | internship_id, tick, revision, cause_id, trigger_code, actor, source_version, payload_ref, delivered_at | Chống chồng lấn thời gian. Duy nhất kỳ + trigger + nguyên nhân và sự kiện + nơi nhận |
| change_requests, issues | task_id, event_id, revision, state, impact, source_kind, evidence_ref, proposal, decision | Một phiếu mỗi nguồn và phiên bản, giữ lịch sử quyết định, kiểm tra lại lúc đóng |
| channels, participants, posts, meetings, notifications | internship_id, channel_id, audience, author_id, event_id, last_read_post_id, read_at, minutes_ref | Chỉ thành viên hiện hành được đọc. Thông báo duy nhất theo người nhận và sự kiện. messages lưu riêng lời giao việc và BA theo phiên |
| imports | owner_id, session_id, repo_ref, commit_sha, selected_paths, digest, submission_id | Chỉ lưu phần đã xác nhận. Không lưu token trong bản nộp. Đóng băng nguồn khi nhập |
| practice_runs, exercises, practice_turns | owner_id, kind, topic, state, revision, checkpoint_id tùy chọn, purpose, prompt_version | Không cần kỳ. Bài tập, phỏng vấn và replay không có khóa ghi sessions hay submissions |
| checkpoints, branches | owner_id, internship_id, event_seq, public_snapshot, practice_run_id, parent_checkpoint_id | Mốc ổn định, mỗi nhánh riêng, không sao chép tác vụ đang chạy hoặc lịch sử riêng |
| evidence, skills, evidence_skills | owner_id, internship_id, task_id, source_type, source_id, version, actor, rule, excerpt_ref | Chỉ nguồn công việc được phép. Tách liên kết nhiều kỹ năng khỏi ID bằng chứng |
| consents, profile_items, recommendations | owner_id, purpose, revision, revoked_at, source_scope, source_ref, skill_id, reason | Kiểm tra đồng ý lúc truy xuất và công bố. Thu hồi loại dữ liệu dẫn xuất, không ghi ngược vào evidence |
| sprint_summaries, evaluations, evaluation_sources | internship_id, sprint_id nếu cần, stage, revision, status, rubric_version, self_review, evidence_id, outcome | Một bản chốt mỗi sprint và mỗi giai đoạn đánh giá trong kỳ. Chỉ tham chiếu nguồn Simulation cùng chủ và kỳ |

## Ghi an toàn qua nhiều phạm vi

- operations dùng phạm vi session, internship, practice hoặc account. Phạm vi ghi ban đầu do backend cấp. Một lệnh khởi tạo có thể giữ ID đối tượng được cấp trước trong cùng giao dịch. Kiểm tra toàn bộ chuỗi chủ sở hữu. Một chỉ mục có điều kiện giữ tối đa một PENDING mỗi phạm vi, không khóa phiên Practice vì có lượt Simulation.
- Khóa theo thứ tự kỳ, sprint, task, phiên rồi tác vụ. Khóa riêng theo người và revision cho quyền ghi nhớ. Ghi sự kiện cùng hiệu ứng vào outbox trước khi commit. Khi callback về, kiểm tra lại cả trạng thái cha, quyền, attempt và hạn. Bỏ kết quả cũ.
- Dùng FK ghép hoặc truy vấn có kiểm tra chủ và kỳ cho evaluation_sources. Dữ liệu Practice không phải nguồn đánh giá. Đóng băng phiên bản rubric, danh sách bằng chứng và kết quả cuối đồng thời với CLOSED. Không ghi chat hay code vào log.
- Trước khi mở đợt thử, thông báo thời hạn lưu theo loại dữ liệu. Khi rút quyền ghi nhớ, vô hiệu hóa truy cập ngay, xóa bản sao và tổng hợp liên quan, ghi trạng thái xóa. Không phục hồi bản đã thu hồi từ backup.
