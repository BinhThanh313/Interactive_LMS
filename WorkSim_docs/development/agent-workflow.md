# Làm việc với Codex và Antigravity

## Một bộ quy tắc chung

Đặt [AGENTS.md](../../AGENTS.md) ở gốc repository. [GEMINI.md](../../GEMINI.md) chỉ nhắc cách bắt đầu và bàn giao trong Antigravity. Không cần sao chép nguyên bộ quy tắc vào từng công cụ. Nếu repo đã có hướng dẫn, so sánh và gộp phần WorkSim, giữ nguyên quy ước và hook của nhóm.

Nguồn về cơ chế nạp chỉ dẫn gồm [OpenAI Codex](https://developers.openai.com/codex/guides/agents-md/) và [Google Antigravity](https://antigravity.google/docs/learn/prompting/). Hướng dẫn toàn cục hoặc thư mục con có thể ảnh hưởng tới phiên. Mở đúng gốc dự án, tạo phiên mới sau khi sửa quy tắc. Kiểm tra bằng prompt sau trước khi giao công việc.

> Chỉ đọc. Cho biết tên dự án, BR quy định điều kiện hoàn thành, việc AI không được làm và tài liệu xác định phạm vi v0.3. Dẫn đường dẫn thực tế. Không sửa file.

Kỳ vọng thấy WorkSim, BR-11 cho BE-101, BR-23–24 cho cuối kỳ, không thực thi Java và không cho AI tự ghi trạng thái, cùng docs/requirements/PRD.md. Nếu thiếu, yêu cầu đọc AGENTS.md trực tiếp và kiểm tra thư mục làm việc.

## Khi nhận việc theo P01–P09

Đọc [lộ trình học](../learning/knowledge-roadmap.md) để biết trọng tâm kỹ thuật của mốc. Chỉ dùng [mẫu thiết kế](../architecture/design-patterns.md) phù hợp với nhu cầu của WS. Khi đổi ranh giới module, cập nhật [sơ đồ](../architecture/architecture-views.md). Khi đổi HTTP, đối chiếu cả [bảng hành vi](../api/api-specification.md) và [OpenAPI](../api/openapi.yaml). Ghi rõ kiểm tra nào chỉ chạy trên tài liệu.

## Hai cách phối hợp

- **Một người viết, một người review.** Cách mặc định cho v0.3. Chọn một công cụ sửa, công cụ còn lại chỉ đọc thay đổi và báo vấn đề có thể tái hiện. Đổi vai ở task sau nếu tiện.
- **Hai nhánh độc lập.** Khi đã có repo và commit gốc, tạo hai working tree riêng. Chốt hợp đồng API trước, giao một bên backend và bên còn lại frontend. Một bên duy nhất sửa migration, lockfile chung và hợp đồng API trong mỗi lượt.

Ví dụ Git Bash tại repo đã có commit, dùng tên nhánh và đường dẫn chưa tồn tại.

```bash
git status --short
git worktree add -b feat/be101-api ../worksim-api HEAD
git worktree add -b feat/be101-ui ../worksim-ui HEAD
git worktree list
```

Mở mỗi công cụ ở một working tree. Dùng database thử và cổng riêng nếu chạy đồng thời. Review từng diff rồi tích hợp lần lượt. Chạy lại test tích hợp trên nhánh sau khi gộp. Không trỏ hai tiến trình ghi vào cùng một checkout.

## Ba prompt dùng ngay

**Triển khai một phần nhỏ**

> Đọc AGENTS.md và P03/D04. Chỉ triển khai bảng chuyển trạng thái BR-03 cùng test cho mọi cạnh hợp lệ và cạnh cấm. Không thêm framework hoặc gọi LLM. Trả lại đường dẫn đã sửa, lệnh test và kết quả thật.

**Review chéo**

> Chỉ đọc diff của nhánh đang mở. Kiểm tra BR-08, BR-09 và AC-10, AC-12. Tìm trường hợp nộp trùng hoặc phản hồi về sau timeout. Với từng phát hiện, chỉ file, hàm, cách tái hiện và test còn thiếu. Không tự sửa.

**Bàn giao giữa các phiên**

> Tóm tắt công việc theo mẫu bên dưới, phân biệt thao tác đã chạy với kế hoạch. Không đưa khóa, token hoặc nội dung bài thật vào bản bàn giao.

| Trường | Dữ liệu cần ghi |
|---|---|
| Mục tiêu | Pxx, WS, UC, Dxx nếu có, FR, BR, AC và điều ngoài phạm vi |
| Nền làm việc | Nhánh, commit đầu, working tree, file thay đổi chưa commit |
| Kết quả | Phụ thuộc, ảnh hưởng dữ liệu, hợp đồng đổi, file sửa, test và kết quả, mô hình giả hay thật |
| Việc tiếp theo | Trở ngại, lệnh tái hiện, người hoặc công cụ phụ trách |

Dán bàn giao vào phiên mới hoặc phần mô tả PR. Khi đổi công cụ, đọc lại trạng thái Git thay vì chỉ dựa vào tóm tắt.
