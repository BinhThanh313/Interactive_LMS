# Bộ máy kịch bản · Từ BE-101 đến chuỗi nhiệm vụ

[Bài thực tập mẫu](scenario-design.md) · [Trạng thái v0.3](simulation-flow.md) · [Rubric](evaluation-rubric.md)

## 1. Vai trò của cấu hình

Một bản đề chứa nội dung công khai, luật riêng, mô tả vai, điều kiện hoàn thành và dữ liệu kiểm chứng. Cấu hình chỉ biểu diễn dữ liệu. Backend ánh xạ mã luật sang hàm đã biết. Không thực thi biểu thức tùy ý, lời nhắc hoặc Java trong cấu hình.

Ví dụ dưới đây là bản thiết kế để lập trình bộ nạp sau này. Trường public_ticket_ref chỉ tới đoạn công khai của BR-04. Không gửi cả khối YAML cho người học.

```yaml
code: BE-101
version: 1
public_ticket_ref: BR-04
policy: refund_minutes_v1
roles: [pm_template, ba, tech_lead]
rules:
  - {id: R1, priority: 1, condition: ineligible, result: -1}
  - {id: R2, priority: 2, condition: at_least_1440, result: 100}
  - {id: R3, priority: 3, condition: remaining_positive, result: 50}
required_cases: [T1, T2, T3, T4, T5]
rubric_ref: BR-11
transitions_ref: BR-03
```

R1 loại mọi trạng thái khác CONFIRMED hoặc phút không dương. Sau R1, R2 xử lý từ 1.440 phút trở lên. R3 xử lý phần dương còn lại. [T1–T7](../requirements/acceptance-criteria.md) là dữ liệu chuẩn. So từng kết quả khi xuất bản. T6, T7 tăng độ phủ cho người kiểm thử, không bắt buộc người học nộp.

## 2. Từ sự kiện đến hành động

| Sự kiện | Điều kiện | Tác động | Khi phát lại |
|---|---|---|---|
| session.created | Phiên mới và mẫu hợp lệ | Gắn bản đề, phát ticket theo vai. BE-101 dùng mẫu PM | Trả lại cùng phiên |
| question.saved | Đang làm hoặc sửa | Hỏi BA theo chủ đề được cấp | Không thêm tin nhắn |
| submission.saved | Bản hợp lệ đã lưu | Chuyển IN_REVIEW, tạo một lượt review | Trả mã tác vụ cũ |
| review.validated | Trích dẫn đúng bản, đủ câu hỏi | Chuyển AWAITING_DEFENSE | Không sinh câu hỏi thứ hai |
| defense.assessed | Đúng lượt và đúng quyền | Áp dụng BR-11, lưu lý do | Không đánh giá hai lần |
| task.completed | Đã lưu báo cáo | Phiên task chỉ đọc. Trong kỳ có thể mở việc kế | Mỗi điều kiện chỉ kích hoạt một lần |

Nếu thao tác là lần thử lại sau lỗi AI, giữ mã lệnh, tăng attempt và loại phản hồi cũ. Khi nhận cùng mã nhưng nội dung khác, từ chối theo BR-08.

## 3. Ví dụ v0.3 · Chính sách mới

Sau khi BE-101 hoàn thành, Customer nêu nhu cầu. Sau phân tích tác động và quyết định duyệt của PM, Tech Lead phân công BE-102 chỉ dành cho loại phòng khuyến mại. Còn từ 1.440 phút và đủ điều kiện thì mức hoàn là 80. Còn 1–1.439 phút thì hoàn 30. Đơn không hợp lệ vẫn là -1. Đây là chính sách giả lập riêng cho BE-102.

```yaml
code: sprint_refund
version: 1
tasks:
  - {id: BE-101, policy: refund_minutes_v1, requires: []}
  - {id: BE-102, policy: promo_minutes_v1, requires: [BE-101]}
triggers:
  - {id: unlock_promo, event: change.approved, source: BE-101, target: BE-102}
```

Đề BE-102 cần gói chính sách và test độc lập trước khi có thể phát hành. Kiểm tra CONFIRMED ở 1.440 phút trả 80 cho BE-102 và 100 cho BE-101. Báo cáo BE-101 không đổi. Trong E2, mã mẫu của BE-104 áp nhầm chính sách phòng thường. Tester chỉ ghi sai lệch của mã mẫu, không gán lỗi đó cho bài người học.

## 4. Kiểm tra bộ nạp và phát hành

1. Kiểm tra schema, mã duy nhất, luật được đăng ký, vai hợp lệ, nguồn của rubric và ví dụ chuẩn đều tồn tại.
2. Kiểm tra đồ thị nhiệm vụ có điểm bắt đầu, không chu trình, không tham chiếu task lạ. Từ chối trigger mở việc khi chưa đủ phụ thuộc.
3. Xem trước giao diện từng vai. Đối chiếu không để lộ trường riêng, test ẩn hoặc thông tin nhóm khác.
4. Chạy nhánh đúng ngay, sai phải sửa, giải thích chưa rõ, AI timeout và phát lại sự kiện. Phiên cũ luôn giữ luật cũ.
5. Người có quyền duyệt phát hành bản mới. Nếu phát hiện lỗi, ngừng cho tạo phiên từ bản đó và giữ dữ liệu lịch sử để xử lý minh bạch.

## 5. Thử lại và làm việc nhóm

Trong Practice chỉ cho phân nhánh từ checkpoint ổn định, không có tác vụ đang chạy. Nhánh nhận mã riêng, ảnh chụp dữ liệu công khai được phép tại mốc và quyền cá nhân tương ứng. Không sao chép quyền chia sẻ. Ở v1.0 việc mở nhánh từ dữ liệu nhóm cần quyết định riêng về quyền của mọi người liên quan. Mặc định chỉ cho thử lại phiên cá nhân.

## 6. Kế hoạch thực thi sự kiện

[NT-HOTEL@1](internship.md) là mẫu toàn kỳ. YAML phía trên chỉ minh họa một đoạn. Mỗi trigger cần phiên bản quy tắc, sự kiện nguồn, điều kiện trạng thái, tập hiệu ứng cho phép và khóa duy nhất theo kỳ, mã trigger, ID nguyên nhân. Khi duyệt E1 phải đồng thời kiểm tra BE-101 đã hoàn thành. Trước khi ghi, khóa kỳ và task theo thứ tự ổn định, kiểm tra revision và trạng thái, ghi sự kiện, hiệu ứng và thông báo cần phát trong cùng giao dịch. Nếu có sự kiện cũ, trả lại tham chiếu đã lưu. Không dùng phản hồi tự do của mô hình để tạo chính sách hoặc chỉnh đồng hồ.

Kiểm tra bộ nạp từ chối vòng phụ thuộc, tác động thiếu quyền, đề thiếu kiểm thử, vượt khoảng lịch hoặc sai số task và tình huống. Khóa phiên bản đề khi mở kỳ. Không đưa cấu hình riêng vào gói tải xuống.
