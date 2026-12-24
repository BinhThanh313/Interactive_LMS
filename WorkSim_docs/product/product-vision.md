# WorkSim · Tầm nhìn sản phẩm

[Tổng quan](product-overview.md) · [Danh mục v0.3](full-feature-list.md) · [Lộ trình](product-roadmap.md)

## Tầm nhìn

WorkSim giúp người học luyện cách ra quyết định trong môi trường làm việc trước khi quyết định đó ảnh hưởng đến khách hàng, đồng nghiệp hoặc hệ thống thật. Người học có thể hỏi, thử một cách làm, nhìn thấy hệ quả và làm lại với hiểu biết tốt hơn.

**Dấu hiệu thành công quan trọng nhất** là khi gặp một nhiệm vụ mới, người học tự nhận ra thông tin còn thiếu, hỏi đúng người và chuyển câu trả lời thành một kết quả có thể kiểm tra.

## Bắt đầu từ một quyết định nhỏ

Một thực tập sinh nhận yêu cầu “Tính tỷ lệ hoàn tiền khi khách hủy phòng”. Bạn ấy viết hàm đúng cú pháp và kiểm tra trước hai ngày, trước một giờ. Cả hai ví dụ đều hợp lý. Khi Tech Lead hỏi “Nếu còn đúng 24 giờ thì sao?”, bạn ấy mới nhận ra chưa từng xác nhận thời điểm chuyển mức hoàn tiền với BA.

WorkSim tạo cơ hội để người học lần lại câu hỏi đã bỏ sót, kiểm tra điều kiện trong hàm rồi bổ sung một test ở đúng ngưỡng. Khi chuyển sang bài tính phí giao hàng, người học có thể vận dụng cùng thói quen để làm rõ đơn đúng ngưỡng miễn phí.

## Đối tượng và giá trị mong đợi

| Nhóm | Công việc họ cần hoàn thành | Dấu hiệu sản phẩm hữu ích |
|---|---|---|
| Sinh viên CNTT cuối khóa, Fresher | Tự xử lý một ticket khi chưa có đồng nghiệp thật để hỏi và review | Chủ động làm rõ điều kiện, đưa ra test và giải thích được quyết định |
| Mentor và giảng viên | Nhận ra người học vướng ở việc đọc đề, giao tiếp hay triển khai | Có thể chỉ đúng lượt trao đổi, đoạn code hoặc test cần thảo luận |
| Đơn vị đào tạo và đội kỹ thuật | Tổ chức tình huống luyện tập nhất quán cho người mới | Có thể dùng lại kịch bản và kiểm tra căn cứ của nhận xét qua nhiều lượt |

v0.3 phục vụ một người học tại NovaTech. Mentor AI kiêm Supervisor, người hướng dẫn thật chỉ tham gia nghiên cứu ngoài ứng dụng. Vai người thật, nhóm và tổ chức thuộc v1.0.

## Tính chân thực và không gian học riêng

Trong Simulation, ưu tiên dự án, hạn và phụ thuộc chi phối công việc. Nếu khách muốn đổi luật trước bàn giao, người học phải cân nhắc ảnh hưởng và trao đổi với PM. Hệ thống chỉ dùng mức sẵn sàng để chọn việc tương đương hoặc cách hỗ trợ. Điểm yếu SQL không tự sinh ra sự cố trong dự án.

Trong Practice, người học có thể chủ động luyện SQL, xin gợi ý hoặc thử lại một quyết định. Lợi ích cần thấy là khả năng vận dụng trên một nhiệm vụ khác. Supervisor không dùng dữ liệu học riêng để chấm công việc.

## Định vị và lựa chọn thiết kế

WorkSim tập trung vào mối liên hệ giữa lời trao đổi và sản phẩm người học nộp. Sau mỗi lượt, người học cần tìm được câu trả lời cho ba câu hỏi.

1. Mình đã xác minh điều gì và còn giả định điều gì?
2. Giả định nào đã ảnh hưởng đến kết quả xử lý?
3. Lần tới mình có thể dùng câu hỏi hoặc phép thử nào để phát hiện sai lệch sớm hơn?

Hội thoại với nhiều vai AI là phương tiện tạo tình huống. Giá trị riêng cần kiểm chứng là khả năng chuyển điều đã học sang nhiệm vụ khác. Nếu checklist đơn giản mang lại kết quả tương đương với ít thời gian hơn, giữ checklist ở bước đó.

## Nguyên tắc phát triển

- **Phản hồi có bằng chứng.** Mọi nhận xét phải chỉ về nội dung có thật trong phiên. Khi chưa đủ dữ liệu, yêu cầu giải thích thêm.
- **Tôn trọng nhiều cách làm đúng.** Người học có thể hỏi nhiều ý một lúc hoặc xử lý đúng ngay. Đánh giá việc làm rõ yêu cầu tách biệt với tính đúng của bài.
- **Kịch bản có giới hạn.** Người thiết kế xác định chính sách, quyền truy cập và điều kiện chuyển bước. AI linh hoạt trong cách trao đổi.
- **Cho phép sửa sai.** Giữ lịch sử phiên bản để người học thấy mình đã thay đổi quyết định nào. Không tạo lỗi giả để kéo dài buổi học.
- **Tôn trọng dữ liệu cá nhân.** Dùng dự án giả lập. Chia sẻ báo cáo cho người khác phải là một lựa chọn rõ ràng của người học khi chức năng này được phát triển.

## Đo tiến bộ

Trong thử nghiệm đầu, mời 4–6 người đã biết Java, cân bằng kinh nghiệm giữa nhóm dùng WorkSim và nhóm dùng checklist. Sau cùng một bài tập, giao một tình huống mới về phí giao hàng. Người hướng dẫn thật chấm theo cùng tiêu chí, ẩn thông tin nhóm nếu có thể.

| Phép đo | Cách đọc kết quả |
|---|---|
| Nội dung chủ động làm rõ, 0–3 | Ghi nhận ba ý về trạng thái đơn, giá trước hay sau giảm và trường hợp đúng ngưỡng |
| Test biên, 0–2 | Mỗi ví dụ đúng tại 500.000 và 499.999 đồng được một điểm |
| Khả năng giải thích, 0–1 | Nêu được ví dụ cho thấy dùng sai giá trị đơn làm thay đổi phí |
| Chi phí và chất lượng | Ghi thời gian, số lần AI trả lời sai chính sách, số nhận xét thiếu dẫn chứng và chi phí mỗi phiên |

Đây là thước đo nghiên cứu trên bài mới. Báo cáo BE-101 vẫn mô tả bằng chứng cho từng kỹ năng. Nếu nhóm WorkSim hỏi tốt hơn mà chất lượng test không giảm, lặp lại trên mẫu lớn hơn. Nếu cả hai nhóm đạt tối đa, đổi bài thử trước khi kết luận. Chưa có kết quả thực nghiệm.

## Giới hạn của lời hứa

WorkSim mô phỏng quy trình do nhóm thiết kế chọn. Hoàn thành một bài chưa đủ để chứng nhận năng lực nghề nghiệp hoặc quyết định tuyển dụng. Chỉ mở rộng sang vị trí khác khi có người hiểu công việc xác nhận kịch bản và có cách đánh giá quan sát được.
