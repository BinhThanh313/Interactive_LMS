# Xưởng tạo bài học (Lesson Studio)

Từ 1–3 video dài, tạo ra **gói bài học tiếng Việt**: video mới 3–5 phút, tài liệu một trang, câu hỏi có đáp án. Mọi nội dung truy được về video gốc. WorkSim, ứng dụng công ty ảo của bạn cùng nhóm, lấy gói này để dạy người học.

> **Trạng thái: bản 0.3, chờ bạn cùng nhóm xác nhận để chốt. Chưa có code.** Đây là phần của tôi trong dự án nhóm mới.
> Câu hỏi chưa có trả lời thì làm theo giả định tạm ở [PLANNING mục 4](docs/planning/PLANNING.md#4-câu-hỏi-chờ-chốt).
> **[chờ chốt]** nghĩa là đề xuất chưa được mentor hoặc bạn cùng nhóm xác nhận. `TBD` chỉ được thay bằng số đo thật; ngưỡng đặt trước khi đo thì ghi "(đề xuất)".

## Bức tranh chung

Sản phẩm của cả nhóm là một **công ty ảo để đào tạo nhân viên mới và thực tập sinh**, hiện mô phỏng **một phòng IT**. Người học làm việc với các vai AI (PM, BA, Tech Lead, Mentor...) theo hai chế độ: học tập và làm việc. Repo này có tài liệu của hai phần:

| Phần | Thư mục | Lo việc gì |
|---|---|---|
| **Xưởng tạo bài học** | `docs/` | Làm ra bài học: video, tài liệu, câu hỏi |
| **WorkSim** (bạn cùng nhóm) | [`WorkSim_docs/`](WorkSim_docs/README.md) | Công ty ảo NovaTech: vai AI, task, tình huống, đánh giá |

Phần còn lại của trang này nói về xưởng. Hai bộ tài liệu đều dùng mã FR, BR, UC, NFR nhưng **khác nghĩa**.

```mermaid
flowchart LR
  G["Người soạn<br/>chọn 1–3 video YouTube"] -->|"bài được giao"| X["Xưởng sinh bài:<br/>video, tài liệu, câu hỏi"]
  Q["Người học hỏi Đức,<br/>kho chưa có bài"] -->|"bài tự hỏi: tự tìm<br/>YouTube"| X
  X -->|"bài được giao"| D["Người duyệt"] --> K[("Kho bài học")]
  X -->|"bài tự hỏi, máy tự kiểm,<br/>nhãn chưa duyệt"| K
  subgraph C["WorkSim (bạn cùng nhóm)"]
    P["Học tập: Practice<br/>học bài, luyện tập với Đức"] <--> L["Làm việc: Simulation<br/>task, tình huống, đánh giá"]
  end
  K --> P
```

| | Bài được giao | Bài tự hỏi |
|---|---|---|
| Khi nào | Đức giao theo kỹ năng cần cho task | Người học chủ động hỏi |
| Nguồn | Video YouTube người soạn chọn | Kho trước, chưa có mới tìm YouTube |
| Duyệt | Trước khi dùng | Sau; trong lúc đó gắn nhãn "AI tạo, chưa duyệt" |

Kết quả trong Practice chỉ để luyện tập. Đạt hay trượt do task trong Simulation quyết định. Hai phần gặp nhau ở gói bài học và vài API, nên làm song song được. Câu hỏi còn mở nằm ở [PLANNING mục 4](docs/planning/PLANNING.md#4-câu-hỏi-chờ-chốt).

## Mind map

Toàn cảnh phần xưởng tạo bài học, 8 nhánh. File gốc để sửa: [xuong-tao-bai-hoc.xmind](docs/mindmap/xuong-tao-bai-hoc.xmind). Sửa xong thì xuất lại ảnh PNG cùng tên.

> Ảnh dưới đây **cũ hơn** file `.xmind`: chưa có luồng bài tự hỏi và phần ghép với WorkSim. Xuất lại ảnh rồi thì xóa dòng này.

![Mind map xưởng tạo bài học](docs/mindmap/xuong-tao-bai-hoc.png)

## Bộ tài liệu

### Requirement Engineering (`docs/requirement-engineering/`)

Chia theo đúng bốn nhánh của mind map Requirement Engineering. INVEST nằm trong USER_STORIES.

#### Usecase diagram (`docs/requirement-engineering/1-usecase/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [USE_CASES](docs/requirement-engineering/1-usecase/USE_CASES.md) | Ai dùng, dùng theo các bước nào? | Mentor, cả nhóm |

#### Spec → User story → INVEST (`docs/requirement-engineering/2-spec/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [REQUIREMENTS](docs/requirement-engineering/2-spec/REQUIREMENTS.md) | Phải làm chức năng nào, tới mức nào? | Mentor, cả nhóm |
| [USER_STORIES](docs/requirement-engineering/2-spec/USER_STORIES.md) | Chia việc ra sao, khi nào là xong? | Người làm |
| [FEATURE_MATRIX](docs/requirement-engineering/2-spec/FEATURE_MATRIX.md) | Chức năng nào nằm ở màn hình, API, bảng, test nào? | Người làm |

#### Information Architecture (UX) (`docs/requirement-engineering/3-information-architecture/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [INFORMATION_ARCHITECTURE](docs/requirement-engineering/3-information-architecture/INFORMATION_ARCHITECTURE.md) | Ứng dụng có khu vực nào, đi lại thế nào? | Người làm giao diện |

#### UIUX → API, Database Diagram (`docs/requirement-engineering/4-uiux/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [UI_UX_SPEC](docs/requirement-engineering/4-uiux/UI_UX_SPEC.md) | Từng màn hình có gì, phản ứng thế nào? | Người làm giao diện |
| [DESIGN_SYSTEM](docs/requirement-engineering/4-uiux/DESIGN_SYSTEM.md) | Màu, chữ, mẫu cảnh của video mới | Người làm giao diện và video |
| [API_CONTRACTS](docs/requirement-engineering/4-uiux/API_CONTRACTS.md) | Gọi API thế nào? | Người làm, bạn cùng nhóm |
| [DATABASE_DESIGN](docs/requirement-engineering/4-uiux/DATABASE_DESIGN.md) | Lưu dữ liệu gì, ràng buộc gì? | Người làm |

### Kỹ thuật (`docs/technical/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [ARCHITECTURE](docs/technical/ARCHITECTURE.md) | Hệ thống gồm phần nào, chạy ra sao? | Người làm |
| [AI_PIPELINE_DESIGN](docs/technical/AI_PIPELINE_DESIGN.md) | Agent quyết định gì, mỗi bước AI nhận gì, trả gì, kiểm thế nào? | Người làm |

### Ghép với WorkSim (`docs/integration/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [INTEGRATION_GUIDE](docs/integration/INTEGRATION_GUIDE.md) | Dùng gói bài học thế nào? | **Bạn cùng nhóm** |

### Kế hoạch và kiểm thử (`docs/planning/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [PLANNING](docs/planning/PLANNING.md) | Làm gì trước, rủi ro gì, còn gì chưa chốt? | Mentor, cả nhóm |
| [TEST_PLAN](docs/planning/TEST_PLAN.md) | Kiểm đúng và kiểm có ích thế nào? | Người làm |

Hợp đồng máy đọc được: [lesson.schema.json](docs/integration/contracts/lesson.schema.json), ví dụ [bài được giao](docs/integration/contracts/lesson.example.json) và [bài tự hỏi](docs/integration/contracts/lesson.on-demand.example.json).

**Đọc nhanh:** mentor đọc REQUIREMENTS rồi PLANNING. Bạn cùng nhóm đọc INTEGRATION_GUIDE.

## Phạm vi

| Phần của tôi | Không thuộc phần của tôi |
|---|---|
| Nhận video, hiểu nội dung, thiết kế bài | Công ty ảo, vai AI, giao diện của người học |
| Sinh video mới, tài liệu, câu hỏi, đáp án | Trò chuyện, giao bài, giao task, tình huống |
| Kho bài học: tìm bài, tự tìm nguồn khi chưa có | Quyết định lúc nào giao bài nào |
| Kiểm nguồn, duyệt, đóng gói | Phát bài, chấm câu hỏi, lưu tiến độ, đánh giá kỳ thực tập |

## Từ dùng chung

| Từ | Nghĩa |
|---|---|
| Người học | Nhân viên mới hoặc thực tập sinh, học trong WorkSim, không vào xưởng |
| WorkSim, công ty ảo | Phần của bạn cùng nhóm, nơi người học học và làm việc |
| Đức | Vai AI trong WorkSim; ở Practice là Mentor, người giao bài và nhận câu hỏi |
| Bài được giao | Bài soạn và duyệt trước, Đức giao cho người học |
| Bài tự hỏi | Bài sinh ra từ câu hỏi của người học khi kho chưa có |
| Kho | Các bài học đã có gói, cả đã duyệt lẫn chưa duyệt |
| Video gốc | Video dài đưa vào |
| Video mới | Video 3–5 phút do xưởng dựng, không cắt từ video gốc |
| Ý chính | Một điều video gốc có nói, kèm câu gốc và mốc giây |
| Mục tiêu | Việc người học làm được sau bài |
| Cảnh | Một đoạn của video mới: lời giảng + mẫu cảnh |
| Nguồn | Liên kết từ cảnh, câu hỏi, mục tài liệu về ý chính |
| Gói bài học | `lesson.json` và các file đi kèm, có số phiên bản |

## Khi thay đổi

Thứ tự: REQUIREMENTS → USER_STORIES → tài liệu thiết kế liên quan → FEATURE_MATRIX → code. Đổi `lesson.json` thì phải báo bạn cùng nhóm trước.
