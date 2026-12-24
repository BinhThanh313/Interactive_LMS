# ADR 002 · Một backend chia module

> **Ghi chú phiên bản.** Giữ nguyên bối cảnh quyết định ban đầu. [ADR 007](007-first-release.md) cập nhật phạm vi và lịch phát hành v0.3.

**Đề xuất cho v0.1 · 21/12/2026** · [Thiết kế liên quan](../architecture/system-architecture.md)

## Bối cảnh

Thời hạn 14 ngày, một người vận hành và cần ghi nhất quán phiên cùng bài nộp.

## Lựa chọn đề xuất

Một FastAPI chia theo nghiệp vụ và PostgreSQL. Chạy tác vụ AI sau khi ghi lệnh.

## Phương án đã cân nhắc

Microservices tăng số điểm lỗi. Một tập route dùng chung logic sẽ khó tách phần chấm.

## Chi phí và mốc xem lại

Dùng chung tài nguyên tiến trình, phải lưu lệnh để phục hồi. Khi đo được tác vụ AI làm nghẽn API hoặc cần worker độc lập. Khi đổi lựa chọn, ghi ADR mới và liên kết về bản này.
