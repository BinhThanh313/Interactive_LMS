# WorkSim · Ca sử dụng theo phạm vi

**v0.3** gồm UC-01–25 và UC-31–54. UC-26–30 dành cho v1.0. Thứ tự mã giữ nguyên để liên kết cũ còn hiệu lực. Dùng [backlog](../planning/product-backlog.md) tra phụ thuộc và mã nghiệm thu.

## Quy ước áp dụng

Xác nhận danh tính và quyền trên từng đối tượng, kiểm tra bước hiện tại, xử lý lệnh lặp cùng mã đúng một lần. Khi AI mất phản hồi, giữ đầu vào đã lưu và cho thử lại. Những thao tác thay đổi vai, phát hành, chia sẻ và thu hồi phải lưu được người thực hiện, thời điểm và phiên bản. Không dùng nội dung lời thoại làm căn cứ cấp quyền.

## v0.3 · Phiên xử lý một ticket

| Mã | Tình huống | Căn cứ |
|---|---|---|
| UC-01 | Đăng nhập và đăng xuất | FR-01 · AC-01, AC-02, AC-03 |
| UC-02 | Chọn bài thực tập | FR-01 · AC-01, AC-02, AC-03 |
| UC-03 | Tạo phiên | FR-01 · AC-01, AC-02, AC-03 |
| UC-04 | Đọc bối cảnh dự án | FR-02 · AC-04 |
| UC-05 | Nhận ticket từ PM | FR-02 · AC-04 |
| UC-06 | Gửi câu hỏi cho BA | FR-03 · AC-05, AC-06, AC-07, AC-08 |
| UC-07 | Làm rõ điều kiện nghiệp vụ | FR-03 · AC-05, AC-06, AC-07, AC-08 |
| UC-08 | Nộp phiên bản Java | FR-04 · AC-09, AC-10 |
| UC-09 | Nhận review của Tech Lead | FR-05 · AC-11, AC-12, AC-13, AC-16 |
| UC-10 | Giải thích quyết định kỹ thuật | FR-05 · AC-11, AC-12, AC-13, AC-16 |
| UC-11 | Chỉnh sửa và nộp lại | FR-06 · AC-14, AC-15, AC-20 |
| UC-12 | Xem báo cáo | FR-07 · AC-15, AC-17 |
| UC-13 | Xem lịch sử cá nhân | FR-08 · AC-18, AC-19 |
| UC-14 | Tiếp tục phiên | FR-08 · AC-18, AC-19 |

Xem [ngoại lệ và điều kiện đầu cuối](acceptance-criteria.md) và [bảng chuyển trạng thái](business-rules.md). AC-21 kiểm tra xuyên phiên bản bài nộp bằng mô hình giả.

## v0.3 · Làm việc theo sprint

### UC-15 · Chạy chuỗi nhiệm vụ · WS-13

- **Tác nhân và điều kiện** — Người học · đã vào kỳ.
- **Luồng chính** — Xem Kanban và phụ thuộc, hoàn thành BE-101, mở nhiệm vụ kế tiếp khi đủ điều kiện.
- **Ngoại lệ** — Thiếu phần trước thì hiện lý do bị khóa. Không tạo task trùng khi tải lại.
- **Kết quả cần kiểm tra** — Hai lượt mở đồng thời chỉ tạo một task con và giữ nguyên kết quả cha.

### UC-16 · Báo vướng mắc cho PM · WS-14

- **Tác nhân và điều kiện** — Người học · có task đang làm.
- **Luồng chính** — Chọn task, mô tả điều đang chờ, PM xác nhận nội dung và gợi ý người phụ trách.
- **Ngoại lệ** — Thiếu thông tin thì hỏi lại. PM không tự thay hạn hoặc chốt nhiệm vụ.
- **Kết quả cần kiểm tra** — Ghi được một trở ngại gắn đúng task và xác nhận khi đã giải quyết.

### UC-17 · Nhận thay đổi yêu cầu · WS-15

- **Tác nhân và điều kiện** — Người học · có sự kiện đủ điều kiện.
- **Luồng chính** — Hệ thống công bố phần thay đổi, người học xác nhận ảnh hưởng rồi nhận task mới.
- **Ngoại lệ** — Sự kiện cũ đến muộn thì bỏ qua. Nếu đề mới chưa duyệt, giữ phiên cũ.
- **Kết quả cần kiểm tra** — Phát lại cùng sự kiện chỉ tạo một ticket thay đổi, không sửa báo cáo trước.

### UC-18 · Tái hiện lỗi từ Tester · WS-16

- **Tác nhân và điều kiện** — Người học · phiếu nguồn có bằng chứng.
- **Luồng chính** — Đọc đầu vào, kỳ vọng và dấu vết sai lệch. Đề xuất sửa, bổ sung test và gửi lại.
- **Ngoại lệ** — Thiếu bằng chứng thì giữ ở dạng câu hỏi. Chỉ đóng khi Tester đối chiếu thành công trước khi chốt BE-104.
- **Kết quả cần kiểm tra** — Tester phân biệt fixture mô phỏng với kết quả chạy thật và dẫn đúng bản nộp.

### UC-19 · Nhập thay đổi từ GitHub · WS-17

- **Tác nhân và điều kiện** — Người học · có quyền đọc và chọn repo.
- **Luồng chính** — Chọn commit và tệp, xem trước nội dung sẽ nhập, xác nhận, thêm test rồi nộp bằng import_id.
- **Ngoại lệ** — Khi hết quyền, dừng nhập, không lưu dở, cho nộp thủ công.
- **Kết quả cần kiểm tra** — Kết quả gắn commit cố định, không đổi khi nhánh nguồn cập nhật.

### UC-20 · Tổng kết sprint · WS-18

- **Tác nhân và điều kiện** — Người học · có ít nhất một task.
- **Luồng chính** — Đối chiếu mục tiêu với kết quả từng task, chọn một quyết định để ghi nhận và một hành động luyện tiếp.
- **Ngoại lệ** — Khi còn task dở, lưu bản tạm. Cuối lịch có thể xác nhận kết thúc với danh sách việc dở, không tính đã xong.
- **Kết quả cần kiểm tra** — Báo cáo cuối khớp từng phiên bản đã chốt, không tính hai lần bản sửa.

## v0.3 · Luyện tập thích ứng

### UC-21 · Xem hồ sơ kỹ năng · WS-19

- **Tác nhân và điều kiện** — Người học · đã chọn lưu tiến bộ.
- **Luồng chính** — Nhóm bằng chứng theo kỹ năng, mở từng ví dụ, xem xu hướng theo loại bài.
- **Ngoại lệ** — Không có nguồn còn hợp lệ thì hiện thiếu dữ liệu.
- **Kết quả cần kiểm tra** — Loại bằng chứng đã xóa khỏi hồ sơ và kết quả tổng hợp.

### UC-22 · Quản lý ghi nhớ · WS-20

- **Tác nhân và điều kiện** — Người học · có tài khoản.
- **Luồng chính** — Xem trước loại dữ liệu, chọn mục đích, bật lưu. Có thể xem, tắt và yêu cầu xóa dữ liệu đã chọn.
- **Ngoại lệ** — Từ chối vẫn dùng được Simulation và Practice. Xóa lỗi thì thông báo đang chờ, không dùng lại dữ liệu.
- **Kết quả cần kiểm tra** — Thu hồi chặn ngay lần truy xuất kế tiếp. Xóa xong không còn gợi ý dựa vào hồ sơ ấy.

### UC-23 · Chọn bài theo điểm cần luyện · WS-21

- **Tác nhân và điều kiện** — Người học · có hồ sơ và bài có nhãn.
- **Luồng chính** — Nhận một gợi ý có lý do, xem trước kỹ năng, chấp nhận hoặc chọn bài khác.
- **Ngoại lệ** — Thiếu bằng chứng hoặc từ chối thì dùng danh sách cố định.
- **Kết quả cần kiểm tra** — Bỏ gợi ý không làm thay đổi kết quả học.

### UC-24 · Thử lại từ điểm lưu · WS-22

- **Tác nhân và điều kiện** — Người học · có checkpoint của phiên cá nhân.
- **Luồng chính** — Trong Practice, chọn mốc trước một quyết định, tạo nhánh, thử cách phản hồi khác, xem hai kết quả.
- **Ngoại lệ** — Từ chối checkpoint của người khác. Thiếu bản đề gốc thì không tạo nhánh.
- **Kết quả cần kiểm tra** — Phiên gốc và báo cáo giữ nguyên, nhánh mới có lịch sử độc lập.

### UC-25 · So sánh tiến bộ · WS-23

- **Tác nhân và điều kiện** — Người học · có bài cũ và bài mới cùng kỹ năng.
- **Luồng chính** — Chọn hai bài có rubric tương thích, so cách đặt câu hỏi, kiểm thử và giải thích.
- **Ngoại lệ** — Nếu chỉ có lần làm lại thì hiển thị luyện lại, chưa kết luận chuyển giao.
- **Kết quả cần kiểm tra** — Không dùng nhánh cùng đề làm bằng chứng tiến bộ trên đề mới.

## v0.3 · Từ tiếp nhận đến đánh giá

Người học đăng nhập bằng tài khoản của mình, ngoại trừ bước tạo tài khoản. Mọi hành động trên kỳ cụ thể yêu cầu đúng chủ. UC-51–53 cũng mở được độc lập. Điều kiện ở cột cuối bao gồm cách kiểm tra ngoại lệ.

| Ca và chức năng | Bắt đầu | Hành động và kết quả | Kiểm tra |
|---|---|---|---|
| UC-31 · WS-33 | Lưu riêng kết quả ban đầu | Ghi mục tiêu và làm bài ngắn để tham khảo khi chọn mức hỗ trợ. | Đề xuất có lý do, bỏ qua vẫn vào kỳ. Không tính điểm cuối kỳ. AC-33 |
| UC-32 · WS-34 | Mở checklist của kỳ đã cấu hình | Supervisor giới thiệu nhóm, quy trình làm việc, tài liệu và nhiệm vụ đầu. | Khôi phục đúng tiến độ. Chỉ kích hoạt một kỳ và một BE-101. AC-34 |
| UC-33 · WS-35 | Chọn task từ bảng việc | Chuyển giữa ticket, tài liệu, hội thoại, bản nộp và phản hồi theo task. | Đúng nguồn, phiên bản, trạng thái và hành động tiếp theo, không lẫn bản nộp. AC-35 |
| UC-34 · WS-36 | Mở thư viện được cấp | Đọc README, yêu cầu, API, quy ước code, Git và sơ đồ kiến trúc theo phiên bản. | Kỳ cũ giữ bản cũ. Chặn tệp riêng và luật ẩn. AC-36 |
| UC-35 · WS-37 | Xem danh mục và lấy bản mẫu | Nhận bộ Java mẫu, dữ liệu giả, hướng dẫn cài và cấu trúc dự án Hotel Booking. | Cùng bản mẫu, không chứa khóa, đáp án hoặc mã riêng. Chặn tệp ngoài phạm vi. AC-37 |
| UC-36 · WS-38 | Đối chiếu vai đang hoạt động | Cấu hình mục tiêu, phong cách, bộ nhớ theo vai. Điều phối qua sự kiện có nguồn. | Vai trả lời đúng quyền, không tự đổi trạng thái hoặc tạo vòng gọi. AC-38 |
| UC-37 · WS-39 | Chọn kênh và người nhận | Chat riêng và kênh nhóm với AI, hỗ trợ tin chưa đọc và lưu nguồn. | Không lộ nội dung riêng. Đếm chưa đọc đúng, từ chối truy cập chéo. AC-39 |
| UC-38 · WS-40 | Đọc ưu tiên và hạn trong bảng việc | Gửi ước lượng, báo rủi ro và ghi nhận hạn mới được duyệt. | Lưu hạn cũ và lý do. Không tự gia hạn hay tự đánh trượt. AC-40 |
| UC-39 · WS-41 | Chia sẻ vướng mắc với Senior | Hỏi người học đã thử gì, gợi ý cách điều tra dựa trên phần được chia sẻ. | Chỉ gợi ý bước kiểm tra. Không cung cấp đáp án hay nộp thay. AC-41 |
| UC-40 · WS-42 | Nhận đề nghị của khách hàng giả lập | Nêu nhu cầu kinh doanh để BA làm rõ, chuyển PM xem xét. | Có đề nghị chờ duyệt, không tự đổi hợp đồng, mã hay hạn. AC-42 |
| UC-41 · WS-44 | Mở cuộc họp đã lên lịch | Daily Standup, họp yêu cầu và ghi biên bản theo vai. | Biên bản đúng tác giả và nhóm được đọc. Chưa đổi phạm vi nếu thiếu duyệt. AC-43 |
| UC-42 · WS-45 | Mở thông báo trong kỳ | Nhận tin mới, thay đổi task, hạn và sự kiện. Đánh dấu đã đọc. | Một thông báo cho đúng người, số chưa đọc không âm, không lộ tin riêng. AC-44 |
| UC-43 · WS-46 | Tiếp tục từ kỳ đang mở | Xem ngày mô phỏng, việc hôm nay, hạn sắp tới, trở ngại và tiến độ. | Đúng kỳ, đúng hạn, số việc tính theo ID. Không dùng dữ liệu Practice. AC-45 |
| UC-44 · WS-47 | Xem căn cứ theo nhóm kỹ năng | Lập nhận xét có nguồn theo kỹ thuật, tác phong nghề nghiệp và giải quyết vấn đề. | Không đếm đôi. Chỉ rõ mâu thuẫn hoặc thiếu dữ liệu, không suy ra điểm 0. AC-46 |
| UC-45 · WS-48 | Đọc đề nghị thay đổi đã ghi | Làm rõ với BA, phân tích tác động, báo PM, nhận quyết định và task có phiên bản. | Chỉ chấp thuận mới mở việc theo luật. Không thay bài cũ, có dấu vết cả hai nhánh. AC-47 |
| UC-46 · WS-49 | Tạo tài khoản hoặc mở hồ sơ cá nhân | Tạo tài khoản, sửa mục tiêu và kinh nghiệm, tách dữ liệu cá nhân. | Từ chối trùng và ghi chéo. Tải lại đúng thay đổi của chính chủ. AC-48 |
| UC-47 · WS-50 | Xem trước kỳ tại NovaTech | Chọn mục tiêu, mức hỗ trợ và lịch 3–7 ngày theo mẫu được duyệt. | Chặn cấu hình lạ. Một kỳ độc lập, khóa phiên bản và lịch đã chọn. AC-49 |
| UC-48 · WS-51 | Mở hồ sơ công ty mẫu | Xem sơ đồ nhóm, vai trò, văn hóa, kênh liên hệ và quy tắc phối hợp. | Đủ 7 vai, đúng tuyến liên hệ. Không lộ prompt hoặc quyền nội bộ. AC-50 |
| UC-49 · WS-52 | Xem đồng hồ và xác nhận sang ngày | Theo dõi ngày và hạn xuyên chế độ. Tách thời gian mô phỏng khỏi timeout AI. | Không đặt lại giờ, không cộng trùng, không trừ thời gian chờ do lỗi. AC-51 |
| UC-50 · WS-53 | Mở buổi trao đổi với Supervisor | Thống nhất mục tiêu, trao đổi 1-1, theo dõi và chủ trì đánh giá trong Simulation. | Chặn dữ liệu riêng ngay khi ghép ngữ cảnh. Dùng đúng một nhân vật. AC-52 |
| UC-51 · WS-54 | Chọn kỹ năng hoặc tự chia sẻ khó khăn | Học riêng trước, trong hoặc sau kỳ. Luyện kỹ thuật, giao tiếp và báo tiến độ. | Giữ nguyên bài, không lộ quy tắc ẩn. Không cần bật hồ sơ để học. AC-53 |
| UC-52 · WS-55 | Chọn mục tiêu và mức gợi ý | Mentor giải thích, tạo bài tương tự, gợi ý từng bước và phản hồi có căn cứ. | Không giải task đang mở. Kết quả chỉ cập nhật lịch sử luyện tập. AC-54 |
| UC-53 · WS-56 | Bắt đầu phỏng vấn riêng | Trả lời bằng văn bản, nhận câu hỏi tiếp theo và góp ý theo mục tiêu. | Phản hồi trích đúng câu trả lời. Không tạo đánh giá dự án. AC-55 |
| UC-54 · WS-57 | Đọc dự thảo và gửi tự đánh giá | Supervisor chủ trì, người học giải trình, backend áp dụng tiêu chí và lưu kết quả. | Đạt, chưa đạt hoặc chờ bổ sung đúng rubric. Một báo cáo cuối, không có điểm Practice. AC-56 |

## v1.0 · Nhóm và lớp học

### UC-26 · Chọn bối cảnh nghề nghiệp · WS-24

- **Tác nhân và điều kiện** — Người học · có quyền vào thư viện.
- **Luồng chính** — Lọc vai, ngành và mức độ, đọc mô tả, chọn bản đề đang phát hành.
- **Ngoại lệ** — Không có bài phù hợp thì cho bỏ bộ lọc. Không hiển thị bản nháp.
- **Kết quả cần kiểm tra** — Phiên mới giữ đúng mã đề và vai đã chọn dù thư viện thay đổi.

### UC-27 · Soạn và phát hành đề · WS-25

- **Tác nhân và điều kiện** — Mentor · có quyền biên soạn.
- **Luồng chính** — Tách thông tin công khai, luật ẩn, vai, đích học và test. Xem trước theo vai, duyệt và phát hành phiên bản.
- **Ngoại lệ** — Thiếu kiểm thử, lộ luật hoặc chu trình phụ thuộc thì giữ nháp.
- **Kết quả cần kiểm tra** — Sửa đề đã phát hành tạo phiên bản mới, phiên cũ vẫn đọc được.

### UC-28 · Bàn giao giữa BA và Developer · WS-26

- **Tác nhân và điều kiện** — Hai người học · cùng nhóm, khác vai.
- **Luồng chính** — BA công bố phần đã thống nhất. Developer xác nhận, làm bài và gắn nguồn bàn giao.
- **Ngoại lệ** — Hai người sửa cùng lúc thì yêu cầu tải bản mới. Nếu mất quyền, ngừng đọc và ghi.
- **Kết quả cần kiểm tra** — Báo cáo nhóm chỉ gồm dữ liệu đã chia sẻ và đúng tác giả từng hành động.

### UC-29 · Tổ chức lớp · WS-27

- **Tác nhân và điều kiện** — Quản lý lớp · có đề đã duyệt.
- **Luồng chính** — Tạo nhóm, thêm thành viên, phân vai, giao phiên bản đề và theo dõi trạng thái.
- **Ngoại lệ** — Nếu đổi vai, kiểm tra quyền trước khi mở tài liệu mới. Không cấp quyền đọc ngược hội thoại riêng.
- **Kết quả cần kiểm tra** — Người ngoài lớp không xem được phiếu giao và danh sách thành viên.

### UC-30 · Xin nhận xét của mentor · WS-28

- **Tác nhân và điều kiện** — Người học và mentor · có báo cáo.
- **Luồng chính** — Chọn phần báo cáo, người xem và thời hạn. Mentor thêm nhận xét có nguồn. Người học xem và thu hồi quyền.
- **Ngoại lệ** — Quyền hết hạn thì dừng truy cập. Phản biện AI được lưu cạnh nhận xét ban đầu.
- **Kết quả cần kiểm tra** — Thu hồi chặn lần mở mới. Nhận xét không ghi đè kết luận gốc.
