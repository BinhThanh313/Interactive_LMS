# WorkSim · Đặc tả sản phẩm v0.3 và định hướng v1.0

[PRD phát hành](PRD.md) · [Ca sử dụng](full-use-cases.md) · [Backlog](../planning/product-backlog.md)

## 1. Trải nghiệm cá nhân v0.3

Một người thật có thể học trước khi vào công ty, nhận kỳ thực tập và trở lại luyện tập sau đánh giá. Mục tiêu là đưa ra quyết định có căn cứ trong dự án và vận dụng trên một bài mới. Tài khoản là ranh giới sở hữu. Hai chế độ dùng cùng danh tính, tách ngữ cảnh và các loại kết quả. Xem [khung đánh giá](../scenarios/evaluation-rubric.md).

## 2. Ranh giới với v1.0

| Năng lực | v0.3 | Mở rộng v1.0 |
|---|---|---|
| Chọn môi trường | NovaTech, Hotel Booking, Backend Intern, lịch và mức hỗ trợ | WS-24 · Thư viện nhiều công ty, vai trò, dự án và mức độ |
| Kịch bản | Nhóm phát triển quản lý gói đã kiểm tra | WS-25 · Soạn, duyệt và phát hành đề theo quyền |
| Giao tiếp | Một người học với các đồng nghiệp AI | WS-26 · Nhiều người thật, bàn giao theo vai và lưu tác giả |
| Tổ chức | Dữ liệu riêng của một người | WS-27 · Lớp, nhóm, thành viên và phân công trong tổ chức |
| Mentor | Một AI kiêm Supervisor với hai ngữ cảnh | WS-28 · Mentor thật chú thích phần báo cáo được chia sẻ |

## 3. Quyền của người thật về sau

Một người có thể giữ vai khác nhau ở từng lớp. Kiểm tra quyền theo tổ chức, nhóm, đối tượng, thời điểm và hành động. Người quản lý lớp không mặc nhiên xem hội thoại. Chuyển vai không cấp quyền đọc ngược. Lịch sử cá nhân v0.3 mặc định riêng tư sau nâng cấp.

## 4. Tiêu chí mở rộng

Thử một nhóm hai vai, một người biên soạn, một quản lý lớp và một mentor thật. Kiểm tra đọc chéo giữa hai nhóm, thu hồi khi đang xử lý, thay đổi đề sau khi giao và một bàn giao có hai lượt sửa đồng thời. Giữ báo cáo theo từng cá nhân và phân biệt nhận xét của mentor với kết luận gốc.

## 5. Chính sách xuyên phiên bản

- **Dấu vết.** Mỗi nhận xét có phiên bản bài, nguồn và vai tạo. Hiển thị “chưa đủ bằng chứng” khi không thể xác minh. Lỗi dịch vụ có luồng thử lại riêng.
- **Công bằng.** Hành vi hỏi, tính đúng, kiểm thử và giải thích tách biệt. Không lấy tốc độ, số tin nhắn hoặc số lần thử làm điểm năng lực.
- **Phiên bản.** Đề đã phát hành bất biến. Thay đổi yêu cầu tạo task hoặc bản đề mới, giữ căn cứ cũ để so sánh.
- **Dữ liệu.** Mặc định dùng dự án giả lập. Tách lịch sử cần cho phiên, hồ sơ ghi nhớ tự nguyện và dữ liệu được chia sẻ. Khi thu hồi quyền, chặn lượt đọc mới và dừng tác vụ liên quan chưa hoàn tất. Giải thích rõ phạm vi xóa.
- **Khả năng tiếp cận.** Hành trình chính dùng được bằng bàn phím. Cung cấp văn bản thay thế khi có nội dung âm thanh. Diễn đạt lỗi cụ thể, giữ dữ liệu đã lưu.
- **Giới hạn.** Không dùng một phiên để chứng nhận nghề nghiệp hoặc tự động quyết định tuyển dụng. Không lấy dữ liệu doanh nghiệp thật làm mặc định.

## 6. Đo lường và quyết định đầu tư

| Quyết định | Cách đo | Hành động nếu kết quả chưa thuyết phục |
|---|---|---|
| Bài BE-101 có giá trị? | So nhóm checklist và WorkSim trên bài mới theo [kế hoạch khảo sát](../research/worksim/04-validation.md). Ghi điểm hỏi /3, test /2, giải thích /1, thời gian và sai lệch AI. | Thử đề khác nếu quá dễ. Giữ checklist nếu tương đương với ít công sức hơn. |
| Có nên mở rộng sprint? | Tỷ lệ phiên mở được task kế đúng điều kiện trên số phiên đủ điều kiện. Đếm sự kiện trùng và phiếu lỗi thiếu căn cứ. | Sửa điều phối trước khi thêm nhân vật. |
| Có nên cá nhân hóa? | So kết quả bài mới tương đương sau gợi ý với lộ trình cố định. Tách lượt làm lại cùng đề. | Cho chọn bài thủ công và xem lại nhãn kỹ năng. |
| Có nên nhân rộng lớp? | Quan sát mentor tự giao bài, tỷ lệ bàn giao được tiếp nhận, trường hợp nhầm tác giả hoặc lộ dữ liệu. | Dừng mở lớp mới nếu có vi phạm quyền hoặc mất dấu vết. |

Ghi số mẫu và dữ liệu thiếu bên cạnh tỷ lệ. Không tính tỷ lệ khi mẫu số bằng 0. Đây là kế hoạch đo, chưa có kết quả. [Điều kiện chuyển mốc](../architecture/evolution-strategy.md) tách kết quả học tập khỏi tiêu chí kỹ thuật.

## 7. Điều chưa chốt

Phạm vi chia sẻ theo tổ chức, quy mô lớp, gói thương mại và lịch v1.0 cần kết quả thử nghiệm. Xem [lộ trình](../product/product-roadmap.md).
