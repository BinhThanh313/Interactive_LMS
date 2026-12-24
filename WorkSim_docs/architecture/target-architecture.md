# Kiến trúc đích WorkSim · v1.0

[Kiến trúc v0.3](system-architecture.md) · [Lộ trình kỹ thuật](evolution-strategy.md) · [Mô hình dữ liệu](../database/conceptual-erd.md)

Mục tiêu v1.0 là cho phép nhiều người thật phối hợp cùng AI và truy được tác giả của từng quyết định. Thiết kế v0.3 đã bao gồm nhiều nhiệm vụ, Practice và ghi nhớ tự nguyện. Bắt đầu với một backend chia module. Các ranh giới dưới đây là trách nhiệm logic. Chỉ tách tiến trình sau khi có đo đạc.

```mermaid
flowchart TD
    UI[Người học và mentor] --> API[API và kiểm tra quyền]
    API --> Workspace[Lớp và nhóm]
    API --> Session[Điều phối phiên]
    API --> Studio[Biên soạn đề]
    Studio --> Catalog[Kho đề phiên bản]
    Catalog --> Session
    Workspace --> Session
    Session --> Engine[Luật kịch bản]
    Session --> Jobs[Tác vụ AI]
    Jobs --> Gateway[Cổng mô hình]
    Jobs --> Eval[Đánh giá bằng chứng]
    Engine --> Eval
    Eval --> Report[Báo cáo và chia sẻ]
    Report --> Learning[Hồ sơ tự nguyện]
```

## Hợp đồng giữa các module

| Module | Dữ liệu sở hữu | Đầu ra | Ranh giới khi mở rộng từ v0.3 |
|---|---|---|---|
| Identity và Workspace | Người dùng, lớp, thành viên, vai | Phạm vi quyền theo đối tượng và thời điểm | Từ chủ sở hữu cá nhân sang quyền theo nhóm |
| Catalog | Mẫu, bản phát hành, luật, cấu hình vai | Bản công khai và tham chiếu luật riêng | Biên soạn, kiểm tra rồi phát hành đề |
| Simulation | Phiên, task, điều kiện phụ thuộc, nhánh | Hành động hợp lệ, phiên bản trạng thái, sự kiện | Task có vòng đời riêng |
| Conversation | Lượt hỏi, phản hồi, phạm vi chia sẻ | Ngữ cảnh tối thiểu theo vai và task | Thêm nhiều người thật và phiếu bàn giao |
| Submission | Bản nộp, nguồn, commit | Ảnh chụp bất biến để review | Có thể chọn phần thay đổi từ GitHub |
| AI Gateway | Cấu hình adapter, lần thử, hạn xử lý | Đề xuất đã kiểm tra cấu trúc | Worker riêng khi cần, không cấp quyền ghi nghiệp vụ cho mô hình |
| Evaluation | Tiêu chí, trích dẫn và kết luận theo phiên bản | Quyết định cho task, báo cáo và ghi chú mentor | Tách kết quả cá nhân và nhóm |
| Learning | Đồng ý, bằng chứng được chọn, đề xuất bài | Gợi ý có lý do hoặc danh sách cố định | Dữ liệu qua phiên mặc định tắt |

## Ví dụ xử lý bàn giao UC-28

1. Backend xác nhận BA thuộc nhóm, đang được giao đúng vai và có quyền công bố. Lệnh chứa ID task, revision, nội dung đã chọn và mã chống lặp.
2. Tạo bản bàn giao có tác giả, liên kết nguồn và danh sách người được đọc. Ghi thay đổi và sự kiện trong cùng giao dịch. Chỉ chia sẻ phần được chọn.
3. Developer mở phiên và xác nhận đúng phiên bản. Nếu BA đã sửa, yêu cầu tải lại bản mới. Nếu người học bị rút vai, chặn lượt đọc tiếp theo.
4. Khi có review, kiểm tra lại quyền và phiên bản trước khi công bố. Báo cáo nhóm trích phần bàn giao, báo cáo riêng giữ hội thoại cá nhân.

## Mở rộng API và triển khai

| Mốc | Tài nguyên dự kiến | Tương thích |
|---|---|---|
| v0.3 | internships, sprints, tasks, sessions | Một phiên nộp cho một task. Giữ đường chạy BE-101. |
| v0.3 | consents, skills, recommendations, checkpoints, practice | Chỉ truy xuất dữ liệu có quyền đang hiệu lực. Bỏ qua gợi ý vẫn học bình thường. |
| v1.0 | classes, memberships, assignments, handoffs, report-shares, annotations | Kiểm tra quyền trên từng tài nguyên con, kể cả khi biết ID. |

Tên tài nguyên trên là đề xuất. [Hợp đồng HTTP hiện tại](../api/api-specification.md) áp dụng v0.3. Khi thay đổi có thể phá client cũ, tách giao diện mới, giữ thời gian chuyển tiếp và đo lượt dùng trước khi gỡ.

## Tính nhất quán và vận hành

- Dùng PostgreSQL làm nguồn trạng thái. Khi tách worker, ghi sự kiện chờ phát cùng giao dịch thay đổi dữ liệu. Worker xử lý lặp an toàn theo ID, không giả định hàng đợi bảo đảm đúng một lần.
- Theo dõi thời gian chờ và xử lý theo vai, lượt thử lại, phản hồi bị loại, sự kiện trùng, chi phí mỗi phiên và tỷ lệ không thể xác minh. Chỉ log mã tham chiếu, tránh ghi nguyên văn dữ liệu học.
- Khi dịch vụ GitHub lỗi, cho nộp tay. Khi gợi ý bài lỗi, trả danh sách chuẩn. Khi review lỗi, giữ đúng phiên bản chờ thử lại. Mất dịch vụ kiểm tra quyền thì từ chối thao tác liên quan.
- Chưa cần Kubernetes, cơ sở dữ liệu vector hay tách từng Agent thành microservice. Đo tải, chi phí và khả năng phục hồi trước khi thay đổi.
