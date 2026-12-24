# BE-101 · Ticket mở đầu kỳ thực tập Backend

[Toàn kỳ NovaTech](internship.md) · [Kiểm chứng độc lập](../requirements/mvp-scope.md)

**Bản kịch bản BE-101@1.** Người hướng dẫn đọc toàn bộ tài liệu. Ứng dụng chỉ đưa đoạn giao việc và ngữ cảnh công khai lên màn hình ban đầu. [Quy tắc BR-04 đến BR-06](../requirements/business-rules.md) quyết định nội dung chính sách.

## Phần công khai

NovaTech là công ty giả lập xây dựng sản phẩm đặt phòng. Bạn là thực tập sinh Backend. Minh (PM) gửi thông tin ticket, Linh (BA) giải thích chính sách, Huy (Tech Lead) phân công kỹ thuật trong kỳ và phản biện bài nộp. Cả ba tên đều hư cấu. Không dùng dữ liệu dự án thật. Thời lượng gợi ý 20–30 phút, không phạt người học quá giờ.

> BE-101 · Hủy đặt phòng. Khách muốn biết tỷ lệ hoàn tiền khi hủy. Hãy làm rõ chính sách với BA, nộp hàm Java nhận trạng thái đặt phòng và số phút nguyên còn lại trước giờ nhận phòng, kèm các ví dụ kiểm thử có kết quả kỳ vọng. Quy ước -1 nghĩa là không được hủy.

Hãy gửi một hàm và ít nhất một ví dụ gồm trạng thái, số phút, kết quả mong đợi. Tech Lead chỉ đọc tĩnh. Bạn có thể hỏi BA trước khi nộp, giải thích bài và sửa khi cần.

## Phần riêng cho người thiết kế

| Tình huống | Điều kiện kích hoạt | Phản ứng | Khi nào kết thúc |
|---|---|---|---|
| SC-01 · Làm rõ | Người học hỏi BA khi đang làm hoặc sửa | Trả đúng chủ đề theo phiên bản chính sách. Ghi hai ID tin nhắn và mã quy tắc. | Người học tiếp tục hỏi hoặc nộp |
| SC-03 · Review | Bản nộp được lưu lần đầu | Dẫn về một điều kiện trong bài. Đặt đúng một câu hỏi có thể trả lời từ bài. | Có review hợp lệ cùng phiên bản |
| SC-04 · Xử lý sai lệch | Sau phản biện, có mâu thuẫn kiểm chứng được | Nêu đầu vào phản ví dụ, kết quả theo code và yêu cầu tương ứng. | Nộp phiên bản khác hoặc tiếp tục phiên sau |
| SC-05 · Thay đổi chính sách | Sau BE-101 trong kỳ | PM phản hồi đề nghị, Tech Lead phân công khi được duyệt. Giữ nguyên lịch sử cũ. | Xem sự kiện E1 |

## Ba đường diễn tập

1. **Sai đúng tại ngưỡng.** Người học hỏi về trước đúng 24 giờ. BA xác nhận hoàn toàn bộ nếu booking hợp lệ. Bản v1 dùng `> 1440`, T1 lại kỳ vọng 100. Tech Lead hỏi hàm trả gì. Người học giải thích đúng ảnh hưởng nhưng vẫn phải sửa code. Bản v2 đổi thành `>= 1440` và giữ đủ T1–T5. Sau phản biện đạt, báo cáo dẫn tới cả hai phiên bản.
2. **Đúng ngay.** Người học không hỏi, nộp bài có đủ căn cứ. Tech Lead hỏi vì sao đơn đã hủy không được hoàn thêm dù còn 2.880 phút. Nếu giải thích đúng, hoàn thành v1. Báo cáo ghi riêng “chưa hỏi”.
3. **Chỉ thiếu giải thích.** Code và test đúng, câu trả lời “vì em thấy hợp lý” chưa nêu nhánh. Tech Lead đề nghị giải thích điều kiện và kết quả. Giữ nguyên bản nộp khi người học bổ sung lời giải thích.

## Thẩm định trước thí điểm

Đưa phần công khai cho hai sinh viên. Ghi câu hỏi đầu tiên mà không gợi ý trước. Mời một người từng giao task xác nhận dữ liệu nào đáng lẽ phải công khai. Nếu nhiều người cùng vướng cú pháp nhập test, sửa biểu mẫu trước khi thay đổi độ khó bài. Lưu kết quả ở [nhật ký phản hồi](../reports/user-feedback.md).
