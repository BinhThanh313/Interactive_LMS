# Cloud và DevOps cho WorkSim v0.3

**Thiết kế dự kiến từ P02 đến P09.** Môi trường đầu tiên dùng [Docker Compose cục bộ](deployment-guide.md). Hiện chưa có pipeline, tài nguyên cloud hoặc bản dựng. AWS và Azure là lựa chọn để so sánh khi cần thử từ xa. Chưa chọn nhà cung cấp hay cam kết chi phí.

## Sơ đồ triển khai mục tiêu

```mermaid
flowchart LR
    Browser["Trình duyệt"] -->|HTTPS| Edge["Web và reverse proxy"]
    subgraph Env["Một môi trường độc lập"]
        Edge -->|/api/v1| API["FastAPI và tác vụ nền"]
        API -->|Kết nối nội bộ| DB[("PostgreSQL")]
        API --> Metrics["Chỉ số và log đã lọc"]
        DB --> Backup["Bản sao có hạn lưu"]
        Config["Cấu hình và bí mật"] --> API
    end
    API -->|Adapter được cấp phép| Outside["LLM và GitHub"]
```

Proxy phục vụ tệp React và chuyển tiếp API cùng origin. Có thể dùng Nginx hoặc dịch vụ tương đương của nền tảng. Chỉ mở web cho người dùng. Tách DB, khóa, tài khoản và dữ liệu từng môi trường. Bản dựng frontend không chứa khóa mô hình hay gói chính sách ẩn.

## Môi trường và chi phí

| Môi trường | Dữ liệu và kết nối | Điều kiện sử dụng |
|---|---|---|
| Local và CI | PostgreSQL riêng, seed giả, adapter fake, không yêu cầu bí mật dịch vụ | Từ P02, sau khi có manifest và lệnh chạy |
| Staging | Dữ liệu giả, DB riêng, HTTPS. Chỉ mở từng tích hợp khi được phép | Diễn tập migration, kiểm thử đầu cuối và phục hồi ở P09 |
| Production | Cấu hình, quyền vận hành và hạn lưu riêng | Chỉ triển khai khi có quyết định phát hành, nơi chạy và ngân sách đã duyệt |

Khi cần cloud, so sánh chi phí web/API, PostgreSQL, sao lưu, lưu log, lưu lượng và LLM theo số buổi thử. Ghi vùng triển khai, cách xuất dữ liệu, khả năng khôi phục và cách ngừng tài nguyên. Đặt giới hạn chi tiêu trước khi chạy có phí. Chỉ cân nhắc Terraform khi cần tái tạo nhiều môi trường. v0.3 có thể chạy trên một máy với Compose.

## P02–P08 · Continuous Integration

Đề xuất GitHub Actions. Mỗi thay đổi dùng nhánh ngắn, review diff và chạy các kiểm tra có liên quan. Khi chưa có manifest, chỉ báo kết quả kiểm tra tài liệu. Không báo bước ứng dụng đã đạt khi chưa chạy.

| Thời điểm | Kiểm tra | Khi thất bại |
|---|---|---|
| Mọi thay đổi tài liệu | Liên kết, sơ đồ, mã WS và AC, cú pháp và tham chiếu OpenAPI | Chỉ rõ tệp, mã hoặc đường dẫn sai |
| P02 khi có mã | Cài theo lockfile, lint, kiểm tra kiểu, unit test, build frontend | Dừng đóng gói, giữ thông báo lỗi đã lọc |
| P03 trở đi | PostgreSQL tạm, migration, test hợp đồng, thử gửi trùng, khôi phục và hai nhánh BE-101 bằng fake | Lưu commit, kết quả và mã ca lỗi. Chạy lại sau sửa |
| P04–P08 | Bổ sung ca theo backlog, kiểm quyền, replay, đồng ý và kết luận | Chặn chuyển bản dựng khi có rò rỉ hoặc sai trạng thái |

Bộ mặc định không gọi dịch vụ ngoài cho nghiệp vụ. Chạy lượt thật bằng tác vụ riêng có phê duyệt, dữ liệu giả và giới hạn chi phí. Không cấp bí mật cho mã chưa được duyệt. Đối chiếu [kế hoạch kiểm thử](../testing/test-plan.md).

## P09 · Continuous Delivery và phục hồi

1. Đóng gói web và API một lần từ commit đã qua CI. Ghi digest image, phiên bản migration, gói NT-HOTEL, prompt và rubric. Không đưa giá trị bí mật vào biên bản.
2. Sao lưu và thử khôi phục vào DB riêng trước khi đổi schema. Kiểm tra tính tương thích của bản dựng trước. Chạy migration một lần trên môi trường đích đã chọn.
3. Triển khai chính image đã kiểm tra lên staging. Kiểm tra đăng nhập A/B, tải lại phiên đang review, nộp tay, tách Practice và báo cáo. Chạy đủ [điều kiện phát hành](../testing/test-plan.md) trên cùng bản ứng viên.
4. Ghi quyết định phát hành. Nếu có môi trường thật được phép, chuyển cùng digest, áp cấu hình riêng và kiểm tra sau triển khai. Quy trình không tự công bố khi gộp nhánh.
5. Khi phát hiện lỗi quyền, mất tiến độ hoặc kết quả sai, dừng ghi bị ảnh hưởng. Quay lại image trước nếu schema tương thích. Nếu cần khôi phục, dùng DB riêng đã kiểm chứng, đối soát giao dịch sau bản sao, áp lại thu hồi và yêu cầu xóa trước khi mở đọc. Kiểm tra A/B, phiên bản bài, tác vụ đang chờ và báo cáo bất biến. Ghi thời gian phục hồi thực tế.

## Theo dõi khi vận hành

Dùng log có cấu trúc với mã yêu cầu, loại thao tác, trạng thái, attempt và thời lượng. Không ghi khóa, cookie, prompt, đáp án, code, test của người học hoặc nội dung trao đổi. Theo dõi lỗi HTTP, độ trễ, timeout AI theo vai, sự kiện chưa phát và tuổi bản sao. Token và chi phí chưa có nguồn thì để trống. Không dùng các chỉ số vận hành để chấm năng lực.

Ưu tiên số liệu có sẵn ở môi trường chạy. Cân nhắc Prometheus và Grafana khi cần theo dõi dài hạn. Kiểm tra sự cố theo [hướng dẫn local](deployment-guide.md) và lưu kết quả tại [biên bản](../testing/test-report.md).
