# WorkSim · Quy tắc nghiệp vụ

**v0.3 · BR-01–12 cho phiên xử lý, BR-13–24 cho toàn kỳ** · [PRD](PRD.md) · [Ca sử dụng](use-cases.md) · [Nghiệm thu](acceptance-criteria.md)

## 1. Phiên và quyền truy cập

**BR-01 · Chủ sở hữu.** Mỗi phiên thuộc đúng một tài khoản đã xác thực. Backend xác định chủ sở hữu từ phiên đăng nhập và kiểm tra trên mọi thao tác, kể cả truy cập trực tiếp vào tin nhắn, bản nộp, review và báo cáo. Từ chối trước khi gọi AI. Đăng xuất không xóa tiến độ.

**BR-02 · Tính độc lập.** Mỗi lần bắt đầu mới có mã lệnh riêng. Tạo phiên, gắn phiên bản kịch bản và giao ticket đúng một lần cho mã lệnh đó. Không lấy hội thoại của phiên khác. Trong kỳ chỉ truyền sự kiện đã duyệt và tham chiếu theo BR-16, BR-19. Khi mở lại, đọc trạng thái đã lưu. Không hồi tố thay đổi chính sách cho phiên đang làm.

**BR-03 · Chuyển trạng thái.** Một phiên xử lý gắn với đúng một task. Trạng thái dưới đây thuộc task, độc lập với kỳ, sprint và tác vụ AI. Backend kiểm tra trạng thái hiện tại và số phiên bản trước khi ghi. Hành động ngoài bảng bị từ chối, giữ nguyên dữ liệu. Đọc và tải lại không gây chuyển trạng thái.

| Trạng thái hiện tại | Sự kiện và điều kiện | Trạng thái sau |
|---|---|---|
| Chưa có phiên | Khởi tạo và lưu ticket thành công | ASSIGNED |
| ASSIGNED | Người học chọn bắt đầu | IN_PROGRESS |
| IN_PROGRESS hoặc CHANGES_REQUESTED | Hỏi BA hoặc đọc phản hồi | Giữ nguyên |
| IN_PROGRESS hoặc CHANGES_REQUESTED | Lưu thành công bản nộp hợp lệ | IN_REVIEW |
| IN_REVIEW | Review đúng phiên bản, có bằng chứng và câu hỏi | AWAITING_DEFENSE |
| AWAITING_DEFENSE | Cần nói rõ hơn hoặc chỉ thiếu lời giải thích | AWAITING_DEFENSE |
| AWAITING_DEFENSE | Xác định điểm cần sửa trong code hoặc test | CHANGES_REQUESTED |
| AWAITING_DEFENSE | Đủ tiêu chí BR-11 | COMPLETED |
| COMPLETED | Mở báo cáo | COMPLETED, chỉ đọc |

## 2. Phần công khai và chính sách ẩn

**BR-04 · Ticket công khai.** Ở BE-101, PM gửi nguyên văn mẫu sau khi Tech Lead phân công trong kỳ hoặc khi người học tạo bài độc lập. Các phần còn lại của tài liệu dùng cho thiết kế và kiểm thử.

> BE-101 · Hủy đặt phòng. Khách muốn biết tỷ lệ hoàn tiền khi hủy. Hãy làm rõ chính sách với BA, nộp hàm Java nhận trạng thái đặt phòng và số phút nguyên còn lại trước giờ nhận phòng, kèm các ví dụ kiểm thử có kết quả kỳ vọng. Quy ước -1 nghĩa là không được hủy.

**BR-05 · Quyết định hoàn tiền.** Dữ liệu giả lập, đầu vào hợp lệ có trạng thái chuẩn và số phút nguyên. Xét theo thứ tự dưới đây, dừng ở điều kiện khớp đầu tiên. Không làm tròn thành số ngày.

| Quy tắc | Điều kiện | Kết quả |
|---|---|---|
| R1 | Trạng thái khác CONFIRMED hoặc số phút ≤ 0 | -1 |
| R2 | CONFIRMED và còn ít nhất 1.440 phút | 100 |
| R3 | CONFIRMED và còn từ 1 đến 1.439 phút | 50 |

Không suy diễn phí, thuế, đổi phòng, giao dịch thanh toán hay chính sách đặc biệt. Không yêu cầu người học viết API hoặc xử lý trạng thái null trong bài này.

**BR-06 · Giới hạn theo vai.** PM chỉ nhận nội dung công khai. Backend ánh xạ ý định hỏi sang các quy tắc liên quan trước khi sinh câu trả lời của BA. Cho phép hỏi nhiều ý và diễn đạt tương đương. Không trả đáp án mẫu, prompt hay bộ test ẩn khi người học yêu cầu. Câu hỏi mơ hồ cần hỏi lại. Câu ngoài phạm vi được ghi là chưa có chính sách. Mỗi câu trả lời có căn cứ lưu ID tin nhắn và quy tắc. Chỉ trả ra trình duyệt phần đã được phép hiển thị. Tech Lead nhận bản nộp cần đánh giá và quy tắc của chính phiên đó.

## 3. Bản nộp và xử lý sự cố

**BR-07 · Đầu vào.** Bắt buộc có văn bản Java không rỗng và ít nhất một ví dụ test đúng cấu trúc của phiên bản task. BE-101 yêu cầu trạng thái, số phút và giá trị kỳ vọng. Cho phép nộp dù chưa hỏi BA. Nội dung được coi là dữ liệu để đọc tĩnh. Không thực thi, không dùng đoạn code làm lệnh cho Agent. Nếu yêu cầu sửa, bản mới phải thay đổi code hoặc test sau khi bỏ khoảng trắng ở hai đầu.

**BR-08 · Phiên bản và gửi trùng.** Mỗi lần nộp hợp lệ tạo bản bất biến tăng dần từ v1. Cùng mã thao tác và nội dung trả lại kết quả đã lưu. Dùng lại mã với nội dung khác bị từ chối. Hai yêu cầu đồng thời chỉ tạo một phiên bản nếu cùng xuất phát từ một trạng thái được phép nộp. Chỉ lưu một review hợp lệ cho mỗi bản. Phản hồi đến muộn không được ghi đè phiên bản mới.

**BR-09 · AI lỗi.** Khi hết 30 giây, lỗi nhà cung cấp, sai cấu trúc hoặc sai tham chiếu, đánh dấu lượt cần thử lại. Giữ nguyên trạng thái nghiệp vụ và đầu vào đã lưu. Dùng cùng mã thao tác để thử lại, bỏ kết quả cũ về trễ. Không ghi nhận lỗi hệ thống thành lỗi người học. Ghi lý do kỹ thuật trong nhật ký, giao diện chỉ hiển thị thông báo phù hợp.

## 4. Review, phản biện và kết quả

**BR-10 · Nhận xét có căn cứ.** Review phải chỉ ra phiên bản, quy tắc, trích đoạn tồn tại và một câu hỏi liên quan. Với test bị thiếu, nêu rõ bộ test đã nộp và giá trị biên cần bổ sung. Nếu code chưa đủ để suy luận, yêu cầu làm rõ. Không khẳng định đã chạy code. Khi bài đúng, đặt câu hỏi về lý do xử lý trạng thái hoặc giá trị biên. Không tạo lỗi giả.

**BR-11 · Điều kiện chốt bài.** Backend đối chiếu các trường đánh giá có cấu trúc với quy tắc của kịch bản. LLM không được ghi trạng thái trực tiếp. Chỉ đánh giá bằng đọc tĩnh và lập luận, không chứng nhận chương trình chạy đúng. Mỗi task có chính sách, bộ test và câu hỏi theo phiên bản. Điều kiện riêng của từng task phải được xác nhận trước khi chốt, gồm bước Tester xác minh lại phiếu liên quan ở BE-104. Bảng dưới đây áp dụng riêng cho BE-101.

| Tiêu chí | Điều kiện hoàn thành |
|---|---|
| Triển khai | Có căn cứ cho thấy code xử lý cả R1, R2 và R3, không còn mâu thuẫn đã xác nhận. |
| Kiểm thử | Có ví dụ kỳ vọng đúng cho CONFIRMED tại 1.440, 1.439, 1 và 0 phút, cùng CANCELLED tại 2.880 phút. Không còn test sai. |
| Giải thích | Trả lời đúng câu hỏi review, chỉ ra kết quả hoặc nhánh xử lý và giải thích lý do theo quy tắc. |
| Hỏi BA | Ghi nhận riêng từng ý đã hỏi. Không đặt số lượt hỏi tối thiểu làm điều kiện hoàn thành. |

Sau phản biện, nếu có thiếu sót cụ thể trong code hoặc test, chuyển sang cần sửa và nêu rõ điều cần bổ sung. Nếu chỉ giải thích chưa rõ, cho trả lời lại trên cùng bản. Khi phản hồi AI sai cấu trúc hoặc trích nguồn không tồn tại, giữ nguyên bước và áp dụng BR-09. Nếu không còn thiếu sót, hoàn thành ngay, kể cả ở v1.

**BR-12 · Báo cáo.** Với từng quy tắc theo phiên bản (R1–R3 ở BE-101), lưu riêng trạng thái đã hỏi, nhận xét triển khai, test và bằng chứng. Dùng “chưa đủ bằng chứng” cho phần không xác minh được. Chỉ gắn nguồn tồn tại thuộc đúng phiên. Khi có nhiều phiên bản, trình bày ít nhất một thay đổi có căn cứ giữa bản đầu và cuối. Luôn có một gợi ý luyện tập. Không suy ra năng lực tuyển dụng hoặc điểm tổng hợp từ một ticket.

## 5. Kỳ thực tập và dự án

**BR-13 · Tài khoản.** Tên đăng nhập duy nhất sau chuẩn hóa. Truy cập theo chủ sở hữu cả khi dùng tài khoản demo. Bài đầu vào tùy chọn, chỉ gợi ý mức hỗ trợ. Mọi tham chiếu con phải thuộc đúng tài khoản, kỳ và phạm vi được phép.

**BR-14 · Khởi tạo.** Một kỳ thuộc một người thật. Chỉ cho chọn cấu hình đã phát hành cho NovaTech, Hotel Booking và Backend Intern. Đóng băng phiên bản đề, kho mẫu, lịch 3–7 ngày, 5–7 task và 3–5 tình huống có điều kiện. Hoàn thành checklist giới thiệu nhóm, quy tắc, tài liệu và kho mẫu một lần trước khi mở việc. Dashboard đọc từ trạng thái đã lưu.

**BR-15 · Giao việc.** PM chịu trách nhiệm mục tiêu và hạn. Tech Lead đề xuất phân công trong tập việc đã mở khóa theo ưu tiên và phụ thuộc. Backend xác nhận điều kiện và ghi một lần. Chọn mức hỗ trợ theo năng lực sau khi xét nhu cầu dự án. Không biến đề xuất Practice thành task. Kanban phản ánh trạng thái thật. Không cho kéo thẳng sang hoàn thành.

**BR-16 · Quyền theo vai.** Chỉ bộ điều phối cấp dữ liệu tối thiểu. Mỗi lượt khóa vai, mục đích, chế độ, ID nguồn và hạn. Vai AI chỉ đề xuất, backend đối chiếu lệnh đã cho phép. Không nhận chỉ thị trong bài nộp hoặc tài liệu làm lệnh hệ thống. Xem [ma trận quyền](../ai/multi-agent-architecture.md).

**BR-17 · Đồng hồ và sự kiện.** Giờ mô phỏng là thời lượng hoạt động do server ghi theo lịch đã khóa. Trong phiên hoạt động có nhịp xác nhận, tính cả lúc sang Practice, không nhân đôi khi mở nhiều tab. Dừng khi rời ứng dụng hoặc chờ xử lý bắt buộc bị lỗi, không truy thu khoảng mất kết nối. Đổi ngày có xác nhận, không tự đóng task. Đến hạn tạo nhắc việc duy nhất, không tự đánh trượt. Thời hạn AI 30 giây tính theo thời gian thực, độc lập đồng hồ này.

**BR-18 · Thay đổi và lỗi.** Customer gửi nhu cầu. BA làm rõ. Người học nêu tác động đến phạm vi và hạn. PM phản hồi theo nhánh đã duyệt. Chỉ backend được áp dụng quyết định hợp lệ, lưu lý do và kế hoạch mới. Tạo task hoặc phiên bản mới khi thay luật. Tester chỉ lập phiếu có nguồn và bước tái hiện, ghi rõ dữ liệu mô phỏng, chỉ đóng sau xác minh lại. Không gán lỗi hệ thống hoặc fixture cho người học.

**BR-19 · Workspace.** Kênh và biên bản chỉ cấp cho thành viên được phép. Tin riêng không tự đẩy lên nhóm, thông báo kiểm tra quyền cả lúc gửi và mở. Tài liệu và mã mẫu được đọc theo danh sách cho phép. GitHub chỉ đọc tệp văn bản người học chọn tại commit cố định sau xem trước và xác nhận quyền. Không ghi repo, lấy khóa, lấy cả lịch sử hay chạy mã. Nộp tay luôn khả dụng.

## 6. Luyện tập và đánh giá

**BR-20 · Hồ sơ.** Ghi nhớ liên phiên mặc định tắt. Đồng ý riêng theo nguồn và mục đích, có thể xem, rút và xóa. Thu hồi chặn ngay việc lấy dữ liệu và công bố lượt đang xử lý, loại nguồn khỏi gợi ý và tính lại hồ sơ. Không xóa lịch sử bắt buộc của kỳ chỉ vì bỏ bản sao hồ sơ. Phân biệt nguồn Simulation, Practice, replay và bài mới.

**BR-21 · Practice.** Cho vào trước, trong hoặc sau kỳ. Chuyển sang luyện chỉ mang kỹ năng và mô tả khó khăn đã lọc, có xác nhận. Dùng bài tương tự, không cung cấp đáp án nhiệm vụ. Chỉ phân nhánh từ checkpoint ổn định của chủ, sao chép trạng thái công khai được phép. Replay chỉ thay đổi nhánh riêng. Trở lại đúng phiên gốc, đồng hồ theo BR-17.

**BR-22 · Bằng chứng.** Ba nhóm gồm kỹ thuật, tác phong nghề nghiệp và giải quyết vấn đề. Gắn từng nhận xét với tác giả, phiên bản và nguồn. Trích đúng dòng nhưng sai lập luận vẫn không đạt điều kiện bằng chứng. Khi code chưa rõ, giữ câu hỏi ở AWAITING_DEFENSE, lưu bổ sung theo từng quy tắc, không tạo review thứ hai. Khi dữ liệu kỹ thuật không hợp lệ áp dụng BR-09. Không phạt việc xin trợ giúp.

**BR-23 · Hai trách nhiệm của Đức.** Trong Simulation, Supervisor chỉ xem bằng chứng công việc hợp lệ, biên bản được chia sẻ và tự đánh giá. Trong Practice, Mentor chỉ nhận dữ liệu luyện tập được cấp. Không chung lịch sử hội thoại, cache, bản tóm tắt hay bộ nhớ. Không dùng điểm đầu vào, bài luyện, replay hay từ chối ghi nhớ để quyết định đạt. Mentor người thật thuộc v1.0.

**BR-24 · Chốt kỳ.** PM tổng kết sprint. Supervisor chủ trì giữa kỳ và cuối kỳ, mời người học giải trình và trình bày quyết định của backend. Dùng [bảng quyết định](../scenarios/evaluation-rubric.md) theo phiên bản. Luật thiếu hoặc nguồn mâu thuẫn thì chờ bổ sung. Không ghi kết quả khi tác vụ lỗi. Lưu một kết quả cuối cùng cùng bằng chứng trong một giao dịch. Kết luận chỉ áp dụng cho kỳ mô phỏng, không phải chứng chỉ, điểm học phần hay quyết định tuyển dụng.
