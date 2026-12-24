# Mô hình dữ liệu · v0.3 và hướng mở rộng

[Từ điển và khóa](database-design.md) là nguồn cho migration. Quan hệ bên dưới mô tả số lượng bản ghi liên kết và quyền sở hữu. Phiên xử lý trực thuộc tối đa một task, có thể độc lập khi dùng BE-101 làm hồi quy.

## 1. Kỳ và công việc

```mermaid
erDiagram
    USER ||--o{ INTERNSHIP : owns
    PROJECT_VERSION ||--o{ INTERNSHIP : pins
    PROJECT_VERSION ||--o{ ASSET : provides
    INTERNSHIP ||--|{ SPRINT : schedules
    SPRINT ||--|{ TASK_INSTANCE : contains
    TEMPLATE ||--o{ TASK_INSTANCE : defines
    TASK_INSTANCE o|--o| SESSION : opens
    SESSION ||--o{ SUBMISSION : receives
    SUBMISSION ||--o| REVIEW : has
    REVIEW ||--o{ DEFENSE : prompts
    INTERNSHIP ||--o{ EVENT : records
    EVENT ||--o{ NOTIFICATION : causes
    INTERNSHIP ||--o{ CHANNEL : contains
    CHANNEL ||--o{ POST : holds
    INTERNSHIP ||--o{ EVALUATION : closes
    EVALUATION ||--o{ EVALUATION_SOURCE : cites
    EVIDENCE ||--o{ EVALUATION_SOURCE : supports
```

## 2. Practice và bộ nhớ

```mermaid
erDiagram
    USER ||--o{ PRACTICE_RUN : owns
    INTERNSHIP ||--o{ CHECKPOINT : captures
    CHECKPOINT ||--o{ BRANCH : forks
    PRACTICE_RUN ||--o| BRANCH : isolates
    PRACTICE_RUN ||--o{ PRACTICE_TURN : stores
    USER ||--o{ CONSENT : grants
    CONSENT ||--o{ PROFILE_ITEM : allows
    SKILL ||--o{ PROFILE_ITEM : labels
    USER ||--o{ RECOMMENDATION : receives
```

Nguồn của hồ sơ được phân biệt bằng chế độ và tham chiếu. Mỗi liên kết phải có quyền còn hiệu lực. Xóa bản sao học tập không xóa báo cáo gốc. Không có quan hệ từ bài luyện tới kết quả kỳ.

Phần [mô hình phân tích P08](data-modeling.md) mô tả góc nhìn đọc. Fact và dimension không thay đổi quyền sở hữu hoặc khóa giao dịch trong ERD này.

## 3. v1.0 · Lớp, quyền và phản hồi

```mermaid
erDiagram
    CLASS ||--o{ TEAM : contains
    TEAM ||--o{ MEMBERSHIP : assigns
    USER ||--o{ MEMBERSHIP : joins
    TEAM ||--o{ ASSIGNMENT : receives
    TEMPLATE_VERSION ||--o{ ASSIGNMENT : targets
    ASSIGNMENT o|--o{ INTERNSHIP : launches
    INTERNSHIP ||--o{ HANDOFF : exchanges
    SESSION ||--o| REPORT : produces
    REPORT ||--o{ REPORT_SHARE : scopes
    REPORT_SHARE ||--o{ ANNOTATION : permits
```

| Đối tượng | Dữ liệu tối thiểu | Kiểm tra đọc và ghi |
|---|---|---|
| MEMBERSHIP | user, team, role, valid_from, valid_until | Vai đang hiệu lực trong nhóm đích |
| HANDOFF | task, author, revision, nội dung công bố, người nhận | Chặn xác nhận phiên bản cũ, không kèm chat riêng |
| REPORT | session, phạm vi cá nhân hoặc nhóm, người liên quan | Một báo cáo mỗi phạm vi và chủ thể. Bản nhóm chỉ dùng phần công khai. |
| REPORT_SHARE | report, viewer, fields, expires_at, revoked_at | Còn hạn, chưa thu hồi và đúng người xem |
| ANNOTATION | share, author, evidence, text, created_at | Chỉ ghi trên phần được cấp và giữ riêng với phản hồi AI |

## 4. Khi mở v1.0

Thêm tổ chức, lớp, thư viện và bản giao. Giữ ID kỳ, người tạo, bản đề, lịch sử và báo cáo v0.3. Liên kết giao bài tùy chọn, mặc định không cấp lại quyền cho lịch sử cá nhân. Xem [kiểm tra chuyển mốc](../architecture/evolution-strategy.md).
