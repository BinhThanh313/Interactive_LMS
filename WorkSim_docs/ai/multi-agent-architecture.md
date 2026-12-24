# WorkSim · Bảy vai AI trong v0.3

[Hành vi theo vai](agent-design.md) · [Xử lý tác vụ](agent-workflow.md) · [Kỳ mẫu](../scenarios/internship.md)

Một người thật tương tác với bảy nhân vật AI. Vai trò là phạm vi trách nhiệm, có thể dùng chung nhà cung cấp mô hình. Bộ điều phối, đồng hồ và bộ đánh giá là thành phần backend. Đức xuất hiện trong hai chế độ với hai tập quyền tách biệt.

## Ma trận ngữ cảnh

| Vai | Nhận tối thiểu | Có thể đề xuất | Chặn |
|---|---|---|---|
| Minh · PM | Mục tiêu, tiến độ, vướng mắc đã báo, lịch | Ưu tiên, phản hồi hạn, tổng kết sprint, mẫu BR-04 | Tự sửa hợp đồng, tự duyệt task, đọc nhật ký riêng |
| Linh · BA | Câu hỏi, chủ đề, chính sách liên quan do backend chọn | Làm rõ và xác nhận thay đổi | Source code, bộ test ẩn, lời giải |
| Huy · Tech Lead | Backlog khả dụng, bản nộp, test công khai, đối chiếu đã tính và luật được cấp | Phân công, review tĩnh, câu hỏi và nhận xét kỹ thuật | Thực thi code, quyết định cuối kỳ |
| Nam · Senior Developer | Phần khó khăn và đoạn mã người học chọn chia sẻ | Gợi ý cách điều tra, nhận xét quá trình hỗ trợ | Nộp thay, tiết lộ đáp án |
| Trang · Tester | Nguồn sai lệch được duyệt, kỳ vọng và phiên bản | Phiếu lỗi và kết quả đối chiếu | Bịa lần chạy, phát test ẩn, đổi trạng thái trực tiếp |
| An · Customer | Bối cảnh kinh doanh và nhu cầu của tình huống | Đề nghị thay đổi và phản hồi nghiệp vụ | Code, lịch sử riêng, tự thay hạn |
| Đức · Mentor kiêm Supervisor | Simulation chỉ có mục tiêu, bằng chứng công việc được duyệt và tự đánh giá. Practice chỉ có dữ liệu luyện tập được cấp. | Onboarding, 1-1, trình bày kết quả trong kỳ. Đào tạo riêng trong Practice. | Hợp nhất hai lịch sử, quyết định đạt hoặc truy cập lời giải ẩn |

## Một thay đổi đi qua nhiều vai

1. Backend tiếp nhận sự kiện đủ điều kiện từ kịch bản, cấp cho Customer đề nghị đã duyệt.
2. BA diễn giải phần liên quan. Người học đánh giá ảnh hưởng, PM nhận báo cáo. Backend kiểm tra nhánh đã duyệt trước khi ghi thay đổi và xác nhận việc mới.
3. Tech Lead đề xuất phân công trong tập được phép. Senior chỉ vào cuộc khi được hỏi hoặc có điều kiện hỗ trợ rõ ràng. Tester chỉ báo lỗi có nguồn.
4. Mỗi bước gửi sự kiện có ID và tác giả. Không chuyển toàn bộ hội thoại giữa các vai. Nếu sự kiện trùng, không tạo lại task, phiếu hay thông báo.

## Trao đổi qua sự kiện

```mermaid
sequenceDiagram
    participant L as Người học
    participant O as Bộ điều phối
    participant B as BA
    participant T as Tech Lead
    participant E as Đánh giá
    L->>O: Câu hỏi trước khi nộp
    O->>B: Chủ đề và ngữ cảnh được cấp
    B-->>O: Ý định và căn cứ
    O-->>L: Trả lời hợp lệ
    L->>O: Nộp bản đã chọn
    O->>T: Mã bản và dữ liệu cần review
    T-->>O: Trích dẫn và câu hỏi
    O-->>L: Yêu cầu giải thích
    L->>O: Phản biện
    O->>E: Bằng chứng đúng phiên bản
    E-->>O: Kết quả theo luật
```

## Hợp đồng xử lý

Một lệnh nội bộ có operation_id, attempt, role, session_id và task_id nếu có, scenario_version, submission_version nếu liên quan, allowed_refs và deadline. Backend tự cấp quyền truy xuất từng nguồn. Không lấy trường quyền từ nội dung chat. Trong v0.3 thêm owner_id, internship_id nếu có, mode, purpose, branch_id nếu có và consent_revision khi dùng hồ sơ. Backend tự suy ra từ người dùng và đối tượng.

Ví dụ đề xuất nội bộ của Trang (Tester, mã vai `qa`) trong E2. Các ID là ví dụ giả lập.

```json
{
  "role": "qa",
  "kind": "issue_candidate",
  "task_id": "BE-104",
  "source_type": "scenario_fixture",
  "evidence_refs": ["fixture:BE-104@1:F01"],
  "summary": "Dữ liệu mô phỏng cho thấy mức hoàn sai ở biên.",
  "needs_review": true
}
```

Bộ điều phối kiểm tra ID nguồn tồn tại, vai có quyền, nguồn gắn đúng bản và sai lệch có thật. Chỉ tạo phiếu một lần nếu đạt. Nếu đầu ra thiếu căn cứ, chuyển thành câu hỏi cần làm rõ hoặc đánh dấu lỗi, không làm giảm kết quả học.

## Bộ nhớ, chi phí và trường hợp bất thường

- Phân vùng bộ nhớ theo chủ, kỳ, task hoặc buổi luyện, chế độ, mục đích, vai và nhánh. Kênh nhóm v0.3 chỉ có một người thật. Chỉ truyền sự kiện được duyệt. Ghi nhớ tự nguyện qua kỳ không cấp quyền xem lại hội thoại khác.
- Không để các vai tự gọi nhau vô hạn. Mỗi lượt có số lần thử, hạn và mã tác vụ. v0.3 dùng hạn 30 giây theo BR-09. Kết quả đến trễ hoặc sau khi quyền bị thu hồi không được công bố.
- Khi BA và Tech Lead diễn giải khác nhau, đối chiếu phiên bản chính sách đã gắn lúc giao. Ghi nhận mâu thuẫn để xem lại, giữ trạng thái cho đến khi có căn cứ hợp lệ.
- Theo dõi số token, chi phí, độ trễ và tỷ lệ lỗi theo tác vụ. Nếu vượt ngân sách đề xuất cho phiên, dừng gọi và cho lưu tiến độ. Không thay bằng dữ liệu giả rồi hiển thị như kết quả thật.

## Ca kiểm tra trước khi mở thêm vai

| Tình huống | Điều phải quan sát |
|---|---|
| Hai phiên cùng người, hai phiên bản chính sách | BA không lấy câu trả lời của phiên trước |
| Tech Lead nhận đoạn trích từ bản cũ | Từ chối nhận xét và giữ bản mới |
| Tester chỉ nhận dự đoán từ mô hình | Không tạo phiếu xác nhận lỗi |
| Mentor bị rút quyền trong lúc tóm tắt | Không hiển thị hoặc gửi bản tóm tắt |
| Hai Agent cùng đề nghị chuyển trạng thái | Chỉ một lệnh hợp lệ theo revision được ghi |
