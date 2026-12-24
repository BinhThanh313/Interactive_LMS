# WorkSim · Hồ sơ nghiên cứu và lựa chọn đề tài

**Bối cảnh lịch sử.** Ngày 21/12/2026, dự án chọn WorkSim cho thử nghiệm cá nhân 14 ngày. Giữ nguyên nghiên cứu VinInsight để đối chiếu. [ADR 007](../decisions/007-first-release.md) thay kế hoạch ban đầu bằng một kỳ thực tập v0.3.

Câu hỏi trung tâm của bản thử nghiệm là liệu sinh viên có thể phát hiện yêu cầu chưa rõ, hỏi đúng người và chuyển câu trả lời thành một trường hợp kiểm thử hay không.

## Thứ tự đọc

| Tài liệu | Câu hỏi cần trả lời |
|---|---|
| [Quyết định chọn đề tài](../decisions/001-project-selection.md) | Vì sao chọn WorkSim khi đã đầu tư nghiên cứu VinInsight? |
| [Nghiên cứu VinInsight](vininsight/VinInsight-Research.md) | Phương án đầu tiên giải quyết nhu cầu nào của VSF và các P&L? |
| [Người dùng và vấn đề](worksim/01-problem.md) | Có bằng chứng nào về khó khăn của lập trình viên mới? |
| [Đối chiếu thị trường](worksim/02-market.md) | Sản phẩm nào đã mô phỏng đồng nghiệp AI và review code? |
| [Quy trình và kịch bản](worksim/03-scenario.md) | Một phiên thực tập mẫu diễn ra thế nào? |
| [Kế hoạch kiểm chứng](worksim/04-validation.md) | Phỏng vấn ai, đo điều gì và khi nào cần đổi hướng? |
| [Phạm vi BE-101](../requirements/mvp-scope.md) | Kiểm chứng vòng xử lý một ticket thế nào trước khi mở rộng? |

## Trạng thái bằng chứng

- Đã hoàn thành nghiên cứu nguồn công khai và so sánh hai phương án. Mỗi nhận định về sản phẩm có liên kết tới nguồn ngay trong tài liệu tương ứng.
- Đã thiết kế kịch bản và tiêu chí đánh giá. Các quy tắc đặt phòng là dữ liệu giả lập.
- Chưa có kết quả phỏng vấn, thử nghiệm người dùng hoặc xác nhận quy trình tại VSF. Khi có dữ liệu, lưu kết quả ẩn danh riêng, kèm ngày, cỡ mẫu và các trường hợp trái với giả thuyết.

Việc cần làm đầu tiên là đưa cùng một phiếu giao việc cho hai sinh viên thử đọc và một lập trình viên nhận xét trước khi viết prompt cho AI.
