# WorkSim · Chỉ mục tài liệu

**v0.3 · Adaptive Workplace Simulation** là lần phát hành đầu tiên. Phạm vi đã chốt, chưa có bản dựng, dữ liệu thử người dùng hoặc kết quả nghiệm thu.

## Bắt đầu trong 15 phút

1. Đọc [danh mục 47 chức năng trong 10 nhóm](product/full-feature-list.md) và [PRD v0.3](requirements/PRD.md).
2. Theo chân một thực tập sinh tại [NovaTech trong 5 ngày](scenarios/internship.md). Xem [bảy vai AI](ai/multi-agent-architecture.md) và [cách đánh giá cuối kỳ](scenarios/evaluation-rubric.md).
3. Tra một WS trong [backlog](planning/product-backlog.md) để tìm giai đoạn, phụ thuộc, FR, UC, BR và AC. Bắt đầu từ [P01](planning/sprint-plan.md). Chỉ ghi nhận đạt khi có [bằng chứng](testing/test-report.md).

## Học kỹ thuật khi xây dựng WorkSim

Bắt đầu với [lộ trình học P01–P09](learning/knowledge-roadmap.md). Mỗi giai đoạn gắn kiến thức với quyết định cần kiểm tra khi triển khai. Đây là tài liệu cho người phát triển. Lộ trình cá nhân của thực tập sinh nằm ở WS-21.

## Sơ đồ tư duy WorkSim

[Tổng quan v0.3](design/worksim-overview.png) · [Hành trình kỳ mẫu](design/worksim-mvp.png) · [Bản chỉnh sửa hai trang trên draw.io](design/worksim-mindmap.drawio) · [Markdown nhập vào XMind](design/worksim-xmind.md)

## Cách đọc theo phiên bản

[ADR 007](decisions/007-first-release.md) thay lịch phát hành cũ trong hồ sơ nghiên cứu và ADR 001–006. Tên tệp có chữ `mvp` được giữ để bảo toàn liên kết. BE-101 là mốc kiểm chứng kỹ thuật nội bộ. Bảng v1.0 và phần chưa xếp lịch nằm ngoài v0.3.

- [Ca sử dụng v0.3 và v1.0](requirements/full-use-cases.md)
- [Bộ máy kịch bản và chuỗi nhiệm vụ](scenarios/scenario-engine.md)
- [Mô hình dữ liệu toàn kỳ và hướng mở rộng](database/conceptual-erd.md)
- [Chiến lược nâng cấp và quay lui](architecture/evolution-strategy.md)
- [Đặc tả mở rộng v1.0](requirements/full-product-prd.md)
- [Kiến trúc đích v1.0](architecture/target-architecture.md)

PRD và BR chốt hành vi. AC xác định cách kiểm chứng. Khi phát hiện mâu thuẫn, cập nhật yêu cầu và ca kiểm thử cùng nhau trước khi thay đổi hợp đồng.

[README gốc](../README.md) · [Codex và quy tắc chung](../AGENTS.md) · [Antigravity](../GEMINI.md)

## Nghiên cứu

- [WorkSim · Hồ sơ nghiên cứu và lựa chọn đề tài](research/README.md)
- [VinInsight](research/vininsight/VinInsight-Research.md)
- [01 · Lập trình viên mới gặp khó ở đâu?](research/worksim/01-problem.md)
- [02 · Đối chiếu thị trường và giả thuyết khác biệt](research/worksim/02-market.md)
- [03 · Một phiên thực tập Backend](research/worksim/03-scenario.md)
- [04 · Kiểm chứng nhu cầu và giá trị của AI](research/worksim/04-validation.md)

## Lựa chọn và ADR

- [001 · Lựa chọn giữa VinInsight và WorkSim](decisions/001-project-selection.md)
- [ADR 002 · Một backend chia module](decisions/002-modular-monolith.md)
- [ADR 003 · Cách ly quy tắc khỏi hạ tầng](decisions/003-clean-architecture.md)
- [ADR 004 · Tách hợp đồng AI khỏi SDK](decisions/004-llm-provider-abstraction.md)
- [ADR 005 · Điều phối theo kịch bản có phiên bản](decisions/005-scenario-driven-simulation.md)
- [ADR 006 · Đánh giá theo từng bằng chứng](decisions/006-evidence-based-evaluation.md)

## Sản phẩm

- [WorkSim · Danh mục chức năng chính thức v0.3](product/full-feature-list.md)
- [WorkSim · Tổng quan sản phẩm](product/product-overview.md)
- [WorkSim · Lộ trình phát triển sản phẩm](product/product-roadmap.md)
- [WorkSim · Tầm nhìn sản phẩm](product/product-vision.md)

## Yêu cầu v0.3

- [WorkSim · Yêu cầu sản phẩm](requirements/PRD.md)
- [WorkSim · Tiêu chí nghiệm thu v0.3](requirements/acceptance-criteria.md)
- [WorkSim · Quy tắc nghiệp vụ](requirements/business-rules.md)
- [WorkSim · Mốc kiểm chứng BE-101](requirements/mvp-scope.md)
- [WorkSim · Ca sử dụng riêng của BE-101](requirements/use-cases.md)

## Kịch bản

- [Đánh giá theo bằng chứng](scenarios/evaluation-rubric.md)
- [BE-101 · Kịch bản thực tập Backend](scenarios/scenario-design.md)
- [Vòng đời phiên và tác vụ AI](scenarios/simulation-flow.md)

## Kiến trúc

- [10 Design Patterns và điều kiện áp dụng](architecture/design-patterns.md)
- [C4, thành phần, lớp, sequence và chỉ mục sơ đồ](architecture/architecture-views.md)
- [Kiến trúc WorkSim v0.3](architecture/system-architecture.md)

## Hệ thống AI

- [Thiết kế hành vi bảy vai AI](ai/agent-design.md)
- [Điều phối Agent, bộ nhớ và kiểm tra đầu ra](ai/agent-workflow.md)

## Dữ liệu

- [Chuẩn hóa, Denormalization và Star Schema](database/data-modeling.md)
- [Lưu trữ và nhất quán dữ liệu](database/database-design.md)

## Giao tiếp HTTP

- [OpenAPI 3.0.3 của WorkSim v0.3](api/openapi.yaml)
- [Hợp đồng API dự kiến · v0.3](api/api-specification.md)

## Giao diện

- [Bố cục và hành trình người học](design/user-flow.md)

## Phát triển

- [Làm việc với Codex và Antigravity](development/agent-workflow.md)
- [Clean Code, SOLID và quy ước review](development/coding-conventions.md)

## Kế hoạch

- [Triển khai v0.3 · P01–P09](planning/sprint-plan.md)

## Kiểm thử

- [Kế hoạch kiểm thử WorkSim v0.3](testing/test-plan.md)
- [Biên bản kiểm thử WorkSim](testing/test-report.md)

## Môi trường

- [Cloud, CI/CD và phục hồi](deployment/cloud-devops.md)
- [Hướng dẫn dựng môi trường demo đề xuất](deployment/deployment-guide.md)

## Báo cáo

- [Kịch bản trình bày toàn kỳ và BE-101](reports/demo-script.md)
- [Nhật ký quyết định theo mốc v0.3](reports/lessons-learned.md)
- [Phiếu kiểm chứng người dùng](reports/user-feedback.md)
