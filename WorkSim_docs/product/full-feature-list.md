# WorkSim · Danh mục chức năng chính thức v0.3

**47 chức năng trong 10 nhóm.** Đây là phạm vi của lần phát hành đầu tiên. Tất cả đang ở mức yêu cầu. Mã WS ổn định theo chức năng nên không liên tục theo phiên bản. Mỗi chức năng chỉ có một nhóm chính dù phục vụ nhiều màn hình.

[PRD](../requirements/PRD.md) · [Phụ thuộc và truy vết](../planning/product-backlog.md) · [Nghiệm thu](../requirements/acceptance-criteria.md) · [Lộ trình](product-roadmap.md)

## 1. Tài khoản và đầu vào

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-01 | Đăng nhập và đăng xuất | Dùng tài khoản riêng hoặc demo. Thu hồi đăng nhập và cô lập lịch sử. |
| WS-33 | Đánh giá đầu vào | Ghi mục tiêu và làm bài ngắn để tham khảo khi chọn mức hỗ trợ. |
| WS-49 | Đăng ký và hồ sơ cá nhân | Tạo tài khoản, sửa mục tiêu và kinh nghiệm, tách dữ liệu cá nhân. |

## 2. Công ty giả lập

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-51 | NovaTech và đội dự án | Xem sơ đồ nhóm, vai trò, văn hóa, kênh liên hệ và quy tắc phối hợp. |

## 3. Quản lý kỳ thực tập

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-02 | Tạo phiên làm việc | Mở một task đúng phiên bản. Nhấn trùng chỉ tạo một phiên. |
| WS-12 | Lịch sử phiên | Tải lại đúng bước, không phát lại lệnh. Phiên hoàn tất chỉ đọc. |
| WS-34 | Onboarding | Supervisor giới thiệu nhóm, quy trình làm việc, tài liệu và nhiệm vụ đầu. |
| WS-46 | Dashboard thực tập | Xem ngày mô phỏng, việc hôm nay, hạn sắp tới, trở ngại và tiến độ. |
| WS-50 | Cấu hình kỳ thực tập | Chọn mục tiêu, mức hỗ trợ và lịch 3–7 ngày theo mẫu được duyệt. |
| WS-53 | Mentor kiêm Supervisor | Thống nhất mục tiêu, trao đổi 1-1, theo dõi và chủ trì đánh giá trong Simulation. |

## 4. Điều phối 7 vai AI

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-04 | Hỏi BA bằng tiếng Việt | Nhận nhiều ý và cách hỏi tương đương, liên kết câu trả lời với nguồn. |
| WS-05 | Làm rõ yêu cầu | Hỏi lại khi mơ hồ. Từ chối lộ lời giải và đánh dấu ý ngoài chính sách. |
| WS-06 | Khôi phục khi AI lỗi | Thử lại đúng lượt, bỏ kết quả muộn và giữ bài đã lưu cho mọi vai. |
| WS-14 | PM tương tác | Báo vướng mắc, đề xuất đổi kế hoạch và nhận phản hồi theo tiến độ. |
| WS-38 | Hành vi và phối hợp AI | Làm việc với từng vai có mục tiêu, phong cách và bộ nhớ riêng. Các vai phối hợp qua sự kiện có nguồn. |
| WS-41 | Senior Developer | Hỏi người học đã thử gì, gợi ý cách điều tra dựa trên phần được chia sẻ. |
| WS-42 | Customer | Nêu nhu cầu kinh doanh để BA làm rõ, chuyển PM xem xét. |

## 5. Không gian làm việc

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-17 | Nhập thay đổi GitHub | Đọc phần thay đổi tại commit và tệp được chọn. Luôn có đường nộp tay. |
| WS-35 | Workspace | Chuyển giữa ticket, tài liệu, hội thoại, bản nộp và phản hồi theo task. |
| WS-36 | Tài liệu dự án | Đọc README, yêu cầu, API, quy ước code, Git và sơ đồ kiến trúc theo phiên bản. |
| WS-37 | Kho mã khởi đầu | Nhận bộ Java mẫu, dữ liệu giả, hướng dẫn cài và cấu trúc dự án Hotel Booking. |
| WS-39 | Kênh trao đổi | Chat riêng và kênh nhóm với AI, hỗ trợ tin chưa đọc và lưu nguồn. |
| WS-44 | Cuộc họp bằng văn bản | Daily Standup, họp yêu cầu và ghi biên bản theo vai. |
| WS-45 | Thông báo | Nhận tin mới, thay đổi task, hạn và sự kiện. Đánh dấu đã đọc. |

## 6. Task và sprint

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-03 | Nhận ticket | PM phát mẫu mở đầu BE-101 một lần. Tech Lead phụ trách phân công kỹ thuật. |
| WS-07 | Nộp bài Java | Lưu code và test bất biến theo phiên bản. Chống gửi trùng. |
| WS-13 | Kanban và chuỗi task | Xem ưu tiên, phụ thuộc, trạng thái và người phụ trách. Chỉ mở việc đủ điều kiện. |
| WS-16 | Tester và vòng đời lỗi | Lập phiếu có nguồn, nhận phân tích nguyên nhân, bản sửa và test rồi xác minh lại. |
| WS-18 | Sprint Review | PM cùng người học đối chiếu kế hoạch, phần dở, nguyên nhân và hành động tiếp theo. |
| WS-40 | Ước lượng và thời hạn | Gửi ước lượng, báo rủi ro và ghi nhận hạn mới được duyệt. |

## 7. Kịch bản động

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-15 | Kích hoạt tình huống | Dùng trạng thái, thời gian và lựa chọn đã xác nhận để phát sự kiện đúng một lần. |
| WS-48 | Quản lý thay đổi | Làm rõ với BA, phân tích tác động, báo PM, nhận quyết định và task có phiên bản. |
| WS-52 | Đồng hồ mô phỏng | Theo dõi ngày và hạn xuyên chế độ. Tách thời gian mô phỏng khỏi timeout AI. |

## 8. Practice và AI Mentor

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-22 | Decision Replay | Từ mốc ổn định, thử quyết định khác trong Practice và đối chiếu hệ quả. |
| WS-54 | Practice và AI Mentor | Học riêng trước, trong hoặc sau kỳ. Luyện kỹ thuật, giao tiếp và báo tiến độ. |
| WS-55 | Bài tập có hướng dẫn | Mentor giải thích, tạo bài tương tự, gợi ý từng bước và phản hồi có căn cứ. |
| WS-56 | Phỏng vấn thử | Trả lời bằng văn bản, nhận câu hỏi tiếp theo và góp ý theo mục tiêu. |

## 9. Đánh giá

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-08 | Review tĩnh | Tech Lead trích đúng phiên bản, đặt câu hỏi và không chạy code. |
| WS-09 | Phản biện bằng văn bản | Giải thích nhánh xử lý, bổ sung trên cùng bản nếu chỉ thiếu lập luận. |
| WS-10 | Sửa hoặc hoàn thành | Backend xét tiêu chí của task. Chấp nhận bản đúng ngay dù chưa hỏi BA. |
| WS-11 | Báo cáo task | Tách trao đổi, code, test và giải thích. Đối chiếu bản đầu với bản cuối nếu có sửa. |
| WS-47 | Khung năng lực | Lập nhận xét có nguồn theo kỹ thuật, tác phong nghề nghiệp và giải quyết vấn đề. |
| WS-57 | Đánh giá giữa và cuối kỳ | Supervisor chủ trì, người học giải trình, backend áp dụng tiêu chí và lưu kết quả. |

## 10. Phát triển cá nhân

| Mã | Chức năng | Người dùng có thể làm gì? |
|---|---|---|
| WS-19 | Hồ sơ kỹ năng | Nhóm bằng chứng được chọn theo kỹ năng, nguồn và chế độ. |
| WS-20 | Bộ nhớ tự nguyện | Cho xem, chọn mục đích, tắt và xóa dữ liệu nhớ qua phiên. |
| WS-21 | Lộ trình cá nhân | Đề xuất nội dung, độ khó và lý do. Cho chọn bài khác. |
| WS-23 | Phân tích tiến bộ | Xem xu hướng kỹ năng, lỗi lặp và khả năng vận dụng trên bài mới. |

WS-17 bắt buộc hỗ trợ nhập có chọn lọc. Kết nối GitHub là lựa chọn của người học. WS-20 cũng yêu cầu khả năng từ chối. WS-53 và WS-54 dùng cùng một Mentor với hai phạm vi dữ liệu. Kỳ đầu có một người thật, các thành viên còn lại là AI.

## v1.0 · Đề xuất cho nhóm và tổ chức

| Mã | Chức năng | Kết quả mong đợi và phụ thuộc |
|---|---|---|
| WS-24 | Thư viện công ty, dự án và vai trò | Chọn tình huống phù hợp theo trình độ. Mỗi vai có tiêu chí riêng do người hiểu nghề kiểm tra. |
| WS-25 | Soạn kịch bản | Mentor thiết lập dữ liệu công khai, chính sách ẩn và tiêu chí. Bản sửa không thay đổi phiên cũ. |
| WS-26 | Nhiều người cùng tham gia | BA và Developer chia sẻ dự án, mỗi người có thông tin, nhiệm vụ và bằng chứng riêng. |
| WS-27 | Quản lý lớp và nhóm | Người phụ trách phân vai, giao bài và kiểm soát quyền giữa các nhóm. |
| WS-28 | Phản hồi của mentor | Người học chia sẻ báo cáo theo phạm vi chọn. Mentor chú thích, phản biện nhận xét AI và lưu lý do điều chỉnh. |

## Ý tưởng chưa xếp lịch

| Mã | Ý tưởng | Câu hỏi cần trả lời trước khi đầu tư |
|---|---|---|
| WS-29 | Hội thoại giọng nói | Có cải thiện kỹ năng giải thích trực tiếp so với phản biện bằng văn bản? |
| WS-30 | IDE và chạy test cách ly | Khi nào đọc tĩnh chưa đủ và có thể kiểm soát chi phí, quyền thực thi bằng cách nào? |
| WS-31 | Thành tích và cấp độ | Có tăng việc luyện lại chủ động mà không thúc đẩy người học chạy theo số điểm? |
| WS-32 | Avatar và văn phòng ảo | Có giúp hiểu vai trò và luồng bàn giao tốt hơn giao diện hội thoại đơn giản? |
| WS-43 | AI HR | Chỉ xem xét nếu có nghiệp vụ nhân sự riêng ngoài trách nhiệm Supervisor. |

WS-24–28 thuộc v1.0. WS-29–32 và WS-43 chưa có lịch. Mã WS-33–48 giữ nghĩa từ bản rà soát brainstorm. WS-49–57 tách các yêu cầu còn thiếu để kiểm thử độc lập.
