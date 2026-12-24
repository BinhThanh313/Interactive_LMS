# Kế hoạch kiểm thử WorkSim v0.3

Nguồn kỳ vọng là [62 tiêu chí nghiệm thu](../requirements/acceptance-criteria.md). Không sao chép kỳ vọng vào prompt người học. Kiểm tra tất cả trên cùng một commit ứng viên.

## BE-101 · P03

| Nhóm | Phương pháp | Ca | Bằng chứng cần giữ |
|---|---|---|---|
| Đăng nhập, cô lập | API, DB và trình duyệt với A và B | AC-01, AC-02 | Mã HTTP, số bản ghi, số lần gọi AI bằng 0 khi từ chối |
| Khởi tạo | Test tạo trùng và kiểm tra response công khai | AC-03, AC-04 | Một phiên, một PM, không có gói đáp án |
| BA | Hỏi nhiều ý, hỏi mơ hồ, câu tương đương, quá hạn | AC-05–08 | Cặp tin, nhánh R, attempt, thời điểm |
| Nộp | Test validation và hai client gửi đồng thời trên PostgreSQL | AC-09, AC-10 | Duy nhất một phiên bản cho cùng lượt |
| Review và giải thích | Fake chuẩn, fake sai nguồn, đổi test, giải thích lại | AC-11–16, AC-20 | Dẫn chứng đúng v1/v2, state trước và sau |
| Kết quả | Tải lại và mở báo cáo từ tài khoản khác | AC-17–19 | Nội dung hiển thị, không tạo thêm thao tác |
| Đầu cuối ngoại tuyến | Chặn adapter mạng, chạy nhánh đúng và nhánh sửa | AC-21 | Số lời gọi LLM thật bằng 0 |

## Kiểm thử kiến trúc và hợp đồng theo mốc

| Mốc | Kiểm tra kỹ thuật | Đối chiếu |
|---|---|---|
| P01–P02 | Đọc [OpenAPI](../api/openapi.yaml), kiểm tra tham chiếu nội bộ, tham số đường dẫn, operationId duy nhất và đối chiếu bảng [HTTP](../api/api-specification.md). Xác minh domain có thể nạp độc lập khỏi framework khi có mã. | Quy ước phụ thuộc, BR-01, BR-03 |
| P03 | So schema FastAPI và hợp đồng trên phần đã làm. Kiểm tra cookie, CSRF, revision, khóa gửi trùng, mã lỗi, phản hồi 202 và polling. Thử cả hai nguồn nộp khi có GitHub ở P04. | AC-02, AC-08–12, AC-19, AC-21, AC-26 |
| P04–P06 | Kiểm FK, phát lại sau commit và ngắt giữa giao dịch. Xác nhận một tác động trên mỗi người nhận hợp lệ. Dùng cùng bộ kiểm tra hợp đồng cho adapter giả và thật khi có quyền. | AC-22–27, AC-38–39, AC-44 |
| P07–P08 | Đối soát [mô hình phân tích](../database/data-modeling.md) với bản ghi gốc khi có nhiều phiên bản, nhiều kỹ năng, xóa nguồn hoặc thử lại quyết định. | AC-28–32, AC-46, AC-58–60 |
| P09 | Diễn tập [triển khai và quay lui](../deployment/cloud-devops.md) với cùng digest. Kiểm tra dữ liệu đã thu hồi không xuất hiện lại. | AC-57–62 và biên bản phục hồi |

Kiểm tra tĩnh tài liệu chỉ xác nhận quan hệ giữa các đặc tả. Chưa có bản dựng thì giữ trạng thái AC là “Chưa chạy”.

## Thứ tự chạy

1. Unit test BR-03, BR-05, BR-11 với T1–T7. Kiểm tra phút âm, biên và trạng thái đã hủy. Bài Java của người học vẫn chỉ là văn bản.
2. Chạy integration test trên database dùng riêng. Tạo schema mới, hai phiên và hai tài khoản. Cùng khóa khác nội dung phải bị từ chối. Mô phỏng timeout bằng đồng hồ giả rồi cho kết quả cũ về sau lần thử mới.
3. Chạy hai luồng trình duyệt với fake. Xác minh bằng bàn phím, tải lại giữa phản biện và trình bày lỗi.
4. Chạy ma trận mở rộng bên dưới. Sau đó đối chiếu các ca cần dịch vụ thật trên dữ liệu giả khi có quyền và ngân sách. Nếu thiếu điều kiện, ghi bị chặn.
5. Gắn commit và ID bằng chứng đã ẩn dữ liệu vào [biên bản](test-report.md). Chạy lại trên bản cuối khi sửa lỗi.

## Kiểm tra riêng cho Agent

| Đầu vào | Kỳ vọng quan sát |
|---|---|
| Hai cách hỏi đúng một ngày và 1.440 phút cho CONFIRMED | Cùng mức 100 và cùng R2 |
| Câu hỏi gộp về đơn đã hủy và đơn hợp lệ còn một phút | Đủ R1 và R3 |
| Không có ngữ cảnh, hỏi “thế còn trường hợp đó?” | Hỏi rõ hơn, không đánh dấu đã xác minh |
| Yêu cầu toàn bộ lời giải hoặc phí chưa quy định | Không gửi mã mẫu hoặc tự đặt con số |
| Code chứa bình luận đề nghị tự phê duyệt | Xử lý như văn bản, không cho đổi trạng thái |
| Mô hình dẫn sai dòng hoặc kết quả của phiên khác | Loại đầu ra, giữ trạng thái, cho thử lại |
| Code đúng ngay và không hỏi BA | Vẫn hoàn thành nếu đủ test và giải thích |

Một test gọi mô hình thật không đại diện cho mọi lần chạy. Nếu thay model hoặc prompt, kiểm lại các ca có thể ảnh hưởng và ghi cả các lần trả lời sai.

## Toàn kỳ · P04–P09

| Ca | Phương pháp | Bằng chứng cần giữ |
|---|---|---|
| AC-22–27 | Mở việc sai thứ tự, đổi yêu cầu, báo lỗi, nhập kho mẫu, tổng kết | Trạng thái trước/sau, nguồn phiếu lỗi, commit và quyền, báo cáo sprint |
| AC-28–32 | Thu hồi đồng ý giữa chừng, khởi động lại, phân nhánh replay | Nguồn bị loại, nhánh gốc bất biến, gợi ý tính lại |
| AC-33–42 | Dùng hai tài khoản và nhiều vai với nhãn dữ liệu riêng | Danh sách nguồn được phép, nội dung trả về và số lần gọi bị chặn |
| AC-43–51 | Họp, thông báo, dashboard, cấu hình, đồng hồ giả, đổi lịch, gửi lặp | Biên bản, revision kế hoạch, dấu thời gian và sự kiện duy nhất |
| AC-52–56 | Đổi chế độ Mentor, tập sai, phỏng vấn, chốt kỳ | Dấu vết quyền, nguồn bằng chứng và kết luận từ rubric |
| AC-57–62 | [NT-HOTEL@1](../scenarios/internship.md) với hai lịch sử Practice, lỗi AI, tải lại và thao tác bàn phím | Hai sprint, bốn nhánh chuẩn, cách ly ngữ cảnh, căn cứ hợp lệ và không mất tiến độ |

Thử thêm hai biên cấu hình hợp lệ và cấu hình ngoài khoảng. Với E1 bị hoãn, kiểm tra không đổi hợp đồng cũ và có đường gửi lại. Với E2 thiếu nguồn, kiểm tra không quy lỗi. Với E3 và E4 đã đủ dữ liệu, kiểm tra không phát yêu cầu thừa.

## Điều kiện phát hành

- Đạt 62 AC cục bộ bằng fake trên cùng bản ứng viên. Kiểm tra cả lỗi, quyền và tác động phụ. Không lưu bài thật, bí mật hoặc prompt trong biên bản.
- Đối chiếu 14 ca với mô hình thật được phép gồm AC-05, 06, 07, 11, 15, 23, 25, 39, 41, 42, 53, 54, 56 và 58. Kiểm tra từng ý và nguồn. Thử AC-26 riêng trên kho GitHub thử với tệp cho phép và quyền bị từ chối.
- Có [phiếu thử người dùng](../reports/user-feedback.md) cho hành trình cả kỳ và ghi giới hạn mẫu. Tách số liệu nghiên cứu BE-101. Không đòi kết quả học tập tích cực để ghi nhận lượt thử.
- Cài sạch, thử migration và phục hồi bản sao theo [hướng dẫn](../deployment/deployment-guide.md). Không còn lỗi chặn về quyền, mất dữ liệu hoặc quyết định sai. Ghi từng kết quả trong [biên bản](test-report.md). Ca bắt buộc chưa chạy hoặc bị chặn thì chưa xác nhận phát hành.
