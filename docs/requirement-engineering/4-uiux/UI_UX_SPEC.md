# Đặc tả giao diện

Nguyên tắc: mỗi màn hình có **một** nút chính; lỗi hiện cạnh chỗ gây lỗi và nói cách sửa; không mất nội dung đang gõ; mọi trạng thái có chữ, không chỉ có màu.

## M1. Danh sách khóa học

| Phần | Nội dung |
|---|---|
| Mỗi dòng | Tên, trạng thái, việc cần làm tiếp, số bài, phiên bản đang phát |
| Lọc | Trạng thái, phòng ban; tìm theo tên |
| Chưa có khóa | "Chưa có khóa học nào. Tạo khóa đầu tiên từ các video bạn đang có." + nút Tạo khóa |
| Lọc không ra | "Không có khóa nào khớp." + nút Bỏ lọc |

## M2. Tạo khóa mới

```
┌ Tạo khóa mới ──────────────────────────────────────┐
│ Tên khóa     [ Xử lý sự cố cho Backend mới       ]  │
│ Phòng ban    [ IT v ]      Vai trò [ Backend v ]    │
│ Kỹ năng      [ Tìm nguyên nhân sai lệch x ]    [+]  │
│ Mong muốn    [ Học xong tự tìm được nguyên nhân  ]  │
│ Mỗi bài      ( ) 3  (•) 4  ( ) 5 phút               │
├ Video nguồn (3) ───────────────────────────────────┤
│ [ Dán link YouTube, mỗi dòng một link            ]  │
│ [ Chọn file MP4 ]          [ Gợi ý video cho tôi ]  │
│ 1. Debugging production   ABC   32:10  Công khai  x │
│ 2. Reading logs           XYZ   18:45  CC BY      x │
│ 3. ! Video này không công khai.        [Đổi link] x │
│                                      [ Tạo khóa ]   │
└────────────────────────────────────────────────────┘
```

| Ô | Kiểm | Thông báo |
|---|---|---|
| Link YouTube | Công khai, đọc được | "Video này không công khai. Hãy dùng video công khai hoặc tải file lên." |
| File | MP4, không rỗng, ≤ 2 GB (đề xuất) | "File này không phải MP4. Hãy chọn file .mp4." |
| Quyền dùng | Bắt buộc cho từng video | "Chọn quyền sử dụng của video 2." |
| Nguồn, tác giả | Bắt buộc | "Ghi tên người giữ video." |
| Kỹ năng | Ít nhất một | "Chọn ít nhất một kỹ năng khóa này dạy." |
| Số video | 1–20 (đề xuất) | "Một khóa nhận tối đa 20 video. Hãy tách thành hai khóa." |

- Dán link thì tự điền tên, tác giả, thời lượng và chọn sẵn "Link công khai"; sửa được. "Link công khai" chỉ dùng được với YouTube.
- Lỗi ở một video không xóa các video khác. Đang tải file: thanh phần trăm và nút Hủy.

**Gợi ý video:** nhập chủ đề (hoặc lấy từ ticket) → "Đang tìm, thường mất vài phút" → danh sách 1–5 video, mỗi video có lý do nên chọn, đoạn liên quan, thời lượng, ngày đăng. Người quản lý đánh dấu rồi bấm "Thêm vào khóa". Không có video tốt: "Chưa tìm được video đủ tốt. Thử chủ đề hẹp hơn, hoặc tự thêm link."

## M3. Tiến độ

```
┌ Xử lý sự cố cho Backend mới · Đang đọc video ───┐
│ 1. Debugging production   Nghe xong  Rút ý xong  │
│ 2. Reading logs           Nghe xong  Đang làm    │
│ 3. Postmortem talk        ! Không có lời nói     │
│                    [Bỏ video] [Thêm phụ đề]      │
│ Gộp ý, lập đề cương       Chờ các video          │
└──────────────────────────────────────────────────┘
```

| Bước (mã) | Tên hiển thị | Chạy theo |
|---|---|---|
| `transcribe` | Nghe và ghi lời thoại | Từng video |
| `extract` | Rút ý chính | Từng video |
| `merge` | Gộp ý các video | Cả khóa |
| `outline` | Lập đề cương | Cả khóa |
| `script` | Viết kịch bản | Từng bài |
| `assess` | Soạn câu hỏi, tài liệu | Từng bài |
| `verify` | Đối chiếu với nguồn | Từng bài |
| `render` | Dựng video | Từng bài |
| `final_exam` | Soạn bài kiểm tra cuối khóa | Cả khóa |
| `course_check` | Kiểm cả khóa | Cả khóa |

- Đang đọc video thì mỗi dòng là một video; đang sinh bài thì mỗi dòng là một bài.
- Bước đang chạy có chữ "Đang làm". Không hiện phần trăm giả. Ghi rõ: "Bạn có thể rời trang."
- Lỗi: tên bước, lý do dễ hiểu, nút "Chạy lại" ở đúng dòng đó.
- **Bảng lời thoại** (chỉ đọc): mốc giây, câu gốc, ô tìm chữ; bấm mốc giây để mở video gốc. Với YouTube ghi: "Lời thoại do AI nghe, có thể sai."

## M4. Đề cương

```
┌ Đề cương: Xử lý sự cố ... 4 bài   [Duyệt đề cương] ┐
│ ! 1 cặp ý trái nhau cần chọn                        │
│ ≡ Bài 1. Báo sự cố đúng cách              ~4 phút   │
│    Mục tiêu: Báo tình hình sớm và đủ thông tin      │
│    Ý: Nói rõ cái gì hỏng, ai lo, khi nào báo lại    │
│       video 1 · 05:12   video 3 · 11:40             │
│ ≡ Bài 2. Giữ dấu vết trước khi sửa        ~3 phút   │
│ [+ Thêm bài]                                        │
├ Ý quan trọng chưa dùng (2) ─────────────────────────┤
│  Viết postmortem không đổ lỗi   [Đưa vào bài v]     │
└─────────────────────────────────────────────────────┘
```

- Đổi thứ tự bằng kéo thả **và** bằng nút lên, xuống. Mỗi bài: đổi tên, sửa mục tiêu, chuyển ý, gộp với bài khác, xóa.
- Ý trái nhau: hai cột cạnh nhau, mỗi cột có câu gốc và nút mở video; chọn "Dùng ý này" hoặc "Giữ cả hai" kèm ghi chú khi nào dùng ý nào.
- Khóa làm từ ticket: đầu trang hiện câu hỏi, và bài nào trả lời nó. Chưa bài nào trả lời thì không duyệt được.
- Thêm bài vào khóa có sẵn: bài cũ hiện mờ, ghi "Giữ nguyên"; chỉ bài mới sẽ được sinh.
- Nội dung không đủ cho mong muốn: "Video hiện có chưa nói về: …" + nút Thêm video.
- Bấm duyệt: "Hệ thống sẽ viết và dựng 4 bài. Sau bước này đổi đề cương sẽ tốn thời gian hơn."

## M5. Một bài: sửa và duyệt

```
┌ Bài 2. Giữ dấu vết trước khi sửa   Chờ duyệt  [Duyệt bài] ┐
│ Kịch bản | Video | Câu hỏi | Tài liệu        2 mục cần xem │
├── Nội dung mới ──────────────┬── Nguồn ────────────────────┤
│ ! Cảnh 4 · Không khớp        │ [ video gốc tại 12:34 ]      │
│ [ Restart có thể xóa...    ] │ "Restarting wipes the state  │
│ [Lưu] [Sinh lại]             │  you need to debug."         │
│ [Đã xem, vẫn đúng] [Ghi chú] │ video 1 · Tác giả            │
└──────────────────────────────┴──────────────────────────────┘
```

| Thẻ | Sửa được |
|---|---|
| Kịch bản | Lời giảng, mẫu cảnh, chữ trên hình, nguồn |
| Video | Xem, nhảy tới cảnh, dựng lại |
| Câu hỏi | Tất cả; cảnh xem lại; thêm hoặc xóa câu |
| Tài liệu | Tiêu đề, nội dung, nguồn |

- Đầu trang sửa được tên bài, kỹ năng, và "Câu hỏi bài này trả lời được" (dùng khi người học hỏi agent).
- Mục cần xem lên đầu: thiếu nguồn, ví dụ bị cấm, không khớp; rồi cảnh → câu hỏi → tài liệu.
- "Duyệt bài" bị khóa khi còn việc; ghi rõ còn gì. "Trả lại" nằm ở nút phụ và cần ít nhất một ghi chú.
- "Sinh lại" cho nhập yêu cầu ngắn, ví dụ "dùng ví dụ về kho hàng". Sắp mất phần sửa tay thì hỏi trước.
- Video cũ hơn kịch bản: "Video chưa khớp lời mới." + nút Dựng lại video.
- Video YouTube mở trong trình phát nhúng của YouTube; không nhúng được thì có nút mở tab mới đúng giây.
- Có thay đổi chưa lưu mà rời trang: hỏi trước. Xung đột: "Bài vừa được sửa ở nơi khác. Chép phần bạn đang gõ rồi tải lại." Không tự xóa phần đang gõ.
- Màn hình hẹp: nguồn nằm ngay dưới nội dung.

## M6. Tổng quan khóa, phát hành

| Phần | Nội dung |
|---|---|
| Danh sách bài | Thứ tự, tên, trạng thái, số mục cần xem, thời lượng |
| Bài kiểm tra cuối khóa | Số câu, ngưỡng đạt, trạng thái, nút mở M10 |
| Kiểm cả khóa | Từng cảnh báo: trùng, sót ý, sai thứ tự. Mỗi dòng có "Tới chỗ sửa" và "Chấp nhận" |
| Trả lời ticket | Câu hỏi, số người chờ, câu trả lời ngắn (sửa được), bài và đoạn sẽ mở, nút "Xác nhận đúng" |
| Nút chính | "Phát hành"; khi chưa được thì ghi còn thiếu gì |
| Phiên bản | Số, người duyệt, thời điểm, bài nào mới hoặc đổi, tải gói |
| Menu phụ | Thêm bài, xem thử, ẩn khóa (Should), xóa video gốc (Should) |

Hộp xác nhận phát hành: "Phiên bản 2 có 1 bài mới. 3 người đang chờ câu trả lời sẽ được báo."

## M7. Ticket (Should)

```
┌ Vì sao database hay bị hết kết nối?    5 người hỏi ┐
│ Kho đang có gần nhất: bài "Khi production gặp..."   │
│ Còn thiếu: vì sao kết nối không được trả lại        │
│ Video gợi ý:  [ ] Connection pools explained 21:03  │
│                   Lý do: giải thích đúng phần thiếu │
│ [Từ chối] [Gộp]  [Tạo khóa mới] [Thêm bài vào khóa] │
└─────────────────────────────────────────────────────┘
```

- "Thêm bài vào khóa" là nút chính vì thường đủ; đã chọn sẵn khóa gần nhất, đổi được. Bấm thì mở M2 rút gọn, chỉ có phần video, và các video đã đánh dấu.
- "Từ chối" cần lý do; ghi rõ: "Người hỏi sẽ đọc được lý do này."
- Ticket mở lại hiện ghi chú "chưa đúng ý" và bài đã trả lời lần trước.
- Không hiện người hỏi là ai, chỉ hiện số người.
- Thẻ thứ hai "Bị báo sai": bài, mục bị báo, ghi chú, nút "Xem mục đó".
- Chưa có ticket: "Chưa có câu hỏi nào kho chưa trả lời được."

## M8. Xem thử như người học

```
┌ Những thói quen đầu tiên của Backend      1 / 2 bài ┐
│ > 1. Kiểm thử giá trị biên │  [ video, phụ đề ]      │
│   2. Khi production gặp... │  Cảnh: 1 · 2 · 3 · 4    │
│                            │  Câu 2/3: ...           │
│ [Tài liệu] [Nguồn]         │  ( ) a  ( ) b  ( ) c    │
└────────────────────────────┴─────────────────────────┘
```

- Đọc **đúng gói** `course.json`, không đọc database, nên lỗi của gói lộ ra ngay. Khóa chưa phát hành thì đọc gói thử (E20), có nhãn "Bản xem thử, chưa phát hành".
- Tới `ask_at_s` thì dừng và hỏi; trả lời xong mới chạy tiếp. Hết video thì hỏi các câu còn lại.
- Trả lời sai: hiện giải thích và nút "Xem lại" từ `review_at_s`. Đáp án chỉ được gửi xuống sau khi trả lời.
- Hết các bài thì mở bài kiểm tra cuối khóa. Làm hết rồi mới nộp. Không đạt: điểm và nút tới từng bài cần học lại, không hiện đáp án. Đạt: điểm, đáp án, giải thích.
- Bài không có video hoặc lỗi tải: nói rõ, vẫn mở được tài liệu và câu hỏi.
- **Đây cũng là trang demo** khi chưa ghép với WorkSim. Không lưu tiến độ, không có agent.

## M9. Thuật ngữ (Should)

Bảng: từ gốc, cách viết trong bài, cách đọc, ghi chú. Ghi rõ: "Chỉ áp dụng cho bài sinh từ bây giờ."

## M10. Bài kiểm tra cuối khóa

```
┌ Bài kiểm tra cuối khóa   Chờ duyệt        [Duyệt] ┐
│ Ngưỡng đạt [ 80 ] %     Mỗi lượt 6 câu / 12 câu   │
├ Bài 1 · Thử đúng ngay tại ngưỡng ─────────────────┤
│ Mục tiêu: Viết ba ca thử quanh một ngưỡng   2 câu │
│   Câu 3. File tải lên tối đa 20 MB...   [Sửa]     │
│   Câu 4. ! Gần giống câu 2 của bài 1    [Sinh lại]│
│                                   [+ Thêm câu]    │
└───────────────────────────────────────────────────┘
```

- Nhóm câu theo bài và mục tiêu, để thấy ngay mục tiêu nào thiếu câu. Dưới 2 câu thì báo và khóa nút Duyệt.
- Mỗi câu: đề, lựa chọn, đáp án, giải thích, nguồn (mở video gốc đúng giây như M5), đoạn cần học lại.
- Mục cần xem lên đầu: thiếu nguồn, không khớp, ví dụ bị cấm, lặp câu trong bài.
- Sửa bài sau khi duyệt đề: "3 câu của bài 2 cần kiểm lại vì bài đã đổi."

## Kiểm khả dụng

- [ ] Làm trọn UC1, UC3, UC5 chỉ bằng bàn phím, kể cả đổi thứ tự bài
- [ ] Ô nhập nào cũng có nhãn; lỗi được trình đọc màn hình đọc lên
- [ ] M8 dùng được ở chiều rộng 390px, không cuộn ngang
- [ ] Trạng thái có chữ đi kèm màu
- [ ] Nút bấm cao ít nhất 44px
