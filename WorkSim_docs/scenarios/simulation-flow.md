# Vòng đời phiên và tác vụ AI

Mỗi phiên xử lý một task. Một kỳ chứa nhiều sprint và task. Ưu tiên [BR-03](../requirements/business-rules.md) khi thay đổi sơ đồ. Mỗi lần luyện tạo phiên riêng.

```mermaid
stateDiagram-v2
    [*] --> ASSIGNED
    ASSIGNED --> IN_PROGRESS : Bắt đầu
    IN_PROGRESS --> IN_REVIEW : Nộp v1
    IN_REVIEW --> AWAITING_DEFENSE : Review hợp lệ
    AWAITING_DEFENSE --> AWAITING_DEFENSE : Hỏi rõ thêm
    AWAITING_DEFENSE --> CHANGES_REQUESTED : Sai code hoặc test
    CHANGES_REQUESTED --> IN_REVIEW : Nộp bản sửa
    AWAITING_DEFENSE --> COMPLETED : Đủ bằng chứng
    COMPLETED --> [*]
```

## Phân biệt trạng thái học tập và trạng thái xử lý

| Tác vụ | Trước khi gọi mô hình | Khi xử lý thành công | Khi lỗi |
|---|---|---|---|
| BA | Lưu câu hỏi, giữ IN_PROGRESS hoặc CHANGES_REQUESTED | Lưu câu trả lời, giữ bước cũ | Câu hỏi còn nguyên |
| REVIEW | Lưu bản nộp, chuyển IN_REVIEW | Lưu review và chuyển AWAITING_DEFENSE | Vẫn ở IN_REVIEW |
| DEFENSE | Lưu lời giải thích ở AWAITING_DEFENSE | Áp dụng bảng quyết định | Cho thử lại trên lời giải thích đã lưu |

Một tác vụ đi từ PENDING sang SUCCEEDED hoặc RETRYABLE. Thử lại chuyển RETRYABLE về PENDING, tăng số lần thử. Đọc trang không gọi lại AI. Khi hết 30 giây, giao diện báo lỗi và cho thử lại. Backend kiểm tra hạn trước khi nhận kết quả. Với tác vụ BA bị lỗi, người học có thể bỏ qua và nộp bài. Khi đó đóng tác vụ cũ là SUPERSEDED. Với REVIEW hoặc DEFENSE phải xử lý xong trước khi chuyển bước.

## Khôi phục

Phiên đang có một tác vụ PENDING chỉ nhận truy vấn đọc và phát lại cùng lệnh. Sau khi tải lại, dùng mã tác vụ đã lưu để theo dõi. Nếu tiến trình bị dừng, trình xử lý kiểm tra hạn khi đọc hoặc ghi, đánh dấu quá hạn trước khi thử lại. Bản nháp chưa gửi nằm trong trình duyệt của phiên hiện tại, không hứa khôi phục sau khi đóng tab.

## Trạng thái bên ngoài task

| Đối tượng | Luồng được phép | Điều kiện |
|---|---|---|
| Kỳ | ONBOARDING → ACTIVE → FINAL_REVIEW → CLOSED | Checklist hoàn tất, kết thúc sprint cuối, backend chốt báo cáo. Giữa kỳ là một lần đánh giá, không khóa kỳ. |
| Sprint | PLANNED → ACTIVE → REVIEW → CLOSED | Chỉ một sprint hoạt động. Bản tổng kết nháp khi còn việc. Chốt khi hoàn tất hoặc đã xác nhận phần việc dở cuối lịch. |
| Task | LOCKED → ASSIGNED → theo BR-03 | LOCKED thuộc kế hoạch. Khi đủ điều kiện, có thể phân công. Chỉ tạo phiên BR-03 khi xác nhận phân công. Đọc bảng không giao việc. |
| Thay đổi | PROPOSED → ASSESSED → APPROVED hoặc DEFERRED | Gửi lại sau hoãn tạo revision mới có liên kết. |
| Lỗi | OPEN → FIX_PROPOSED → VERIFIED hoặc quay lại OPEN | Có nguồn ban đầu và kiểm tra lại đúng phiên bản. |
| Practice | OPEN → FINISHED | Có thể mở độc lập. Rời màn hình vẫn giữ bản ghi. Replay tạo nhánh mới. |
| Đánh giá | DRAFT → NEEDS_EVIDENCE hoặc PUBLISHED | Bổ sung hợp lệ đưa về DRAFT. Bản giữa kỳ chỉ để phản hồi. Bản cuối PUBLISHED gắn PASSED hoặc NOT_PASSED. |

Khi BE-104 đang ở AWAITING_DEFENSE, có thể đính kèm bản nộp đã review vào phiếu E2 để Tester đối chiếu. Đúng thì lưu VERIFIED trước khi áp dụng BR-11. Nếu còn sai lệch có nguồn, mở lại phiếu và yêu cầu sửa sau phản biện. Lỗi đối chiếu hệ thống giữ bước và cho thử lại.

Khi chốt sprint cuối với việc dở, ghi ảnh chụp và lý do xác nhận theo rubric. Không ép task sang COMPLETED. Khóa nộp mới khi đang FINAL_REVIEW, cho bổ sung giải trình hoặc nguồn được phép. Nếu thiếu do hệ thống, cho phục hồi đúng lần thử, chưa công bố. Khi kỳ CLOSED, các phiên dự án chỉ đọc. Practice vẫn dùng được độc lập.

## State diagram của tác vụ và kỳ

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> SUCCEEDED : Đúng quyền, nguồn, attempt và hạn
    PENDING --> RETRYABLE : Timeout hoặc đầu ra lỗi
    RETRYABLE --> PENDING : Thử lại hợp lệ, tăng attempt
    RETRYABLE --> SUPERSEDED : Bỏ qua lượt BA và nộp bài
    SUCCEEDED --> [*]
    SUPERSEDED --> [*]
```

```mermaid
stateDiagram-v2
    [*] --> ONBOARDING
    ONBOARDING --> ACTIVE : Đủ checklist
    ACTIVE --> ACTIVE : Giữa kỳ hoặc chuyển sprint
    ACTIVE --> FINAL_REVIEW : Xác nhận kết thúc sprint cuối
    FINAL_REVIEW --> FINAL_REVIEW : Chờ nguồn hoặc giải trình
    FINAL_REVIEW --> CLOSED : Công bố kết quả hợp lệ
    CLOSED --> [*]
```

Hai sơ đồ có vòng đời riêng với task. Lỗi kỹ thuật không chuyển kỳ sang CLOSED. Mở Practice không tạo chuyển trạng thái kỳ. [Quyết định thiết kế](../architecture/design-patterns.md) giữ bảng chuyển làm nguồn kiểm tra cạnh hợp lệ.
