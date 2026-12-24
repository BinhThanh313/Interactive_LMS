# Kế hoạch triển khai WorkSim v0.3

Một người làm 4–5 giờ mỗi ngày làm việc. Ước lượng ban đầu 17–25 tuần, cần tính lại sau khi thử BE-101 và tích hợp AI. Chưa có ngày bắt đầu. P01–P09 là các giai đoạn phát triển. Hai sprint A và B trong [kỳ mẫu](../scenarios/internship.md) thuộc lịch của người học.

Học và triển khai trong cùng giai đoạn theo [lộ trình kỹ thuật](../learning/knowledge-roadmap.md). Ước lượng dưới đây chưa được kiểm chứng. Việc học thêm có thể làm thay đổi thời lượng.

| Mốc | Tuần | Đầu ra | Chức năng chính | Kiểm tra trước khi chuyển |
|---|---|---|---|---|
| P01 | 1–2 | Chốt mẫu, dữ liệu và UI | Toàn bộ | Rà từng task, test biên, vai, quyền và điều kiện đạt. Duyệt bản công khai tách đáp án, wireframe và hợp đồng dữ liệu. |
| P02 | 1–2 | Khởi tạo và tài khoản | WS-01, WS-49 | Dựng frontend, backend, migration, seed, hai tài khoản cô lập và luồng đăng ký. |
| P03 | 2 | Hoàn tất BE-101 | WS-02, WS-03, WS-04, WS-05, WS-06, WS-07, WS-08, WS-09, WS-10, WS-11, WS-12 | Hai nhánh đúng ngay và cần sửa qua API và UI. Tải lại, retry, kiểm tra nguồn và quyền. |
| P04 | 2–3 | Công ty và dự án | WS-13, WS-17, WS-33, WS-35, WS-36, WS-37, WS-50, WS-51 | Từ đầu vào đến bảng việc. Mở tài liệu, mã mẫu, nộp tay hoặc nhập tệp tại commit đã chọn. |
| P05 | 3–4 | Đội AI và onboarding | WS-14, WS-34, WS-38, WS-39, WS-41, WS-44, WS-53 | Cấp ngữ cảnh tách biệt cho bảy vai, thử onboarding, kênh riêng, họp và hỗ trợ. Kiểm tra hành vi Customer và Tester với tình huống thật ở P06. |
| P06 | 2–3 | Hai sprint và tình huống | WS-15, WS-16, WS-18, WS-40, WS-42, WS-45, WS-46, WS-48, WS-52 | Chạy cả kỳ với đồng hồ giả, cả nhánh hoãn thay đổi và nhánh được duyệt. Tải lại không nhân đôi nhắc hạn. |
| P07 | 2–3 | Practice và ghi nhớ | WS-20, WS-22, WS-54, WS-55, WS-56 | Luyện trước, trong và sau kỳ. Thử replay, thu hồi đồng ý, trở về đúng phiên và kiểm tra cách ly. |
| P08 | 2–3 | Báo cáo và tiến bộ | WS-19, WS-21, WS-23, WS-47, WS-57 | So cùng bằng chứng với hai lịch sử luyện khác nhau. Kiểm tra kết luận, căn cứ, lộ trình và quyền xóa. |
| P09 | 2–3 | Kiểm chứng và bàn giao | Toàn bộ | Chạy hồi quy, tích hợp thật được phép, thử người dùng, cài mới và diễn tập quay lui trên bản ứng viên. |

Đọc [backlog](product-backlog.md) theo phụ thuộc trong từng mốc. Một WS có thể cần tích hợp lại ở mốc sau. Kiểm thử bằng fake từ đầu. Không coi hoàn tất P03 hay P06 là đủ phát hành.

## Tài liệu kỹ thuật cần đối chiếu

| Mốc | Trọng tâm rà soát |
|---|---|
| P01 | Kiểm tra [C4, ERD và sequence](../architecture/architecture-views.md), bảng trạng thái, wireframe và [OpenAPI](../api/openapi.yaml) cho một lượt nộp bài. |
| P02 | Theo [Clean Code và SOLID](../development/coding-conventions.md), dựng các module cần dùng, DB thử, migration, Compose và CI tối thiểu. |
| P03 | Xác nhận chiều phụ thuộc, kiểm thử hợp đồng và hai nhánh BE-101 qua API/UI. |
| P04 | Rà khóa, chuẩn hóa, phân quyền tệp và truy vấn Kanban theo [mô hình dữ liệu](../database/data-modeling.md). |
| P05 | Đối chiếu [quyết định chọn mẫu](../architecture/design-patterns.md) với cổng AI, ngữ cảnh và vai trò được cấp. |
| P06 | Kiểm tra sequence E1, trạng thái khi lỗi, tác động sau commit và số thông báo. |
| P07 | Đối chiếu snapshot, khóa sở hữu, nhánh riêng và hiệu lực thu hồi. |
| P08 | So truy vấn gốc với số liệu tổng hợp. Chỉ tạo cấu trúc đọc riêng khi đã xác định nhu cầu. |
| P09 | Đối chiếu [Cloud và DevOps](../deployment/cloud-devops.md) với bản dựng đã kiểm tra, môi trường thử và kế hoạch phục hồi. |

## Công việc chi tiết của lõi BE-101

Giữ D01–D14 để tra các kế hoạch cũ. Đây là mã công việc, không ấn định số ngày. D01 thuộc P01, D02 nối P01 và P02, D03 thuộc P02. D04–D14 thuộc P03. Dùng [AC-01–21 và AC-61](../requirements/acceptance-criteria.md) cho lõi này.

| ID | Việc chính | Bằng chứng để đóng việc |
|---|---|---|
| D01 | Tách ticket công khai và chính sách. Phỏng vấn thử nếu có người tham gia | Bản BE-101@1, ghi chú ẩn danh hoặc ghi chưa có mẫu |
| D02 | Chốt rubric, wireframe, hợp đồng HTTP và bootstrap repo | Mở được UI khung và điểm kiểm tra API, fixture T1–T7 |
| D03 | Tạo migration, seed, đăng nhập và kiểm tra quyền | Hai tài khoản demo, test AC-01–02 |
| D04 | Domain, FSM, tạo phiên và đọc ticket | Test mọi cạnh BR-03, AC-03–04 |
| D05 | Dùng fake hoàn thành hai nhánh tối giản, lưu lịch sử qua tải lại | Chạy thử AC-14, AC-15, AC-21 qua API |
| D06 | BA với fake, thêm lượt thật khi có quyền, ghép ngữ cảnh và bằng chứng | AC-05–07 với câu tương đương |
| D07 | Bản nộp, chống trùng, vòng đời tác vụ và hạn xử lý | AC-08–10, gồm gửi đồng thời |
| D08 | Review tĩnh và câu hỏi Tech Lead | AC-11–12, loại trích dẫn sai |
| D09 | Phản biện, sửa, bổ sung lời giải thích | AC-13–16 và AC-20 |
| D10 | Hoàn thiện UI báo cáo, lịch sử và khôi phục | AC-17–19, kiểm tra A và B |
| D11 | Chạy bộ AC của lõi trên một bản dựng | Ma trận test có bằng chứng, danh sách lỗi |
| D12 | Thử với người học hoặc kiểm tra chéo nếu chưa mời được | Ghi đúng loại dữ liệu, không thay thử nghiệm thật bằng ý kiến AI |
| D13 | Sửa lỗi, thử migration và chạy lại từ môi trường sạch | Nhật ký bản dựng ứng viên, cập nhật lệnh chạy |
| D14 | Xác minh lại trên bản cuối, chuẩn bị demo và bàn giao P04 | Kết quả theo AC, demo hai nhánh, giới hạn, phụ thuộc P04 |

## Khi chậm kế hoạch

Nếu D05 chưa khép được vòng giả, ưu tiên luồng đầu cuối trước khi tích hợp mô hình thật. Ghi nguyên nhân và điều chỉnh ước lượng sau mỗi mốc. Khi một điều kiện [phát hành](../testing/test-plan.md) chưa đạt, ghi rõ bản thử, lỗi và phần còn thiếu. Đổi phạm vi phải cập nhật đồng thời WS, UC, BR và AC.
