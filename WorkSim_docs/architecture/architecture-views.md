# Các góc nhìn kiến trúc WorkSim v0.3

Bộ sơ đồ C4 dưới đây dùng ký pháp Mermaid. Các tên lớp và thành phần là thiết kế đề xuất. [Kiến trúc hệ thống](system-architecture.md) xác định trách nhiệm của module. [Quy tắc nghiệp vụ](../requirements/business-rules.md) xác định hành vi.

## C4 cấp 1 · System Context

```mermaid
flowchart LR
    Learner["Người học · Backend Intern"] -->|Thực tập và luyện riêng| WS["WorkSim v0.3"]
    WS -->|Ngữ cảnh tối thiểu theo vai| Model["Dịch vụ mô hình ngôn ngữ"]
    WS -->|Đọc tệp đã chọn tại một commit| GH["GitHub"]
```

Người học là người thật duy nhất trong kỳ. Bảy nhân vật thuộc WorkSim. Có thể thay hai tích hợp ngoài bằng bộ giả khi thử ngoại tuyến. Nộp tay vẫn khả dụng khi GitHub không khả dụng.

## C4 cấp 2 · Containers và N-tier

```mermaid
flowchart LR
    Person["Người học"] --> Web
    subgraph WorkSim
      Web["Web · React và TypeScript"] -->|HTTPS cùng origin, JSON /api/v1| API["API và tác vụ nền · FastAPI"]
      API -->|SQL và transaction| DB[("PostgreSQL")]
    end
    API -->|HTTPS| LLM["Dịch vụ mô hình"]
    API -->|HTTPS chỉ đọc| Repo["GitHub"]
```

Ba tầng triển khai dự kiến là giao diện, xử lý nghiệp vụ và lưu trữ. Một container C4 mô tả ứng dụng hoặc nơi chứa dữ liệu. Việc phục vụ tệp web, proxy và đóng gói Docker được mô tả trong [triển khai](../deployment/cloud-devops.md). Ở local có thể dùng HTTP cùng origin. Trình duyệt không truy cập trực tiếp DB hoặc dùng khóa của nhà cung cấp.

## C4 cấp 3 · Thành phần frontend

```mermaid
flowchart TD
    App["Điều hướng và tài khoản"] --> Dashboard["Dashboard và Kanban"]
    Dashboard --> Work["Workspace và review"]
    Work -->|Chỉ chuyển nội dung được duyệt| Practice["Practice và Replay"]
    App --> Practice
    App --> Reports["Báo cáo và hồ sơ"]
    App --> Client["HTTP client có phiên"]
    Dashboard --> Client
    Work --> Client
    Practice --> Client
    Reports --> Client
    Client -->|JSON| API["Backend"]
```

Cache phải phân biệt người dùng, kỳ, phiên, chế độ và nhánh. Khi đổi chế độ, giữ định danh phiên gốc để quay lại, không chia sẻ lịch sử chat. Tham chiếu [hành trình màn hình](../design/user-flow.md).

## C4 cấp 3 · Thành phần backend

Các mũi tên dưới đây biểu diễn luồng gọi và trao đổi dữ liệu khi chạy. Mỗi module sở hữu nghiệp vụ và công bố ca sử dụng cho module khác. FastAPI và tiến trình xử lý tác vụ dùng chung một bản triển khai Modular Monolith.

```mermaid
flowchart TD
    HTTP["HTTP và xác thực"] --> Identity["Identity"]
    HTTP --> Internship["Internship"]
    HTTP --> Workspace["Workspace"]
    HTTP --> Simulation["Simulation"]
    HTTP --> Practice["Practice"]
    HTTP --> Learning["Learning"]
    Internship -->|Giao việc| Simulation
    Internship -->|Tổng kết| Evaluation["Evaluation"]
    Simulation --> Submission["Submission"]
    Submission -->|Bản nộp bất biến| Evaluation
    Simulation --> Conversation["Conversation"]
    Conversation --> AI["AI"]
    Evaluation -->|Yêu cầu nhận xét| AI
    Practice -->|Ngữ cảnh luyện riêng| AI
    Learning -->|Đọc bản sao đã đồng ý| Sources["Nguồn được phép của từng chế độ"]
    Workspace --> Git["Cổng GitHub"]
    AI --> Model["Cổng mô hình"]
```

Kiểm quyền ở mọi ca sử dụng, kể cả khi gọi nội bộ. Practice chỉ ghi vào buổi luyện hoặc nhánh riêng. Evaluation lấy bằng chứng công việc từ đúng kỳ. Không đọc ngược dữ liệu tổng hợp của Learning để chốt kỳ.

## C4 cấp 4 · Code của luồng nộp bài

```mermaid
classDiagram
    class SubmissionRoute
    class SubmitWork
    class TaskPolicy
    class SessionRepository {
        <<interface>>
    }
    class UnitOfWork {
        <<interface>>
    }
    class PgSessionRepository
    class PgUnitOfWork
    SubmissionRoute ..> SubmitWork
    SubmitWork ..> TaskPolicy
    SubmitWork ..> SessionRepository
    SubmitWork ..> UnitOfWork
    PgSessionRepository ..|> SessionRepository
    PgUnitOfWork ..|> UnitOfWork
```

Các mũi tên ở cấp này chỉ phụ thuộc mã nguồn. Presentation chuyển HTTP thành đầu vào cho Application. SubmitWork kiểm quyền và gọi TaskPolicy trong Domain. Hai cổng thuộc Application, lớp PostgreSQL thuộc Infrastructure. Repository và UnitOfWork dùng cùng giao dịch. Lắp ghép tại điểm khởi tạo, domain độc lập với FastAPI, SQLAlchemy và SDK. Các module chỉ tạo lớp khi có trách nhiệm cụ thể.

## Sequence · Từ E1 đến giao việc mới

```mermaid
sequenceDiagram
    participant U as Người học
    participant I as Internship
    participant A as Điều phối AI
    participant D as PostgreSQL
    participant C as Conversation
    I->>A: Yêu cầu Customer và BA nêu thay đổi đã duyệt
    A-->>I: Nhu cầu và phần làm rõ theo nguồn
    I-->>U: Công bố nội dung được phép
    U->>I: Gửi phân tích tác động và revision
    I->>A: Lấy phản hồi của PM
    A-->>I: Đề xuất theo kịch bản
    I->>I: Xác minh quyền, điều kiện và revision
    alt Được duyệt
        I->>D: Ghi quyết định, mở khóa BE-102 và ghi outbox
        D-->>I: Commit
        I->>C: Phát sự kiện sau commit
        C-->>U: Thông báo đúng người nhận một lần
        I->>A: Yêu cầu Tech Lead đề xuất phân công
        A-->>I: Đề xuất từ tập task đã mở khóa
        I->>D: Xác nhận phân công hợp lệ và tạo phiên một lần
    else Hoãn
        I->>D: Lưu lý do và revision, giữ lịch cũ
        I-->>U: Có thể sửa và gửi lại
    end
```

Phản hồi của AI được backend lọc trước khi hiển thị. Không giữ giao dịch mở khi chờ AI. Khi sự kiện bị phát lại, kiểm tra khóa theo nguyên nhân và người nhận. BE-101 vẫn giữ nguyên phiên bản.

## Tra cứu sơ đồ theo nghiệp vụ

| Cần kiểm tra | Nguồn | Khi nào cập nhật |
|---|---|---|
| Sequence nộp bài và review | [Luồng ghi](system-architecture.md) và [trao đổi AI](../ai/multi-agent-architecture.md) | Thay thứ tự ghi, gọi AI, retry hoặc nhận kết quả |
| State của task, operation và kỳ | [Vòng đời](../scenarios/simulation-flow.md) | Thêm trạng thái, điều kiện hoặc cạnh chuyển |
| ERD giao dịch và liên kết toàn kỳ | [Phiên xử lý](../database/database-design.md) và [ERD toàn kỳ](../database/conceptual-erd.md) | Đổi khóa, quan hệ, quyền hoặc vòng đời dữ liệu |
| ERD phân tích | [Mô hình dữ liệu](../database/data-modeling.md) | Thay đơn vị đo hoặc nguồn đồng ý |
| Deployment | [Cloud và DevOps](../deployment/cloud-devops.md) | Đổi nơi chạy, kết nối hoặc cơ chế phục hồi |
