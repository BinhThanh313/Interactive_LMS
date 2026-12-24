# Interactive LMS

Công ty ảo giúp **nhân viên mới và thực tập sinh IT** tập làm việc trước khi vào việc thật: học đúng kiến thức còn thiếu, rồi dùng ngay để xử lý task và tình huống cùng các đồng nghiệp AI.

> **Trạng thái:** đang chốt tài liệu, chưa có code. Hiện mô phỏng một phòng IT, vị trí thực tập sinh Backend, trên web.

## Toàn cảnh

![Mind map toàn cảnh dự án](mindmap/toan-canh-du-an.png)

File để sửa: [toan-canh-du-an.xmind](mindmap/toan-canh-du-an.xmind). Sửa xong thì xuất lại ảnh PNG cùng tên.

## Người học trải qua những gì

Ví dụ với task đầu tiên, tính tiền hoàn khi khách hủy phòng:

1. PM giao task. Yêu cầu còn thiếu thông tin, người học phải tự hỏi BA.
2. Người học chưa biết thử các trường hợp ngay tại ngưỡng, nên chuyển sang chế độ học tập.
3. Đức, Mentor AI, mở bài học 3–5 phút về kỹ năng đó trong khóa học, với ví dụ khác để không lộ đáp án. Người học hỏi gì thì agent trả lời từ kho khóa học; kho chưa có thì gửi ticket để người quản lý bổ sung, có câu trả lời sẽ được báo.
4. Người học quay lại task, nộp bài. Tech Lead hỏi lại để xem họ có thật sự hiểu không.
5. Kết quả dựa trên bằng chứng công việc, không dựa trên điểm luyện tập.

| | Học tập (Practice) | Làm việc (Simulation) |
|---|---|---|
| Để làm gì | Lấp chỗ còn hổng | Chứng minh tự làm được |
| Có gì | Bài học, bài tập có gợi ý, làm lại thoải mái | Task nối tiếp, tình huống phát sinh, thời hạn |
| Kết quả | Chỉ để luyện | Xét đạt hay chưa đạt cho kỳ mô phỏng |

## Hai phần của dự án

```mermaid
flowchart TD
  U["Người học:<br/>người thật duy nhất trong phòng ảo"] <--> W
  M["Người quản lý"] <--> X
  subgraph W["WorkSim: công ty ảo"]
    P["Học tập<br/>với Đức, Mentor AI"] <--> S["Làm việc<br/>với 7 vai AI"]
  end
  subgraph X["Xưởng tạo khóa học: AI có workflow"]
    V["Nhiều video dài"] --> O["Lập đề cương,<br/>người quản lý duyệt"] --> G["Sinh từng bài,<br/>người quản lý duyệt"] --> K[("Kho khóa học")]
    T["Ticket"] --> V
  end
  K -->|"khóa học, câu trả lời"| W
  W -->|"kho chưa có: gửi ticket"| T
```

| Phần | Lo việc gì | Tài liệu |
|---|---|---|
| **WorkSim** | Giao diện của người học, 7 vai AI, task, tình huống, đánh giá | [WorkSim_docs](WorkSim_docs/README.md) |
| **Xưởng tạo khóa học** | Công cụ của người quản lý: từ nhiều video dài ra một khóa gồm nhiều bài, mỗi bài có video ngắn tiếng Việt, tài liệu, câu hỏi, cuối khóa có bài kiểm tra; giữ kho, xử lý ticket | [docs](docs/README.md) |

Hai phần chỉ gặp nhau ở gói khóa học (`course.json`) và vài API, nên làm song song được. Cách ghép: [INTEGRATION_GUIDE](docs/integration/INTEGRATION_GUIDE.md).

## Nguyên tắc chung

- **Có căn cứ.** Bài học dẫn về đúng câu trong video gốc; nhận xét dẫn về đúng bài làm.
- **AI không tự quyết kết quả.** Code áp dụng luật chấm; AI chỉ đề xuất và giải thích.
- **Người duyệt trước, người học xem sau.** AI soạn khóa học, nhưng nội dung chỉ tới người học khi người quản lý đã duyệt.
- **Khó vì giống thật, không vì đánh đố.** Không tạo lỗi giả; làm đúng thì qua.
- **Tôn trọng nguồn.** Đọc video YouTube qua link, không tải về, luôn ghi nguồn.

## Đường tới bản demo

Thứ tự đề xuất, cả nhóm chưa chốt. Mã mốc theo [kế hoạch xưởng](docs/planning/PLANNING.md) và [kế hoạch WorkSim](WorkSim_docs/planning/sprint-plan.md).

| Bước | Xưởng | WorkSim | Xong khi |
|---|---|---|---|
| 1. Chốt chỗ nối | Mốc 0–1 | P01 | Hai bên đồng ý gói khóa học và chỗ người học xem khóa |
| 2. Mỗi phần tự chạy được | Mốc 2–4 | P02–P03 | Có một khóa học thật; làm trọn được task BE-101 |
| 3. **Demo chung** | Khóa học, agent gợi ý video | BE-101; xem khóa trong Practice hoặc trên trang xem thử của xưởng | Đi được từ video dài tới khóa học, rồi tới task |
| 4. Thử với người thật | Mốc 5 | Thử BE-101 | 3–5 người, có số đo trước và sau |
| 5. Mở rộng | Mốc 6–8, gồm hỏi đáp và ticket | P04–P09 | Theo kết quả bước 4 |

## Còn phải chốt

| Việc | Ai trả lời |
|---|---|
| Người học xem khóa học, hỏi agent và gửi ticket ở đâu trong WorkSim, làm khi nào | Nhóm |
| Đọc YouTube qua link có đúng ý mentor không; có dùng ngoài học tập và demo không | Mentor |
| Người quản lý tự duyệt chuyên môn, hay cần thêm người duyệt riêng | Mentor |
| Phần làm việc khó tới mức nào; tạm theo WorkSim: giống thật, không đánh đố | Nhóm, mentor |
| Ngày demo | Mentor |

Danh sách đầy đủ kèm giả định tạm: [PLANNING mục 4](docs/planning/PLANNING.md#4-câu-hỏi-chờ-chốt).

## Nên đọc gì

| Bạn là | Đọc theo thứ tự |
|---|---|
| Mentor | Trang này → [Yêu cầu của xưởng](docs/requirement-engineering/2-spec/REQUIREMENTS.md) → [PRD của WorkSim](WorkSim_docs/requirements/PRD.md) |
| Người làm WorkSim | [INTEGRATION_GUIDE](docs/integration/INTEGRATION_GUIDE.md), nhất là mục 4 và 9 |
| Người làm xưởng | [Thiết kế workflow và agent](docs/technical/AI_PIPELINE_DESIGN.md) → [Kế hoạch](docs/planning/PLANNING.md) |
| Người mới vào nhóm | Trang này → [Kỳ thực tập mẫu](WorkSim_docs/scenarios/internship.md) → README của phần mình làm |

```
README.md         trang này, cho cả dự án
mindmap/          mind map toàn cảnh
docs/             tài liệu xưởng tạo khóa học
WorkSim_docs/     tài liệu công ty ảo
```

Hai bộ tài liệu cùng dùng mã FR, BR, UC, NFR nhưng **khác nghĩa**, nên khi nhắc tới một mã hãy ghi rõ của phần nào. Đổi `course.json`, `lesson.json` hoặc API thì báo cho phần kia trước.
