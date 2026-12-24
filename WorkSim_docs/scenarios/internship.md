# Kỳ tham chiếu · NovaTech / Hotel Booking

**Mẫu thiết kế NT-HOTEL@1** cho AC-57. Một Backend Intern, 5 ngày mô phỏng, 2 sprint, 6 nhiệm vụ, 4 tình huống. Đây là bộ dữ liệu dự kiến để triển khai và kiểm thử. Chưa có kho mẫu hoặc kết quả chạy. [Luật BR-13–24](../requirements/business-rules.md) · [Bảng quyết định](evaluation-rubric.md).

## Chuẩn bị

Người học chọn mục tiêu, xem hạn và tiêu chí. Đức giới thiệu nhóm, cách báo vướng mắc, phạm vi riêng tư và kênh liên hệ. Bộ khởi đầu gồm README, hợp đồng API, sơ đồ, hướng dẫn Git, quy ước Java, dữ liệu đặt phòng giả và mã Java có sẵn. Người học chỉ cần đọc, tách một hàm hoặc thay đổi và mô tả test. Không biên dịch hoặc chạy bài nộp. Mỗi bản phát hành của bộ mẫu có ID và danh sách tệp công khai. Luật, prompt và đáp án nằm riêng phía server.

## Đường đi chuẩn

Mỗi dòng là một task độc lập, có phiên nộp, test kỳ vọng, câu hỏi phản biện, bản sửa nếu cần và báo cáo riêng. Mốc ngày là lịch dự kiến. Người học có thể báo vướng mắc. Không kết luận lỗi chỉ từ thời gian.

| Ngày / sprint | Task, phụ thuộc | Việc giao | Bằng chứng cần quan sát |
|---|---|---|---|
| 1 / A | BE-101 · mở sau onboarding | Xác định mức hoàn khi hủy phòng. Giữ [ticket cố định](scenario-design.md). | BR-05, BR-11 và các trường hợp biên của BE-101@1. |
| 2 / A | BE-102 · sau BE-101 và quyết định đổi luật | Áp dụng chính sách phòng khuyến mại. | Nêu phạm vi, ảnh hưởng và test hai phía mốc. So với luật gốc theo [bản riêng](scenario-engine.md). |
| 2 / A | BE-103 · sau BE-102 | Chọn đúng chính sách cho phòng thường hoặc khuyến mại. | Hai đầu vào cùng giờ khác loại phòng, một đơn không hợp lệ, giải thích ưu tiên trạng thái. |
| 3 / B | BE-104 · sau tổng kết A | Phân tích phiếu sai lệch của bộ mã mẫu dùng nhầm luật phòng thường. | Chỉ nguồn mẫu, xác định nguyên nhân, đề xuất thay đổi Java và test ngăn tái diễn. Tester đối chiếu tĩnh. |
| 4 / B | BE-105 · sau BE-104 | Tính số tiền hoàn từ tỷ lệ hợp lệ và số tiền nguyên chia hết cho 100. | Kiểm tra số tiền bằng 0, một mức hoàn một phần và trường hợp không cho hủy. Không thực hiện thanh toán. |
| 5 / B | BE-106 · sau BE-105 | Chuẩn hóa kết quả để bàn giao cho nhóm giao diện. | Phân biệt không được hủy với được hủy nhưng số tiền bằng 0. Nộp hàm, test và giải thích cách dùng. |

Quy tắc nội bộ cho BE-105 và BE-106 trong mẫu này là giữ tín hiệu không thể hủy tách khỏi số tiền. BE-105 trả -1 khi không hợp lệ. BE-106 trả cặp được phép và số tiền, dùng giá trị trống cho số tiền khi không được hủy. Không áp bộ T1–T5 của BE-101 cho các bài khác. P01 phải rà lại từng bộ luật, test và bản công khai trước khi đưa vào kho đề.

## Dữ liệu kiểm chứng riêng cho người thiết kế

Đây là các ví dụ đề xuất để rà ở P01. Chỉ công khai mục tiêu, kiểu dữ liệu và quy ước đầu ra của từng task. Không đưa bảng đáp án vào kho mẫu cho người học. Những ví dụ dưới đây dùng số phút nguyên và tiền theo đồng. Tỷ lệ là số phần trăm nguyên.

| Task | Đầu vào tối thiểu trong ví dụ | Kỳ vọng và câu hỏi phản biện |
|---|---|---|
| BE-101 | Trạng thái, số phút | Dùng nguyên [T1–T5](../requirements/acceptance-criteria.md) và BR-11. |
| BE-102 | Phòng khuyến mại, CONFIRMED ở 1440, 1439 và 0 phút. CANCELLED ở 2880 phút. | Lần lượt 80, 30, -1 và -1. Khi nào phải xét trạng thái trước khi xét mức hoàn? |
| BE-103 | CONFIRMED ở 1440 phút với phòng thường và khuyến mại. Thử thêm phòng khuyến mại đã hủy. | 100, 80 và -1. Loại phòng quyết định điều gì sau khi kiểm tra trạng thái? |
| BE-104 | Mẫu F01 dùng nhầm luật phòng thường cho phòng khuyến mại CONFIRMED ở 1439 phút. | Đọc tĩnh suy ra mẫu trả 50, kỳ vọng 30. Vì sao sửa đúng bộ chọn chính sách mà vẫn giữ 50 cho phòng thường? |
| BE-105 | Cặp số tiền và tỷ lệ (0, 100), (100000, 30), (100000, -1). | Lần lượt 0, 30000 và -1. Vì sao không nhân số tiền với -1? |
| BE-106 | Kết quả BE-105 bằng -1, 0 và 30000. | Cặp (allowed, amount) lần lượt (false, null), (true, 0), (true, 30000). Giao diện phân biệt hai trường hợp đầu ra sao? |

Bộ mẫu gắn chính sách đã duyệt với từng task. Không dùng bản nộp sai của người học làm đầu vào chuẩn cho task sau. F01 là dữ liệu có sẵn của công ty mô phỏng. Hoàn thành BE-104 cần cả bản sửa có căn cứ và bước đối chiếu lại của Tester.

## Bốn tình huống theo hành động

| Sự kiện | Khi nào phát | Phản ứng của hệ thống và nhánh thay thế |
|---|---|---|
| E1 · Đổi chính sách | BE-101 hoàn thành, Customer gửi nhu cầu mới | BA làm rõ, người học báo tác động cho PM. Khi duyệt, mở BE-102. Khi hoãn, giữ nguyên luật và lịch, cho gửi lại đề xuất đã sửa theo revision mới. |
| E2 · Sai lệch mẫu | Bắt đầu B, tệp mẫu có sai lệch xác nhận được | Tester mở một phiếu cho BE-104. Nếu nguồn chưa đủ, chặn công bố lỗi, cần bổ sung dữ liệu hệ thống. |
| E3 · Nguy cơ trễ | Ước lượng BE-105 vượt thời gian còn lại theo lịch | PM yêu cầu kế hoạch. Giữ hạn hoặc duyệt dời hạn trong lịch. Nếu đủ thời gian thì không nhắc. |
| E4 · Bàn giao | BE-105 hoàn thành và BE-106 chuẩn bị mở | BA yêu cầu làm rõ cách biểu diễn trạng thái từ chối. Nếu đã có giải thích, chuyển thẳng tham chiếu cho Tech Lead. |

Đường chuẩn chấp nhận E1, cung cấp fixture E2, đặt ước lượng vượt hạn cho E3 và tạo lượt làm rõ ở E4. Không thêm sự kiện giả để đủ số lần. Lưu ID nguồn, điều kiện, phiên bản, lựa chọn, tác động và bản ghi trước/sau. Tình huống là một phần của nhiệm vụ, không tăng số task ngoài kế hoạch. Khi lịch kết thúc, cho người học xác nhận kết thúc hoặc đề nghị điều chỉnh theo kịch bản, không tự chấm rớt.

## Luyện tập và kết thúc

Trước khi trả lời E1, tạo checkpoint cá nhân. Trong Practice, thử phương án nhận yêu cầu mà không báo tác động, so với phương án xin điều chỉnh, không đổi deadline thật của kỳ. Khi trở lại, giải quyết E1 trên nguồn gốc. Bài luyện kiểm tra biên dùng ví dụ khác bài nghiên cứu chuyển giao.

Minh chủ trì tổng kết A, Đức trao đổi giữa kỳ. Sau B, Minh ghi nhận kết quả và việc dở. Người học tự đánh giá, xem nguồn và giải trình. Đức chỉ dùng ngữ cảnh Supervisor để công bố kết quả mô phỏng. Sau đó người học có thể chuyển sang Practice, chọn chia sẻ một kỹ năng cần luyện.
