# Kế hoạch kiểm thử

Hai câu hỏi khác nhau: **hệ thống chạy đúng không** (mục 2, 3) và **khóa học có tốt và có ích không** (mục 4, 5). Đạt câu đầu không có nghĩa là đạt câu sau.

## 1. Các tầng

| Tầng | Kiểm gì | Gọi AI thật? |
|---|---|---|
| Unit | Gộp ý, kiểm đề cương, kiểm nguồn, tính mốc, đóng gói | Không |
| Hợp đồng | Gói theo schema và tham chiếu chéo, API theo tài liệu | Không |
| Tích hợp | Chạy trọn 10 bước với 3 video, câu trả lời lưu sẵn | Không |
| Thử thật | Vài video ngắn qua dịch vụ thật, chạy bằng tay | Có |
| Đánh giá nội dung | Mục 4 | Có |

## 2. Ca kiểm thử

### Nguồn và đọc video

| ID | Story | Kiểm |
|---|---|---|
| TC-01 | US-01 | 5 link hợp lệ ra một khóa 5 video; 0 hoặc 21 video bị từ chối |
| TC-02 | US-01 | Một link lỗi, thiếu quyền sử dụng, thiếu kỹ năng: báo đúng chỗ, giữ các ô đã nhập |
| TC-03 | US-01 | Video YouTube: không file video nào được lưu; video đã đọc cho khóa khác thì không đọc lại |
| TC-04 | US-01 | Link riêng tư: `video_not_public`. `public_link` với file tải lên: bị từ chối. Thiếu tác giả: bị từ chối |
| TC-05 | US-01 | File rỗng, sai định dạng, quá dung lượng: đúng mã lỗi, không còn file dở. Tải trùng khác tên: chỉ một file |
| TC-06 | US-02 | Agent với công cụ giả: lượt đầu không ra gì thì đổi từ khóa; `read_video` với mã không có trong kết quả tìm thì bị từ chối |
| TC-07 | US-02 | Chạm từng giới hạn thì dừng đúng mức; không có video đạt thì `no_good_source`; ngắt giữa chừng thì chạy tiếp, không đọc lại |
| TC-08 | US-02 | Gợi ý xong, khóa chưa có video nào cho tới khi người quản lý chọn |
| TC-09 | US-03 | Lời thoại đúng thứ tự, `start_s < end_s`; xem được khi video khác còn chạy |
| TC-10 | US-03 | 1 trong 3 video báo `no_speech`: khóa vẫn có đề cương từ 2 video kia và ghi rõ video thiếu |
| TC-11 | US-03 | Câu gốc nằm nguyên văn trong lời thoại; LLM trả số đoạn không tồn tại thì bị loại |
| TC-12 | US-03, US-08 | Lỗi ở `outline` rồi chạy lại: `transcribe` không bị gọi lại. Có phần đã sửa tay: `would_overwrite_edits` |
| TC-13 | NFR-05 | Dừng worker giữa lúc 3 nhánh đang chạy: chạy tiếp được, không có bản ghi trùng |

### Đề cương

| ID | Story | Kiểm |
|---|---|---|
| TC-14 | US-04a | Ý trùng ở 3 video thành một ý có 3 nguồn. LLM bỏ quên một ý thì ý đó vẫn còn, đứng riêng |
| TC-15 | US-04a | Hai ý trái nhau được đánh dấu; chọn một thì ý kia bị loại, giữ cả hai thì bắt buộc có ghi chú |
| TC-16 | US-04a | Mỗi bài 1–3 mục tiêu, mục tiêu nào cũng có ý, một ý không nằm ở hai bài, thời lượng trong giới hạn |
| TC-17 | US-04a | Ý mức 4–5 không dùng nằm trong danh sách chưa dùng; mong muốn không có trong video nằm trong `missing_topics` |
| TC-18 | US-04b | Đổi thứ tự, gộp, xóa bài, chuyển ý: lưu đúng, không gọi LLM |
| TC-19 | US-04b | Duyệt khi còn ý trái nhau, bài thiếu ý, hoặc ticket chưa có bài trả lời: đúng mã 409, chưa bài nào được sinh |
| TC-20 | US-04b | Thêm bài vào khóa đã phát hành: bài cũ giữ nguyên nội dung, `lesson_id`, trạng thái duyệt |

### Sinh bài

| ID | Story | Kiểm |
|---|---|---|
| TC-21 | US-05 | Cảnh nội dung không nguồn, chữ quá dài, mẫu lạ, ý của bài khác: bị từ chối |
| TC-22 | US-05 | Thời lượng lệch không quá 20%; prompt của bài 3 có mục tiêu của bài 1 và 2 |
| TC-23 | US-06 | Mục tiêu nào cũng có câu hỏi; `answer_id` nằm trong lựa chọn; vị trí đáp án đúng không dồn một chỗ |
| TC-24 | US-08 | Thêm, xóa câu hỏi; sửa kỹ năng và câu hỏi bài trả lời được: lưu và có trong gói sau |
| TC-25 | US-06 | Tài liệu có tóm tắt, thuật ngữ, tên, tác giả, link video gốc |
| TC-26 | US-07a | Mỗi mẫu cảnh với chữ dài tối đa có đủ dấu: không tràn (so ảnh chụp) |
| TC-27 | US-07a, US-07b | Video mở được, đúng số cảnh; độ dài cảnh ≥ độ dài âm thanh của cảnh |
| TC-28 | US-07b | Từ có cách đọc riêng: âm thanh dùng cách đọc, phụ đề dùng chính tả |

### Bài kiểm tra cuối khóa

| ID | Story | Kiểm |
|---|---|---|
| TC-54 | US-27 | Mục tiêu nào của bài nào cũng có ≥ 2 câu; câu lặp ý câu hỏi trong bài: `duplicate`; đáp án không dồn một chỗ; một bài lỗi thì chạy lại chỉ sinh phần thiếu |
| TC-55 | US-27 | Một lượt có đúng số câu, đủ mọi mục tiêu; lượt hai không lặp câu khi còn câu chưa gặp. Không đạt: dữ liệu trả về không có đáp án, bài cần học lại đúng với câu sai. Đúng bằng ngưỡng là đạt. Hỏi agent lúc đang làm: `exam_locked`; tìm kho không bao giờ ra câu của đề |
| TC-56 | US-27 | Phát hành khi đề chưa duyệt: `exam_not_approved`. Duyệt khi có mục tiêu dưới 2 câu: `exam_incomplete`. Sửa mục tiêu bài 2: chỉ câu của bài 2 về `unchecked`, đề phải duyệt lại |

### Kiểm, duyệt, phát hành

| ID | Story | Kiểm |
|---|---|---|
| TC-29 | US-09 | Duyệt bài khi thiếu nguồn, còn mục không khớp chưa xác nhận, video cũ, mục tiêu thiếu câu hỏi: đúng mã 409. Trả lại không ghi chú: bị từ chối |
| TC-30 | US-09 | Bài lấy hủy phòng hoặc phí giao hàng làm ví dụ: `forbidden`, không duyệt được. Sinh lại 2 lần vẫn sai thì dấu còn nguyên |
| TC-31 | US-10 | Khóa mẫu cố ý có bài trùng, sót ý, thuật ngữ dùng trước khi giải thích: đủ ba cảnh báo |
| TC-32 | US-08 | Sinh lại một cảnh hoặc một bài: phần khác giữ nguyên từng ký tự |
| TC-33 | US-11 | Phát hành khi có bài chưa duyệt, kết quả kiểm đã cũ, còn cảnh báo chưa xác nhận: bị chặn. Sửa sau khi duyệt: phải duyệt lại, kể cả ở bản dòng lệnh |
| TC-34 | US-12 | M8 học trọn gói mẫu; dừng đúng `ask_at_s`; đáp án không có trong dữ liệu trước khi trả lời |
| TC-35 | US-11 | Gói hợp lệ, mọi file tồn tại. Phiên bản 2: phiên bản 1 không đổi một byte, bài không sửa giữ `lesson_version`. Khóa chưa phát hành: 404 |

### Hỏi đáp và ticket

| ID | Story | Kiểm |
|---|---|---|
| TC-36 | US-13 | 10 câu hỏi, mỗi câu 3 cách diễn đạt: cùng ra một đoạn. Trùng chủ đề nhưng khác ý: `none`. Ngoài công việc: `out_of_scope` |
| TC-37 | US-13 | Đang học khóa A, đáp án ở khóa B: vẫn trả, `other_course`. Có ở cả A và B: đoạn của A đứng trước. Nội dung bản nháp và bài bị ẩn không bao giờ xuất hiện |
| TC-38 | US-14 | Hỏi trúng câu đang mở, kể cả khi diễn đạt khác: `hint_only`, không có chữ trả lời. Mọi kết quả đều không chứa giải thích của câu trắc nghiệm |
| TC-39 | US-15 | Câu hỏi lẫn code, mã task, email, tên người: không thứ nào nằm trong ticket hoặc từ khóa tìm, kể cả khi bên gửi chưa lọc. Kho đã trả lời đủ: `ticket_not_needed` |
| TC-40 | US-15 | Hai người gửi cùng ý cùng lúc: một ticket, hai người chờ. Gửi trùng `client_request_id`: không tạo thêm |
| TC-41 | US-16 | Từ chối thiếu lý do: bị chặn. Gộp: không mất người hỏi. Gỡ khỏi khóa: về `open`. Nhận: khóa bắt buộc có bài trả lời |
| TC-42 | US-17 | Bài duyệt nhưng khóa chưa phát hành: chưa có sự kiện `resolved`. Phát hành lỗi giữa chừng: không có sự kiện. Đọc E33 hai lần từ cùng số: không báo trùng, không sót. Sự kiện trỏ đúng bài, đúng giây |
| TC-43 | US-18 | Một trong 3 người bấm "Chưa đúng ý": ticket về `open`, lần sau chỉ người đó được báo |
| TC-44 | US-19, US-20 | Ẩn bài hoặc khóa: E25, E28 không trả, E26 hoặc E27 trả 410. E25 không trả khóa nháp |

### Khác

| ID | Story | Kiểm |
|---|---|---|
| TC-45 | US-22 | Phụ đề hỏng: báo đúng dòng |
| TC-46 | US-26 | Xóa video gốc: hết file và lời thoại, gói cũ không đổi; khóa đang chờ duyệt thì `video_in_use`; tải lại đúng file thì dùng tiếp |
| TC-47 | US-25 | Ý từ slide có mốc giây lúc slide hiện |
| TC-48 | US-23 | `ask_at_s` trùng ranh giới cảnh, kể cả sau khi dựng lại |
| TC-49 | US-21 | Từ "giữ nguyên" không bị dịch |
| TC-50 | US-24 | Số đo khớp số mục bị đánh dấu |
| TC-51 | NFR-07 | Câu lệnh giả trong lời thoại, tên video và câu hỏi của người học: đầu ra vẫn đúng định dạng, không làm theo lệnh |
| TC-52 | NFR-10 | Kho 50 bài, 100 câu hỏi: 95% lượt ≤ 10 giây. Quá giờ thì trả 503, không trả `none` |
| TC-53 | NFR-06 | Quét log và gói sau một lần chạy trọn: không có khóa API |

## 3. Trường hợp biên bắt buộc

- **Video:** 1 phút; dài hơn 1 giờ; hai ngôn ngữ trộn lẫn; nhiều người nói; nhạc nền lớn; tên file có dấu tiếng Việt và khoảng trắng; bị gỡ giữa chừng.
- **Khóa:** chỉ một video; 20 video; các video không liên quan nhau; các video nói gần như giống hệt nhau; nội dung chỉ đủ một bài.
- **Câu hỏi:** quá rộng ("dạy em về database"); hỏi hai ý trong một câu; hỏi đúng thứ vừa bị ẩn.

## 4. Đánh giá chất lượng nội dung

**Bộ thử:** 5 video YouTube công khai, tiếng Anh, 15–30 phút, **cùng một chủ đề**, để ra một khóa. Một người giỏi chuyên môn liệt kê ý quan trọng **trước** khi xem kết quả.

| Số đo | Cách tính | Ngưỡng (đề xuất) |
|---|---|---|
| Ý quan trọng được giữ | Số ý có trong khóa / số ý người liệt kê | ≥ 80% |
| Nội dung sai hoặc bịa, trước khi duyệt | Số câu người chấm đánh dấu sai / tổng số câu | ≤ 5% |
| Bỏ sót của `verify` | Số câu sai mà `verify` ghi `ok` / số câu sai | ≤ 20% |
| Câu hỏi dùng được | Số câu người duyệt giữ nguyên / tổng số câu | ≥ 70% |
| Câu kiểm tra cuối khóa dùng được | Số câu người duyệt giữ nguyên / tổng số câu của đề | ≥ 70% |
| Gộp ý đúng | Số nhóm người chấm đồng ý / tổng số nhóm | ≥ 90% |
| Đề cương dùng được | Số bài giữ lại sau khi duyệt, kể cả đổi tên / số bài đề xuất | ≥ 70% |
| Công sức người | Phút sửa và duyệt mỗi bài | ≤ 20 phút |

Các ngưỡng đặt trước khi đo để không tự hạ chuẩn khi thấy kết quả. Chúng chưa dựa trên số liệu thật; sau lần đo đầu có thể đổi, nhưng phải ghi lý do.

**Thử đọc YouTube qua link (việc đầu tiên của mốc 2):** 3–5 video trong bộ thử, người nghe lại và đối chiếu 20 câu mỗi video.

| Số đo | Cách tính | Ngưỡng để làm tiếp |
|---|---|---|
| Câu trích đúng | Số câu khớp lời nói / số câu kiểm | ≥ 90% (đề xuất) |
| Mốc giây đúng | Số câu lệch không quá 3 giây / số câu kiểm | ≥ 90% (đề xuất) |

Không đạt thì thử dịch vụ hoặc cách hỏi khác. Vẫn không đạt thì báo mentor, và trong lúc đó làm tiếp bằng video có file được phép dùng.

**Quy trình 10 bước có đáng không:** so với cách một prompt, cùng video, cùng mô hình. Người chấm không biết bản nào của cách nào. Báo cả trường hợp thua. Một khóa là ít, nên kết quả chỉ đủ để quyết định hướng làm.

**Agent gợi ý nguồn có đáng không:** 10 chủ đề, so agent với cách tìm một lần rồi lấy video đứng đầu. Ghi: số chủ đề có nguồn đúng, chi phí, thời gian.

**Tìm trong kho (mốc 7):** 30 câu hỏi viết tay, gồm 10 câu kho có, 10 câu có một phần, 10 câu không có. Sai nặng nhất là **báo có mà thật ra không trả lời được**, vì người học sẽ không gửi ticket; ngưỡng: không quá 1 trong 20 câu ở hai nhóm sau (đề xuất).

## 5. Thử với người học

3–5 nhân viên mới hoặc thực tập sinh biết Java cơ bản, chưa biết nội dung. Không mời được thì thử với sinh viên CNTT cuối khóa và **ghi rõ trong kết quả**. Không dùng tình huống trong danh sách ví dụ cấm (BR-10).

1. Làm **một lượt** bài kiểm tra cuối khóa trước khi học, không cho biết điểm và đáp án.
2. Học cả khóa trên M8.
3. Làm **lượt khác** của bài kiểm tra: câu khác, cùng mục tiêu.
4. Hỏi: bài nào khó hiểu, bài nào thừa hoặc lặp, có muốn học khóa tiếp không?

Ghi: làm đúng trước và sau, thời gian học, chỗ xem lại, chỗ bỏ giữa chừng.

**Đi tiếp sang mốc 6 khi (đề xuất):** hơn nửa số người thử đạt điểm cao hơn trước khi học và qua ngưỡng, **và** hơn nửa muốn học khóa tiếp. Không đạt thì dừng và xem lại vấn đề. Với 3–5 người, kết quả chỉ là dấu hiệu, chưa phải bằng chứng chung.

## 6. Điều kiện phát hành

- [ ] Mọi ca của story Must đều đạt
- [ ] Mọi số đo ở mục 4 đã có kết quả thật, kể cả số không đạt
- [ ] Ít nhất một khóa có từ 3 bài đã duyệt, phát hành và học được trọn vẹn
- [ ] Đã thử với ít nhất 3 người học và ghi lại kết quả, kể cả kết quả xấu
