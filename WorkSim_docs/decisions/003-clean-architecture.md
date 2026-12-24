# ADR 003 · Cách ly quy tắc khỏi hạ tầng

> **Ghi chú phiên bản.** Giữ nguyên bối cảnh quyết định ban đầu. [ADR 007](007-first-release.md) cập nhật phạm vi và lịch phát hành v0.3.

**Đề xuất cho v0.1 · 21/12/2026** · [Thiết kế liên quan](../architecture/design-patterns.md)

## Bối cảnh

Cần kiểm thử nhánh biên và quyền chuyển trạng thái khi chưa có API hay LLM.

## Lựa chọn đề xuất

Domain thuần, ca sử dụng qua cổng, router và adapter ở biên.

## Phương án đã cân nhắc

Gọi ORM và SDK ngay trong endpoint rút ngắn ban đầu nhưng buộc test luật đi qua mạng hoặc DB.

## Chi phí và mốc xem lại

Có thêm ánh xạ DTO, chỉ tạo cổng tại điểm cần thay thế. Khi DTO trùng lặp nhiều mà không có khác biệt về trách nhiệm. Khi đổi lựa chọn, ghi ADR mới và liên kết về bản này.
