# Use case

## 1. Tác nhân

| Tác nhân | Là ai | Mục đích |
|---|---|---|
| Người quản lý | Người phụ trách đào tạo của phòng | Có khóa học từ video sẵn có; bổ sung thứ người học còn thiếu |
| Phòng IT ảo (WorkSim) | Hệ thống của bạn cùng nhóm, gồm các agent đồng nghiệp | Lấy khóa cho người học, tìm câu trả lời, gửi ticket |
| Người học | Nhân viên mới hoặc thực tập sinh, người thật duy nhất trong phòng ảo | Học, và hỏi khi chưa hiểu |

Người học **không vào xưởng**: họ nói chuyện với agent, agent gọi xưởng. Ở bản đầu người quản lý làm cả việc soạn và duyệt; có cần thêm người duyệt chuyên môn riêng không là Q6.

## 2. Sơ đồ

```mermaid
flowchart LR
  A["Người quản lý"]
  subgraph X["Xưởng tạo khóa học"]
    U1(["UC1. Tạo khóa từ nhiều video"])
    U2(["UC2. Theo dõi, chạy lại"])
    U3(["UC3. Duyệt đề cương"])
    U4(["UC4. Chỉnh bài"])
    U5(["UC5. Duyệt và phát hành"])
    U6(["UC6. Xử lý ticket"])
    U10(["UC10. Ẩn, thuật ngữ, xóa video"])
    U7(["UC7. Lấy khóa học"])
    U8(["UC8. Hỏi agent"])
    U9(["UC9. Gửi ticket, nhận trả lời"])
    U11(["UC11. Kiểm tra cuối khóa"])
  end
  A --- U1
  A --- U2
  A --- U3
  A --- U4
  A --- U5
  A --- U6
  A --- U10
  U7 --- C["Phòng IT ảo<br/>(agent)"]
  U8 --- C
  U9 --- C
  U11 --- C
  C --- H["Người học"]
```

## 3. Đặc tả: phía người quản lý

### UC1. Tạo khóa từ nhiều video

| | |
|---|---|
| Điều kiện trước | Có ít nhất một link YouTube công khai, hoặc file MP4 và quyền sử dụng |
| Kết quả | Khóa ở trạng thái `analyzing` |
| Chức năng | FR-01 đến 07 |

**Luồng chính**
1. Nhập tên khóa, phòng ban, vai trò, kỹ năng, mong muốn ("học xong biết tự tìm nguyên nhân lỗi"), độ dài mỗi bài.
2. Dán nhiều link YouTube, mỗi dòng một link; hoặc chọn nhiều file. Hệ thống kiểm từng video, tự điền tên, tác giả, nguồn.
3. Kiểm lại nguồn và quyền sử dụng của từng video.
4. Bấm "Tạo khóa"; hệ thống lưu và mở màn hình tiến độ.

**Luồng khác**
- 2a. Chưa có đủ video: nhập chủ đề, agent gợi ý vài video kèm lý do. Người quản lý chọn cái nào thì cái đó mới vào khóa.
- 2b. Một link không công khai hoặc file hỏng: báo ngay ở dòng đó, các video khác vẫn giữ.
- 2c. Video đã đọc cho khóa khác: dùng lại lời thoại và ý chính, không đọc lần hai.
- 3a. Có video chưa chọn quyền sử dụng: không cho tạo khóa.

### UC2. Theo dõi, chạy lại

| | |
|---|---|
| Điều kiện trước | Khóa ở `analyzing`, `generating` hoặc `failed` |
| Kết quả | Khóa chuyển sang chờ duyệt, hoặc biết phần nào lỗi và vì sao |
| Chức năng | FR-09, 10, 12 |

**Luồng chính**
1. Xem từng video đã đọc tới đâu; khi sinh bài thì xem từng bài.
2. Video đọc xong thì mở được lời thoại để kiểm hệ thống nghe đúng không.
3. Xong thì hệ thống mở đề cương (UC3) hoặc danh sách bài (UC4, UC5).

**Luồng khác**
- 1a. Một video không có lời nói hoặc không đọc được: báo ở video đó. Người quản lý bỏ video, thêm phụ đề, hoặc chạy lại. Các video khác không bị ảnh hưởng.
- 1b. Một bài sinh lỗi: các bài khác vẫn xong; chạy lại riêng bài đó.
- 1c. Rời trang: việc xử lý vẫn tiếp tục.

### UC3. Duyệt đề cương

| | |
|---|---|
| Điều kiện trước | Khóa ở `outline_review` |
| Kết quả | Khóa sang `generating` |
| Chức năng | FR-13, 14, 15 |

**Luồng chính**
1. Xem đề cương: các bài theo thứ tự, mục tiêu và ý của từng bài, ý quan trọng chưa dùng.
2. Đổi tên, thứ tự; thêm, gộp, xóa bài; sửa mục tiêu; chuyển ý sang bài khác.
3. Bấm "Duyệt đề cương"; hệ thống bắt đầu sinh các bài.

**Luồng khác**
- 1a. Nội dung chưa đủ cho mong muốn của khóa: hệ thống nêu phần còn thiếu; người quản lý thêm video (UC1 bước 2) hoặc sửa mong muốn.
- 1b. Hai video nói trái nhau: hiện hai ý cạnh nhau kèm nguồn; chọn một, hoặc giữ cả hai và ghi khi nào dùng ý nào.
- 3a. Còn việc chưa xong theo BR-03: hiện danh sách, mỗi dòng dẫn tới chỗ cần sửa.

Đây là chỗ sửa **rẻ nhất**: đổi hướng ở đây chưa tốn công viết và dựng video.

### UC4. Chỉnh bài

| | |
|---|---|
| Điều kiện trước | Khóa ở `content_review` hoặc `published` |
| Kết quả | Nội dung mới được lưu |
| Chức năng | FR-16 đến 20, 24, 40, 41 |

**Luồng chính**
1. Mở một bài, chọn thẻ Kịch bản, Video, Câu hỏi hoặc Tài liệu.
2. Sửa tại chỗ, hoặc bấm "Sinh lại" cho một mục hay cả bài, kèm yêu cầu nếu muốn.
3. Nếu sửa kịch bản, hệ thống báo video đã cũ; bấm "Dựng lại video".

**Luồng khác**
- 2a. Sinh lại sẽ mất phần đã sửa tay: hỏi trước, nêu rõ mục nào.
- 2b. Người khác vừa sửa: không ghi đè; báo tải lại.
- 2c. Khóa đang `published`: khóa về `content_review`, bản đang phát vẫn chạy.
- 2d. Sửa bài kiểm tra cuối khóa: mở mục riêng, sửa hoặc sinh lại từng câu, đổi ngưỡng đạt. Sửa mục tiêu hoặc ý của một bài thì các câu kiểm bài đó phải kiểm lại.

### UC5. Duyệt và phát hành

| | |
|---|---|
| Điều kiện trước | Khóa ở `content_review` |
| Kết quả | Phiên bản mới của khóa có trong kho; người gửi ticket liên quan được báo |
| Chức năng | FR-22 đến 29, 37, 41 |

**Luồng chính**
1. Mở từng bài; mục bị đánh dấu hiện trước.
2. Chọn một mục: thấy câu tiếng Việt, câu gốc, và video gốc mở đúng giây.
3. Xác nhận từng mục "không khớp" hoặc sửa; bấm "Duyệt bài".
4. Khi mọi bài đã duyệt: duyệt bài kiểm tra cuối khóa, xem kết quả kiểm cả khóa, và xem thử như người học.
5. Khóa có ticket: kiểm câu trả lời ngắn và đoạn trả lời mà hệ thống đề xuất.
6. Bấm "Phát hành"; hệ thống đóng gói và đánh số phiên bản.

**Luồng khác**
- 3a. Người duyệt không phải người soạn: ghi chú vào mục sai rồi "Trả lại" để người soạn sửa.
- 4a. Kiểm cả khóa có cảnh báo (trùng, sót ý, sai thứ tự): sửa, hoặc xác nhận là chấp nhận được.
- 6a. Đóng gói lỗi: khóa giữ nguyên trạng thái, không có gói dở, chưa ai được báo.

### UC6. Xử lý ticket

| | |
|---|---|
| Điều kiện trước | Có ticket ở `open` |
| Kết quả | Ticket bị từ chối, được gộp, hoặc gắn với một khóa |
| Chức năng | FR-06, 35, 36 |

**Luồng chính**
1. Mở danh sách ticket; ticket nhiều người hỏi nằm trên cùng.
2. Mở một ticket: thấy câu hỏi, số người hỏi, kho đang có gì gần đó, và các video agent gợi ý.
3. Thấy hợp lý thì chọn một trong hai:
   - **Thêm bài vào khóa có sẵn** (thường gặp nhất): chọn khóa, chọn video.
   - **Tạo khóa mới**: khi chủ đề lớn, cần nhiều bài.
4. Hệ thống báo người hỏi là yêu cầu đã được nhận, rồi chạy tiếp như UC1 bước 4, UC3, UC4, UC5.

**Luồng khác**
- 2a. Trùng ticket khác: gộp; người hỏi của cả hai cùng được báo sau này.
- 3a. Không hợp lý hoặc ngoài phạm vi: từ chối kèm lý do; người hỏi nhận được lý do đó.
- 3b. Agent không tìm được video: người quản lý tự thêm video, hoặc để ticket mở.
- 4a. Làm giữa chừng thì thấy không ổn: gỡ ticket khỏi khóa, ticket về `open`.

## 4. Đặc tả: phía người học (qua agent)

### UC7. Lấy khóa học

| | |
|---|---|
| Tác nhân | Phòng IT ảo |
| Điều kiện trước | Khóa có ít nhất một phiên bản |
| Kết quả | Nhận `course.json`, các bài và file |
| Chức năng | FR-27, 28, 31 |

**Luồng chính:** tìm khóa theo phòng ban, vai trò, kỹ năng → lấy `course.json` → tải từng bài khi người học mở.

**Luồng khác:** khóa chưa phát hành thì nhận 404, không lộ bản nháp. Khóa bị ẩn thì nhận 410.

### UC8. Hỏi agent

| | |
|---|---|
| Tác nhân | Người học, qua agent |
| Kết quả | Có câu trả lời từ kho, hoặc biết là chưa có |
| Chức năng | FR-32, 33 |

**Luồng chính**
1. Người học đang học khóa A, hỏi agent một điều.
2. Agent gửi câu hỏi kèm ngữ cảnh: khóa, bài, câu hỏi đang mở.
3. Xưởng tìm trong khóa A trước, rồi cả kho; trả các đoạn trả lời được.
4. Agent trả lời ngắn bằng các đoạn đó và chỉ chỗ mở lại.

**Luồng khác**

| | Khi | Agent làm gì |
|---|---|---|
| 3a | Đoạn nằm ở bài sau của khóa A | Trả lời ngắn, báo "phần này học kỹ ở bài 5" |
| 3b | Đoạn nằm ở **khóa khác** | Vẫn trả lời, ghi rõ từ khóa nào, mời "Lưu để học sau", rồi đưa người học về bài đang học |
| 3c | Hỏi trúng câu hỏi hoặc task đang làm | Chỉ gợi ý và chỉ chỗ xem lại, không đưa đáp án |
| 3d | Kho có một phần | Trả lời phần có, mời gửi ticket cho phần thiếu |
| 3e | Kho không có, thuộc công việc của phòng | Sang UC9 |
| 3f | Không liên quan công việc | Nói là ngoài phạm vi |

Đang làm bài kiểm tra cuối khóa thì agent nói "làm xong bài kiểm tra rồi mình giải đáp" (BR-14).

Hỏi không làm đổi tiến độ của khóa A (BR-11).

### UC9. Gửi ticket, nhận trả lời

| | |
|---|---|
| Tác nhân | Người học, qua agent |
| Điều kiện trước | UC8 không trả lời đủ |
| Kết quả | Người học có câu trả lời đã duyệt, hoặc biết lý do bị từ chối |
| Chức năng | FR-34, 35, 38, 39 |

**Luồng chính**
1. Agent nói kho chưa có và soạn sẵn ticket; người học xem, sửa, bấm gửi.
2. Người học làm việc khác. Agent không bắt chờ, không hứa thời gian.
3. Người quản lý xử lý (UC6) và phát hành (UC5).
4. Người học được báo: câu hỏi của mình, câu trả lời ngắn, nút mở **đúng đoạn** trong bài; kèm lời mời xem cả khóa, không bắt buộc.
5. Bấm "Đã rõ".

**Luồng khác**
- 1a. Đã có ticket giống vậy: người học được thêm vào ticket đó, không tạo cái mới.
- 3a. Bị từ chối: người học nhận lý do.
- 5a. Bấm "Chưa đúng ý" kèm ghi chú: ticket mở lại cho riêng người này; những người khác không bị báo lại.

### UC11. Làm bài kiểm tra cuối khóa

| | |
|---|---|
| Tác nhân | Người học, trong phòng IT ảo |
| Điều kiện trước | Đã học hết các bài của khóa |
| Kết quả | Đạt khóa, hoặc biết cần học lại bài nào |
| Chức năng | FR-27, 40 |

**Luồng chính**
1. Mở bài kiểm tra; thấy số câu, ngưỡng đạt, và biết là làm lại được.
2. Trả lời hết các câu rồi nộp. Câu bỏ trống được nhắc trước khi nộp.
3. Đạt: thấy điểm, đáp án, giải thích, và các bài còn yếu nếu có. Khóa được đánh dấu hoàn thành.

**Luồng khác**
- 3a. Không đạt: thấy điểm và danh sách bài cần học lại, mở thẳng tới đúng đoạn; không thấy đáp án. Làm lại thì gặp câu khác khi còn câu chưa gặp.
- 2a. Thoát giữa chừng: câu đã trả lời được giữ, mở lại làm tiếp.

## 5. UC10. Ẩn, thuật ngữ, xóa video (Should)

| Việc | Luồng | Lưu ý |
|---|---|---|
| Ẩn khóa hoặc bài (FR-30) | Chọn, ghi lý do, xác nhận; hiện lại được | Không ra trong tìm kiếm nữa; người đang học thấy báo đã bị gỡ |
| Xem bài bị báo sai (FR-39) | Mở danh sách, xem mục bị báo, sửa hoặc ẩn | Báo sai không tự ẩn bài |
| Thuật ngữ (FR-21) | Chọn phòng ban, sửa từ gốc, cách viết, cách đọc, lưu | Chỉ áp dụng cho bài sinh **sau đó** |
| Xóa video gốc (FR-08) | Bấm xóa; hệ thống nêu khóa bị ảnh hưởng; xác nhận | Không xóa được khi có khóa đang xử lý hoặc chờ duyệt. Khóa và gói đã có vẫn giữ |
