# ADR 004 · Tách hợp đồng AI khỏi SDK

> **Ghi chú phiên bản.** Giữ nguyên bối cảnh quyết định ban đầu. [ADR 007](007-first-release.md) cập nhật phạm vi và lịch phát hành v0.3.

**Đề xuất cho v0.1 · 21/12/2026** · [Thiết kế liên quan](../ai/agent-design.md)

## Bối cảnh

AC-21 phải chạy khi không có khóa. BA và Tech Lead có quyền khác nhau.

## Lựa chọn đề xuất

Một adapter thật và một fake với cùng kiểu trả về, lỗi và hạn thời gian. Cấu hình mặc định là fake.

## Phương án đã cân nhắc

Dùng trực tiếp SDK ở mọi ca sử dụng làm khó tái hiện lỗi.

## Chi phí và mốc xem lại

Phải kiểm thử cả hai adapter vì fake có thể che sai lệch mô hình thật. Khi thêm nhà cung cấp mới hoặc thay định dạng phản hồi. Khi đổi lựa chọn, ghi ADR mới và liên kết về bản này.
