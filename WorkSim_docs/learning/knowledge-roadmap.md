# Lộ trình học kỹ thuật khi xây dựng WorkSim v0.3

Lộ trình này dành cho người phát triển WorkSim. Người thực tập trong sản phẩm dùng [Practice và hồ sơ kỹ năng](../product/full-feature-list.md). Kết quả học của người phát triển không ghi vào tài khoản hay báo cáo trong ứng dụng.

[Chín giai đoạn triển khai](../planning/sprint-plan.md) · [Phụ thuộc của từng WS](../planning/product-backlog.md) · [10 Design Patterns](../architecture/design-patterns.md)

## Học theo công việc đang làm

Mỗi hàng gắn một chủ đề với một quyết định của dự án. Cột cuối giúp người phát triển tự đánh giá. Để nghiệm thu sản phẩm, dùng [AC](../requirements/acceptance-criteria.md) và [biên bản kiểm thử](../testing/test-report.md). Các mốc dưới đây chưa có kết quả thực hành.

| Mốc | Kiến thức trọng tâm | Công việc trong WorkSim | Tự kiểm tra |
|---|---|---|---|
| P01 | C4, N-tier, Modular Monolith, Clean Architecture, UML, ERD, OpenAPI | Lần theo đường nộp bài từ trình duyệt đến DB và mô hình. Đối chiếu D01–D02, BR-03 và BR-08. | Tôi chỉ được nơi giữ trạng thái và dữ liệu nào không được ra client chưa? |
| P02 | Clean Code, SOLID, Git, Docker Compose, CI, chuẩn hóa | Dựng tài khoản và phiên đăng nhập, migration và quy trình kiểm tra trên DB riêng. WS-01, WS-49. | Tôi có thể dựng lại từ đầu và chỉ ra ranh giới quyền A/B theo AC-02 không? |
| P03 | Thiết kế ca sử dụng, kiểm thử đơn vị, tích hợp và hợp đồng | Làm BE-101 từ nộp bài tới phản biện. Xem Adapter, Command, Strategy và điều kiện dùng State ở D04, D07–D09. | Khi gửi trùng hoặc AI quá hạn, tôi giải thích được dữ liệu nào đã lưu và bước nào có thể thử lại theo AC-08, AC-10, AC-12 không? |
| P04 | 1NF–3NF, khóa ngoại, chỉ mục, ranh giới module | Gắn phiên với task, sprint và kỳ. Tách tài liệu, mã mẫu và tệp GitHub đã xác nhận. WS-13, WS-17, WS-35–37. | Tôi giải thích được vì sao đổi nhánh GitHub không đổi bài đã nộp theo AC-26 không? |
| P05 | Điều phối bảy vai, phân quyền dữ liệu, đo lường | Xem Builder, Facade, Factory Method và Decorator trong WS-38, WS-39, WS-53. | Tôi lần được từng nguồn dữ liệu vào ngữ cảnh và chứng minh Supervisor không thấy Practice theo AC-52, AC-58 không? |
| P06 | State diagram, sequence diagram, sự kiện và tính nhất quán | Theo dõi E1 từ đề nghị đến thông báo. Xem Observer, cân nhắc lại State và phân biệt đồng hồ mô phỏng với timeout. WS-15, WS-45, WS-48, WS-52. | Sau khi phát lại E1, chỉ có một thay đổi và mỗi người nhận chỉ có một thông báo theo AC-24, AC-44 không? |
| P07 | Memento, phân nhánh, đồng ý và thu hồi | Theo dõi checkpoint, nguồn công khai và quyền ghi của replay. WS-20, WS-22, WS-54. | Khi rút quyền trong lúc xử lý, tôi phân biệt được dữ liệu cần xóa với lịch sử dự án cần giữ theo AC-29, AC-31 không? |
| P08 | Denormalization, Fact và Dimension, Star Schema | Chọn mức chi tiết của dữ liệu phân tích, tránh đếm lặp. Đối chiếu Strategy và căn cứ đánh giá. WS-19, WS-23, WS-47, WS-57. | Tôi chứng minh được rằng làm lại không tính là bài mới và hai kỳ chỉ khác Practice cho cùng kết luận theo AC-32, AC-59 không? |
| P09 | Cloud, CD, quan sát hệ thống, sao lưu và quay lui | Kiểm tra cùng một bản dựng ở môi trường sạch, diễn tập phục hồi, tính chi phí và đánh giá giới hạn triển khai. | Tôi có thể phục hồi đúng phiên bản, truy lại giao dịch lỗi mà không xem mã nộp và giữ nguyên các quyền đã thu hồi không? |

## Tài liệu đi cùng từng chặng

- **P01–P03** · [Bộ sơ đồ kiến trúc](../architecture/architecture-views.md), [quy ước phát triển](../development/coding-conventions.md), [hợp đồng OpenAPI](../api/openapi.yaml) và [kế hoạch kiểm thử](../testing/test-plan.md).
- **P04–P06** · [Thiết kế dữ liệu](../database/database-design.md), [quyền của AI](../ai/multi-agent-architecture.md) và [vòng đời phiên](../scenarios/simulation-flow.md).
- **P07–P09** · [Chuẩn hóa và mô hình phân tích](../database/data-modeling.md), [đánh giá theo bằng chứng](../scenarios/evaluation-rubric.md), [Cloud và DevOps](../deployment/cloud-devops.md).

## Cách bắt đầu

Ở P01, đọc BE-101 trong [kỳ mẫu](../scenarios/internship.md), mở sơ đồ C4 cấp 2 rồi lần theo sequence nộp bài. Đánh dấu chỗ giao dịch kết thúc trước khi gọi AI. Đối chiếu với hợp đồng HTTP 202, trạng thái IN_REVIEW và hành vi khi tải lại. Sau đó mới chốt wireframe và cấu trúc module cho D02.

Sau mỗi Pxx, ghi vào [nhật ký quyết định](../reports/lessons-learned.md) điều đã hiểu, căn cứ đã quan sát và điều cần xem lại. Thời lượng học nằm trong ước lượng từng mốc và cần điều chỉnh theo tiến độ thực tế.
