# 04 · Kiểm chứng nhu cầu và giá trị của AI

**Trạng thái** — Kế hoạch đề xuất, chưa có người tham gia hay kết quả đo. Thử nghiệm nhỏ dùng để phát hiện vấn đề thiết kế. Không suy rộng ra toàn bộ sinh viên.

## Phỏng vấn trước khi lập trình

Mời 4–6 sinh viên đã từng viết API và 1–2 lập trình viên từng nhận hoặc giao task. Xin phép trước khi lưu ghi chú. Dùng mã P01, P02… và dữ liệu giả lập. Không thu mã nguồn, ticket hoặc hội thoại nội bộ.

1. Sinh viên kể lại lần gần nhất gặp đề bài thiếu thông tin. Bạn đã kiểm tra với ai, đã tự giả định gì và có phải sửa lại không?
2. Đưa riêng phần BE-101 dành cho người học. “Nếu bắt đầu bây giờ, bạn sẽ làm gì trước?” Để người thử tự lựa chọn, ghi câu hỏi đầu tiên và lý do.
3. Developer kể một lần gần đây phải yêu cầu người mới sửa bài. Bằng chứng nào cho thấy họ hiểu sai nghiệp vụ?
4. Đưa kịch bản đầy đủ cho mentor sau khi họ trả lời. Thông tin nào cần công khai ngay từ đầu? Hành vi nào của BA hoặc Tech Lead thiếu thực tế?

## Thử nghiệm so sánh

Chia đều người học theo mức kinh nghiệm rồi phân vào hai nhóm. Mỗi người có 20 phút làm BE-101. Nhóm A có checklist và chính sách viết sẵn. Nhóm B dùng hội thoại BA và phản biện của Tech Lead. Giữ cùng nhiệm vụ, dữ liệu và thời gian. So sánh hai trải nghiệm trọn gói, chưa tách được tác dụng riêng của từng Agent.

Sau đó, cả hai nhóm làm bài mới trong 10 phút với cùng một người đóng vai BA. Phiếu giao việc chỉ ghi “Tính phí giao hàng theo giá trị đơn”. BA giữ ba quy tắc giả lập và trả lời khi được hỏi. Đơn bị hủy không tính phí. Đơn hợp lệ từ 500.000 đồng sau giảm giá được miễn phí. Dưới ngưỡng thu 30.000 đồng.

## Chấm bài mới bằng bằng chứng

| Nội dung | Cách chấm |
|---|---|
| Làm rõ yêu cầu, 0–3 | Mỗi nội dung đã hỏi được 1 điểm, gồm trạng thái hợp lệ, giá trước hay sau giảm và cách xử lý đúng ngưỡng. |
| Kiểm thử, 0–2 | 1 điểm nếu có test đúng 500.000 đồng và 1 điểm nếu có test 499.999 đồng kèm kết quả đúng. |
| Giải thích, 0–1 | 1 điểm nếu giải thích được vì sao dùng giá trước giảm có thể tính sai phí, kèm ví dụ. |

Ghi riêng thời gian, số lần AI đưa sai quy tắc và nhận xét thiếu bằng chứng. Nếu được, nhờ mentor chấm ẩn nhóm. Không để AI tự xác nhận chất lượng phản hồi của chính nó.

| Mã | Nhóm | Kinh nghiệm | Hỏi /3 | Test /2 | Giải thích /1 | Phút | Lỗi và bằng chứng |
|---|---|---|---|---|---|---|---|
| Chưa thu thập | — | — | — | — | — | — | — |

## Quyết định sau thử nghiệm

- Sửa ngay bất kỳ trường hợp nào BA bịa chính sách hoặc reviewer nói đã chạy code. Chạy lại bộ tình huống cố định trước khi mời người tiếp theo.
- So sánh điểm từng người, trung vị theo nhóm và thời gian. Nếu nhóm B chủ động hỏi nhiều hơn trên bài mới và không giảm chất lượng test, thử lại với mẫu lớn hơn.
- Nếu checklist tương đương hoặc tốt hơn, xem lại chi phí và thời gian hội thoại. Nếu cả hai nhóm đạt tối đa, nâng độ khó trước khi rút kết luận.

## Thử trải nghiệm cả kỳ v0.3

Dùng [NT-HOTEL@1](../../scenarios/internship.md) với dữ liệu giả sau bài chuyển giao hoặc với một nhóm độc lập để tránh gợi ý trước. Ghi rõ người nào hoàn thành trọn kỳ, người nào chỉ thử một đoạn. Trao đổi với người từng hướng dẫn thực tập về tính hợp lý của phân công, phản hồi và điều kiện kết thúc.

- Không nhắc tên người cần hỏi. Quan sát cách người học tìm tài liệu, báo tác động E1, trao đổi với Tester và xin dời hạn.
- Cho chọn luyện riêng rồi quay lại dự án. Hỏi người học điều gì đã thay đổi, thời gian được tính ra sao và Supervisor thấy dữ liệu nào. Không chép nội dung chat riêng.
- Khi xem kết quả, yêu cầu người học tìm một nguồn chứng minh và nêu cách giải trình nếu có sai sót. Ghi nhầm lẫn, điểm bỏ dở, lỗi hệ thống và phản hồi trái dự đoán vào [phiếu riêng](../../reports/user-feedback.md).

Đây là kế hoạch thử, chưa có kết quả về tính chân thực hoặc hiệu quả học tập.
