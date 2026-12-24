# Quy ước triển khai và review

Đây là cấu trúc mục tiêu. Chỉ thêm thư mục khi có code cần sử dụng. Tên thật của script và lệnh kiểm tra phải được đối chiếu với manifest sau khi khởi tạo.

| Khu vực dự kiến | Nội dung | Không đặt tại đây |
|---|---|---|
| backend/app/domain | Policy, chuyển trạng thái và giá trị bất biến | HTTP, ORM, SDK mô hình |
| backend/app/application | Ca sử dụng, giao dịch và giao diện cổng | Route hoặc chi tiết prompt riêng nhà cung cấp |
| backend/app/infrastructure | PostgreSQL, adapter AI, fixture giả | Logic quyết định hoàn thành |
| backend/app/presentation | FastAPI, schema công khai, ánh xạ lỗi | Quy tắc chấm hoặc bảng đáp án trả khách |
| backend/tests | unit, integration, ai, fixtures | Khóa thật, dữ liệu sinh viên |
| frontend/src/features | auth, internships, sessions, workspace, practice, reports | Chính sách ẩn hoặc API key |
| frontend/src/components | Form, thông báo và thành phần dùng lại | Logic nghiệp vụ riêng một task |
| scenarios | Phiên bản kịch bản phía server và dữ liệu mẫu | Source code nội bộ doanh nghiệp |

## Clean Code trong từng module

- Đặt tên theo nghiệp vụ. Phân biệt session đăng nhập, phiên xử lý task và practice_run. Dùng từ chỉ hành động cho lệnh và sự kiện đã xảy ra cho thông báo.
- Tách phần tính toán thuần khỏi đọc, ghi và gọi mạng. Đưa ngưỡng, mã luật và phiên bản về một nguồn. Giữ tên trạng thái trùng với BR-03.
- Trả lỗi nghiệp vụ có mã ổn định. Chỉ ánh xạ sang HTTP tại presentation. Chú thích lý do bảo toàn quyền, thứ tự khóa hoặc xử lý đồng thời khi tên hàm chưa diễn đạt đủ.
- Ở frontend, tách trạng thái bản nháp khỏi dữ liệu đã xác nhận. Gom chuyển đổi DTO ở biên API. Nút hành động phản ánh next_actions mà server cấp.

## SOLID khi review

| Nguyên tắc | Câu hỏi kiểm tra trong WorkSim |
|---|---|
| S · Single Responsibility | Đổi cách hiển thị báo cáo có buộc sửa luật đánh giá không? |
| O · Open/Closed | Có thể thêm nhà cung cấp qua cổng hiện có mà không sửa BR-11 không? |
| L · Liskov Substitution | Adapter giả và thật có tuân cùng hợp đồng về dữ liệu, trích dẫn và lỗi không? |
| I · Interface Segregation | Một bên chỉ đọc ticket có phải nhận cả phương thức chốt task không? |
| D · Dependency Inversion | Ca sử dụng có phụ thuộc vào cổng do ứng dụng định nghĩa và chạy được khi chưa có SDK hoặc ORM không? |

Đối chiếu [chiều phụ thuộc](../architecture/architecture-views.md) và [quyết định chọn mẫu](../architecture/design-patterns.md). Chỉ tạo cổng khi cần tách hạ tầng, kiểm soát quyền hoặc thay thế hành vi.

## Tên và hợp đồng

Python dùng snake_case cho hàm, PascalCase cho kiểu, enum trạng thái phiên theo BR-03, tách riêng kỳ, sprint và nhánh Practice. Khai báo kiểu đầu vào và đầu ra cho các cổng. Dùng số nguyên cho phút và phần trăm. TypeScript dùng camelCase cục bộ, chuyển đổi ở một lớp API duy nhất. Không đổi tên trường JSON tùy từng màn hình.

Tên test nên mô tả điều kiện và kết quả, ví dụ `test_confirmed_exactly_1440_returns_100`. Mỗi bản sửa lỗi đi cùng một test tái hiện. Dùng đồng hồ giả và adapter giả cho timeout. Tách test cần mạng ra khỏi bộ mặc định.

## Từ task tới commit

1. Chọn một mốc và mã WS trong [backlog](../planning/product-backlog.md), đối chiếu AC trong [kế hoạch](../planning/sprint-plan.md). Kiểm tra thay đổi chưa commit trước khi sửa.
2. Dùng nhánh ngắn như `feat/be101-review`. Thống nhất ví dụ payload nếu đổi giao diện giữa hai thành phần.
3. Chạy test gần nhất, xem diff, đối chiếu BR và AC. Ghi điều chưa chạy và nguyên nhân. Không commit khóa, nhật ký người dùng, thư mục build hoặc môi trường ảo.
4. Ví dụ commit `feat(review): validate evidence before defense`. Mô tả PR cần có mục tiêu, AC, cách thử lại, tác động dữ liệu và cách quay lui.

## Tiêu chí duyệt

- Logic đổi trạng thái có đúng một nơi sở hữu, có test cạnh cấm và cạnh được phép.
- Mỗi đường đọc dữ liệu có test với chủ sở hữu khác. Lỗi kỹ thuật không chứa code người dùng.
- Thay đổi schema có migration, thử trên database dùng một lần, nêu phương án giữ dữ liệu cũ.
- Thay đổi prompt có phiên bản, test diễn đạt tương đương và kiểm tra trích dẫn.
- Kiểm tra dữ liệu đầu vào của từng vai, phân tách Supervisor và Mentor, thử rút đồng ý giữa tác vụ. Kết quả Practice không đổi điểm kỳ.
- Kiểm tra commit, quyền đọc và tệp nhập. Không chạy hoặc biên dịch bài của người học, kể cả khi thử tích hợp.
- Chỉ thêm thư viện khi có ca sử dụng hiện tại, ghi lý do khi có thay đổi kiến trúc.

## Lệnh kiểm tra dự kiến khi đã có source

Xem [quy trình CI/CD](../deployment/cloud-devops.md) để tách kiểm tra tài liệu, bản dựng và tích hợp ngoài. Sau khi cài dependencies vào môi trường riêng và cấu hình database test, chạy từ gốc repo trong Git Bash. Các lệnh giả định backend dùng Ruff, Pytest với marker real_llm và real_github và frontend khai báo hai script lint, build. Kiểm tra manifest trước khi chạy. Nếu thiếu script, ghi chưa có thay vì báo đạt.

```bash
(cd backend && python -m ruff check . && python -m pytest -m "not real_llm and not real_github" -q)
(cd frontend && npm run lint && npm run build)
git diff --check
git diff --cached --check
```

Khi có CI, chạy cùng các bước trên trong PR với fake và PostgreSQL tách biệt. Chạy lượt mô hình thật theo yêu cầu riêng, không trao khóa cho job xử lý mã chưa được duyệt. Trước khi phát hành, kiểm tra thủ công luồng demo trên trình duyệt và ghi commit vào biên bản.
