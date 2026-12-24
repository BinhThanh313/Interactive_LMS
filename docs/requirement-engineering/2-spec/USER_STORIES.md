# User story

## 1. Cách kiểm INVEST

| Chữ | Câu hỏi phải trả lời "có" |
|---|---|
| **I**ndependent | Làm và thử được bằng dữ liệu mẫu, không chờ story khác? |
| **N**egotiable | Nói nhu cầu, chưa khóa cách làm? |
| **V**aluable | Có người cụ thể hưởng lợi? |
| **E**stimable | Đủ rõ để ước lượng? |
| **S**mall | Xong trong vài ngày? Cỡ L thì phải tách |
| **T**estable | Có tiêu chí kiểm được? |

Để các story độc lập, mỗi bước nhận và trả một file JSON có định dạng cố định. Nhờ vậy làm US-04 không cần chờ US-03. Cỡ S/M/L là ước lượng tương đối ban đầu.

## 2. Danh sách

| ID | Story | Cỡ | Ưu tiên | Chức năng |
|---|---|---|---|---|
| US-01 | Là người soạn bài, tôi dán link YouTube hoặc tải video, khai báo nguồn và kỹ năng, để bắt đầu một bài hợp lệ | S | Must | FR-01, FR-02, FR-03, FR-05, FR-34 |
| US-02 | Là người soạn bài, tôi xem lời thoại có mốc giây, để biết hệ thống nghe đúng không | M | Must | FR-06, FR-08 |
| US-03 | Là người soạn bài, tôi xem và sửa mục tiêu, ý chính, để bài dạy đúng thứ người học cần | M | Must | FR-07, FR-10, FR-11 |
| US-04 | Là người soạn bài, tôi nhận kịch bản tiếng Việt theo cảnh, để chỉnh lời trước khi dựng | M | Must | FR-12 |
| US-05a | Là người soạn bài, tôi nhận video có hình và phụ đề, để xem trước bài giảng | M | Must | FR-14 |
| US-05b | Là người soạn bài, tôi nhận video có giọng đọc khớp hình, để người học nghe được | M | Must | FR-14 |
| US-06 | Là người soạn bài, tôi nhận câu hỏi có đáp án và tài liệu, để kiểm tra người học | M | Must | FR-15, FR-16 |
| US-07 | Là người duyệt, tôi đối chiếu nội dung với nguồn rồi duyệt hoặc trả lại, để không có kiến thức sai đến người học | M | Must | FR-19, FR-20, FR-26 |
| US-08 | Là ứng dụng công ty ảo, tôi lấy gói bài đã duyệt theo định dạng cố định, để phát trong phòng ban | S | Must | FR-23, FR-24 |
| US-09 | Là người soạn bài, tôi sinh lại một cảnh hoặc câu hỏi, để sửa nhanh chỗ chưa đạt | S | Should | FR-21 |
| US-10 | Là người soạn bài, tôi quản lý thuật ngữ, để cách dùng từ nhất quán | S | Should | FR-13 |
| US-11 | Là người soạn bài, tôi dùng phụ đề có sẵn, để lời thoại chính xác hơn | S | Should | FR-04 |
| US-12 | Là người soạn bài, tôi có câu hỏi giữa video, để người học không xem thụ động | S | Should | FR-17 |
| US-13 | Là người soạn bài, tôi thấy số đo chất lượng, để biết bài nào cần xem kỹ | M | Should | FR-22 |
| US-14 | Là Đức trong WorkSim, tôi tìm bài đã duyệt theo vai trò và kỹ năng, để giao đúng bài người học cần | S | Should | FR-25 |
| US-15 | Là người soạn bài, tôi có nội dung trên màn hình làm ngữ cảnh, để bài không sót phần giảng viên chỉ vào hình | M | Should | FR-09 |
| US-16 | Là người soạn bài, tôi xóa video gốc khi không cần nữa, để không giữ dữ liệu nội bộ lâu hơn cần thiết | S | Should | FR-27 |
| US-17 | Là người học, tôi hỏi một điều chưa hiểu và được mở đúng bài có sẵn, để học ngay không phải chờ | M | Should | FR-28 |
| US-18a | Là người học, tôi được agent tự tìm nguồn tốt khi kho chưa có, để không phải tự lọc video | M | Must | FR-29 |
| US-18b | Là người học, tôi nhận bài mới soạn cho câu hỏi của mình và biết tiến độ, để làm việc khác trong lúc chờ | M | Should | FR-30, FR-32 |
| US-19 | Là người soạn bài, tôi ghép 1–3 video vào một bài và thấy chỗ chúng trái nhau, để bài đủ ý mà không mâu thuẫn | M | Should | FR-11, FR-31 |
| US-20 | Là người học, tôi báo bài chưa đúng ý hoặc sai, để bài sai không tiếp tục được dùng | S | Should | FR-33 |
| US-21 | Là người duyệt, tôi thấy bài tự hỏi nào đáng xem trước rồi duyệt hoặc ẩn, để kho đáng tin mà không phải duyệt hết | M | Should | FR-20, FR-33 |

FR-18 đã cắt nên không có story.

## 3. Kết quả chấm INVEST

✓ đạt, ? chưa chắc, ✗ chưa đạt. Story có ? phải làm rõ trước khi bắt đầu; ✗ ở chữ I nghĩa là phải xếp sau story mà nó cần.

| Story | I | N | V | E | S | T | Ghi chú |
|---|---|---|---|---|---|---|---|
| US-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| US-02 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Thử bằng video mẫu, không cần US-01 |
| US-03 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Thử bằng lời thoại mẫu |
| US-04 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Thử bằng ý chính mẫu |
| US-05a | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Đã tách từ story dựng video cỡ L; chỉ làm 3 mẫu cảnh đợt 1 |
| US-05b | ✗ | ✓ | ✓ | ? | ✓ | ✓ | I: cần US-05a. E: thử 2 giọng đọc rồi mới ước lượng |
| US-06 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Thử bằng kịch bản mẫu |
| US-07 | ✓ | ✓ | ✓ | ✓ | ? | ✓ | S: nếu quá vài ngày, tách "gửi duyệt" và "duyệt" |
| US-08 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Thử bằng bài viết tay; định dạng còn chờ Q5 |
| US-09 | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | I: cần US-04 và US-06 |
| US-10 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| US-11 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| US-12 | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | I: cần US-06, và bạn cùng nhóm hỗ trợ dừng video |
| US-13 | ✓ | ✓ | ✓ | ? | ✓ | ✓ | E: cách tính "ý quan trọng được giữ" khi không có người liệt kê chưa rõ |
| US-14 | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | I: cần US-08 |
| US-15 | ✓ | ✓ | ✓ | ? | ✓ | ✓ | E: thử phát hiện đổi slide trên 2 video trước |
| US-16 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Thời gian giữ còn chờ Q8, không chặn việc xóa bằng tay |
| US-17 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Thử bằng kho 5–10 bài viết tay |
| US-18a | ✓ | ✓ | ✓ | ? | ✓ | ✓ | E: chờ kết quả thử đọc YouTube ở mốc 2 |
| US-18b | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | I: cần bảy bước chạy trọn (mốc 3). Thử được bằng nguồn có sẵn, không cần US-18a |
| US-19 | ✗ | ✓ | ✓ | ? | ✓ | ✓ | I: cần US-03. E: thử gộp 2 video cùng chủ đề rồi mới ước lượng |
| US-20 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| US-21 | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | I: cần US-07 |

## 4. Tiêu chí chấp nhận: Must

### US-01
1. **Cho** MP4 hợp lệ và đủ thông tin, **khi** bấm tạo bài, **thì** có bài mới ở `processing`.
2. **Cho** chưa chọn quyền sử dụng, **khi** bấm tạo bài, **thì** không tạo và chỉ rõ ô còn thiếu.
3. **Cho** file rỗng, sai định dạng hoặc quá dung lượng, **khi** tải lên, **thì** báo đúng lý do và không lưu file.
4. **Cho** video đã tải trước đó nhưng khác tên, **khi** tải lại, **thì** không lưu thêm bản thứ hai.
5. **Cho** link YouTube công khai, **khi** tạo bài, **thì** bài chạy như với file và không có file video nào được lưu.
6. **Cho** link YouTube riêng tư, không công khai hoặc không tồn tại, **khi** tạo bài, **thì** báo đúng lý do cạnh ô link.
7. **Cho** chưa chọn kỹ năng nào, **khi** bấm tạo bài, **thì** không tạo và chỉ rõ ô còn thiếu.

### US-02
1. **Cho** video tiếng Anh, **khi** nhận dạng xong, **thì** mỗi đoạn có `start_s < end_s`, chữ tiếng Anh, theo thứ tự thời gian.
2. **Cho** video không có tiếng, **khi** xử lý, **thì** bài `failed` với mã `no_speech`.
3. **Cho** một bước sau bị lỗi, **khi** chạy lại, **thì** không nhận dạng lời thoại lần nữa.
4. **Cho** bước nhận dạng đã xong, **khi** mở "Xem lời thoại", **thì** thấy từng đoạn kèm mốc giây, kể cả khi các bước sau còn chạy.

### US-03
1. **Cho** lời thoại, **khi** thiết kế xong, **thì** có 3–5 mục tiêu, mỗi mục tiêu có ít nhất một ý được chọn.
2. **Cho** mỗi ý, **thì** câu gốc xuất hiện nguyên văn trong lời thoại tại đúng mốc giây.
3. **Cho** tôi đã sửa một mục tiêu, **khi** thiết kế lại, **thì** mục tiêu đó giữ nguyên và ý được chọn lại theo nó.

### US-04
1. **Cho** các ý đã chọn, **khi** viết xong, **thì** cảnh nội dung nào cũng có lời giảng, mẫu cảnh và ít nhất một nguồn.
2. **Cho** thời lượng 4 phút, **khi** viết xong, **thì** thời lượng ước tính lệch không quá 20%.
3. **Cho** tôi đã sửa một cảnh, **khi** viết lại cả kịch bản, **thì** hệ thống hỏi trước khi bỏ phần tôi sửa.

### US-05a
1. **Cho** kịch bản, **khi** dựng, **thì** có MP4 chạy được, đủ mọi cảnh, đúng thứ tự.
2. **Cho** chữ dài bằng giới hạn của mẫu, **khi** dựng, **thì** chữ không tràn và không đè hình khác.
3. **Cho** phụ đề, **thì** đúng dấu tiếng Việt và khớp cảnh đang chiếu.
4. **Cho** bài chưa duyệt đã dựng xong video, **khi** mở thẻ Video, **thì** xem được video và nhảy tới từng cảnh.

### US-05b
1. **Cho** cảnh có lời, **khi** phát, **thì** cảnh không chuyển trước khi đọc hết lời.
2. **Cho** từ có cách đọc riêng, **khi** đọc, **thì** dùng cách đọc đó còn phụ đề vẫn viết đúng chính tả.

### US-06
1. **Cho** bài có 3–5 mục tiêu, **khi** sinh câu hỏi, **thì** mục tiêu nào cũng có ít nhất một câu.
2. **Cho** mỗi câu, **thì** có 2–4 lựa chọn, đúng một đáp án, có giải thích, có nguồn và cảnh để xem lại.
3. **Cho** tài liệu, **thì** có tóm tắt, thuật ngữ, ghi nguồn video gốc.
4. **Cho** một mục tiêu chưa có câu hỏi, **khi** tôi tự thêm một câu đủ thông tin và có nguồn, **thì** không còn bị chặn gửi duyệt vì mục tiêu đó.

### US-07
1. **Cho** nội dung thiếu nguồn, **khi** gửi duyệt, **thì** bị chặn và thấy danh sách mục cần sửa.
2. **Cho** một mục, **khi** người duyệt chọn, **thì** thấy câu tiếng Việt, câu gốc và mở được video gốc đúng giây.
3. **Cho** còn mục "không khớp" chưa xác nhận, **khi** duyệt, **thì** bị chặn.
4. **Cho** trả lại mà không có ghi chú, **thì** không gửi được; có ghi chú thì bài về `draft` và người soạn thấy ghi chú.
5. **Cho** bài ở `in_review`, **khi** người soạn sửa, **thì** bị từ chối.
6. **Cho** bước đối chiếu bị lỗi kỹ thuật lúc gửi duyệt, **thì** bài về `draft`, không mất nội dung, và người soạn gửi lại được.

### US-08
1. **Cho** bài đã duyệt, **khi** lấy gói, **thì** `lesson.json` hợp lệ theo [schema](../../integration/contracts/lesson.schema.json) và mọi file mở được.
2. **Cho** bài được giao chưa từng duyệt, **khi** lấy gói, **thì** nhận 409.
3. **Cho** bài được sửa và duyệt lại, **thì** có phiên bản 2, phiên bản 1 vẫn lấy được và không đổi.
4. **Cho** bài có nhiều phiên bản, **khi** mở màn hình Gói bài học, **thì** thấy mọi phiên bản kèm người duyệt và thời điểm.

### US-18a
1. **Cho** kho đã trả lời đủ, **khi** hỏi, **thì** agent không chạy và không gọi YouTube.
2. **Cho** kho chưa có, **khi** agent chạy xong, **thì** có 1–3 video, và mỗi video đã xét đều có lý do chọn hoặc loại.
3. **Cho** lượt tìm đầu không ra video phù hợp, **khi** còn lượt, **thì** agent đổi từ khóa và tìm lại.
4. **Cho** agent chạm một giới hạn, **thì** dừng đúng mức; chưa có nguồn trả lời được câu hỏi thì trả `no_good_source`.
5. **Cho** câu hỏi có lẫn code, nội dung ticket hay tên người, **thì** không thứ nào nằm trong từ khóa gửi đi.

## 5. Tiêu chí chấp nhận: Should (rút gọn)

Bổ sung trường hợp biên ngay trước khi làm.

| Story | Tiêu chí chính |
|---|---|
| US-09 | Sinh lại cảnh 3 thì các cảnh khác không đổi một ký tự |
| US-10 | Từ được đánh dấu "giữ nguyên" không bị dịch trong bài tạo sau đó |
| US-11 | Có phụ đề hợp lệ thì không gọi nhận dạng giọng nói; phụ đề hỏng thì báo số dòng lỗi |
| US-12 | Câu hỏi giữa bài có `ask_at_s` trùng ranh giới giữa hai cảnh |
| US-13 | Số mục thiếu nguồn hiển thị bằng đúng số mục bị đánh dấu |
| US-14 | Chỉ trả bài đã duyệt, không bị ẩn, đúng phòng ban, vai trò, kỹ năng, phiên bản mới nhất |
| US-15 | Ý rút từ slide có mốc giây lúc slide hiện ra |
| US-16 | Xóa xong thì không còn file gốc, lời thoại; gói đã phát hành vẫn dùng được. Có bài đang chờ duyệt thì bị chặn |
| US-17 | Hỏi cùng ý bằng cách diễn đạt khác vẫn ra đúng bài. Bài chỉ trùng chủ đề mà không trả lời câu hỏi thì không được tính là "đủ". Có cả bài đã duyệt và chưa duyệt cùng trả lời được thì bài đã duyệt đứng trước |
| US-18b | Nhận mã yêu cầu ngay. Bài xong có gói `unreviewed`. Tự kiểm không đạt thì `failed`, kho không có bài đó. Hai yêu cầu giống nhau cùng lúc chỉ sinh một bài |
| US-19 | Ý trùng ở hai video chỉ xuất hiện một lần, giữ cả hai nguồn. Ý trái nhau được đánh dấu; bài được giao chưa chọn thì không gửi duyệt được |
| US-20 | Báo "chưa đúng ý" thì lần tìm sau không dùng lại các video cũ. Báo sai thì bài lên đầu danh sách của người duyệt |
| US-21 | Duyệt tạo phiên bản mới ghi `approved`, phiên bản cũ không đổi. Ẩn thì mọi lượt tìm đều không trả bài đó nữa |
