# Xưởng tạo khóa học (Lesson Studio)

[← README của cả dự án](../README.md)

Công cụ của **người quản lý đào tạo**: đưa vào nhiều video dài, nhận ra **một khóa học tiếng Việt** gồm nhiều bài. Mỗi bài có video ngắn 3–5 phút, tài liệu một trang, câu hỏi có đáp án; cuối khóa có bài kiểm tra đầu ra. Mọi nội dung truy được về video gốc và **đã có người duyệt** trước khi tới người học.

> **Trạng thái: bản 0.4. Chưa có code.** Đây là phần của tôi trong dự án nhóm.
> Bản 0.4 đổi đơn vị từ bài lẻ sang khóa học và **đánh số lại** các mã FR, BR, UC, US, E, TC, M. Mã của bản 0.3 không còn dùng.
> Câu hỏi chưa có trả lời thì làm theo giả định tạm ở [PLANNING mục 4](planning/PLANNING.md#4-câu-hỏi-chờ-chốt).
> **[chờ chốt]** nghĩa là đề xuất chưa được mentor hoặc bạn cùng nhóm xác nhận. `TBD` chỉ được thay bằng số đo thật; ngưỡng đặt trước khi đo thì ghi "(đề xuất)".

## Bức tranh chung

Sản phẩm của cả nhóm là một **công ty ảo để đào tạo nhân viên mới và thực tập sinh**, hiện mô phỏng một phòng IT. Trong phòng đó người học là **người thật duy nhất**; mọi đồng nghiệp là agent.

| Phần | Thư mục | Ai dùng | Lo việc gì |
|---|---|---|---|
| **Xưởng** | `docs/` | Người quản lý | Làm khóa học, giữ kho, xử lý ticket |
| **WorkSim** (bạn cùng nhóm) | `WorkSim_docs/` (đang chỉnh sửa) | Người học | Phòng IT ảo: agent, task, xem khóa, đánh giá |

```mermaid
flowchart LR
  subgraph X["Xưởng: phía người quản lý"]
    V["Nhiều video dài"] --> P1["AI đọc, gộp ý,<br/>lập đề cương"] --> D1{{"Duyệt<br/>đề cương"}}
    D1 --> P2["AI sinh từng bài và<br/>bài kiểm tra cuối khóa"] --> D2{{"Duyệt,<br/>phát hành"}}
    D2 --> K[("Kho khóa học")]
    T["Ticket"] --> V
  end
  subgraph W["WorkSim: phía người học"]
    AG["Các agent"] <--> H["Người học"]
  end
  K -->|"khóa học"| H
  AG -->|"tìm câu trả lời"| K
  AG -->|"kho chưa có"| T
  K -->|"báo đã có câu trả lời"| AG
```

### Khi người học hỏi agent

| Kho | Chuyện gì xảy ra |
|---|---|
| Có, kể cả ở khóa khác | Agent trả lời ngay, chỉ chỗ mở lại. Lộ trình đang học không đổi |
| Chưa có | Người học gửi ticket. Người quản lý từ chối kèm lý do, hoặc thêm bài, tạo khóa mới. Phát hành xong thì người hỏi được báo và mở **đúng đoạn trả lời** |

Hệ thống không tự sinh bài cho người học, vì như vậy sẽ bỏ qua bước người duyệt.

## Mind map

File gốc để sửa: [xuong-tao-bai-hoc.xmind](mindmap/xuong-tao-bai-hoc.xmind). Sửa xong thì xuất lại ảnh PNG cùng tên.

![Mind map xưởng tạo khóa học](mindmap/xuong-tao-bai-hoc.png)

## Đọc theo thứ tự nào

| Bạn là | Đọc |
|---|---|
| Mentor | Trang này → [REQUIREMENTS](requirement-engineering/2-spec/REQUIREMENTS.md) → [PLANNING](planning/PLANNING.md) |
| Bạn cùng nhóm | [INTEGRATION_GUIDE](integration/INTEGRATION_GUIDE.md) |
| Người làm | [USE_CASES](requirement-engineering/1-usecase/USE_CASES.md) → [AI_PIPELINE_DESIGN](technical/AI_PIPELINE_DESIGN.md) → [ARCHITECTURE](technical/ARCHITECTURE.md) → PLANNING |

## Bộ tài liệu

| Nhóm | Tài liệu | Trả lời câu hỏi |
|---|---|---|
| Use case | [USE_CASES](requirement-engineering/1-usecase/USE_CASES.md) | Ai dùng, dùng theo các bước nào? |
| Spec | [REQUIREMENTS](requirement-engineering/2-spec/REQUIREMENTS.md) | Phải làm chức năng nào, theo quy tắc gì? |
| | [USER_STORIES](requirement-engineering/2-spec/USER_STORIES.md) | Chia việc ra sao (INVEST), khi nào là xong? |
| | [FEATURE_MATRIX](requirement-engineering/2-spec/FEATURE_MATRIX.md) | Chức năng nào nằm ở màn hình, API, bảng, test nào? |
| UX | [INFORMATION_ARCHITECTURE](requirement-engineering/3-information-architecture/INFORMATION_ARCHITECTURE.md) | Có khu vực nào, khóa và ticket đi qua trạng thái nào? |
| UI, API, dữ liệu | [UI_UX_SPEC](requirement-engineering/4-uiux/UI_UX_SPEC.md) | Từng màn hình có gì? |
| | [DESIGN_SYSTEM](requirement-engineering/4-uiux/DESIGN_SYSTEM.md) | Màu, chữ, mẫu cảnh của video mới |
| | [API_CONTRACTS](requirement-engineering/4-uiux/API_CONTRACTS.md) | Gọi API thế nào? |
| | [DATABASE_DESIGN](requirement-engineering/4-uiux/DATABASE_DESIGN.md) | Lưu dữ liệu gì, ràng buộc gì? |
| Kỹ thuật | [AI_PIPELINE_DESIGN](technical/AI_PIPELINE_DESIGN.md) | Từng bước AI nhận gì, trả gì, kiểm thế nào? |
| | [ARCHITECTURE](technical/ARCHITECTURE.md) | Hệ thống gồm phần nào, chạy ra sao? |
| Ghép | [INTEGRATION_GUIDE](integration/INTEGRATION_GUIDE.md) | WorkSim dùng khóa học và ticket thế nào? |
| Kế hoạch | [PLANNING](planning/PLANNING.md) | Làm gì trước, rủi ro gì, còn gì chưa chốt? |
| | [TEST_PLAN](planning/TEST_PLAN.md) | Kiểm đúng và kiểm có ích thế nào? |

Hợp đồng máy đọc được: [course.schema.json](integration/contracts/course.schema.json), [lesson.schema.json](integration/contracts/lesson.schema.json), [exam.schema.json](integration/contracts/exam.schema.json), và [gói mẫu](integration/contracts/example/course.json).

## Phạm vi

| Phần của xưởng | Không thuộc xưởng |
|---|---|
| Nhận nhiều video, hiểu nội dung, lập đề cương | Phòng IT ảo, các agent, giao diện của người học |
| Sinh video ngắn, tài liệu, câu hỏi, bài kiểm tra cuối khóa kèm đáp án và ngưỡng đạt | Trò chuyện, giao việc, giao khóa |
| Duyệt, phát hành, giữ kho | Lưu tiến độ, chấm câu hỏi và bài kiểm tra, đánh giá kỳ thực tập |
| Tìm trong kho, nhận và xử lý ticket | Viết câu trả lời cho người học, hiện thông báo |

## Từ dùng chung

| Từ | Nghĩa |
|---|---|
| Người quản lý | Người phụ trách đào tạo; tạo, duyệt, phát hành khóa, xử lý ticket |
| Người học | Nhân viên mới hoặc thực tập sinh; ở trong phòng IT ảo, không vào xưởng |
| Agent | Đồng nghiệp AI của người học, thuộc WorkSim. Khác với *agent gợi ý nguồn* của xưởng |
| Video gốc | Video dài đưa vào |
| Ý chính | Một điều video gốc có nói, kèm câu gốc và mốc giây |
| Ý của khóa | Ý chính sau khi gộp các video; có thể có nhiều nguồn |
| Đề cương | Danh sách bài theo thứ tự, mục tiêu và ý của từng bài. Duyệt xong mới sinh bài |
| Khóa học | Nhiều bài theo thứ tự và một bài kiểm tra cuối khóa, có số phiên bản |
| Bài kiểm tra cuối khóa | Bài kiểm tra đầu ra: ngân hàng câu hỏi tình huống phủ mọi mục tiêu, có ngưỡng đạt |
| Bài | Một video ngắn, một tài liệu, các câu hỏi |
| Cảnh | Một đoạn của video ngắn: lời giảng và mẫu cảnh |
| Kho | Các khóa **đã phát hành** |
| Gói | `course.json`, `kiem-tra.json` và thư mục từng bài |
| Ticket | Yêu cầu bổ sung **kiến thức** do người học gửi. Không phải ticket công việc trong WorkSim |

## Khi thay đổi

Thứ tự: REQUIREMENTS → USER_STORIES → tài liệu thiết kế liên quan → FEATURE_MATRIX → code. Đổi `course.json`, `lesson.json` hoặc API dành cho WorkSim thì phải báo bạn cùng nhóm trước.
