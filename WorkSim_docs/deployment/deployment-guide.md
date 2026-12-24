# Hướng dẫn dựng môi trường WorkSim v0.3 đề xuất

**Trạng thái** — Chưa có mã nguồn, migration, manifest hoặc Compose trong gói tài liệu. Các lệnh dưới đây là giao ước triển khai cho P02–P09, chưa được chạy trên ứng dụng. Chỉ dùng sau khi repo có các tệp và lệnh tương ứng. Hướng dẫn dành cho local, chưa phải triển khai công khai.

Xem [Cloud và DevOps](cloud-devops.md) để phân biệt môi trường local, CI, staging và các điều kiện triển khai. Khi có bản dựng, đối chiếu [hợp đồng OpenAPI](../api/openapi.yaml) với API đang chạy trước khi thử UI.

## Kiểm tra công cụ bằng Git Bash

```bash
git --version
python --version
node --version
npm --version
docker --version
docker compose version
```

Dự kiến Python 3.12, Node.js LTS tương thích với manifest frontend và PostgreSQL trong Compose. Chốt phiên bản trong lockfile khi khởi tạo. Tên dịch vụ đề xuất là db, api và web. Web phục vụ UI và proxy cùng origin cho /api. Dùng cổng web 5173 và API nội bộ 8000.

## Biến môi trường cần khai báo trong .env.example khi triển khai

| Tên | Mục đích | Mặc định đề xuất |
|---|---|---|
| APP_ENV | Phân biệt local với test | local |
| DATABASE_URL | Chuỗi kết nối PostgreSQL, host db khi ở Compose | Điền cục bộ |
| WEB_ORIGIN | Origin chính xác của trình duyệt | http://localhost:5173 |
| SESSION_SECRET | Bí mật cho phiên ứng dụng | Sinh riêng ở local, không ghi mẫu thật |
| DEMO_USER_A_PASSWORD, DEMO_USER_B_PASSWORD | Hai tài khoản do lệnh seed tạo | Khác nhau, chỉ lưu local |
| AI_PROVIDER | Bộ mô hình được chọn | fake |
| AI_MODEL, AI_API_KEY | Model và khóa phía server | Để trống ở chế độ fake |
| GITHUB_PROVIDER | Nguồn tệp thử, dùng quyền đọc riêng khi kiểm tra tích hợp | fake |
| SCENARIO_VERSION | Gói kỳ thực tập và phiên bản nội dung | NT-HOTEL@1 |
| AI_TIMEOUT_SECONDS | Hạn toàn bộ lượt AI | 30 |

Kiểm tra .env được loại khỏi Git trước khi điền. Không thêm bí mật vào biến frontend hoặc ghi ra terminal. Local HTTP chỉ dùng trên máy cá nhân. Môi trường chia sẻ cần HTTPS và cookie Secure. Đối chiếu [chính sách API](../api/api-specification.md).

## Quy trình dự kiến tại gốc dự án

```bash
docker compose config --quiet
docker compose build api web
docker compose up -d --wait db
docker compose run --rm api alembic upgrade head
docker compose run --rm api python -m app.seed_demo
docker compose up -d --build api web
docker compose ps
```

Đảm bảo image api đã được build trước migration, database sẵn sàng và seed chạy lần hai không nhân đôi dữ liệu. Kiểm tra trang chủ, đăng nhập A, mở BE-101, gửi câu hỏi, tải lại và đăng xuất. Lặp lại với B để kiểm chứng cách ly. Từ P04, seed gói NT-HOTEL@1 và kho mẫu có danh sách tệp công khai. P09 chạy AC-57 và AC-62, kiểm tra quyền A/B cả ở Practice và khi mở báo cáo cuối. Chỉ bật từng adapter thật khi được phép cho [các lượt tích hợp riêng](../testing/test-plan.md).

## Khắc phục và quay lui

- Cổng bị chiếm thì đổi cổng web và WEB_ORIGIN đồng bộ. Lỗi DB thì kiểm tra host trong container và tình trạng migration. Không gửi file .env để chẩn đoán.
- Nếu mô hình thật lỗi, đánh dấu bị chặn, chuyển demo về fake và thông báo rõ. Không tự coi kết quả fake là kết quả thật.
- Dừng bằng `docker compose stop`. Trước thay đổi schema, sao lưu và diễn tập khôi phục vào DB riêng. Khi cần quay lui, dùng bản dựng trước tương thích dữ liệu hoặc khôi phục bản sao riêng đã kiểm chứng. Không xóa volume để chữa lỗi.
- D13 đối chiếu lệnh cho BE-101. P09 ghi phiên bản đã xác minh, khôi phục trên DB riêng rồi so ID phiên đang làm, phiên bản chính sách, checkpoint, quyền ghi nhớ và báo cáo. Chạy lại kiểm tra A/B và thử tiếp tục một task.
