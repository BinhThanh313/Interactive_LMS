# Thiết kế dữ liệu WorkSim v0.3

[ERD](conceptual-erd.md) · [Bảng và giao dịch](database-design.md) · [BR-19–24](../requirements/business-rules.md)

## P02–P04 · Chuẩn hóa phần ghi

Mỗi dòng của [từ điển dữ liệu](database-design.md) có thể liệt kê nhiều bảng. Xác định khóa và phụ thuộc hàm cho **từng bảng** trước khi viết migration. Mục tiêu cho dữ liệu quan hệ có cập nhật là 3NF. Mô hình dưới đây cần được đối chiếu lại với DDL thực tế.

| Bước | Quyết định | Kiểm tra |
|---|---|---|
| 1NF | Tách từng bản nộp, phản biện, thành viên kênh và quan hệ phụ thuộc thành dòng riêng. Không lưu danh sách thành viên bằng chuỗi phân cách. | Mỗi dòng có định danh hoặc khóa ghép. Có thể thu hồi quyền của một thành viên mà không viết lại các thành viên khác. |
| 2NF | Với khóa nghiệp vụ (session_id, version), code và cases thuộc bản nộp. Chủ phiên, đề và trạng thái hiện hành thuộc phiên. | Xét cả khóa ứng viên dù đã có UUID. Không sao chép chủ phiên hoặc tên đề vào từng bản nộp để tiện truy vấn. |
| 3NF | Lưu mô tả kỹ năng ở skills. Liên kết evidence_skills giữ quan hệ giữa minh chứng và kỹ năng. Tên kỹ năng phụ thuộc skill_id. | Sửa mô tả hiện hành ở một nơi. Khi cần tái hiện kết quả cũ, tham chiếu phiên bản rubric đã khóa. |

Các gói rules, cases và trích dẫn có cấu trúc JSONB được giữ theo phiên bản tại biên tài liệu. Kiểm tra schema khi ghi. Nếu cần lọc từng phần tử, đặt FK hoặc cập nhật riêng, tách thành hàng quan hệ. Danh sách phục vụ phân quyền luôn phải kiểm được từng tham chiếu. Không mặc định toàn bộ schema đạt 3NF chỉ vì đã có sơ đồ.

### Kiểm tra trước migration

- Khóa duy nhất trên phiên và số bản nộp, review theo bản nộp, mã thao tác theo chủ. Kiểm tra ghi đồng thời bằng AC-10 trên PostgreSQL.
- Ràng buộc cùng kỳ và cùng chủ cho tham chiếu chéo. Các cột lặp để kiểm tra phạm vi bằng khóa ghép phải có ràng buộc tương ứng. Không chỉ kiểm ở UI.
- Xét chỉ mục lịch sử theo owner_id, updated_at và id, bảng việc theo sprint và thứ tự, sự kiện theo kỳ và nguyên nhân. Đo trên truy vấn đại diện trước khi thêm chỉ mục mới.

## P06–P08 · Denormalization có kiểm soát

Tính dashboard từ nguồn quan hệ trước. Khi AC-45 đúng nhưng truy vấn chậm, ghi kích thước tập dữ liệu, kế hoạch truy vấn và độ trễ trước/sau. Ưu tiên sửa truy vấn hoặc chỉ mục. Chỉ lưu bản tổng hợp khi lợi ích đo được bù chi phí đồng bộ.

| Dữ liệu đọc | Nguồn chuẩn và đơn vị | Làm mới và phục hồi |
|---|---|---|
| Tiến độ sprint | Task đã giao, trạng thái sessions, một dòng mỗi kỳ và sprint | Tái tính sau commit theo ID task. Đối chiếu với truy vấn gốc khi phát lại sự kiện. |
| Hồ sơ kỹ năng | Nguồn còn đồng ý, mỗi chủ, kỹ năng, loại nguồn và phiên bản tiêu chí | Kiểm quyền trước khi đọc. Thu hồi phải chặn ngay, loại bản sao và tính lại. |
| Báo cáo cuối kỳ | Bản công bố theo kỳ và rubric_version | Là hồ sơ bất biến theo BR-24. Không xây lại từ cache dashboard hay hồ sơ tự nguyện. |

Phiên ghi không dựa vào bản tổng hợp để cấp quyền hoặc xác nhận hoàn thành. Nếu dữ liệu tổng hợp hỏng, bỏ bản dẫn xuất, áp dụng lại danh sách thu hồi và dựng từ nguồn còn hợp lệ.

## P08 · Fact và Dimension cho Learning Analytics

Đây là mô hình đọc đề xuất cho WS-19 và WS-23. Có thể bắt đầu bằng truy vấn hoặc view PostgreSQL. Chưa yêu cầu kho dữ liệu hay dịch vụ ETL riêng. Mỗi phép đo chọn một mức chi tiết trước khi nối bảng.

| Fact | Một dòng đại diện cho | Phép đo và giới hạn |
|---|---|---|
| FactTaskCompletion | Một task hoàn thành trong kỳ | Đếm task theo ID, không đếm lại khi mở báo cáo |
| FactSubmission | Một phiên và số phiên bản | Số bản nộp, tách nộp lại khỏi số task |
| FactEvaluation | Một lần đánh giá được công bố cho một kỹ năng theo phiên bản tiêu chí | Trạng thái bằng chứng, so sánh khi cùng tiêu chí và loại bài. Thiếu nguồn không quy thành điểm 0 |
| FactPracticeSession | Một buổi luyện hoặc nhánh replay đã kết thúc | Tách học mới, phỏng vấn và làm lại. Không dùng để chốt kỳ |
| FactAIInteraction | Một operation và attempt | Thời gian xử lý, token nếu có, loại lỗi theo vai. Dùng riêng cho vận hành, không lưu prompt, code hay chat |

### Star Schema đề xuất cho phân tích tiến bộ

```mermaid
erDiagram
    DIM_USER ||--o{ FACT_EVALUATION : owns
    DIM_DATE ||--o{ FACT_EVALUATION : records
    DIM_TASK ||--o{ FACT_EVALUATION : scopes
    DIM_SKILL ||--o{ FACT_EVALUATION : measures
    DIM_RUBRIC ||--o{ FACT_EVALUATION : pins
    DIM_AGENT ||--o{ FACT_AI_INTERACTION : handles
    DIM_DATE ||--o{ FACT_AI_INTERACTION : records
```

DimUser dùng khóa thay thế theo chủ. DimDate phân biệt ngày ghi nhận thực và ngày mô phỏng. DimTask gắn phiên bản bài, DimSkill định danh kỹ năng, DimRubric giữ phiên bản tiêu chí. DimAgent định danh vai trong phép đo kỹ thuật. Không gắn nội dung hội thoại vào dimension.

Khi so sánh tiến bộ, lọc quyền BR-20 trước khi lấy dữ liệu. Tổng hợp từng fact về cùng mức chi tiết rồi mới nối. Một task có hai bản nộp và ba kỹ năng vẫn chỉ là một task hoàn thành. Không nối trực tiếp hai bảng nhiều dòng theo task_id để đếm. So kết quả với nguồn thực qua AC-28–32, AC-46 và AC-59. Không tạo đường ghi từ phân tích sang kết quả kỳ.
