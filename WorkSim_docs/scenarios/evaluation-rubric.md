# Đánh giá theo bằng chứng

Mục đích là xác định bước luyện tiếp. Không cộng điểm tổng, không chấm số lượt chat. [BR-11 và BR-12](../requirements/business-rules.md) áp dụng cho BE-101. Phần cuối hướng dẫn đánh giá cả kỳ.

| Trục | Dữ kiện cần có | Ví dụ nhận xét phù hợp |
|---|---|---|
| Xác minh yêu cầu | Cặp tin nhắn BA theo R1–R3. Với mỗi ý ghi đã hỏi hoặc chưa hỏi | “Em đã xác nhận mốc 24 giờ nhưng chưa hỏi trạng thái nào được hủy.” |
| Triển khai | Trích đoạn của bản đang xét. Đánh giá riêng R1, R2, R3 | “v1 dùng > ở dòng 3 nên đúng 1.440 phút đi vào nhánh 50.” |
| Test | T1–T5 đúng, mọi test thêm đều nhất quán | “Bộ test chưa có trường hợp đúng giờ nhận phòng.” |
| Giải thích | Câu trả lời chỉ ra nhánh, kết quả và lý do | “Em đã phân biệt được điều kiện hợp lệ và mức hoàn.” |

## Quyết định sau phản biện BE-101 theo thứ tự ưu tiên

1. Dữ liệu AI không hợp lệ, hết thời gian hoặc sai nguồn → RETRYABLE. Không ghi lỗi cho người học.
2. Bằng chứng chỉ ra sai code, test sai hoặc thiếu test bắt buộc → CHANGES_REQUESTED. Nêu đúng chỗ cần sửa, không thay code.
3. Chưa hiểu được ý nghĩa đoạn code hoặc lời giải thích → AWAITING_DEFENSE. Yêu cầu giải thích thêm, không kết luận từ việc thiếu bằng chứng.
4. Đủ căn cứ R1–R3, test và giải thích → COMPLETED, bất kể số câu hỏi đã đặt.

Duyệt test bằng bảng quy tắc [BR-05](../requirements/business-rules.md) trên đầu vào, không chạy hàm Java. Hai test trùng đầu vào không bù cho một test thiếu. Nếu hai kỳ vọng trái nhau thì ít nhất một test sai.

## Ví dụ báo cáo sau lần sửa

| Ý | Hỏi BA | Bằng chứng triển khai | Bằng chứng test |
|---|---|---|---|
| R1 | Chưa hỏi | v2 dòng 2 loại trạng thái sai hoặc phút không dương | T4 và T5 |
| R2 | Tin m3 và m4 | v1 dòng 3 dùng >, v2 đổi sang >= | T1 |
| R3 | Chưa hỏi | v2 dòng 3 trả 50 sau hai bước kiểm tra | T2 và T3 |

Ví dụ dùng [mẫu hàm tham chiếu](../requirements/acceptance-criteria.md). Lời khuyên tiếp theo là thử viết thêm một ví dụ ngay phía bên kia ngưỡng trước khi sửa điều kiện. Chỉ số 0–6 của nghiên cứu chuyển giao kỹ năng thuộc bài khác, không hiển thị như điểm BE-101.

## Đánh giá kỳ NT-HOTEL@1 · BR-22–24

Đề xuất rubric phiên bản 1 để kiểm thử và hiệu chỉnh cùng người hướng dẫn. Công bố các nhóm và điều kiện cho người học khi onboarding. Không dùng điểm tổng, tốc độ hay số lượt chat để tự động quyết định.

| Nhóm | Dữ kiện cần đối chiếu | Người cung cấp nhận xét |
|---|---|---|
| Kỹ thuật | Báo cáo các task bắt buộc, thay đổi có nguồn và test đúng tiêu chí từng bài | Tech Lead và Tester |
| Tác phong nghề nghiệp | Một lần ước lượng hoặc cập nhật tiến độ, cách báo tác động khi thay đổi và nội dung bàn giao | PM và BA |
| Giải quyết vấn đề | Chỉ ra nguyên nhân sai lệch ở BE-104, cách sửa và test ngăn lặp lại | Senior, Tech Lead và Tester |

Customer chỉ nói về nhu cầu và hành vi mong đợi. Supervisor dẫn buổi trao đổi. Một phát hiện phải trỏ tới đúng phiên bản, tác giả, thời điểm và mục tiêu. Nhiều người trích cùng nguồn chỉ tính là một bằng chứng. Cho phép cách làm tương đương nếu có căn cứ. Phần tự đánh giá hỗ trợ giải trình, không tự biến bài thiếu thành đúng.

| Ưu tiên | Tình huống | Xử lý |
|---|---|---|
| 1 | Dữ liệu sai, mất nguồn, lỗi AI hoặc mâu thuẫn chưa giải quyết | Chờ bổ sung hoặc thử lại, không ra kết luận cuối. |
| 2 | Giữa kỳ | Nêu điều đã làm được, điều cần bổ sung và hành động tiếp. Không quyết định đạt. |
| 3 | Cuối kỳ còn nhiệm vụ bắt buộc dở đã được người học xác nhận kết thúc hoặc một tiêu chí có thiếu sót xác minh được sau giải trình | NOT_PASSED, ghi rõ căn cứ và cách luyện. Đơn thuần chưa quan sát được không phải thiếu sót. |
| 4 | Còn nhóm thiếu căn cứ để kết luận | NEEDS_EVIDENCE, nêu nguồn cần bổ sung. |
| 5 | Hoàn thành mọi nhiệm vụ bắt buộc trong kế hoạch đã duyệt và đủ cả ba nhóm | PASSED, ghi nhận ít nhất một quyết định có căn cứ và bước tiếp theo. |

Sau khi xác nhận cuối kỳ, lưu bất biến kết luận và phiên bản luật. Chỉ backend ghi trạng thái. Không sử dụng dữ liệu Practice, bài đầu vào hay hồ sơ tự nguyện làm căn cứ đánh trượt hoặc cho qua. Không dùng kết quả cho quyết định tuyển dụng.
