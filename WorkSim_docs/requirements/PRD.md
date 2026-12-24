# WorkSim · PRD v0.3

**Phát hành đầu tiên · Adaptive Workplace Simulation · Đã chốt phạm vi, chưa triển khai.** [47 chức năng](../product/full-feature-list.md) · [Ca sử dụng](full-use-cases.md) · [Luật](business-rules.md) · [Nghiệm thu](acceptance-criteria.md)

## 1. Kết quả mong đợi

Người biết Java cơ bản vào vai Backend Developer Intern ở NovaTech. Sau khi tiếp nhận dự án Hotel Booking, họ biết tìm đúng người để hỏi, ước lượng công việc, xử lý thay đổi, bảo vệ quyết định kỹ thuật và lần lại hệ quả của một quyết định. Việc vận dụng được kỹ năng ở bài mới là giả thuyết cần thử.

**Giới hạn.** Một người học mỗi kỳ, một công ty, một dự án và một vị trí. Giao tiếp bằng văn bản tiếng Việt. Mỗi kỳ có 3–7 ngày mô phỏng, 5–7 nhiệm vụ liên kết và 3–5 tình huống có điều kiện trong mẫu. Bản tham chiếu dùng 5 ngày, 2 sprint, 6 nhiệm vụ và 4 tình huống. Thời lượng 20–30 phút chỉ dành cho BE-101. Xem [kỳ mẫu](../scenarios/internship.md).

## 2. Hành trình phát hành

1. Đăng ký hoặc dùng tài khoản demo. Chọn mục tiêu và mức hỗ trợ. Có thể làm bài đầu vào hoặc mở Practice ngay.
2. Chọn lịch thực tập. Đức, Mentor kiêm Internship Supervisor, giới thiệu NovaTech, tài liệu, kho mã Java mẫu, tiêu chí và các kênh liên hệ.
3. PM quản lý mục tiêu và tiến độ. Tech Lead phân công phần kỹ thuật trong backlog. BA trả lời theo chính sách, Senior hướng dẫn điều tra, Tester báo sai lệch có nguồn, Customer đề nghị thay đổi.
4. Người học ước lượng, họp, hỏi nếu cần, nộp bài và giải thích. Backend lưu quyết định theo phiên bản. Ưu tiên và phụ thuộc dự án quyết định việc nào có thể giao. Năng lực chỉ giúp chọn giữa việc phù hợp và điều chỉnh hỗ trợ.
5. Có thể sang Practice luyện một tình huống tương tự hoặc thử lại từ điểm lưu. Trở lại đúng task. Đồng hồ tiếp tục theo BR-17, không cộng kết quả luyện tập vào công việc.
6. PM tổng kết sprint. Supervisor trao đổi giữa kỳ, nhận tự đánh giá và công bố kết quả do backend xác định. Người học xem căn cứ và tùy chọn lưu hồ sơ để luyện tiếp.

## 3. Hợp đồng chức năng

[M1–M5](mvp-scope.md) là các bước kiểm chứng nội bộ. FR-01–08 giữ luồng [BE-101](use-cases.md) và dùng lại khi phù hợp với từng ticket. Tài khoản demo phục vụ kiểm thử. Trong kỳ, task có sẵn từ kế hoạch đã duyệt. Luồng khởi tạo riêng chỉ dùng cho bài độc lập.

| Mã | Yêu cầu bắt buộc | Ca sử dụng |
|---|---|---|
| FR-01 | Vào bằng tài khoản demo riêng, xem kịch bản và bắt đầu phiên có chủ sở hữu. | UC-01–03 |
| FR-02 | Đọc bối cảnh và nhận ticket công khai trước khi làm bài. | UC-04–05 |
| FR-03 | Hỏi BA nhiều lượt, chấp nhận cách diễn đạt tương đương, lưu căn cứ từng câu trả lời. | UC-06–07 |
| FR-04 | Nhận mã Java dạng văn bản và mô tả test, lưu bản nộp bất biến, chống gửi trùng. | UC-08 |
| FR-05 | Review tĩnh, dẫn chứng đúng phiên bản và đặt một câu hỏi phản biện. | UC-09–10 |
| FR-06 | Cho sửa khi có vấn đề hoặc hoàn thành ngay nếu đủ bằng chứng. | UC-11 |
| FR-07 | Báo cáo từng quy tắc, cách xử lý, điều chưa rõ và việc cần luyện tiếp. | UC-12 |
| FR-08 | Xem lịch sử, mở lại phiên đúng bước và giữ những lượt đã lưu. | UC-13–14 |
| FR-09 | Đăng ký, tiếp nhận, xem đội, cấu hình kỳ, dashboard và 1-1 với Supervisor. | UC-31–32, UC-43, UC-46–48, UC-50 |
| FR-10 | Workspace, tài liệu, kho mẫu, nhập GitHub có quyền, kênh chat, cuộc họp và thông báo. | UC-19, UC-33–35, UC-37, UC-41–42 |
| FR-11 | Kanban, ước lượng, quản lý bug có nguồn và tổng kết sprint. | UC-15, UC-18, UC-20, UC-38 |
| FR-12 | Điều phối bảy vai, xử lý trở ngại, hướng dẫn và đề nghị của khách hàng. | UC-16, UC-36, UC-39–40 |
| FR-13 | Kích hoạt sự kiện có điều kiện, quản lý giờ và xác nhận hệ quả thay đổi. | UC-17, UC-45, UC-49 |
| FR-14 | Luyện riêng với Mentor, bài tập, phỏng vấn thử và Decision Replay. | UC-24, UC-51–53 |
| FR-15 | Quản lý đồng ý, hồ sơ, độ khó, gợi ý và tiến bộ trên bài mới. | UC-21–23, UC-25 |
| FR-16 | Đánh giá theo ba nhóm năng lực và giải trình giữa, cuối kỳ. | UC-44, UC-54 |

## 4. Giới hạn trách nhiệm

Cùng một AI Mentor thuộc hai ngữ cảnh độc lập. Trong Simulation, Supervisor chỉ dùng bằng chứng công việc có quyền xem. Trong Practice, Mentor chỉ thấy nội dung học và phần khó khăn được phép chuyển. Lỗi khi học, từ chối ghi nhớ hoặc cần giúp đỡ không làm giảm kết quả thực tập. Các tác vụ phê duyệt và thay đổi trạng thái đều do backend kiểm tra theo [BR-13–24](business-rules.md).

## 5. Yêu cầu phi chức năng

| Mã | Yêu cầu kiểm chứng được | Kiểm tra |
|---|---|---|
| NFR-01 | Phiên, hội thoại, bản nộp và báo cáo chỉ hiển thị cho chủ sở hữu. Trình duyệt không nhận gói đáp án ẩn. | AC-02, AC-04 |
| NFR-02 | Tải lại trang giữ dữ liệu đã lưu. Gửi lại cùng thao tác không tạo bản ghi thứ hai. | AC-10, AC-17, AC-19 |
| NFR-03 | Mỗi lượt AI chờ tối đa 30 giây theo cấu hình demo. Lỗi có đường thử lại, không phạt người học. | AC-08, AC-12 |
| NFR-04 | Nhận xét phải truy được tới bằng chứng. Không chạy Java, không công bố kết quả chạy giả. | AC-09, AC-11, AC-20 |
| NFR-05 | Có thể kiểm thử toàn bộ hai nhánh bằng phản hồi AI giả lập, không cần khóa dịch vụ. | AC-21 |
| NFR-06 | Cô lập tài khoản, kỳ, phiên, vai, chế độ và nhánh. Thu hồi cả lượt đang xử lý. | AC-29, AC-31, AC-58–60 |
| NFR-07 | Hoàn thành luồng bằng bàn phím. Tải lại, đổi chế độ và thử lại không làm mất bài đã lưu. | AC-35, AC-51, AC-53, AC-62 |
| NFR-08 | Mỗi kết quả có nguồn, mã luật và phiên bản. Sự kiện gửi lặp không tạo hai tác động. | AC-24, AC-46, AC-56–61 |

### Tài liệu hỗ trợ triển khai

[Kiến trúc và sơ đồ](../architecture/architecture-views.md), [OpenAPI](../api/openapi.yaml), [thiết kế dữ liệu](../database/data-modeling.md) và [quy trình triển khai](../deployment/cloud-devops.md) cụ thể hóa các yêu cầu trên. [Lộ trình kỹ thuật P01–P09](../learning/knowledge-roadmap.md) dành cho người xây dựng hệ thống. FR-15 vẫn chỉ điều chỉnh sự phát triển kỹ năng của người thực tập.

## 6. Hoàn thành và giới hạn

Đối chiếu 47 WS với [backlog](../planning/product-backlog.md) và [điều kiện phát hành](../testing/test-plan.md). Phải có luồng hoàn chỉnh từ tiếp nhận đến kết quả, thử nghiệm người dùng, bằng chứng tích hợp, cài đặt và phục hồi. Mã WS thể hiện yêu cầu đã chốt, chưa xác nhận tính năng hoạt động.

**Thử nghiệm BE-101.** Mời 4–6 người học, chia theo mức kinh nghiệm. So sánh nhóm dùng checklist và nhóm dùng WorkSim. Sau BE-101, giao cùng một bài tính phí giao hàng chưa từng thấy. Người hướng dẫn thật chấm số nội dung chủ động hỏi (0–3), test biên đúng (0–2) và giải thích (0–1). Ghi thêm thời gian và số lần AI bịa quy tắc. Nếu nhóm dùng WorkSim hỏi tốt hơn mà chất lượng test không giảm, thử lại với mẫu lớn hơn. Điểm này thuộc nghiên cứu, tách khỏi báo cáo BE-101.

Đánh giá trải nghiệm cả kỳ riêng theo [kế hoạch nghiên cứu](../research/worksim/04-validation.md). Mở rộng nhiều vai thật, lớp học và tổ chức theo [đặc tả v1.0](full-product-prd.md).
