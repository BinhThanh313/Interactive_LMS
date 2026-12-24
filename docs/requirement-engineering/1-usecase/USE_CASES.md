# Use case

## 1. Tác nhân

| Tác nhân | Là ai | Mục đích |
|---|---|---|
| Người soạn bài | Người phụ trách đào tạo hoặc senior | Có bài học mà không phải dựng từ đầu |
| Người duyệt | Người giỏi chuyên môn của phòng ban | Kiểm nhanh nội dung đúng hay sai |
| Ứng dụng công ty ảo (WorkSim) | Hệ thống của bạn cùng nhóm; Đức, Mentor trong Practice, là vai AI gọi xưởng | Lấy bài để giao, và hỏi bài thay cho người học |

Một người có thể vừa soạn vừa duyệt ở bản đầu; có bắt buộc tách hai người hay không là Q6. Người học (nhân viên mới hoặc thực tập sinh) không vào xưởng: họ nói chuyện với Đức trong WorkSim, Đức gọi xưởng.

## 2. Sơ đồ

```mermaid
flowchart LR
  A["Người soạn bài"]
  subgraph X["Xưởng tạo bài học"]
    U1(["UC1. Tạo bài từ video"])
    U2(["UC2. Theo dõi, chạy lại"])
    U3(["UC3. Chỉnh nội dung"])
    U4(["UC4. Gửi duyệt"])
    U7(["UC7. Quản lý thuật ngữ"])
    U8(["UC8. Xóa video gốc"])
    U5(["UC5. Đối chiếu và duyệt"])
    U6(["UC6. Lấy gói bài học"])
    U9(["UC9. Hỏi để học"])
    U10(["UC10. Xử lý bài tự hỏi"])
  end
  A --- U1
  A --- U2
  A --- U3
  A --- U4
  A --- U7
  A --- U8
  U5 --- B["Người duyệt"]
  U10 --- B
  U6 --- C["WorkSim (Đức)"]
  U9 --- C
  C --- H["Người học"]
```

## 3. Đặc tả

### UC1. Tạo bài từ video

| | |
|---|---|
| Tác nhân | Người soạn bài |
| Điều kiện trước | Có 1–3 link YouTube công khai, hoặc file MP4 và quyền sử dụng |
| Kết quả | Bài ở trạng thái `processing` |
| Chức năng | FR-01, 02, 03, 04, 05, 31, 34 |

**Luồng chính**
1. Dán link YouTube; hệ thống kiểm video công khai và tự điền tên, nguồn. Hoặc chọn file; hệ thống kiểm định dạng và dung lượng.
2. Kiểm lại hoặc nhập tên, nguồn, quyền sử dụng, ngôn ngữ của video. Muốn thêm video thì lặp lại bước 1–2, tối đa 3.
3. Chọn phòng ban, vai trò, kỹ năng, thời lượng video mới.
4. Bấm "Tạo bài"; hệ thống lưu và chuyển sang màn hình tiến độ.

**Luồng khác**
- 1a. File không hợp lệ: nêu lý do cạnh ô tải file, giữ nguyên các ô đã nhập.
- 1d. Link không công khai hoặc không tồn tại: nêu lý do cạnh ô link.
- 1b. Video đã từng tải: dùng lại file cũ và lời thoại đã có, vẫn tạo bài mới.
- 2a. Chưa chọn quyền sử dụng: không cho tạo bài.
- 1c. Mất mạng khi tải lên: báo lỗi, không lưu file dở.

### UC2. Theo dõi, chạy lại

| | |
|---|---|
| Tác nhân | Người soạn bài |
| Điều kiện trước | Bài ở `processing` hoặc `failed` |
| Kết quả | Bài thành `draft`, hoặc biết lý do lỗi |
| Chức năng | FR-06, 07, 08 |

**Luồng chính**
1. Xem bước đang chạy và các bước đã xong.
2. Khi nhận dạng xong, có thể mở lời thoại để xem hệ thống nghe đúng không.
3. Khi mọi bước xong, hệ thống chuyển bài sang `draft` và mở trang bài học.

**Luồng khác**
- 1a. Video không có lời nói: bài `failed`; gợi ý thêm phụ đề hoặc chọn video khác.
- 1b. Dịch vụ AI lỗi tạm thời: tự thử lại; hết số lần thì `failed`, người soạn bấm "Chạy lại".
- 1c. Rời trang: việc xử lý vẫn tiếp tục.

### UC3. Chỉnh nội dung

| | |
|---|---|
| Tác nhân | Người soạn bài |
| Điều kiện trước | Bài ở `draft` hoặc `published` |
| Kết quả | Nội dung mới được lưu |
| Chức năng | FR-10 đến 16, 21 |

**Luồng chính**
1. Mở một thẻ: Mục tiêu, Kịch bản, Video, Câu hỏi hoặc Tài liệu.
2. Sửa tại chỗ và lưu; ở thẻ Câu hỏi có thể thêm hoặc xóa câu.
3. Nếu sửa kịch bản, hệ thống báo video đã cũ; người soạn bấm "Dựng lại video".

**Luồng khác**
- 1a. Hai video nói trái nhau: thẻ Mục tiêu hiện hai ý cạnh nhau kèm nguồn; người soạn chọn một ý, hoặc giữ cả hai và ghi rõ khi nào dùng ý nào.
- 2a. Sửa mục tiêu: hệ thống đề nghị chọn lại ý và viết lại kịch bản, báo rõ phần nào sẽ bị thay.
- 2b. Người khác vừa sửa: không ghi đè; báo tải lại để xem bản mới.
- 2c. Bài đang `published`: sửa xong bài về `draft`, gói cũ vẫn phát.

### UC4. Gửi duyệt

| | |
|---|---|
| Tác nhân | Người soạn bài |
| Điều kiện trước | Bài ở `draft` |
| Kết quả | Bài ở `in_review`, khóa sửa |
| Chức năng | FR-19, 26 |

**Luồng chính**
1. Bấm "Gửi duyệt".
2. Hệ thống kiểm: mọi nội dung có nguồn, video khớp kịch bản, mục tiêu nào cũng có câu hỏi, không còn ý trái nhau chưa chọn.
3. Bài sang `processing`; hệ thống so nội dung vừa sửa với nguồn.
4. So xong, bài sang `in_review`, kể cả khi có mục "không khớp" (người duyệt sẽ xem các mục đó).

**Luồng khác**
- 2a. Chưa đạt: hiện danh sách việc cần làm, mỗi dòng dẫn thẳng tới chỗ cần sửa.
- 3a. Đối chiếu lỗi kỹ thuật sau khi đã thử lại: bài về `draft`, giữ nguyên nội dung, báo lý do để người soạn gửi lại.

### UC5. Đối chiếu và duyệt

| | |
|---|---|
| Tác nhân | Người duyệt |
| Điều kiện trước | Bài ở `in_review` |
| Kết quả | Bài `published` kèm gói mới, hoặc về `draft` kèm ghi chú |
| Chức năng | FR-19, 20, 23, 24 |

**Luồng chính**
1. Mở bài; các mục bị đánh dấu "không khớp nguồn" hiện trước.
2. Chọn một mục: thấy câu tiếng Việt, câu gốc và video gốc đúng mốc giây.
3. Xác nhận từng mục bị đánh dấu.
4. Bấm "Duyệt"; hệ thống tạo gói với số phiên bản mới.

**Luồng khác**
- 3a. Có chỗ sai: ghi chú vào mục đó và bấm "Trả lại".
- 4a. Đóng gói lỗi: bài giữ ở `in_review`, không có gói dở.

### UC6. Lấy gói bài học

| | |
|---|---|
| Tác nhân | Ứng dụng công ty ảo |
| Điều kiện trước | Bài có ít nhất một gói |
| Kết quả | Nhận `lesson.json` và các file |
| Chức năng | FR-23, 24, 25 |

**Luồng chính**
1. Tìm bài đã duyệt theo phòng ban, vai trò, kỹ năng để giao, hoặc dùng `lesson_id` đã biết.
2. Lấy `lesson.json` của phiên bản mới nhất hoặc phiên bản chỉ định.
3. Tải video, phụ đề, tài liệu theo tên file trong gói.

**Luồng khác**
- 2a. Chưa có gói: nhận lỗi 409, không nhận nội dung nháp.

### UC7. Quản lý thuật ngữ (Should)

| | |
|---|---|
| Tác nhân | Người soạn bài |
| Kết quả | Bài tạo **sau đó** dùng thuật ngữ mới; bài cũ không tự đổi |
| Chức năng | FR-13 |

**Luồng chính:** chọn phòng ban → thêm hoặc sửa từ gốc, cách viết, cách đọc → lưu.

### UC8. Xóa video gốc (Should)

| | |
|---|---|
| Tác nhân | Người soạn bài |
| Điều kiện trước | Không có bài nào dùng video này đang `processing` hoặc `in_review` |
| Kết quả | File gốc, lời thoại và dữ liệu tạm bị xóa; bài và gói đã có vẫn giữ |
| Chức năng | FR-27 |

**Luồng chính**
1. Bấm "Xóa video gốc"; hệ thống nêu các bài bị ảnh hưởng và việc không làm được nữa.
2. Xác nhận; hệ thống xóa.

**Luồng khác**
- 1a. Có bài đang xử lý hoặc chờ duyệt: không cho xóa, nêu tên các bài đó.
- 2a. Sau này cần gửi duyệt lại: tải lên đúng file cũ để dùng tiếp.

### UC9. Hỏi để học (Should)

| | |
|---|---|
| Tác nhân | Người học, qua Đức trong Practice của WorkSim |
| Điều kiện trước | Người học đã xem và đồng ý phần mô tả sẽ gửi đi |
| Kết quả | Người học có bài để học, hoặc biết vì sao chưa có |
| Chức năng | FR-28, 29, 30, 32 |

**Luồng chính**
1. Người học hỏi, ví dụ "em chưa hiểu vì sao phải thử đúng ngay tại ngưỡng".
2. Xưởng tìm trong kho. Có bài trả lời đủ: Đức mở bài, nhảy tới đúng đoạn. Hết.
3. Chưa có: Đức báo sẽ soạn bài mới và người học làm việc khác được trong lúc chờ.
4. Agent tìm nguồn tự tìm YouTube, đọc và chọn 1–3 video; xưởng sinh bài và tự kiểm.
5. Bài vào kho với nhãn "AI tạo, chưa duyệt"; WorkSim báo cho người học.

**Luồng khác**
- 1a. Câu hỏi quá rộng ("dạy em về database"): Đức hỏi lại **một** câu để rõ mục đích.
- 1b. Câu hỏi ngoài phạm vi phòng IT: Đức nói là ngoài phạm vi, không gọi xưởng.
- 2a. Kho chỉ trả lời được một phần: đưa phần có sẵn trước, xưởng chỉ sinh phần còn thiếu thành bài bổ sung.
- 3a. Đã có người khác hỏi điều này và bài đang được sinh: dùng chung, không sinh lần hai.
- 4a. Không có video nào đạt tiêu chí: báo chưa tìm được nguồn tốt, không sinh bài.
- 4b. Hai nguồn trái nhau: bài nêu cả hai ý kèm nguồn.
- 4c. Tự kiểm không đạt sau 2 lần sinh lại: báo chưa soạn được, không đưa bài lỗi cho người học.
- 5a. Người học bấm "Chưa đúng ý": xưởng tìm nguồn khác một lần nữa, bỏ qua các video đã dùng.

### UC10. Xử lý bài tự hỏi (Should)

| | |
|---|---|
| Tác nhân | Người duyệt |
| Điều kiện trước | Bài ở `available` |
| Kết quả | Bài thành bài chính thức, về bản nháp để sửa, hoặc bị ẩn |
| Chức năng | FR-20, 24, 33 |

**Luồng chính**
1. Mở danh sách bài tự hỏi; bài bị báo sai và bài được hỏi nhiều nằm trên cùng.
2. Gửi duyệt rồi đối chiếu như UC5.
3. Duyệt: tạo phiên bản mới ghi `approved`. Từ đây Đức được chủ động giao bài này.

**Luồng khác**
- 1a. Không duyệt gì: bài vẫn dùng được với nhãn chưa duyệt. Không bắt buộc duyệt hết.
- 2a. Nội dung sai: ẩn bài kèm lý do. Kho không trả bài này nữa; người đang học thấy thông báo bài đã bị gỡ.
