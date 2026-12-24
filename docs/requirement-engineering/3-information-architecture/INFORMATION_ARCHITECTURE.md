# Kiến trúc thông tin

## 1. Bản đồ ứng dụng

Quy tắc: mỗi nhánh **tối đa 3 tầng**. Bản đồ này: ứng dụng → khu vực → chức năng. Mục 5 mở riêng từng khu vực, cũng không quá 3 tầng. Ô viền đứt là Should.

```mermaid
flowchart TD
  R["Xưởng tạo bài học"] --> A["Tạo bài mới"]
  R --> B["Bài học"]
  R --> C["Chờ duyệt"]
  R -.-> D["Bài tự hỏi"]
  R -.-> E["Thuật ngữ"]
  A --> A1["1. Tải 1–3 video<br/>2. Nguồn, quyền sử dụng<br/>3. Người học, kỹ năng, thời lượng"]
  B --> B1["1. Danh sách<br/>2. Tiến độ, chạy lại<br/>3. Trang bài học<br/>4. Gói bài học"]
  C --> C1["1. Đối chiếu với nguồn<br/>2. Ghi chú<br/>3. Duyệt hoặc trả lại"]
  D -.-> D1["1. Được hỏi nhiều, bị báo sai<br/>2. Gửi duyệt<br/>3. Ẩn bài"]
  E -.-> E1["Theo phòng ban"]
  classDef area fill:#5d6f82,color:#fff,stroke:#5d6f82
  classDef box fill:#fff,color:#1d2733,stroke:#8fa1b3,text-align:left
  classDef later fill:#fff,color:#1d2733,stroke:#8fa1b3,stroke-dasharray:5 4
  class A,B,C area
  class A1,B1,C1 box
  class D,D1,E,E1 later
  style R fill:#0f7a66,color:#fff,stroke:#0f7a66
```

## 2. Điều hướng và đường dẫn

| Khu vực | Đường dẫn | Màn hình | Ghi chú |
|---|---|---|---|
| Bài học (trang chủ) | `/bai-hoc` | M2 | Mở đầu tiên vì đây là nơi quay lại nhiều nhất |
| Tạo bài mới | `/bai-hoc/moi` | M1 | Nút chính trên mọi trang |
| Tiến độ | `/bai-hoc/{id}/tien-do` | M3 | Tự chuyển sang M4 khi xong |
| Trang bài học | `/bai-hoc/{id}` | M4 | Thẻ đang mở nằm trong đường dẫn: `?the=kich-ban` |
| Gói bài học | `/bai-hoc/{id}/goi` | M6 | |
| Chờ duyệt | `/duyet` | M2 đã lọc | Có số bài đang chờ |
| Duyệt một bài | `/duyet/{id}` | M5 | |
| Bài tự hỏi | `/bai-tu-hoi` | M8 | Should. Bài do người học hỏi mà có |
| Thuật ngữ | `/thuat-ngu/{phong-ban}` | M7 | Should |

## 3. Vòng đời bài học

```mermaid
stateDiagram-v2
  [*] --> processing: tạo bài
  processing --> failed: một bước lỗi
  failed --> processing: chạy lại
  processing --> draft: sinh xong, hoặc đối chiếu lỗi khi gửi duyệt
  processing --> available: bài tự hỏi, tự kiểm đạt
  available --> processing: gửi duyệt
  available --> draft: sửa
  draft --> processing: dựng, sinh lại hoặc gửi duyệt
  processing --> in_review: đối chiếu xong khi gửi duyệt
  in_review --> draft: trả lại
  in_review --> published: duyệt
  published --> draft: sửa
```

| Trạng thái | Tên hiển thị | Ai làm gì tiếp | Mở màn hình |
|---|---|---|---|
| `processing` | Đang xử lý | Chờ | M3 |
| `failed` | Bị lỗi | Người soạn chạy lại | M3 |
| `draft` | Bản nháp | Người soạn sửa, gửi duyệt | M4 |
| `in_review` | Chờ duyệt | Người duyệt quyết định; không ai sửa được | M5 |
| `available` | Dùng được, chưa duyệt | Người học dùng trong Practice; người duyệt xem khi cần | M8 |
| `published` | Đã phát hành | Ứng dụng công ty ảo lấy gói | M6 |

`available` chỉ dành cho bài tự hỏi. Bài tự hỏi mà tự kiểm không đạt thì thành `failed`, không thành `draft`, vì không có ai chờ để sửa.

**Ẩn** là một cờ riêng, không phải trạng thái: bài `available` hoặc `published` đều ẩn được, và hiện lại được. Bài bị ẩn không ra trong mọi lượt tìm.

Gửi duyệt luôn đi qua `processing` để đối chiếu nguồn. Nếu bước này lỗi kỹ thuật, bài về `draft` chứ không thành `failed`, vì nội dung vẫn đủ để sửa và gửi lại.

Bài `draft` có thể vẫn có gói cũ đang phát. Danh sách phải hiện rõ: "Bản nháp, đang phát phiên bản 1".

## 4. Thứ bậc thông tin trên danh sách

1. Tên bài. 2. Trạng thái và việc cần làm tiếp. 3. Phòng ban, vai trò. 4. Lần cập nhật cuối.

Sắp xếp mặc định: bài cần người dùng xử lý (`failed`, `draft` bị trả lại) lên đầu, rồi theo lần cập nhật.

## 5. Phân rã chi tiết từng khu vực

Đọc từ trái sang: khu vực → chức năng → nội dung bên trong. Màu xám đậm là chức năng, xám nhạt là hành động, viền đứt là Should.

### Tạo bài mới

```mermaid
flowchart LR
  A["Tạo bài mới"] --> A1["Tải video<br/>FR-01"] --> A1a["1. Chọn hoặc kéo file MP4<br/>2. Kiểm định dạng, dung lượng<br/>3. Phần trăm tải, Hủy"]
  A --> A2["Nguồn, quyền<br/>FR-02"] --> A2a["1. Tên video<br/>2. Link hoặc tên người giữ<br/>3. Nội bộ, được phép, CC BY<br/>4. Ngôn ngữ gốc"]
  A --> A3["Người học<br/>FR-03"] --> A3a["1. Phòng ban, vai trò<br/>2. Kỹ năng, FR-34<br/>3. Video mới 3, 4, 5 phút"]
  A -.-> A6["Thêm nguồn<br/>FR-05, 31"] -.-> A6a["1. Video thứ 2, 3<br/>2. Link YouTube, chờ chốt"]
  A -.-> A4["Phụ đề có sẵn<br/>FR-04"] -.-> A4a["1. File SRT, VTT<br/>2. Báo dòng lỗi"]
  A --> A5["Tạo bài"]
  classDef area fill:#0f7a66,color:#fff,stroke:#0f7a66
  classDef fn fill:#5d6f82,color:#fff,stroke:#5d6f82
  classDef box fill:#fff,color:#1d2733,stroke:#8fa1b3,text-align:left
  classDef act fill:#c3d0dc,color:#1d2733,stroke:#8fa1b3
  classDef later fill:#fff,color:#1d2733,stroke:#8fa1b3,stroke-dasharray:5 4
  class A area
  class A1,A2,A3 fn
  class A1a,A2a,A3a box
  class A5 act
  class A4,A4a,A6,A6a later
```

### Bài học

```mermaid
flowchart LR
  B["Bài học"] --> L["Danh sách"] --> La["1. Lọc trạng thái, phòng ban<br/>2. Tìm theo tên<br/>3. Việc cần làm tiếp"]
  B --> P["Tiến độ<br/>FR-08"] --> Pa["1. Bảy bước xử lý<br/>2. Lý do lỗi<br/>3. Chạy lại từ bước lỗi"]
  B --> N["Video gốc<br/>FR-06, 27"] --> Na["1. Xem lời thoại, mốc giây<br/>2. Xóa video gốc (Should)"]
  B --> O["Mục tiêu<br/>FR-10, 11"] --> Oa["1. Sửa mục tiêu<br/>2. Chọn, bỏ ý chính<br/>3. Câu gốc, video, mốc giây<br/>4. Chọn giữa hai ý trái nhau"]
  B --> S["Kịch bản<br/>FR-12"] --> Sa["1. Lời giảng<br/>2. Mẫu cảnh, chữ trên hình<br/>3. Nguồn của cảnh"]
  B --> V["Video<br/>FR-14"] --> Va["1. Xem, nhảy tới cảnh<br/>2. Phụ đề<br/>3. Dựng lại khi kịch bản đổi"]
  B --> Q["Câu hỏi<br/>FR-15"] --> Qa["1. Câu, lựa chọn, đáp án<br/>2. Giải thích<br/>3. Cảnh để xem lại<br/>4. Thêm, xóa câu"]
  B --> T["Tài liệu<br/>FR-16"] --> Ta["1. Tóm tắt<br/>2. Thuật ngữ<br/>3. Ghi nguồn"]
  B --> G["Gói bài học<br/>FR-23, 24"] --> Ga["1. Các phiên bản<br/>2. Người duyệt, thời điểm<br/>3. Tải lesson.json"]
  B -.-> X["Bổ sung"] -.-> Xa["1. Sinh lại một mục, FR-21<br/>2. Câu hỏi giữa video, FR-17<br/>3. Số đo chất lượng, FR-22<br/>4. Ý từ slide, FR-09"]
  B --> Z["Gửi duyệt<br/>FR-19, 26"]
  classDef area fill:#0f7a66,color:#fff,stroke:#0f7a66
  classDef fn fill:#5d6f82,color:#fff,stroke:#5d6f82
  classDef box fill:#fff,color:#1d2733,stroke:#8fa1b3,text-align:left
  classDef act fill:#c3d0dc,color:#1d2733,stroke:#8fa1b3
  classDef later fill:#fff,color:#1d2733,stroke:#8fa1b3,stroke-dasharray:5 4
  class B area
  class L,P,N,O,S,V,Q,T,G fn
  class La,Pa,Na,Oa,Sa,Va,Qa,Ta,Ga box
  class Z act
  class X,Xa later
```

### Chờ duyệt, Bài tự hỏi và Thuật ngữ

```mermaid
flowchart LR
  C["Chờ duyệt"] --> C1["Mục cần xem trước<br/>FR-19"] --> C1a["1. Mục không khớp nguồn<br/>2. Lý do bị đánh dấu<br/>3. Xác nhận đã xem"]
  C --> C2["Đối chiếu<br/>FR-20"] --> C2a["1. Câu tiếng Việt<br/>2. Câu gốc<br/>3. Video gốc đúng mốc giây"]
  C --> C3["Ghi chú<br/>FR-20"] --> C3a["1. Theo từng mục<br/>2. Chung cho cả bài"]
  C --> C4{"Quyết định"} --> C5["Duyệt: tạo phiên bản mới"]
  C4 --> C6["Trả lại: về bản nháp"]
  D["Bài tự hỏi"] -.-> D1["Danh sách<br/>FR-32, 33"] -.-> D1a["1. Câu hỏi của người học<br/>2. Số lần được hỏi, bị báo<br/>3. Nguồn đã dùng"]
  D -.-> D2["Gửi duyệt hoặc ẩn"]
  E["Thuật ngữ"] -.-> E1["Theo phòng ban<br/>FR-13"] -.-> E1a["1. Từ gốc<br/>2. Cách viết<br/>3. Cách đọc<br/>4. Ghi chú"]
  classDef area fill:#0f7a66,color:#fff,stroke:#0f7a66
  classDef fn fill:#5d6f82,color:#fff,stroke:#5d6f82
  classDef box fill:#fff,color:#1d2733,stroke:#8fa1b3,text-align:left
  classDef act fill:#c3d0dc,color:#1d2733,stroke:#8fa1b3
  classDef later fill:#fff,color:#1d2733,stroke:#8fa1b3,stroke-dasharray:5 4
  class C area
  class C1,C2,C3 fn
  class C1a,C2a,C3a box
  class C5,C6 act
  class D,D1,D1a,D2,E,E1,E1a later
```

Không nằm trên giao diện xưởng: FR-25, FR-28, FR-29, FR-30 (chỉ có API cho WorkSim; người học thấy chúng trong Practice).
