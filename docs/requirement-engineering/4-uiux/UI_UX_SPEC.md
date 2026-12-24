# Đặc tả giao diện

Nguyên tắc: mỗi màn hình có **một** nút chính; lỗi hiện cạnh chỗ gây lỗi và nói cách sửa; không mất nội dung đang gõ; mọi trạng thái có chữ, không chỉ có màu.

## M1. Tạo bài mới

```
┌ Tạo bài mới ───────────────────────────────┐
│ Video        [ Dán link YouTube          ]  │
│              hoặc [ Chọn file MP4 ]         │
│ Tên video    [___________________________]  │
│ Nguồn        [ link hoặc tên người giữ   ]  │
│ Quyền dùng   (•) Link công khai ( ) Nội bộ  │
│              ( ) Được phép ( ) CC BY        │
│ Ngôn ngữ     [ Tiếng Anh v ]                │
│ Phòng ban    [ IT v ]   Vai trò [ Backend ] │
│ Kỹ năng      [ Kiểm thử giá trị biên x ] [+]│
│ Video mới    ( ) 3  (•) 4  ( ) 5 phút       │
│                                [ Tạo bài ]  │
└─────────────────────────────────────────────┘
```

| Ô | Kiểm | Thông báo |
|---|---|---|
| Link YouTube | Video công khai, đọc được | "Video này không công khai. Hãy dùng video công khai hoặc tải file lên." |
| File | MP4, không rỗng, ≤ giới hạn | "File này không phải MP4. Hãy chọn file .mp4." |
| Quyền dùng | Bắt buộc | "Chọn quyền sử dụng để tiếp tục." |
| Nguồn | Bắt buộc | "Ghi link hoặc tên người giữ video." |
| Phòng ban, vai trò | Bắt buộc; hiện chỉ có IT, Backend và được chọn sẵn | "Chọn phòng ban và vai trò người học." |
| Kỹ năng | Ít nhất một | "Chọn ít nhất một kỹ năng bài này dạy." |

"Thêm video" (Should) mở thêm một khối Video, Tên, Nguồn, Quyền, Ngôn ngữ; tối đa 3 khối. Mỗi khối báo lỗi riêng.

Dán link thì tự điền Tên, Nguồn và chọn sẵn "Link công khai"; người soạn sửa được. "Link công khai" chỉ chọn được khi dùng link YouTube.

Đang tải lên: thanh phần trăm và nút Hủy. Tải lỗi: giữ nguyên các ô đã nhập.

## M2. Danh sách bài học

| Phần | Nội dung |
|---|---|
| Mỗi dòng | Tên bài, trạng thái, việc cần làm tiếp, phòng ban, cập nhật lúc nào |
| Lọc | Trạng thái, phòng ban; tìm theo tên |
| Chưa có bài | "Chưa có bài học nào. Tạo bài đầu tiên từ một video." + nút Tạo bài |
| Lọc không ra | "Không có bài nào khớp." + nút Bỏ lọc |

## M3. Tiến độ

| Bước (mã) | Tên hiển thị |
|---|---|
| `transcribe` | Nghe và ghi lời thoại |
| `extract` | Rút ý chính |
| `design` | Đặt mục tiêu, chọn ý |
| `script` | Viết kịch bản |
| `render` | Dựng video |
| `assess` | Soạn câu hỏi, tài liệu |
| `verify` | Đối chiếu với nguồn |

- Bước xong có dấu và thời gian chạy; bước đang chạy có chữ "Đang làm". Không hiện phần trăm giả.
- Lỗi: tên bước, lý do dễ hiểu, nút "Chạy lại từ bước này".
- Ghi rõ: "Bạn có thể rời trang, bài vẫn được xử lý."
- `transcribe` xong thì hiện nút "Xem lời thoại".
- Khi đang gửi duyệt, chỉ hiện bước "Đối chiếu với nguồn". Lỗi thì quay về M4.

**Bảng lời thoại** (mở từ M3 và M4, chỉ đọc): từng đoạn gồm mốc giây và câu gốc; có ô tìm chữ; bấm mốc giây để nghe video gốc từ chỗ đó. Đóng bảng thì về đúng chỗ đang làm.

## M4. Trang bài học

```
┌ Khi production gặp sự cố   Bản nháp  [Gửi duyệt]┐
│ Mục tiêu | Kịch bản | Video | Câu hỏi | Tài liệu │
├──────────────────────────────────────────────────┤
│ ! Video cũ hơn kịch bản.        [Dựng lại video] │
│ Cảnh 2 · So sánh · ~14 giây                      │
│ Lời giảng [____________________________________] │
│ Nguồn     12:34 "Restarting wipes the state..."  │
│                                 [Lưu] [Sinh lại] │
└──────────────────────────────────────────────────┘
```

| Thẻ | Hiện | Sửa được |
|---|---|---|
| Mục tiêu | Từng mục tiêu và các ý thuộc nó, mỗi ý ghi tên video nguồn; ý không chọn nằm nhóm riêng; hai ý trái nhau nằm cạnh nhau | Chữ của mục tiêu, chọn hay bỏ ý, kỹ năng, câu hỏi bài trả lời được |
| Kịch bản | Từng cảnh theo thứ tự, thời lượng ước tính, nguồn | Lời giảng, mẫu cảnh, chữ trên hình, nguồn |
| Video | Trình phát bản nháp, phụ đề, danh sách cảnh để nhảy tới | Dựng lại |
| Câu hỏi | Câu, lựa chọn, đáp án, giải thích, mục tiêu | Tất cả; cảnh xem lại; thêm hoặc xóa câu |
| Tài liệu | Từng mục và nguồn | Tiêu đề, nội dung, nguồn |

- Chỗ bị trả lại hiện ghi chú của người duyệt ngay tại mục đó.
- Đầu trang có nút phụ "Xem lời thoại".
- Mục tiêu chưa có câu hỏi: thẻ Câu hỏi hiện cảnh báo và nút "Thêm câu hỏi" đã chọn sẵn mục tiêu đó. Xóa câu thì hỏi trước.
- Đối chiếu lỗi khi gửi duyệt: "Chưa gửi được vì bước đối chiếu bị lỗi. Nội dung vẫn còn nguyên." + nút Gửi lại.
- "Xóa video gốc" (Should) nằm trong menu phụ của M4 và M6. Hộp xác nhận nêu tên các bài dùng video này và ghi: "Bạn sẽ không xem được lời thoại, không chạy lại từ đầu và không gửi duyệt được cho tới khi tải lại đúng file này. Các gói đã phát hành không bị ảnh hưởng."
- Gửi duyệt chưa đạt: danh sách việc cần làm, mỗi dòng bấm được để tới đúng chỗ.
- Có thay đổi chưa lưu mà rời trang: hỏi trước.
- Xung đột: "Bài vừa được sửa ở nơi khác. Chép phần bạn đang gõ rồi tải lại." Không tự xóa phần đang gõ.

## M5. Duyệt

```
┌ Duyệt: Khi production gặp sự cố   2 mục cần xem ┐
├── Nội dung mới ─────────┬── Nguồn ──────────────┤
│ ! Cảnh 4  Không khớp    │ [ video gốc tại 12:34 ]│
│ "Restart có thể xóa..." │ "Restarting wipes the  │
│ [Đã xem, vẫn đúng]      │  state you need..."    │
│ [Ghi chú]               │                        │
├─────────────────────────┴────────────────────────┤
│                      [Trả lại]  [Duyệt bài]      │
└──────────────────────────────────────────────────┘
```

- Thứ tự: mục "không khớp" trước, sau đó cảnh → câu hỏi → tài liệu.
- "Duyệt bài" bị khóa khi còn mục "không khớp" chưa xác nhận; ghi rõ còn mấy mục.
- "Trả lại" cần ít nhất một ghi chú.
- Màn hình hẹp: nguồn nằm ngay dưới nội dung.

## M6. Gói bài học

Danh sách phiên bản: số, người duyệt, thời điểm, các file, nút "Tải `lesson.json`". Phiên bản mới nhất được đánh dấu. Chưa có gói: "Bài chưa được duyệt nên chưa có gói."

## M7. Thuật ngữ (Should)

Bảng: từ gốc, cách viết trong bài, cách đọc, ghi chú. Ghi rõ: "Chỉ áp dụng cho bài tạo từ bây giờ."

## M8. Bài tự hỏi (Should)

| Phần | Nội dung |
|---|---|
| Mỗi dòng | Tên bài, câu hỏi đã sinh ra bài, số lần được hỏi, số lần bị báo, nguồn |
| Thứ tự | Bị báo "nội dung sai" trước, rồi theo số lần được hỏi |
| Hành động | "Xem bài" (mở M4), "Gửi duyệt", "Ẩn bài" (bắt buộc ghi lý do), "Hiện lại" |
| Chưa có bài | "Chưa có bài nào từ câu hỏi của người học." |

Không hiện người hỏi là ai. Đầu trang ghi: "Không cần duyệt hết. Hãy xem bài bị báo sai và bài được hỏi nhiều trước."

Giao diện của người học (hỏi, chờ, học, báo sai) nằm trong WorkSim, xem [INTEGRATION_GUIDE mục 5](../../integration/INTEGRATION_GUIDE.md#5-người-học-nhìn-thấy-gì).

## Kiểm khả dụng

- [ ] Làm trọn UC1, UC3, UC5 chỉ bằng bàn phím
- [ ] Ô nhập nào cũng có nhãn; lỗi được trình đọc màn hình đọc lên
- [ ] Dùng được ở chiều rộng 390px, không cuộn ngang
- [ ] Trạng thái có chữ đi kèm màu
- [ ] Nút bấm cao ít nhất 44px
