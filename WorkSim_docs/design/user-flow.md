# Hành trình người học v0.3

```mermaid
flowchart TD
    A[Đăng ký hoặc đăng nhập] --> H[Trang chủ]
    H --> K[Chọn lịch và mục tiêu]
    K --> O[Onboarding với Đức]
    O --> D[Dashboard và Kanban]
    H -->|Tiếp tục kỳ| D
    D --> T[Task và kênh nhóm]
    T --> R[Review và phản biện]
    R -->|Sửa hoặc giải thích| T
    R -->|Hoàn thành| D
    D --> S[Tổng kết sprint]
    S -->|Giữa kỳ| D
    S -->|Cuối kỳ| F[Tự đánh giá và giải trình]
    F --> B[Báo cáo cuối kỳ]
    H --> P[Practice riêng với Mentor]
    T -->|Chọn phần được chia sẻ| P
    P -->|Quay về việc đang làm| T
    P -->|Học độc lập| H
    B --> P
```

| Khu vực | Hiển thị và tương tác | Khi bị gián đoạn |
|---|---|---|
| Trang chủ | Đăng ký, đăng nhập, hồ sơ, đầu vào tùy chọn. Chọn Practice, kỳ mới hoặc tiếp tục. | Khi chưa có kỳ, giới thiệu vai Backend và mẫu 5 ngày. |
| Tiếp nhận | Lịch, mục tiêu, nhóm, tài liệu, kho Java và tiêu chí. | Tải lại trở về bước còn thiếu, không tạo kỳ trùng. |
| Dashboard | Sprint, giờ, deadline, Kanban, việc bị chặn và lý do. | Hiện bản đã lưu, tải trạng thái mới nếu hai tab sửa cùng lúc. |
| Workspace | Ticket, kênh riêng và nhóm, họp, thông báo, thay đổi và phiếu lỗi. GitHub có xem trước commit và tệp. | Mất quyền nhập thì cho nộp tay. Lỗi AI giữ bản đã gửi. |
| Practice | Gắn nhãn riêng, báo đồng hồ khi kỳ hoạt động. Xem trước dữ liệu chuyển, bài luyện, phỏng vấn hoặc replay. | Nút trở lại chỉ mở phiên gốc khi có nguồn. Nhánh không ghi vào dự án. |
| Tổng kết | Biên bản sprint, tự đánh giá, nguồn theo từng kỹ năng và phản hồi Supervisor. | Nếu thiếu căn cứ, chỉ rõ điều cần bổ sung. Lỗi xử lý cho thử lại. |
| Hồ sơ | Bật ghi nhớ theo nguồn, xem đề xuất và tiến bộ trên bài mới. | Khi thu hồi, bỏ dữ liệu khỏi gợi ý. Nếu chỉ có một bài, chưa so tiến bộ. |

## Chi tiết BE-101 ở mốc P03

Mục tiêu là thực hiện toàn bộ BE-101 bằng bàn phím hoặc chuột, kể cả khi cần tải lại giữa lượt AI.

```mermaid
flowchart TD
    A[Đăng nhập] --> B[Lịch sử cá nhân]
    B --> C[BE-101]
    B --> D[Phiên đang làm]
    C --> D
    D --> E[Hỏi BA và soạn bài]
    E --> F[Review và phản biện]
    F -->|Cần sửa| E
    F -->|Nói rõ hơn| F
    F -->|Đạt| G[Báo cáo]
    B -->|Đã hoàn thành| G
```

## Bố cục từng màn hình

| Màn hình | Ưu tiên hiển thị | Hành động chính | Trạng thái trống hoặc lỗi |
|---|---|---|---|
| Đăng nhập | Tên tài khoản demo, mật khẩu, cách nhận tài khoản | Đăng nhập | “Thông tin đăng nhập chưa đúng.” |
| Trang chủ | Phiên gần nhất, thời gian, nhãn tiến độ, lịch sử | Tiếp tục hoặc luyện mới | Giới thiệu vai trò, 20–30 phút và nút xem BE-101 |
| Ticket | Tên dự án, người giao, đầu ra, giới hạn review | Bắt đầu làm | Lỗi tải thì thử lại cùng phiên |
| Workspace | Ticket ghim, chat BA và form gồm code cùng danh sách test | Gửi câu hỏi hoặc nộp bài | Lỗi tại dòng test, giữ bản nháp trong tab |
| Review | Phiên bản, đoạn trích, câu hỏi của Tech Lead | Gửi lời giải thích | “Chưa nhận được phản hồi. Bài v1 vẫn được lưu.” |
| Báo cáo | Quy tắc, căn cứ, thay đổi giữa hai bản, bước luyện mới | Xem lại bằng chứng hoặc tạo phiên mới | Ẩn đối chiếu khi chỉ có v1 |

## Chi tiết Workspace

Trên màn hình rộng, đặt ticket và hội thoại bên trái, vùng code cùng test bên phải. Vùng nhập code dùng phông đơn cách và giữ xuống dòng. Với BE-101, mỗi test có trạng thái, số phút và kết quả mong đợi. Khi review, giữ bản nộp chỉ đọc cạnh đoạn trích, nhấn “Sửa bài” để tạo bản nháp từ phiên bản trước. Trên màn hình hẹp dùng ba thẻ Đề bài, Trao đổi, Bài làm. Đổi thẻ không làm mất nội dung.

## Quy tắc tương tác

- Khi chờ, khóa nút gửi trùng, hiển thị hành động đang diễn ra, thông báo trạng thái qua vùng đọc màn hình. Không dựa vào màu để phân biệt lỗi với hoàn thành.
- Dùng nhãn liên kết với từng trường, thứ tự Tab theo thứ tự đọc, focus rõ. Đưa focus tới lỗi đầu tiên sau khi nộp thiếu trường.
- Trong IN_REVIEW, hiển thị đang đọc tĩnh, không dùng nhãn “đang chạy test”. Khi cần làm rõ, giữ nguyên bản và mở lại vùng trả lời.
- Trang báo cáo cho phép chuyển tới tin nhắn hoặc dòng code đã trích. Đăng xuất xóa dữ liệu hiển thị và cache của tài khoản trên trình duyệt.

## Đối chiếu khi dựng wireframe

Gắn từng màn hình với [thành phần frontend](../architecture/architecture-views.md) và [thao tác HTTP](../api/api-specification.md). Với mỗi thao tác ghi, thiết kế cả lúc đang chờ, tải lại, xung đột phiên bản và lỗi có thể thử lại. Mở lại bằng ID đã lưu, lấy next_actions mới trước khi bật nút. Không hiển thị đáp án hoặc quyền dựa trên dữ liệu từ màn hình khác.
