# Kiến trúc thông tin

Xưởng chỉ có **người quản lý** dùng. Màn hình của người học nằm trong phòng IT ảo, xem [INTEGRATION_GUIDE mục 5](../../integration/INTEGRATION_GUIDE.md#5-người-học-nhìn-thấy-gì).

## 1. Bản đồ ứng dụng

Quy tắc: mỗi nhánh **tối đa 3 tầng**: ứng dụng → khu vực → chức năng. Ô viền đứt là Should.

```mermaid
flowchart TD
  R["Xưởng tạo khóa học"] --> A["Khóa học"]
  R --> B["Tạo khóa mới"]
  R -.-> C["Ticket"]
  R -.-> D["Thuật ngữ"]
  A --> A1["1. Danh sách<br/>2. Tiến độ, chạy lại<br/>3. Đề cương<br/>4. Từng bài: sửa, duyệt<br/>5. Kiểm tra cuối khóa<br/>6. Tổng quan, phát hành<br/>7. Xem thử"]
  B --> B1["1. Khai báo khóa<br/>2. Nhiều link hoặc file<br/>3. Agent gợi ý video"]
  C -.-> C1["1. Danh sách theo số người hỏi<br/>2. Từ chối, gộp<br/>3. Thêm bài hoặc tạo khóa"]
  D -.-> D1["Theo phòng ban"]
  classDef area fill:#5d6f82,color:#fff,stroke:#5d6f82
  classDef box fill:#fff,color:#1d2733,stroke:#8fa1b3,text-align:left
  classDef later fill:#fff,color:#1d2733,stroke:#8fa1b3,stroke-dasharray:5 4
  class A,B area
  class A1,B1 box
  class C,C1,D,D1 later
  style R fill:#0f7a66,color:#fff,stroke:#0f7a66
```

## 2. Điều hướng và đường dẫn

| Khu vực | Đường dẫn | Màn hình | Ghi chú |
|---|---|---|---|
| Khóa học (trang chủ) | `/khoa-hoc` | M1 | Có số khóa đang chờ duyệt |
| Tạo khóa mới | `/khoa-hoc/moi` | M2 | Nút chính trên M1 |
| Tiến độ | `/khoa-hoc/{id}/tien-do` | M3 | Tự chuyển sang M4 hoặc M6 khi xong |
| Đề cương | `/khoa-hoc/{id}/de-cuong` | M4 | |
| Một bài | `/khoa-hoc/{id}/bai/{lesson_id}` | M5 | Thẻ đang mở nằm trong đường dẫn: `?the=kich-ban` |
| Bài kiểm tra cuối khóa | `/khoa-hoc/{id}/kiem-tra` | M10 | |
| Tổng quan khóa | `/khoa-hoc/{id}` | M6 | Danh sách bài, kết quả kiểm, phát hành, phiên bản |
| Xem thử | `/khoa-hoc/{id}/xem-thu` | M8 | Giống người học thấy; dùng để demo |
| Ticket | `/ticket`, `/ticket/{id}` | M7 | Should. Có số ticket đang mở |
| Thuật ngữ | `/thuat-ngu/{phong-ban}` | M9 | Should |

## 3. Vòng đời khóa học

```mermaid
stateDiagram-v2
  [*] --> analyzing: tạo khóa
  analyzing --> outline_review: có đề cương
  analyzing --> failed: không video nào đọc được
  failed --> analyzing: chạy lại
  outline_review --> analyzing: thêm video, lập lại
  outline_review --> generating: DUYỆT ĐỀ CƯƠNG
  generating --> content_review: các bài đã chạy xong
  content_review --> generating: sinh lại, dựng lại
  content_review --> outline_review: thêm, bớt bài
  content_review --> published: PHÁT HÀNH
  published --> content_review: sửa bài
  published --> outline_review: thêm bài từ ý có sẵn
  published --> analyzing: thêm video
```

| Trạng thái | Tên hiển thị | Ai làm gì tiếp | Mở màn hình |
|---|---|---|---|
| `analyzing` | Đang đọc video | Chờ | M3 |
| `outline_review` | Chờ duyệt đề cương | Người quản lý sửa, duyệt | M4 |
| `generating` | Đang sinh bài | Chờ; bài nào xong thì xem được trước | M3 |
| `content_review` | Chờ duyệt nội dung | Người quản lý duyệt từng bài và bài kiểm tra, phát hành | M6 |
| `published` | Đã phát hành | Không cần làm gì | M6 |
| `failed` | Bị lỗi | Chạy lại hoặc đổi video | M3 |

- Khóa chỉ `failed` khi **không** video nào đọc được. Một video hoặc một bài lỗi thì khóa vẫn đi tiếp, phần lỗi hiện rõ.
- Bản đang phát không phụ thuộc trạng thái này. Danh sách phải ghi: "Chờ duyệt nội dung, đang phát phiên bản 1".
- **Ẩn** là một cờ riêng, không phải trạng thái.

**Trạng thái từng bài:** `planned` (mới có trong đề cương) → `generating` → `ready` (chờ duyệt) → `approved`. Lỗi thì `failed`, chạy lại thì về `generating`. Sửa bài `approved` thì về `ready`. **Bài kiểm tra cuối khóa** dùng cùng các trạng thái này.

## 4. Vòng đời ticket

```mermaid
stateDiagram-v2
  [*] --> open: người học gửi
  open --> rejected: từ chối, có lý do
  open --> merged: gộp vào ticket khác
  open --> accepted: thêm bài hoặc tạo khóa
  accepted --> open: gỡ khỏi khóa
  accepted --> resolved: PHÁT HÀNH, đã xác nhận đoạn trả lời
  resolved --> open: "chưa đúng ý"
```

Người hỏi được báo khi ticket sang `accepted`, `rejected` và `resolved`.

## 5. Thứ bậc thông tin

| Danh sách | Thứ tự trong mỗi dòng | Sắp xếp mặc định |
|---|---|---|
| Khóa học | Tên → trạng thái và việc cần làm tiếp → số bài → phiên bản đang phát | Khóa cần người xử lý lên đầu, rồi theo lần cập nhật |
| Bài trong khóa | Số thứ tự → tên → trạng thái → số mục cần xem | Theo thứ tự học |
| Ticket | Câu hỏi → số người hỏi → trạng thái → ngày gửi | Ticket bị "chưa đúng ý" lên đầu, rồi theo số người hỏi |

Không nằm trên giao diện xưởng: FR-31, FR-32, FR-33, FR-34, FR-38. Chúng chỉ có API cho WorkSim; người học thấy chúng khi nói chuyện với agent.
