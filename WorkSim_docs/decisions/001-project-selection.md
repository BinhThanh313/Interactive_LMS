# 001 · Lựa chọn giữa VinInsight và WorkSim

> **Ghi chú phiên bản.** Giữ nguyên bối cảnh quyết định ban đầu. [ADR 007](007-first-release.md) cập nhật phạm vi và lịch phát hành v0.3.

**Ngày 21/12/2026 · Đã chọn WorkSim cho MVP 14 ngày**

## Bối cảnh

Một người phát triển, ưu tiên sản phẩm AI dùng được, kỹ thuật đủ sâu và có thể kiểm thử từng thành phần. Kế hoạch dựa trên giả định 4–5 giờ/ngày. Chưa xác nhận quyền truy cập dữ liệu doanh nghiệp hoặc lịch tham gia của người thử.

Phương án ban đầu, [VinInsight](../research/vininsight/VinInsight-Research.md), giúp chuyên viên phân tích nghiệp vụ (BA) nhận ra hai P&L có thể dùng chung phần nào trong một quy trình. [WorkSim](../research/worksim/01-problem.md) giúp sinh viên xử lý một yêu cầu backend thiếu thông tin và học từ lần sửa bài.

## So sánh theo bốn tiêu chí đã đặt ra

| Tiêu chí | VinInsight | WorkSim |
|---|---|---|
| AI, người dùng và khó khăn cụ thể | AI phỏng vấn nhân viên, tìm điểm chung và đối chiếu phần mềm. Cần BA và chủ hệ thống xác nhận đề xuất có dùng lại được. | AI đóng vai BA và người review. Có thể quan sát sinh viên đặt câu hỏi, viết test và sửa lỗi trên một ticket mẫu. |
| Chiều sâu kỹ thuật | Tìm kiếm ngữ nghĩa, phân quyền liên đơn vị, nhóm vấn đề và tránh tính trùng lợi ích. | Quản lý trạng thái, giới hạn thông tin theo vai, xử lý sự kiện lặp, đánh giá dựa trên bằng chứng. |
| MVP trong 14 ngày | Có thể demo trên dữ liệu giả. Khó chứng minh tiết kiệm thời gian khi chưa có hồ sơ thật và cách làm hiện tại để đối chiếu. | Một ticket có thể chạy hết vòng hỏi, nộp, review và sửa. Rủi ro là kịch bản thiếu chân thực hoặc AI tự tiết lộ đáp án. |
| Clean Code, SOLID và mẫu thiết kế | Có thể tách thuật toán so khớp, cách tính tác động và nguồn danh mục phần mềm. | Tách quy tắc mô phỏng khỏi LLM. Dùng Adapter cho mô hình, Repository cho phiên và Strategy khi có nhiều cách chấm. |

## Yếu tố quyết định

Cả hai có đủ chiều sâu kỹ thuật. Khác biệt lớn nhất là khả năng thu thập bằng chứng trong hai tuần. Thử nghiệm gốc của VinInsight đề xuất 20 hồ sơ thuộc hai P&L và hai BA. Dữ liệu giả giúp kiểm tra chức năng nhưng chưa chứng minh được lợi ích trong vận hành. Với WorkSim, người làm dự án có thể tự chuẩn bị bài tập có đáp án kiểm chứng được, rồi mời sinh viên thử và nhờ lập trình viên phản biện.

## Đánh đổi và điều kiện xem xét lại

- Chấp nhận thu hẹp trải nghiệm còn một nghiệp vụ. Kết quả không đại diện cho toàn bộ năng lực nghề nghiệp.
- [Các sản phẩm khác trên thị trường](../research/worksim/02-market.md) đã mô phỏng team AI. Giả thuyết khác biệt là khả năng truy vết từ câu hỏi bị bỏ sót tới lỗi và lần sửa.
- Nếu người thử đã làm tốt bằng checklist, ưu tiên cải thiện bài tập và cân nhắc bỏ hội thoại AI ở bước đó.
- Xem xét lại VinInsight khi có BA đầu mối, hai đơn vị đồng ý tham gia và bộ hồ sơ được phép sử dụng. Nếu cần đổi hướng, ghi quyết định mới để giữ lịch sử cân nhắc.
