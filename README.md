# Xưởng tạo bài học (Lesson Studio)

Từ một video dài, tạo ra **gói bài học tiếng Việt**: video mới 3–5 phút, tài liệu một trang, câu hỏi có đáp án. Mọi nội dung truy được về video gốc. Ứng dụng công ty ảo của bạn cùng nhóm lấy gói này để dạy người học.

> **Trạng thái: bản nháp 0.2, chưa có code.** Đây là phần của tôi trong dự án nhóm mới.
> **[chờ chốt]** nghĩa là đề xuất chưa được mentor hoặc bạn cùng nhóm xác nhận. `TBD` chỉ được thay bằng số đo thật.

## Bức tranh chung

Sản phẩm của cả nhóm là một **công ty ảo 3D để đào tạo nhân viên mới và thực tập sinh**. Người học vào từng phòng ban, gặp agent đóng vai PO, PM, Senior..., học bài rồi làm thử việc thật, thay vì chỉ chat qua lại. Repo này chỉ là **một phần**: xưởng làm ra bài học cho công ty ảo dùng.

```mermaid
flowchart LR
  subgraph X["Xưởng tạo bài học (repo này)"]
    V["Video dài"] --> L["Video mới, tài liệu,<br/>câu hỏi, đáp án"] --> D["Người duyệt"]
  end
  D -->|"gói lesson.json"| P
  subgraph C["Công ty ảo 3D (bạn cùng nhóm)"]
    P["Vào phòng ban,<br/>nhận việc từ agent"] --> H["Học bài,<br/>trả lời câu hỏi"] --> T["Xử lý<br/>tình huống"] --> N["Nhận xét,<br/>xem lại chỗ sai"]
  end
```

| Người học làm gì | Công ty ảo lo | Xưởng cung cấp |
|---|---|---|
| Vào phòng ban, nhận việc | Phòng 3D, agent | Phòng ban, vai trò, mục tiêu bài học |
| Học bài, trả lời câu hỏi | Phát video, dừng để hỏi, chấm **[chờ chốt]** | Video mới, tài liệu, câu hỏi, đáp án |
| Xử lý tình huống **[chờ chốt]** | Agent diễn tình huống | Chưa chốt ai soạn, ai chấm (Q3) |
| Xem lại chỗ sai | Agent nhận xét, mở lại video | Mốc giây cần xem lại, câu gốc trong nguồn |

Phòng IT làm trước, các phòng khác dùng lại cùng cách làm với nội dung khác. Hai phần chỉ gặp nhau ở gói bài học nên làm song song được. Câu hỏi còn mở nằm ở [PLANNING mục 4](docs/planning/PLANNING.md#4-câu-hỏi-chờ-chốt).

## Mind map

Toàn cảnh phần xưởng tạo bài học, 8 nhánh. File gốc để sửa: [xuong-tao-bai-hoc.xmind](docs/mindmap/xuong-tao-bai-hoc.xmind). Sửa xong thì xuất lại ảnh PNG cùng tên.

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
| [AI_PIPELINE_DESIGN](docs/technical/AI_PIPELINE_DESIGN.md) | Mỗi bước AI nhận gì, trả gì, kiểm thế nào? | Người làm |

### Ghép với công ty ảo (`docs/integration/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [INTEGRATION_GUIDE](docs/integration/INTEGRATION_GUIDE.md) | Dùng gói bài học thế nào? | **Bạn cùng nhóm** |

### Kế hoạch và kiểm thử (`docs/planning/`)

| Tài liệu | Trả lời câu hỏi | Ai nên đọc |
|---|---|---|
| [PLANNING](docs/planning/PLANNING.md) | Làm gì trước, rủi ro gì, còn gì chưa chốt? | Mentor, cả nhóm |
| [TEST_PLAN](docs/planning/TEST_PLAN.md) | Kiểm đúng và kiểm có ích thế nào? | Người làm |

Hợp đồng máy đọc được: [lesson.schema.json](docs/integration/contracts/lesson.schema.json) và [lesson.example.json](docs/integration/contracts/lesson.example.json).

**Đọc nhanh:** mentor đọc REQUIREMENTS rồi PLANNING. Bạn cùng nhóm đọc INTEGRATION_GUIDE.

## Phạm vi

| Phần của tôi | Không thuộc phần của tôi |
|---|---|
| Nhận video, hiểu nội dung, thiết kế bài | Phòng ban và nhân vật 3D |
| Sinh video mới, tài liệu, câu hỏi, đáp án | Agent đóng vai, giao việc, trò chuyện |
| Kiểm nguồn, duyệt, đóng gói | Phát bài, chấm bài, lưu điểm và tiến độ **[chờ chốt]** |

## Từ dùng chung

| Từ | Nghĩa |
|---|---|
| Người học | Nhân viên mới hoặc thực tập sinh, học trong công ty ảo, không vào xưởng |
| Video gốc | Video dài đưa vào |
| Video mới | Video 3–5 phút do xưởng dựng, không cắt từ video gốc |
| Ý chính | Một điều video gốc có nói, kèm câu gốc và mốc giây |
| Mục tiêu | Việc người học làm được sau bài |
| Cảnh | Một đoạn của video mới: lời giảng + mẫu cảnh |
| Nguồn | Liên kết từ cảnh, câu hỏi, mục tài liệu về ý chính |
| Gói bài học | `lesson.json` và các file đi kèm, có số phiên bản |

## Khi thay đổi

Thứ tự: REQUIREMENTS → USER_STORIES → tài liệu thiết kế liên quan → FEATURE_MATRIX → code. Đổi `lesson.json` thì phải báo bạn cùng nhóm trước.
