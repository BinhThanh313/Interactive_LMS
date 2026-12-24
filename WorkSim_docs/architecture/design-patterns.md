# WorkSim v0.3 · 10 Design Patterns

[Kiến trúc](system-architecture.md) · [Clean Code và SOLID](../development/coding-conventions.md) · [Lộ trình học](../learning/knowledge-roadmap.md)

Bảng này ghi quyết định thiết kế dự kiến cho người xây dựng WorkSim. **Dự kiến** là lựa chọn ban đầu. **Có điều kiện** nghĩa là chỉ triển khai khi xuất hiện nhu cầu trong cột cuối. Pxx là mốc xem xét. Việc sử dụng đủ mười mẫu không phải tiêu chí phát hành.

| STT | Mẫu GoF | Nhóm | Mốc và phạm vi | Quyết định áp dụng |
|---|---|---|---|---|
| 01 | Factory Method | Khởi tạo | P05 · AI · WS-38 | Có điều kiện. Chỉ cho lớp tạo chuyên biệt quyết định loại đối tượng khi quy trình chung cần các bước khởi tạo khác nhau. Nếu chỉ khác cấu hình vai, dùng một hàm lắp ghép. |
| 02 | Builder | Khởi tạo | P05 · AI · WS-38, WS-53 | Dự kiến. Lắp ngữ cảnh bất biến từng bước sau kiểm quyền, theo mục đích, chế độ, nguồn và giới hạn của lượt. Không tái sử dụng dữ liệu giữa hai lượt. |
| 03 | Adapter | Cấu trúc | P03–P04 · AI, Workspace · WS-04, WS-17 | Dự kiến. Chuyển giao diện nhà cung cấp thành hợp đồng của ứng dụng. Giữ SDK và định dạng lỗi riêng bên ngoài domain. |
| 04 | Decorator | Cấu trúc | P05 · AI · WS-38 | Có điều kiện. Bọc cổng gọi mô hình khi nhiều adapter cần cùng cách đo độ trễ, token và lỗi. Giữ nguyên kết quả, quyền và số lần gọi. |
| 05 | Facade | Cấu trúc | P05 · AI · WS-38 | Dự kiến. Cung cấp một điểm vào cho điều phối vai. Giữ quyền quyết định trạng thái ở module nghiệp vụ. |
| 06 | Strategy | Hành vi | P03, P08 · Evaluation · WS-08, WS-47 | Dự kiến. Chọn chính sách đánh giá theo loại bằng chứng và phiên bản rubric đã khóa. Backend tổng hợp kết luận theo BR-11 và BR-24. |
| 07 | State | Hành vi | P03, P06 · Simulation, Internship · WS-10, WS-13 | Có điều kiện. Giữ bảng chuyển BR-03 khi quy tắc còn gọn. Chỉ tách đối tượng trạng thái khi hành vi từng trạng thái tăng và bị lặp ở nhiều chỗ. |
| 08 | Observer | Hành vi | P06 · Internship, Conversation · WS-15, WS-45 | Dự kiến. Các bên theo dõi phản ứng sau khi giao dịch hoàn tất. Kiểm quyền người nhận và chống xử lý trùng cho từng bên. |
| 09 | Command | Hành vi | P03 · Submission · WS-07, WS-09 | Dự kiến. Đóng gói ý định ghi cùng định danh thao tác và phiên bản mong đợi. Ca sử dụng kiểm quyền và xử lý gửi lặp theo BR-08. |
| 10 | Memento | Hành vi | P07 · Practice · WS-22 | Dự kiến. Lưu ảnh chụp công khai đã lọc tại mốc ổn định. Khôi phục vào nhánh riêng, không ghi đè phiên gốc hay khôi phục quyền đã rút. |

## Ranh giới khi triển khai

- Repository quản lý đọc và ghi theo chủ sở hữu. Transactional outbox giữ sự kiện cùng giao dịch với thay đổi. Cả hai là kỹ thuật hỗ trợ ngoài danh sách GoF ở trên.
- Bảng trạng thái và hàm khởi tạo đơn giản vẫn là lựa chọn ban đầu của [bộ máy kịch bản](../scenarios/scenario-engine.md). Một thay đổi trong vai AI không tự tạo thêm module hay lớp con.
- Nếu một mẫu làm tăng phụ thuộc mà chưa giải quyết được vấn đề cụ thể, giữ thiết kế đơn giản và ghi điều kiện xem lại trong quyết định kỹ thuật liên quan.
