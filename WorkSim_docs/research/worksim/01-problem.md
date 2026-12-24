# 01 · Lập trình viên mới gặp khó ở đâu?

## Người dùng mục tiêu

Sinh viên năm cuối hoặc lập trình viên mới đã viết được API và biết kiểm thử cơ bản, nhưng ít có dịp nhận ticket chưa đầy đủ và làm việc với người phụ trách nghiệp vụ. Người mới học cú pháp Java cần bài học khác vì lỗi cú pháp có thể che mất khó khăn cần đo.

**Nhu cầu giả định của người học** — Khi nhận yêu cầu “cho phép hủy đặt phòng”, tôi muốn biết cần hỏi gì trước khi viết code và làm sao chứng minh cách hiểu của mình đúng.

## Bằng chứng hiện có

[Begel và Simon, ACM SIGCSE 2008](https://www.microsoft.com/en-us/research/publication/struggles-of-new-college-graduates-in-their-first-software-development-job/) quan sát tám nhân viên mới tốt nghiệp tại Microsoft trong sáu tháng đầu, với tổng cộng 85 giờ quan sát. Nghiên cứu ghi nhận trở ngại về giao tiếp, cộng tác, kỹ thuật, nhận thức và làm quen môi trường. Điều này gợi ý nên đưa tương tác với đồng nghiệp vào bài tập lập trình.

Mẫu nhỏ, từ một công ty và đã lâu. Nghiên cứu không cho biết bao nhiêu sinh viên Việt Nam gặp vấn đề, hoặc liệu AI có giúp họ tiến bộ. Việc người phát triển dự án còn băn khoăn về quy trình doanh nghiệp là động lực khảo sát, chưa đủ để suy rộng ra thị trường.

## Các giả thuyết cần quyết định bằng quan sát

| Giả thuyết | Hành vi cần ghi nhận | Dấu hiệu cần đổi hướng |
|---|---|---|
| H1. Người mới tự điền yêu cầu còn thiếu | Viết công thức hoàn tiền trước khi hỏi mốc thời gian và điều kiện | Đa số xác định đúng điều còn thiếu nhưng không biết viết test. Chuyển trọng tâm sang kiểm thử. |
| H2. Người học cần thấy hậu quả của giả định | Sau khi thấy giao dịch sai ở đúng mốc 24 giờ, họ giải thích và bổ sung test biên | Người học chỉ sao chép đáp án. Thử yêu cầu dự đoán kết quả trước khi nhận gợi ý. |
| H3. Hội thoại đem lại giá trị hơn đọc checklist | Ở bài mới, nhóm luyện với BA tự đặt thêm câu hỏi phù hợp | Checklist cho kết quả tương đương với ít thời gian hơn. Giữ bản đơn giản. |

## Phạm vi tác động

Người học nhận lại một câu hỏi cần cải thiện, một ví dụ gây lỗi và một bài thử lại. Mentor xem được bằng chứng để nhận xét đúng chỗ. Chưa dùng điểm để tuyển dụng hoặc cấp chứng nhận. [Kế hoạch kiểm chứng](04-validation.md) mô tả cách đánh giá ở một bài mới.
