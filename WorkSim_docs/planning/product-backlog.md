# WorkSim · Backlog triển khai v0.3

[Danh mục chính thức](../product/full-feature-list.md) xác định phạm vi. Bảng v0.3 nối từng WS với [giai đoạn](sprint-plan.md), [yêu cầu](../requirements/PRD.md), [ca sử dụng](../requirements/full-use-cases.md), [luật chính](../requirements/business-rules.md) và [phép thử](../requirements/acceptance-criteria.md). Mọi dòng đang chờ triển khai. P01–P09 là các giai đoạn của v0.3. Phụ thuộc là thứ tự xây dựng, không buộc người học thực hiện tính năng tùy chọn. P01 chốt thiết kế, P09 xác minh toàn bộ. Dùng cột giai đoạn để tra [lộ trình học kỹ thuật](../learning/knowledge-roadmap.md). Kiến thức học cùng mỗi WS không tạo thêm chức năng hoặc điều kiện cho người thực tập.

| Giai đoạn | Chức năng | Cần trước | FR | UC | BR chính | AC |
|---|---|---|---|---|---|---|
| P02 | WS-01 · Đăng nhập và đăng xuất | — | FR-01 | UC-01 | BR-01 | AC-01, AC-02 |
| P02 | WS-49 · Đăng ký và hồ sơ cá nhân | WS-01 | FR-09 | UC-46 | BR-13 | AC-48 |
| P03 | WS-02 · Tạo phiên làm việc | WS-01 | FR-01 | UC-02, UC-03 | BR-02, BR-03 | AC-03 |
| P03 | WS-03 · Nhận ticket | WS-02 | FR-02 | UC-04, UC-05 | BR-04 | AC-04 |
| P03 | WS-04 · Hỏi BA bằng tiếng Việt | WS-03 | FR-03 | UC-06, UC-07 | BR-06 | AC-05, AC-06 |
| P03 | WS-05 · Làm rõ yêu cầu | WS-04 | FR-03 | UC-07 | BR-05, BR-06 | AC-07 |
| P03 | WS-06 · Khôi phục khi AI lỗi | WS-04 | FR-03, FR-05 | UC-06, UC-09, UC-10 | BR-09 | AC-08, AC-12 |
| P03 | WS-07 · Nộp bài Java | WS-03 | FR-04 | UC-08 | BR-07, BR-08 | AC-09, AC-10 |
| P03 | WS-08 · Review tĩnh | WS-06, WS-07 | FR-05 | UC-09 | BR-10 | AC-11, AC-12 |
| P03 | WS-09 · Phản biện bằng văn bản | WS-08 | FR-05 | UC-10 | BR-11 | AC-13, AC-16 |
| P03 | WS-10 · Sửa hoặc hoàn thành | WS-09 | FR-06 | UC-11 | BR-11 | AC-14, AC-15, AC-20 |
| P03 | WS-11 · Báo cáo task | WS-10 | FR-07 | UC-12 | BR-12 | AC-15, AC-17 |
| P03 | WS-12 · Lịch sử phiên | WS-02 | FR-08 | UC-13, UC-14 | BR-02 | AC-18, AC-19 |
| P04 | WS-13 · Kanban và chuỗi task | WS-03, WS-12, WS-50 | FR-11 | UC-15 | BR-15 | AC-22 |
| P04 | WS-17 · Nhập thay đổi GitHub | WS-07, WS-37 | FR-10 | UC-19 | BR-19 | AC-26 |
| P04 | WS-33 · Đánh giá đầu vào | WS-49 | FR-09 | UC-31 | BR-13 | AC-33 |
| P04 | WS-35 · Workspace | WS-13, WS-36 | FR-10 | UC-33 | BR-14 | AC-35 |
| P04 | WS-36 · Tài liệu dự án | WS-51 | FR-10 | UC-34 | BR-19 | AC-36 |
| P04 | WS-37 · Kho mã khởi đầu | WS-36 | FR-10 | UC-35 | BR-19 | AC-37 |
| P04 | WS-50 · Cấu hình kỳ thực tập | WS-49, WS-51, WS-33 | FR-09 | UC-47 | BR-14 | AC-49 |
| P04 | WS-51 · NovaTech và đội dự án | WS-01 | FR-09 | UC-48 | BR-14 | AC-50 |
| P05 | WS-14 · PM tương tác | WS-13, WS-38 | FR-12 | UC-16 | BR-16 | AC-23 |
| P05 | WS-34 · Onboarding | WS-50, WS-35, WS-53 | FR-09 | UC-32 | BR-14 | AC-34 |
| P05 | WS-38 · Hành vi và phối hợp AI | WS-06, WS-51 | FR-12 | UC-36 | BR-16 | AC-38 |
| P05 | WS-39 · Kênh trao đổi | WS-35, WS-38 | FR-10 | UC-37 | BR-19 | AC-39 |
| P05 | WS-41 · Senior Developer | WS-38, WS-39 | FR-12 | UC-39 | BR-16 | AC-41 |
| P05 | WS-44 · Cuộc họp bằng văn bản | WS-14, WS-39 | FR-10 | UC-41 | BR-19 | AC-43 |
| P05 | WS-53 · Mentor kiêm Supervisor | WS-38, WS-50 | FR-09 | UC-50 | BR-23 | AC-52 |
| P06 | WS-15 · Kích hoạt tình huống | WS-13, WS-52 | FR-13 | UC-17 | BR-17 | AC-24 |
| P06 | WS-16 · Tester và vòng đời lỗi | WS-08, WS-15, WS-38 | FR-11 | UC-18 | BR-18 | AC-25 |
| P06 | WS-18 · Sprint Review | WS-13, WS-11, WS-44 | FR-11 | UC-20 | BR-24 | AC-27 |
| P06 | WS-40 · Ước lượng và thời hạn | WS-13, WS-52 | FR-11 | UC-38 | BR-17 | AC-40 |
| P06 | WS-42 · Customer | WS-38, WS-15 | FR-12 | UC-40 | BR-16 | AC-42 |
| P06 | WS-45 · Thông báo | WS-39, WS-15 | FR-10 | UC-42 | BR-19 | AC-44 |
| P06 | WS-46 · Dashboard thực tập | WS-13, WS-45 | FR-09 | UC-43 | BR-14 | AC-45 |
| P06 | WS-48 · Quản lý thay đổi | WS-42, WS-40, WS-14 | FR-13 | UC-45 | BR-18 | AC-47 |
| P06 | WS-52 · Đồng hồ mô phỏng | WS-50, WS-13 | FR-13 | UC-49 | BR-17 | AC-51 |
| P07 | WS-20 · Bộ nhớ tự nguyện | WS-01, WS-12 | FR-15 | UC-22 | BR-20 | AC-29 |
| P07 | WS-22 · Decision Replay | WS-15, WS-54 | FR-14 | UC-24 | BR-21 | AC-31 |
| P07 | WS-54 · Practice và AI Mentor | WS-53, WS-20 | FR-14 | UC-51 | BR-21 | AC-53 |
| P07 | WS-55 · Bài tập có hướng dẫn | WS-54 | FR-14 | UC-52 | BR-21 | AC-54 |
| P07 | WS-56 · Phỏng vấn thử | WS-54 | FR-14 | UC-53 | BR-21 | AC-55 |
| P08 | WS-19 · Hồ sơ kỹ năng | WS-20, WS-11, WS-47 | FR-15 | UC-21 | BR-20 | AC-28 |
| P08 | WS-21 · Lộ trình cá nhân | WS-19, WS-55 | FR-15 | UC-23 | BR-20 | AC-30 |
| P08 | WS-23 · Phân tích tiến bộ | WS-19, WS-22 | FR-15 | UC-25 | BR-20 | AC-32 |
| P08 | WS-47 · Khung năng lực | WS-11, WS-18 | FR-16 | UC-44 | BR-22 | AC-46 |
| P08 | WS-57 · Đánh giá giữa và cuối kỳ | WS-47, WS-53, WS-48, WS-16, WS-46 | FR-16 | UC-54 | BR-24 | AC-56 |

AC-21 kiểm tra cả hai đường BE-101 bằng fake. AC-57–62 áp dụng xuyên chức năng. BR-01, BR-08, BR-09 và BR-23 áp dụng cho mọi thao tác thuộc phạm vi tương ứng. Chỉ đóng WS khi có bằng chứng cho điều kiện thành công và ngoại lệ.

## v1.0 · Nhóm và lớp học

| Mã | Ưu tiên | Hạng mục | Phụ thuộc | Kết quả kiểm tra dự kiến |
|---|---|---|---|---|
| WS-24 | Cao | UC-26 · Thư viện công ty, dự án và vai trò | 02,25 | Phiên mới giữ đúng mã đề và vai đã chọn dù thư viện thay đổi. |
| WS-25 | Cao | UC-27 · Soạn kịch bản | 15,11 | Sửa đề đã phát hành tạo phiên bản mới, phiên cũ vẫn đọc được. |
| WS-26 | Cao | UC-28 · Nhiều người cùng tham gia | 24,27 | Báo cáo nhóm chỉ gồm dữ liệu đã chia sẻ và đúng tác giả từng hành động. |
| WS-27 | Cao | UC-29 · Quản lý lớp và nhóm | 25,01 | Người ngoài lớp không xem được phiếu giao và danh sách thành viên. |
| WS-28 | P1 | UC-30 · Phản hồi của mentor | 27,11 | Thu hồi chặn lần mở mới. Nhận xét không ghi đè kết luận gốc. |

Các số phụ thuộc trong bảng v1.0 là mã WS. WS-25 cần có trước WS-24 và WS-27. Chỉ mở WS-26 sau khi kiểm chứng cô lập giữa các nhóm.

## Chưa xếp lịch · Chỉ nghiên cứu

| Mã | Giả thuyết | Phép thử nhỏ nhất | Điều kiện hoãn |
|---|---|---|---|
| WS-29 | Nói giúp giải thích lập luận rõ hơn | So cùng một bài bằng lời và văn bản với người đồng ý tham gia | Chi phí phiên âm cao, thiếu phương án văn bản hoặc chưa rõ cách giữ dữ liệu |
| WS-30 | Kết quả chạy thật giúp xử lý lỗi mà đọc tĩnh bỏ qua | Phân loại các lỗi không thể kết luận từ mẫu tĩnh. Đánh giá chi phí và cách ly trước khi thiết kế | Chưa có môi trường cách ly được thẩm định. Không chạy bài của người dùng trong v0.3 |
| WS-31 | Thành tích khuyến khích làm bài mới | Thử giao diện tiến độ với và không có huy hiệu | Chỉ tăng làm lại để lấy điểm |
| WS-32 | Hình ảnh văn phòng giúp nhận biết đúng vai | So thời gian tìm đúng người hỏi trên hai bản mẫu | Trải nghiệm chậm hơn hoặc khó dùng bằng bàn phím |
| WS-43 | HR chuyên trách có giá trị riêng | Đối chiếu với Supervisor đang phụ trách onboarding | Trùng trách nhiệm hoặc chưa có tiêu chí |

Trước khi đưa một ý tưởng vào bản phát hành, bổ sung UC, BR, AC, ảnh hưởng dữ liệu và phương án quay lui.
