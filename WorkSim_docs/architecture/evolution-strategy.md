# Chiến lược phát triển và quay lui

## 1. Từ lõi đến kỳ thực tập

Khởi tạo theo [thiết kế dữ liệu v0.3](../database/database-design.md). Bộ hồi quy độc lập dùng phiên BE-101, không cần giả lập cả kỳ ở mọi unit test. P04 bổ sung liên kết kỳ, sprint và phân công. Khi có dữ liệu thử cũ, giữ phiên độc lập, không suy ra nó đã hoàn thành một kỳ.

## 2. Sự kiện và Practice

Phát lại cùng sự kiện và kiểm tra số task, thông báo và lần gọi AI. Khi chặn nguồn GitHub, người học vẫn nộp tay. Nếu bộ điều phối gặp lỗi, ngừng mở việc mới, lưu đầu vào đã xác nhận và cho thử lại. Khi có sai phạm quyền, chặn truy xuất trước khi xử lý các yêu cầu đã xếp hàng.

Bật cơ chế đồng ý trước khi dùng hồ sơ liên phiên. Tắt gợi ý và replay độc lập với luồng nộp. Sau khi khôi phục dữ liệu phải áp dụng lại thu hồi và danh sách yêu cầu xóa trước khi mở truy cập.

## 3. Trước phát hành v0.3

Thử migration, cài mới và khôi phục vào database riêng. So tổng số chủ sở hữu, phiên, version, báo cáo và nguồn bằng chứng. Khi không tương thích, giữ chế độ chỉ đọc và phục hồi bản sao đã kiểm tra. Chỉ xác nhận phát hành theo [test plan](../testing/test-plan.md).

## 4. v0.3 → v1.0 · Nhiều vai và lớp

**Thứ tự.** Tạo thư viện đề phiên bản, quyền soạn và duyệt, nhóm và vai. Chạy thử một lớp, hai nhóm, hai vai BA và Developer. Mở chia sẻ báo cáo sau khi kiểm chứng bảng quyền.

| Thao tác | Người học | Đồng đội | Quản lý lớp | Mentor |
|---|---|---|---|---|
| Mở chat cá nhân | Chính chủ | Không | Không | Không |
| Đọc bàn giao nhóm | Khi đúng vai | Khi là người nhận | Không mặc định | Khi được giao vai nhận |
| Xem tiến độ lớp | Phần của mình | Không | Lớp phụ trách | Khi được cấp quyền lớp |
| Chú thích báo cáo | Xem phản hồi của mình | Không | Không mặc định | Đúng phần được chia sẻ và còn hạn |

**Điều kiện mở rộng.** Từ chối truy cập khác nhóm, đổi vai giữa lượt và thu hồi khi đang tạo nhận xét đều đúng. Mọi bàn giao có tác giả. Mentor tự tổ chức được phiên. Dừng mở lớp nếu có lộ dữ liệu.

**Quay lui.** Khóa chức năng tạo lớp và chia sẻ mới, ngăn tiếp tục đọc phạm vi có sự cố. Giữ phiên cá nhân độc lập. Lưu dấu vết đã ẩn dữ liệu để xác định ảnh hưởng và kiểm tra lại trước khi bật.

## 5. Quyết định cần lưu sau mỗi lần thử

Ghi phiên bản nguồn và đích, ID WS, commit, trạng thái trước/sau migration, kết quả test, dấu hiệu sử dụng thật, sự cố, người phụ trách và quyết định tiếp tục, chỉnh sửa hoặc hoãn. Cập nhật ADR liên quan khi thay đổi quyết định kiến trúc. Không xóa cấu trúc cũ trong cùng lần phát hành khi vẫn cần quay lui.
