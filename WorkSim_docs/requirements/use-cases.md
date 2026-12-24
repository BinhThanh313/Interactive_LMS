# WorkSim · Ca sử dụng chi tiết cho BE-101

**v0.3 · UC-01–14** · [PRD](PRD.md) · [Quy tắc](business-rules.md) · [Nghiệm thu](acceptance-criteria.md)

## Ranh giới hệ thống

Người học là tác nhân chính. Nhà cung cấp mô hình ngôn ngữ là dịch vụ bên ngoài hỗ trợ hội thoại và review. PM, BA, Tech Lead và bộ điều phối là thành phần bên trong WorkSim. Đây là đường chạy độc lập để kiểm tra BE-101. Trong kỳ, UC-03 được kích hoạt bởi phân công đã duyệt. Một task có đúng một phiên xử lý. Xem [luồng cả kỳ và Practice](full-use-cases.md).

Các ca từ UC-02 trở đi yêu cầu đã đăng nhập. Từ UC-04 đến UC-12 cần phiên thuộc người đang thao tác. Trường hợp không đủ quyền dừng trước khi truy vấn AI hoặc thay đổi dữ liệu.

## A. Nhận nhiệm vụ

### UC-01 · Đăng nhập và đăng xuất

- **Điểm bắt đầu.** Người học có tài khoản cá nhân hoặc demo riêng.
- **Luồng chính.** Nhập thông tin, hệ thống xác thực và mở danh sách phiên. Chọn đăng xuất để kết thúc quyền truy cập.
- **Ngoại lệ.** Thông tin sai hoặc đăng nhập hết hạn thì yêu cầu đăng nhập lại, giữ dữ liệu đã lưu.
- **Kết quả.** Tài khoản khác không xem được lịch sử của người vừa đăng xuất.

### UC-02 · Chọn bài thực tập

- **Điểm bắt đầu.** Mở trang danh sách.
- **Luồng chính.** Xem tên bài, vai trò Backend Intern, thời lượng dự kiến và đầu ra Java. Chọn bắt đầu mới hoặc mở lịch sử qua UC-13.
- **Ngoại lệ.** Không tải được danh sách thì hiển thị thử lại.
- **Kết quả.** Chọn xem thông tin chưa tạo phiên.

### UC-03 · Tạo phiên

- **Điểm bắt đầu.** Người học chọn bắt đầu mới với BE-101.
- **Luồng chính.** Hệ thống ghi chủ sở hữu, phiên bản kịch bản, mã phiên và ticket của PM trong cùng thao tác. Mở trang dự án.
- **Ngoại lệ.** Nhấn hai lần cùng thao tác trả về cùng phiên. Nếu lưu thất bại, không để lại phiên thiếu ticket.
- **Kết quả.** Phiên ở trạng thái ASSIGNED. Lần chủ động làm mới khác có mã riêng.

### UC-04 · Đọc bối cảnh dự án

- **Điểm bắt đầu.** Mở phiên mới hoặc chọn mục thông tin dự án.
- **Luồng chính.** Xem dự án đặt phòng giả lập, nhiệm vụ của người học, vai trò của BA và Tech Lead, giới hạn review tĩnh.
- **Ngoại lệ.** Nếu thiếu nội dung, cho tải lại đúng phiên bản kịch bản.
- **Kết quả.** Không thay đổi trạng thái hoặc công bố đáp án.

### UC-05 · Nhận ticket từ PM

- **Điểm bắt đầu.** Phiên ASSIGNED.
- **Luồng chính.** Đọc ticket theo BR-04 và chọn “Bắt đầu làm”. Hệ thống mở khu vực hỏi BA và soạn bài.
- **Ngoại lệ.** Tải lại không phát thêm ticket hoặc ghi đè tiến độ.
- **Kết quả.** Phiên chuyển sang IN_PROGRESS.

## B. Khai thác yêu cầu

### UC-06 · Gửi câu hỏi cho BA

- **Điểm bắt đầu.** Phiên IN_PROGRESS hoặc CHANGES_REQUESTED.
- **Luồng chính.** Người học đặt câu hỏi bằng tiếng Việt. Hệ thống lưu lượt hỏi, xác định chủ đề, cấp dữ liệu phù hợp cho BA và lưu câu trả lời.
- **Ngoại lệ.** Chặn câu trống. Khi hết thời gian chờ, giữ câu hỏi để thử lại theo BR-09.
- **Kết quả.** Hội thoại hiển thị đúng thứ tự. Việc hỏi không tự đổi trạng thái task.

### UC-07 · Làm rõ điều kiện nghiệp vụ

- **Điểm bắt đầu.** Trong UC-06, BA nhận câu hỏi về chính sách.
- **Luồng chính.** BA trả lời mọi ý liên quan, kể cả nhiều ý trong một lượt. Ghi quan hệ giữa câu hỏi, câu trả lời và mã quy tắc.
- **Ngoại lệ.** Nếu người học hỏi “Trường hợp đó thì sao?” mà thiếu ngữ cảnh, BA hỏi lại. Nếu hỏi phí ngân hàng ngoài phạm vi, BA ghi nhận chưa có quy định.
- **Kết quả.** Chỉ nội dung có căn cứ được tính là đã xác minh. Có thể hỏi tiếp hoặc nộp ngay.

## C. Nộp bài và phản biện

### UC-08 · Nộp phiên bản Java

- **Điểm bắt đầu.** IN_PROGRESS hoặc CHANGES_REQUESTED.
- **Luồng chính.** Nhập hàm Java và ít nhất một mô tả test có đầu vào, đầu ra mong đợi. Chọn nộp. Hệ thống lưu bản bất biến, cấp số phiên bản và tạo yêu cầu review.
- **Ngoại lệ.** Thiếu trường thì chỉ rõ lỗi. Nếu gửi trùng, trả bản đã lưu theo BR-08. Bài đã hoàn thành không nhận bản mới.
- **Kết quả.** Phiên IN_REVIEW. Giao diện cho biết đang xử lý phiên bản nào.

### UC-09 · Nhận review của Tech Lead

- **Điểm bắt đầu.** Có phiên bản đang chờ review.
- **Luồng chính.** Tech Lead đọc bản nộp và test, trích đoạn liên quan, chỉ ra một vấn đề hoặc điểm đúng rồi đặt câu hỏi gắn với lập luận của người học.
- **Ngoại lệ.** Nếu trích dẫn không tồn tại hoặc AI lỗi, hiển thị cần xem lại và cho thử lại trên phiên bản đó. Không tự kết luận người học sai.
- **Kết quả.** Một review hợp lệ đưa phiên sang AWAITING_DEFENSE.

### UC-10 · Giải thích quyết định kỹ thuật

- **Điểm bắt đầu.** Người học đang thấy câu hỏi của Tech Lead.
- **Luồng chính.** Người học dự đoán kết quả và giải thích. Backend lưu câu trả lời, đối chiếu nhận xét có căn cứ với tiêu chí BR-11, rồi chuyển sang cần sửa hoặc hoàn thành.
- **Ngoại lệ.** Nếu thiếu bằng chứng, hiển thị phần cần giải thích thêm. Lỗi phân tích giữ nguyên câu trả lời để thử lại.
- **Kết quả.** Trạng thái và lý do được lưu cùng bản nộp. Có thể hoàn thành ngay lần đầu.

### UC-11 · Chỉnh sửa và nộp lại

- **Điểm bắt đầu.** Phiên CHANGES_REQUESTED.
- **Luồng chính.** Xem vấn đề và bản trước, điều chỉnh code hoặc test, nộp qua UC-08 rồi tiếp tục UC-09 và UC-10.
- **Ngoại lệ.** Nội dung không thay đổi thì đề nghị chỉnh sửa. Nếu chỉ thiếu lời giải thích, bổ sung tại UC-10.
- **Kết quả.** Bản cũ và review cũ vẫn đọc được. Chỉ bản mới nhất quyết định kết quả.

## D. Kết quả và lịch sử

### UC-12 · Xem báo cáo

- **Điểm bắt đầu.** Phiên COMPLETED.
- **Luồng chính.** Mở kết quả theo R1–R3. Xem bằng chứng về hỏi BA, triển khai, test và phản biện. Nếu đã sửa, đối chiếu lần đầu với lần cuối.
- **Ngoại lệ.** Nếu chỉ có một bản, không dựng lịch sử sửa giả. Nếu chưa hoàn thành, hiển thị bước cần làm tiếp.
- **Kết quả.** Người học nhận một gợi ý luyện tập cụ thể. Mở lại báo cáo không tạo review mới.

### UC-13 · Xem lịch sử cá nhân

- **Điểm bắt đầu.** Mở mục lịch sử.
- **Luồng chính.** Xem các phiên của chính mình theo lần cập nhật mới nhất, gồm mã, bài, thời điểm và trạng thái. Chọn một phiên.
- **Ngoại lệ.** Lịch sử trống thì cung cấp lựa chọn bắt đầu mới.
- **Kết quả.** Điều hướng tới UC-14 hoặc UC-12.

### UC-14 · Tiếp tục phiên

- **Điểm bắt đầu.** Chọn phiên cũ hoặc tải lại trang.
- **Luồng chính.** Kiểm tra chủ sở hữu, đọc bước gần nhất, hội thoại và phiên bản đã lưu. Hiển thị hành động hợp lệ tiếp theo.
- **Ngoại lệ.** Nếu thao tác AI chưa hoàn tất, cho chờ hoặc thử lại sau khi lỗi. Không tự nộp lần nữa.
- **Kết quả.** Tiếp tục đúng bước. Phiên COMPLETED mở ở chế độ chỉ đọc. Nội dung chưa gửi chưa được cam kết khôi phục.
