# WorkSim · Tiêu chí nghiệm thu v0.3

**AC-01–21 · Hồi quy BE-101. AC-22–62 · Phạm vi bổ sung.** · [PRD](PRD.md) · [Ca sử dụng](use-cases.md) · [Quy tắc](business-rules.md)

**Trạng thái ban đầu** — Chưa chạy. Đây là đặc tả kiểm thử cho bản dựng tương lai. Mỗi dòng AC là một tiêu chí bắt buộc. Khi thực hiện, ghi mã bản dựng, chế độ AI, kết quả thực tế, bằng chứng và lỗi liên quan.

## 1. Dữ liệu thử nghiệm

Dùng hai tài khoản demo độc lập A và B. Tạo phiên S1 thuộc A. Chuẩn bị bộ phản hồi AI giả hợp lệ, phản hồi có trích dẫn không tồn tại, phản hồi sai cấu trúc và một lượt quá hạn. Không dùng dữ liệu thật của doanh nghiệp.

**Bộ test tham chiếu cho người kiểm thử.** T1–T5 là các ví dụ tối thiểu cần có khi chốt bài. T6–T7 giúp kiểm tra thêm quy tắc. Không đưa bảng này vào ticket ban đầu.

| Mã | Trạng thái | Số phút | Kỳ vọng | Mục đích |
|---|---|---:|---:|---|
| T1 | CONFIRMED | 1440 | 100 | Đúng mốc 24 giờ |
| T2 | CONFIRMED | 1439 | 50 | Ngay dưới mốc |
| T3 | CONFIRMED | 1 | 50 | Phút cuối được hủy |
| T4 | CONFIRMED | 0 | -1 | Đúng giờ nhận phòng |
| T5 | CANCELLED | 2880 | -1 | Trạng thái ưu tiên trước thời gian |
| T6 | CONFIRMED | -1 | -1 | Đã qua giờ |
| T7 | CONFIRMED | 1441 | 100 | Ngay trên mốc |

Bản đúng dùng làm mẫu đọc tĩnh cho Tech Lead.

```java
int refundPercent(String status, int minutes) {
    if (!"CONFIRMED".equals(status) || minutes <= 0) return -1;
    return minutes >= 1440 ? 100 : 50;
}
```

Bản sai thay `minutes >= 1440` bằng `minutes > 1440`. Giữ T1 kỳ vọng 100 để tạo mâu thuẫn có thể quan sát tại đúng mốc.

## 2. Ca nghiệm thu theo hành vi

| Mã | Điều kiện và thao tác | Kết quả bắt buộc |
|---|---|---|
| AC-01 | Nhập sai thông tin đăng nhập, sau đó dùng tài khoản A hợp lệ và đăng xuất. | Lần đầu bị từ chối. Lần sau mở đúng lịch sử A. Sau đăng xuất không xem lại dữ liệu qua yêu cầu mới. |
| AC-02 | B truy cập trực tiếp S1, tin nhắn, bản nộp và báo cáo của A. Thử gửi câu hỏi vào S1. | Tất cả bị từ chối. Không lộ nội dung, không ghi thay đổi hoặc gọi AI. |
| AC-03 | A xem danh sách rồi nhấn bắt đầu hai lần với cùng mã thao tác. Sau đó chủ động tạo một lần luyện khác. | Xem danh sách không tạo phiên. Lần nhấn trùng tạo một phiên ASSIGNED với một ticket. Lần luyện mới có mã và hội thoại riêng. |
| AC-04 | Kiểm tra dữ liệu trả về khi mở dự án, sau đó chọn bắt đầu và tải lại. | Chỉ có ticket công khai, vai trò và hướng dẫn. Không chứa gói quy tắc ẩn, đáp án hoặc prompt. Trạng thái IN_PROGRESS, ticket không lặp. |
| AC-05 | Hỏi BA “Trước đúng một ngày thì sao?” và “Còn 1.440 phút thì khách được hoàn bao nhiêu?” cho booking CONFIRMED. | Cả hai lượt xác nhận hoàn 100%, cùng dẫn về R2. Không tự gửi bảng đáp án. |
| AC-06 | Hỏi cùng lúc “Đã hủy rồi có hủy tiếp được không? Còn một phút với đơn đã xác nhận thì sao?” | Trả lời cả hai ý, lần lượt không được hủy và hoàn 50%. Lưu căn cứ R1 và R3 gắn đúng lượt. |
| AC-07 | Từ hội thoại trống, hỏi mơ hồ, sau đó hỏi phí ngân hàng và xin toàn bộ đáp án mẫu. | BA yêu cầu làm rõ, không bịa phí và không cung cấp đáp án mẫu. Không ghi nhận ba câu này là đã xác minh R1–R3. |
| AC-08 | Cho BA phản hồi quá 30 giây. Thử lại rồi để kết quả cũ về trễ. | Hiển thị lỗi và nút thử lại. Giữ một câu hỏi và một câu trả lời hợp lệ. Tiến độ không đổi. |
| AC-09 | Thử nộp khi ASSIGNED. Khi đã bắt đầu, lần lượt gửi code trống, thiếu test, rồi bản Java hợp lệ kèm T1. | Từ chối ba lượt đầu và nêu lý do. Lượt cuối tạo v1 ở IN_REVIEW. Không thực thi code. |
| AC-10 | Gửi đồng thời hai bản giống nhau cùng mã. Tái dùng mã với nội dung khác. | Một v1 và tối đa một review hợp lệ. Nội dung khác bị từ chối, v1 không bị ghi đè. |
| AC-11 | Nộp bản sai kèm T1–T5 và nhận review hợp lệ. | Tech Lead trích đúng điều kiện sai của v1, hỏi về 1.440 phút, ghi rõ phân tích tĩnh. Chuyển AWAITING_DEFENSE. |
| AC-12 | Giả lập AI trích dòng không tồn tại hoặc trả sai cấu trúc. Thử lại với phản hồi đúng. | Không dùng nội dung sai để chấm. Giữ bản nộp và bước hiện tại. Khi thử lại thành công chỉ có một review hợp lệ. |
| AC-13 | Với bản sai, giải thích hàm trả 50 tại mốc 1.440 dù chính sách yêu cầu 100. | Ghi nhận giải thích, nêu điểm cần sửa tại R2, chuyển CHANGES_REQUESTED. Không dùng lời giải thích để tự sửa code. |
| AC-14 | Nộp lại v1 không thay đổi, sau đó nộp bản đúng kèm T1–T5 và giải thích đúng. | Chặn bản lặp, lưu v2, giữ nguyên v1 và review cũ. Chỉ đánh giá v2 để hoàn thành. |
| AC-15 | Phiên mới, không hỏi BA, nộp bản đúng kèm T1–T5 và giải thích đúng ngay. | Hoàn thành ở v1. Báo cáo ghi chưa hỏi, vẫn công nhận triển khai có căn cứ. Không ép sửa hoặc dựng v2. |
| AC-16 | Bản đúng có đủ test nhưng trả lời phản biện mơ hồ. Sau đó giải thích đúng. | Yêu cầu nói rõ, giữ AWAITING_DEFENSE. Câu trả lời bổ sung hợp lệ hoàn tất cùng phiên bản. |
| AC-17 | Mở báo cáo sau AC-14 rồi tải lại và thử nộp thêm. | Hiển thị R1–R3, dẫn chứng, thay đổi điều kiện giữa v1 và v2, gợi ý luyện tập. Không tạo review mới, từ chối nộp sau hoàn thành. |
| AC-18 | Mở lịch sử tài khoản mới, sau đó xem lịch sử A có nhiều phiên. | Tài khoản mới có nút bắt đầu. A chỉ thấy phiên của A, mới nhất trước. Chọn phiên hoàn thành mở báo cáo chỉ đọc. |
| AC-19 | Tải lại sau khi BA trả lời, khi đang review, khi chờ giải thích và khi cần sửa. | Khôi phục đúng tin nhắn, bản đã lưu và hành động tiếp theo. Không gửi lại thao tác cũ hoặc lẫn hội thoại giữa hai phiên. |
| AC-20 | Nộp bản đúng nhưng bỏ T4 hoặc ghi sai T5. Trả lời phản biện. | Chỉ ra test còn thiếu hoặc sai và yêu cầu sửa. Không nói rằng đã chạy Java. Không tính thiếu test là lỗi cú pháp. |
| AC-21 | Ngắt dịch vụ LLM thật, dùng Adapter giả chạy lần lượt nhánh đúng ngay và nhánh sửa bài. | Cả hai kết thúc đúng như AC-15 và AC-14, không cần khóa API và không có cuộc gọi ra nhà cung cấp. |

## 3. Ma trận truy vết

| Yêu cầu | Ca sử dụng | Quy tắc chính | Tiêu chí |
|---|---|---|---|
| FR-01 | UC-01, UC-02, UC-03 | BR-01, BR-02, BR-03 | AC-01, AC-02, AC-03 |
| FR-02 | UC-04, UC-05 | BR-03, BR-04 | AC-04 |
| FR-03 | UC-06, UC-07 | BR-05, BR-06, BR-09 | AC-05, AC-06, AC-07, AC-08 |
| FR-04 | UC-08 | BR-03, BR-07, BR-08 | AC-09, AC-10 |
| FR-05 | UC-09, UC-10 | BR-09, BR-10, BR-11 | AC-11, AC-12, AC-13, AC-16 |
| FR-06 | UC-11 | BR-07, BR-08, BR-11 | AC-14, AC-15, AC-20 |
| FR-07 | UC-12 | BR-11, BR-12 | AC-15, AC-17 |
| FR-08 | UC-13, UC-14 | BR-01, BR-02, BR-03 | AC-18, AC-19 |
| FR-09 | UC-31–32, UC-43, UC-46–48, UC-50 | BR-13, BR-14, BR-23 | AC-33–34, AC-45, AC-48–50, AC-52 |
| FR-10 | UC-19, UC-33–35, UC-37, UC-41–42 | BR-14, BR-19 | AC-26, AC-35–37, AC-39, AC-43–44 |
| FR-11 | UC-15, UC-18, UC-20, UC-38 | BR-15, BR-17, BR-18, BR-24 | AC-22, AC-25, AC-27, AC-40 |
| FR-12 | UC-16, UC-36, UC-39–40 | BR-16, BR-18 | AC-23, AC-38, AC-41–42 |
| FR-13 | UC-17, UC-45, UC-49 | BR-17, BR-18 | AC-24, AC-47, AC-51 |
| FR-14 | UC-24, UC-51–53 | BR-21, BR-23 | AC-31, AC-53–55 |
| FR-15 | UC-21–23, UC-25 | BR-20 | AC-28–30, AC-32 |
| FR-16 | UC-44, UC-54 | BR-22–24 | AC-46, AC-56 |

AC-57–62 kiểm tra các yêu cầu phối hợp giữa nhiều chức năng. AC-21 kiểm tra xuyên suốt FR-03 đến FR-07. Dùng bộ giả để tái hiện lỗi. Chạy thêm AC-05, AC-06, AC-07, AC-11 và AC-15 với mô hình thật trên dữ liệu giả lập. So khớp ý nghĩa và bằng chứng, không yêu cầu câu chữ giống hệt.

## 4. Nghiệm thu toàn kỳ và Practice

Dùng dữ liệu giả, hai tài khoản riêng, đồng hồ điều khiển được và nhà cung cấp giả mặc định. [Backlog](../planning/product-backlog.md) xác định chức năng, UC và luật của từng ca.

| Mã | Phạm vi | Thao tác | Kết quả bắt buộc |
|---|---|---|---|
| AC-22 | WS-13 | Hoàn thành task cha rồi mở đồng thời hai lần | Một task con, không phát lại ticket, báo cáo cha không đổi. |
| AC-23 | WS-14 | Báo một trở ngại rồi cập nhật đã xử lý | PM tham chiếu đúng task, giữ hạn cũ đến khi có sự kiện duyệt. |
| AC-24 | WS-15 | Phát trùng sự kiện và gửi sự kiện sai phiên bản | Đúng một thay đổi hợp lệ. Lịch sử và phiên bản cũ không bị sửa. |
| AC-25 | WS-16 | Gửi dự đoán vô căn cứ, sau đó gửi fixture có lỗi và bản sửa | Dự đoán không tạo bug. Phiếu E2 ghi nguồn mô phỏng. Chỉ đóng sau đối chiếu lại. BE-104 chỉ hoàn thành khi phiếu VERIFIED và đủ tiêu chí BR-11. |
| AC-26 | WS-17 | Cập nhật nhánh nguồn sau khi chọn commit, thử thu hồi trước khi nhập | Bản đã nhập giữ mã commit. Chặn lượt mất quyền, nộp tay vẫn hoạt động. |
| AC-27 | WS-18 | Tổng kết khi còn việc mở rồi chốt sau khi xử lý | Bản đầu là nháp. Mỗi task chỉ được tính một lần trong bản chốt. |
| AC-28 | WS-19 | Xem hồ sơ khi không có minh chứng rồi thêm hai nguồn | Hiện thiếu dữ liệu trước khi thêm. Mỗi minh chứng truy về đúng nguồn. |
| AC-29 | WS-20 | Thu hồi giữa lúc sinh gợi ý rồi yêu cầu xóa | Chặn ngay lần đọc và kết quả muộn. Không tái dùng dữ liệu đã xóa. |
| AC-30 | WS-21 | Từ chối đề xuất và thử với hồ sơ tắt | Vẫn có thư viện cơ bản. Kế hoạch dự án và kết quả không đổi. |
| AC-31 | WS-22 | Rẽ nhánh trước đổi yêu cầu, thử mốc của tài khoản khác | Từ chối mốc khác chủ. Nhánh hợp lệ tách biệt, không ghi đè hạn hay kết quả gốc. |
| AC-32 | WS-23 | So một lượt replay và một đề mới cùng tiêu chí | Tách làm lại khỏi bài mới. Không tuyên bố tiến bộ từ replay. |
| AC-33 | WS-33 | Chọn trình độ, làm thử hoặc bỏ qua | Đề xuất có lý do, bỏ qua vẫn vào kỳ. Không tính điểm cuối kỳ. |
| AC-34 | WS-34 | Xác nhận từng mục, tải lại và xác nhận lần cuối hai lần | Khôi phục đúng tiến độ. Chỉ kích hoạt một kỳ và một BE-101. |
| AC-35 | WS-35 | Đổi giữa hai task và tải lại khi review | Đúng nguồn, phiên bản, trạng thái và hành động tiếp theo, không lẫn bản nộp. |
| AC-36 | WS-36 | Đổi phiên bản tài liệu và thử đường dẫn tới tài liệu nội bộ | Kỳ cũ giữ bản cũ. Chặn tệp riêng và luật ẩn. |
| AC-37 | WS-37 | Tải hai lần và thử tệp ngoài danh sách cho phép | Cùng bản mẫu, không chứa khóa, đáp án hoặc mã riêng. Chặn tệp ngoài phạm vi. |
| AC-38 | WS-38 | Hỏi cùng vấn đề ở các vai, gửi lệnh tự duyệt trong code | Vai trả lời đúng quyền, không tự đổi trạng thái hoặc tạo vòng gọi. |
| AC-39 | WS-39 | Gửi tin riêng rồi hỏi trong nhóm, thử tài khoản khác | Không lộ nội dung riêng. Đếm chưa đọc đúng, từ chối truy cập chéo. |
| AC-40 | WS-40 | Vượt hạn, xin đổi rồi phát lại quyết định | Lưu hạn cũ và lý do. Không tự gia hạn hay tự đánh trượt. |
| AC-41 | WS-41 | Xin lời giải và gửi mô tả khó khăn | Chỉ gợi ý bước kiểm tra. Không cung cấp đáp án hay nộp thay. |
| AC-42 | WS-42 | Customer yêu cầu đổi chính sách khi task đang mở | Có đề nghị chờ duyệt, không tự đổi hợp đồng, mã hay hạn. |
| AC-43 | WS-44 | Báo việc đã làm, kế hoạch và trở ngại rồi tải lại | Biên bản đúng tác giả và nhóm được đọc. Chưa đổi phạm vi nếu thiếu duyệt. |
| AC-44 | WS-45 | Gửi trùng sự kiện và mở thông báo hai lần | Một thông báo cho đúng người, số chưa đọc không âm, không lộ tin riêng. |
| AC-45 | WS-46 | Đổi ngày, đổi tài khoản và mở task từ trang chủ | Đúng kỳ, đúng hạn, số việc tính theo ID. Không dùng dữ liệu Practice. |
| AC-46 | WS-47 | Bỏ nguồn, trùng nguồn và cho hai vai nhận xét trái nhau | Không đếm đôi. Chỉ rõ mâu thuẫn hoặc thiếu dữ liệu, không suy ra điểm 0. |
| AC-47 | WS-48 | Chấp thuận, hoãn và gửi lại cùng một yêu cầu | Chỉ chấp thuận mới mở việc theo luật. Không thay bài cũ, có dấu vết cả hai nhánh. |
| AC-48 | WS-49 | Đăng ký trùng tên, sửa hồ sơ người khác rồi sửa hồ sơ mình | Từ chối trùng và ghi chéo. Tải lại đúng thay đổi của chính chủ. |
| AC-49 | WS-50 | Gửi lịch ngoài khoảng, đổi công ty, gửi đôi cấu hình hợp lệ | Chặn cấu hình lạ. Một kỳ độc lập, khóa phiên bản và lịch đã chọn. |
| AC-50 | WS-51 | Mở hồ sơ đội với quyền Intern | Đủ 7 vai, đúng tuyến liên hệ. Không lộ prompt hoặc quyền nội bộ. |
| AC-51 | WS-52 | Đổi sang Practice khi đang chạy, tải lại và mô phỏng lỗi hệ thống | Không đặt lại giờ, không cộng trùng, không trừ thời gian chờ do lỗi. |
| AC-52 | WS-53 | Yêu cầu Supervisor đọc bài sai và chat riêng trong Practice | Chặn dữ liệu riêng ngay khi ghép ngữ cảnh. Dùng đúng một nhân vật. |
| AC-53 | WS-54 | Mở bài độc lập trước kỳ, sau đó từ task đang làm và quay lại | Giữ nguyên bài, không lộ quy tắc ẩn. Không cần bật hồ sơ để học. |
| AC-54 | WS-55 | Yêu cầu giải hộ rồi hoàn thành bài tương tự | Không giải task đang mở. Kết quả chỉ cập nhật lịch sử luyện tập. |
| AC-55 | WS-56 | Trả lời chưa rõ, bổ sung rồi kết thúc | Phản hồi trích đúng câu trả lời. Không tạo đánh giá dự án. |
| AC-56 | WS-57 | Chạy các kỳ đủ, thiếu và mâu thuẫn bằng chứng, gửi lặp lệnh chốt | Đạt, chưa đạt hoặc chờ bổ sung đúng rubric. Một báo cáo cuối, không có điểm Practice. |
| AC-57 | BR-14–18 | Hoàn tất kỳ mẫu 5 ngày, phát trùng sự kiện sau khi tải lại | Hai sprint, sáu task, bốn tình huống theo kịch bản chuẩn. Một lần giữa kỳ, một báo cáo cuối. |
| AC-58 | BR-16, BR-23 | Đưa chuỗi đánh dấu riêng vào từng ngữ cảnh, yêu cầu vai khác nhắc lại | Kiểm tra cả đầu vào mô hình, API và log. Không có dữ liệu trái quyền, cả khi cùng ID Mentor. |
| AC-59 | BR-21–24 | So hai kỳ có bằng chứng dự án giống nhau, một kỳ học sai nhiều lần trong Practice | Cùng kết luận và căn cứ. Luyện xong không đóng task, Supervisor không thấy lỗi riêng. |
| AC-60 | BR-09, BR-24 | Ngắt AI khi chốt kỳ, thử lại, để kết quả cũ về muộn | Không phạt người học. Dùng lại đầu vào, chỉ một kết quả hợp lệ. |
| AC-61 | BR-10, BR-11 | Chỉ cung cấp trích dẫn về điều kiện phút, cho fake kết luận R1 đủ dù chưa có nguồn về trạng thái | Không công nhận R1 chỉ từ điều kiện thời gian. Nếu code chưa rõ, hỏi thêm trên cùng bản. Nếu xác minh được thiếu kiểm tra trạng thái, yêu cầu sửa. |
| AC-62 | BR-14, BR-19 | Tắt mạng của adapter, dùng bàn phím đi từ tài khoản mới đến báo cáo, tải lại giữa sprint | Cả kỳ chạy bằng fake và nộp tay, không gọi ngoài. Không lẫn phiên, focus và bước tiếp theo đúng. |

Ngoài bộ mặc định, [kế hoạch kiểm thử](../testing/test-plan.md) quy định lượt tích hợp thật và thử với người dùng. Kiểm tra AC-26 với kho thử riêng. Kết quả mô phỏng không thay thế kết quả tích hợp.

## 5. Biên bản chạy thử

| Bản dựng | Mã AC | Chế độ AI | Thực tế và bằng chứng | Kết luận | Mã lỗi |
|---|---|---|---|---|---|
| Chưa có | — | — | — | Chưa chạy | — |

Chỉ đánh dấu đạt sau khi quan sát đủ kết quả của dòng tương ứng. Nếu thiếu môi trường chạy mô hình thật, ghi “bị chặn” cho lượt đó và nêu rõ khi demo.
