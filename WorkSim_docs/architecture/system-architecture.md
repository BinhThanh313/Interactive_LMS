# Kiến trúc WorkSim v0.3

**Đề xuất triển khai.** Một ứng dụng web, một backend chia module, một PostgreSQL. Trình duyệt chỉ nhận nội dung được phép công khai. Không cần dịch vụ hàng đợi riêng cho thử nghiệm cá nhân.

```mermaid
flowchart TD
    UI[React và TypeScript] --> API[FastAPI]
    API --> APP[Ca sử dụng]
    APP --> SIM[Quy tắc mô phỏng]
    APP --> INT[Kỳ thực tập và đồng hồ]
    APP --> PR[Luyện tập riêng]
    APP --> EV[Đánh giá theo bằng chứng]
    APP --> WS[Tài liệu và mã mẫu]
    WS --> GH[Adapter GitHub chỉ đọc]
    APP --> DB[Kho phiên và giao dịch]
    APP --> AI[Điều phối bảy vai theo ngữ cảnh]
    DB --> PG[(PostgreSQL)]
    AI --> FAKE[Phản hồi giả]
    AI --> REAL[Bộ chuyển đổi LLM]
```

## Ba quyết định kiến trúc

| Góc nhìn | Quyết định v0.3 | Ranh giới cần giữ |
|---|---|---|
| N-tier | Web, xử lý nghiệp vụ và PostgreSQL | Web đi qua API. Backend quản lý transaction và quyền. |
| Modular Monolith | Một backend chia thành các module theo trách nhiệm bên dưới | Module khác gọi ca sử dụng được công bố. Không tự ghi bảng của nhau. |
| Clean Architecture | Presentation và Infrastructure phụ thuộc vào các hợp đồng phía trong | Application điều phối. Domain quyết định theo luật và không import hạ tầng. |

Xem [C4 bốn cấp và danh mục sơ đồ](architecture-views.md), [10 Design Patterns](design-patterns.md) và [Clean Code, SOLID](../development/coding-conventions.md). Các tầng triển khai và các lớp mã nguồn phục vụ hai câu hỏi khác nhau. Chưa cần triển khai riêng từng module.

## Ranh giới trách nhiệm

| Module | Sở hữu | Giao tiếp với phần khác |
|---|---|---|
| Identity | Đăng ký, hồ sơ cá nhân, tài khoản demo, đăng nhập, thu hồi phiên đăng nhập | Cung cấp ID người dùng cho mỗi ca sử dụng |
| Simulation | Kịch bản, phiên, quy tắc chuyển trạng thái | Xác minh hành động theo bước và phiên bản |
| Conversation | Kênh, phiên họp, trao đổi theo vai và dấu vết xác minh | Gửi chủ đề và phần ngữ cảnh được phép |
| Submission | Phiên bản code, test, phản biện | Cho đánh giá đúng phiên bản bất biến |
| Evaluation | Quy tắc, bằng chứng, quyết định và báo cáo | Đọc tĩnh, trả kết luận có căn cứ |
| Workspace | Công ty, mã mẫu, tài liệu và nguồn GitHub | Chỉ công bố tệp được phép theo phiên bản |
| Internship | Onboarding, lịch, sprint, bảng việc, thay đổi, phiếu và tổng kết | Phát sự kiện và tham chiếu task đã duyệt |
| Practice | Buổi học, bài tập, phỏng vấn, replay | Chỉ nhận phần được chia sẻ, không cập nhật task |
| Learning | Đồng ý, hồ sơ, tiến bộ | Gợi ý theo nguồn đã chọn, lọc lại khi thu hồi |
| AI | Hợp đồng phản hồi, ngữ cảnh và nhà cung cấp | Trả đề xuất có cấu trúc, không có quyền ghi trạng thái |

## Luồng ghi quan trọng

```mermaid
sequenceDiagram
    participant U as Người học
    participant A as API
    participant D as PostgreSQL
    participant W as Tác vụ AI
    U->>A: Nộp code và test
    A->>D: Khóa phiên, ghi v1 và tác vụ
    D-->>A: Đã commit
    A-->>U: 202 và mã tác vụ
    W->>D: Nhận việc đúng lần thử
    W->>W: Gọi mô hình và kiểm tra nguồn
    W->>D: Ghi review nếu còn hiệu lực
    U->>A: Đọc lại phiên
    A-->>U: Review hoặc cách thử lại
```

Thiết kế cho phép tác vụ nền cùng tiến trình sau commit. Khi tiến trình chết, bản ghi còn tồn tại để người học thử lại. Không giữ transaction trong thời gian đợi LLM. Mỗi lượt ghi cuối so khớp phiên, bản nộp, attempt và hạn xử lý. Xem [dữ liệu](../database/database-design.md) và [API](../api/api-specification.md).

## Cách mở rộng

Một kỳ có nhiều sprint. Mỗi task được giao có đúng một phiên xử lý. Kho phiên là nơi duy nhất ghi trạng thái BR-03. Internship giữ trạng thái tổng, không sao chép trạng thái con. Backend kiểm chứng bằng chứng trước khi công bố kết quả. Đồng hồ nghiệp vụ độc lập với hạn tác vụ AI.

Mỗi thay đổi được ghi cùng một bản sự kiện cần phát trong giao dịch. Tác vụ nền cùng tiến trình đọc các bản đã commit, kiểm tra ID nguyên nhân và đánh dấu đã xử lý. Sau khi khởi động lại, tiếp tục bản chờ, không phát lại tác động. Tách worker khi có số liệu về độ trễ và phục hồi. [Bảng dữ liệu](../database/database-design.md) · [Phân quyền AI](../ai/multi-agent-architecture.md).

## Ba luồng dữ liệu

- **Simulation** đi từ lệnh người học đến kiểm tra quyền, luật kịch bản, thay đổi trạng thái và bằng chứng công việc.
- **Practice** dùng kho và nhánh độc lập. Chỉ nhận chủ đề và phần người học đã xem trước. Không cấp cổng ghi task hoặc quyền đọc gói luật.
- **Đánh giá** lấy ảnh chụp nguồn công việc có phiên bản. Learning chỉ đọc bản sao được chọn. Không có luồng ghi ngược từ Learning sang đánh giá cuối kỳ.

## Lựa chọn công nghệ ban đầu

| Phạm vi | Lựa chọn đề xuất | Khi nào xem lại |
|---|---|---|
| Giao diện | React, TypeScript và Vite. Form HTML có nhãn, CSS đơn giản hoặc Tailwind nếu đã cài | Chỉ bổ sung thư viện component khi các màn hình thật sự dùng chung |
| API | Python 3.12, FastAPI, Pydantic và HTTP polling | Cân nhắc SSE khi đo được chi phí polling cao hoặc cần stream nội dung |
| Dữ liệu | PostgreSQL, SQLAlchemy và Alembic | Chưa cần vector DB cho ba quy tắc có thể tra theo mã |
| Mô hình | Fake trước, thêm một adapter thật theo khóa được phép sử dụng | Chọn nhà cung cấp sau khi so độ chính xác tiếng Việt, chi phí và timeout |
| Điều phối | Hàm và bảng chuyển trạng thái. LangGraph là lựa chọn mở | Dùng graph khi có nhánh dài, lặp nhiều bước và cần quan sát từng nút |
| Đóng gói | Docker Compose cho môi trường demo | Chưa quyết định nền tảng production |

Repository hiện có tài liệu, chưa khóa phiên bản thư viện. Chỉ chọn SDK thực sự dùng và ghi phiên bản khi dựng môi trường.
