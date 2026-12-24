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

Để các story độc lập, mỗi bước nhận và trả một file JSON có định dạng cố định. Nhờ vậy làm US-05 không cần chờ US-04a. Cỡ S/M/L là ước lượng tương đối ban đầu.

## 2. Danh sách

| ID | Story | Cỡ | Ưu tiên | Chức năng |
|---|---|---|---|---|
| US-01 | Là người quản lý, tôi đưa nhiều video vào một khóa và khai báo nguồn, để bắt đầu mà không phải làm từng video | M | Must | FR-01, 02, 03, 04, 05 |
| US-02 | Là người quản lý, tôi được agent gợi ý video theo chủ đề, để không phải tự lọc YouTube | M | Must | FR-06 |
| US-03 | Là người quản lý, tôi thấy từng video được đọc tới đâu và chạy lại phần lỗi, để một video hỏng không làm hỏng cả khóa | M | Must | FR-09, 10, 12 |
| US-04a | Là người quản lý, tôi nhận đề cương gộp từ mọi video, để thấy khóa sẽ dạy gì trước khi tốn công làm | M | Must | FR-13, 14 |
| US-04b | Là người quản lý, tôi sửa và duyệt đề cương, để khóa đúng ý mình | M | Must | FR-15 |
| US-05 | Là người quản lý, tôi nhận kịch bản tiếng Việt theo cảnh cho từng bài, để chỉnh lời trước khi dùng | M | Must | FR-16 |
| US-06 | Là người quản lý, tôi nhận câu hỏi có đáp án và tài liệu cho từng bài, để người học luyện và tra lại | M | Must | FR-17, 18 |
| US-07a | Là người quản lý, tôi nhận video ngắn có hình và phụ đề, để xem trước bài | M | Must | FR-19 |
| US-07b | Là người quản lý, tôi nhận video có giọng đọc khớp hình, để người học nghe được | M | Must | FR-19 |
| US-08 | Là người quản lý, tôi sửa hoặc sinh lại một mục hay một bài, để không phải làm lại cả khóa | M | Must | FR-24 |
| US-09 | Là người quản lý, tôi đối chiếu từng mục với video gốc rồi duyệt bài, để không có kiến thức sai tới người học | M | Must | FR-22, 25 |
| US-10 | Là người quản lý, tôi thấy khóa có bài trùng, sót ý hay sai thứ tự không, để khóa liền mạch | M | Must | FR-23 |
| US-11 | Là phòng IT ảo, tôi lấy khóa đã phát hành theo định dạng cố định, để phát cho người học | M | Must | FR-25, 27, 28 |
| US-12 | Là người quản lý, tôi xem thử khóa như người học, để bắt lỗi trước khi phát hành và để demo | M | Must | FR-29 |
| US-27 | Là người quản lý, tôi nhận bài kiểm tra cuối khóa phủ mọi mục tiêu rồi sửa và duyệt, để biết người học nắm được kiến thức cả khóa | M | Must | FR-40, 41 |
| US-13 | Là người học, tôi hỏi agent và được trả lời từ kho, dù kiến thức nằm ngoài khóa đang học, để không bị kẹt | M | Should | FR-32 |
| US-14 | Là người học, tôi được gợi ý thay vì đáp án khi hỏi trúng câu đang làm, để tự làm được | S | Should | FR-33 |
| US-15 | Là người học, tôi gửi ticket khi kho chưa có, để điều tôi cần được bổ sung | M | Should | FR-34, 35 |
| US-16 | Là người quản lý, tôi nhận, từ chối hoặc gộp ticket, để bổ sung đúng thứ người học thiếu | M | Should | FR-36 |
| US-17 | Là người học, tôi được báo và mở đúng đoạn trả lời câu mình hỏi, để không phải tìm trong cả khóa | M | Should | FR-37, 38 |
| US-18 | Là người học, tôi báo "chưa đúng ý" hoặc "nội dung sai", để câu trả lời được làm lại | S | Should | FR-39 |
| US-19 | Là người quản lý, tôi ẩn khóa hoặc bài đã lỗi thời, để không ai học nhầm | S | Should | FR-30 |
| US-20 | Là phòng IT ảo, tôi tìm khóa theo vai trò và kỹ năng, để giao đúng khóa | S | Should | FR-31 |
| US-21 | Là người quản lý, tôi quản lý thuật ngữ, để cách dùng từ nhất quán cả kho | S | Should | FR-21 |
| US-22 | Là người quản lý, tôi dùng phụ đề có sẵn, để lời thoại chính xác hơn | S | Should | FR-07 |
| US-23 | Là người học, tôi có câu hỏi giữa video, để không xem thụ động | S | Should | FR-20 |
| US-24 | Là người quản lý, tôi thấy số đo chất lượng, để biết bài nào cần xem kỹ | M | Should | FR-26 |
| US-25 | Là người quản lý, tôi có nội dung trên màn hình làm ngữ cảnh, để bài không sót phần giảng viên chỉ vào hình | M | Should | FR-11 |
| US-26 | Là người quản lý, tôi xóa video gốc khi không cần nữa, để không giữ dữ liệu nội bộ lâu hơn cần thiết | S | Should | FR-08 |

## 3. Kết quả chấm INVEST

✓ đạt, ? chưa chắc, ✗ chưa đạt. Chỉ liệt kê story có chỗ chưa đạt; các story còn lại đạt cả sáu. Story có ? phải làm rõ trước khi bắt đầu; ✗ ở chữ I nghĩa là xếp sau story mà nó cần.

| Story | I | E | S | Ghi chú |
|---|---|---|---|---|
| US-02 | ✓ | ? | ✓ | E: chờ kết quả thử đọc YouTube ở mốc 2, và chọn cách tìm kiếm |
| US-04a | ✓ | ? | ✓ | E: thử gộp ý 3 video cùng chủ đề rồi mới ước lượng. Thử được bằng ý chính mẫu |
| US-07b | ✗ | ? | ✓ | I: cần US-07a. E: thử 2 giọng đọc trước |
| US-08 | ✗ | ✓ | ✓ | I: cần US-05, US-06 |
| US-09 | ✓ | ✓ | ? | S: nếu quá vài ngày, tách "đối chiếu" và "duyệt" |
| US-10 | ✓ | ? | ✓ | E: chưa rõ máy bắt được bài trùng và sai thứ tự tốt tới đâu |
| US-27 | ✓ | ? | ✓ | E: chưa rõ AI viết tình huống mới, không lặp câu trong bài, tốt tới đâu |
| US-14 | ✗ | ✓ | ✓ | I: cần US-13 |
| US-16 | ✗ | ✓ | ✓ | I: cần US-15, và luồng tạo khóa |
| US-17 | ✗ | ✓ | ✓ | I: cần US-16, và WorkSim hiện thông báo |
| US-23 | ✗ | ✓ | ✓ | I: cần US-06, và WorkSim hỗ trợ dừng video |
| US-24 | ✓ | ? | ✓ | E: cách tính "ý quan trọng được giữ" khi không có người liệt kê chưa rõ |
| US-25 | ✓ | ? | ✓ | E: thử phát hiện đổi slide trên 2 video trước |

## 4. Tiêu chí chấp nhận: Must

### US-01
1. **Cho** 5 link YouTube công khai và đủ thông tin, **khi** bấm tạo khóa, **thì** có một khóa ở `analyzing` với 5 video, và không có file video nào được lưu.
2. **Cho** 1 trong 5 link không công khai, **thì** lỗi hiện ở đúng dòng đó và 4 link kia vẫn giữ.
3. **Cho** một video chưa chọn quyền sử dụng, **khi** bấm tạo khóa, **thì** không tạo và chỉ rõ video đó.
4. **Cho** file rỗng, sai định dạng hoặc quá dung lượng, **khi** tải lên, **thì** báo đúng lý do và không lưu file.
5. **Cho** video đã đọc cho khóa khác, **thì** không đọc lại lần hai.
6. **Cho** chưa chọn kỹ năng nào, **thì** không tạo và chỉ rõ ô còn thiếu.

### US-02
1. **Cho** một chủ đề, **khi** agent chạy xong, **thì** có 1–5 video, và mỗi video đã xét đều có lý do nên chọn hoặc bị loại.
2. **Cho** lượt tìm đầu không ra video phù hợp, **khi** còn lượt, **thì** agent đổi từ khóa và tìm lại.
3. **Cho** agent chạm một giới hạn, **thì** dừng đúng mức; không có video tốt thì nói rõ là không có.
4. **Cho** danh sách gợi ý, **thì** không video nào vào khóa khi người quản lý chưa chọn.

### US-03
1. **Cho** video tiếng Anh, **khi** đọc xong, **thì** mỗi đoạn có `start_s < end_s`, chữ tiếng Anh, theo thứ tự thời gian, và xem được ngay cả khi video khác còn chạy.
2. **Cho** mỗi ý chính, **thì** câu gốc xuất hiện nguyên văn trong lời thoại tại đúng mốc giây.
3. **Cho** một video không có tiếng, **thì** video đó báo `no_speech`, các video khác vẫn chạy.
4. **Cho** một bước lỗi, **khi** chạy lại, **thì** phần đã xong không chạy lại.

### US-04a
1. **Cho** 3 video có ý trùng nhau, **thì** ý đó chỉ có một trong đề cương và giữ đủ câu gốc của các video.
2. **Cho** hai video trái nhau, **thì** hai ý được đánh dấu kèm lý do.
3. **Cho** đề cương, **thì** mỗi bài có 1–3 mục tiêu, mỗi mục tiêu có ít nhất một ý, thời lượng ước tính vừa mức đã chọn.
4. **Cho** ý quan trọng không được dùng, **thì** nó nằm trong danh sách "chưa dùng", không biến mất.
5. **Cho** video không đủ nội dung cho mong muốn của khóa, **thì** nêu rõ phần thiếu, không bịa bài.

### US-04b
1. **Cho** đề cương, **khi** đổi thứ tự, gộp, xóa bài hoặc chuyển ý, **thì** lưu đúng và không gọi AI viết lại phần khác.
2. **Cho** còn ý trái nhau chưa chọn, **khi** duyệt, **thì** bị chặn và thấy việc cần làm.
3. **Cho** đề cương chưa duyệt, **thì** không bài nào được sinh.
4. **Cho** khóa đã có 3 bài, **khi** thêm video để thêm bài, **thì** 3 bài cũ không đổi một ký tự.

### US-05
1. **Cho** một bài trong đề cương, **khi** viết xong, **thì** cảnh nội dung nào cũng có lời giảng, mẫu cảnh và ít nhất một nguồn.
2. **Cho** độ dài 4 phút, **thì** thời lượng ước tính lệch không quá 20%.
3. **Cho** nhiều bài, **thì** bài sau không giảng lại điều bài trước đã dạy, chỉ nhắc lại nếu cần.

### US-06
1. **Cho** bài có 1–3 mục tiêu, **thì** mục tiêu nào cũng có ít nhất một câu hỏi.
2. **Cho** mỗi câu, **thì** có 2–4 lựa chọn, đúng một đáp án, có giải thích, có nguồn và cảnh để xem lại.
3. **Cho** tài liệu, **thì** có tóm tắt, thuật ngữ, và ghi tên, tác giả, link video gốc.

### US-07a
1. **Cho** kịch bản, **khi** dựng, **thì** có MP4 chạy được, đủ mọi cảnh, đúng thứ tự.
2. **Cho** chữ dài bằng giới hạn của mẫu, **thì** chữ không tràn và không đè hình khác.
3. **Cho** phụ đề, **thì** đúng dấu tiếng Việt và khớp cảnh đang chiếu.

### US-07b
1. **Cho** cảnh có lời, **thì** cảnh không chuyển trước khi đọc hết lời.
2. **Cho** từ có cách đọc riêng, **thì** đọc theo cách đó còn phụ đề vẫn viết đúng chính tả.

### US-08
1. **Cho** sinh lại cảnh 3, **thì** các cảnh khác không đổi một ký tự. **Cho** sinh lại bài 2, **thì** các bài khác không đổi.
2. **Cho** mục đã sửa tay, **khi** sinh lại, **thì** hỏi trước khi bỏ phần đã sửa.
3. **Cho** mục tiêu chưa có câu hỏi, **khi** tôi tự thêm một câu đủ thông tin và có nguồn, **thì** không còn bị chặn vì mục tiêu đó.
4. **Cho** sửa kỹ năng hoặc câu hỏi mà bài trả lời được, **thì** lưu được và có trong lần phát hành sau.

### US-09
1. **Cho** một mục, **khi** chọn, **thì** thấy câu tiếng Việt, câu gốc và mở được video gốc đúng giây.
2. **Cho** còn mục thiếu nguồn, hoặc mục "không khớp" chưa xác nhận, **khi** duyệt bài, **thì** bị chặn và thấy danh sách.
3. **Cho** bài dùng ví dụ bị cấm, **thì** mục đó bị đánh dấu và bài không duyệt được.
4. **Cho** trả lại mà không có ghi chú, **thì** không gửi được.
5. **Cho** bài đã duyệt bị sửa, **thì** bài phải duyệt lại.

### US-10
1. **Cho** hai bài cùng dạy một ý, **thì** có cảnh báo nêu hai bài đó.
2. **Cho** một bài dùng thuật ngữ mà bài sau mới giải thích, **thì** có cảnh báo sai thứ tự.
3. **Cho** nội dung đổi sau lần kiểm, **khi** phát hành, **thì** bị chặn cho tới khi kiểm lại.

### US-11
1. **Cho** mọi bài đã duyệt, **khi** phát hành, **thì** `course.json` và mọi `lesson.json` hợp lệ theo [schema](../../integration/contracts/course.schema.json) và mọi file mở được.
2. **Cho** một bài chưa duyệt, **khi** phát hành, **thì** bị chặn. Khóa chưa phát hành thì bên ngoài nhận 404.
3. **Cho** khóa được thêm một bài và phát hành lại, **thì** có phiên bản 2; phiên bản 1 không đổi; các bài cũ giữ nguyên `lesson_id` và `lesson_version`.

### US-12
1. **Cho** một gói hợp lệ, **khi** xem thử, **thì** học được trọn khóa: chuyển bài, phát video, phụ đề, trả lời câu hỏi, xem giải thích, xem lại đúng cảnh, mở tài liệu và nguồn.
2. **Cho** câu hỏi giữa video, **thì** video dừng đúng lúc và chỉ tiếp tục sau khi trả lời.
3. **Cho** chưa trả lời, **thì** đáp án không nằm trong dữ liệu gửi xuống trình duyệt.

### US-27
1. **Cho** khóa 5 bài, mỗi bài 2 mục tiêu, **khi** sinh xong, **thì** có ít nhất 20 câu, mục tiêu nào cũng có ít nhất 2 câu, và mỗi lượt làm có 10 câu.
2. **Cho** mỗi câu, **thì** là tình huống mới so với câu hỏi trong bài, có một đáp án, giải thích, nguồn, và bài cần học lại.
3. **Cho** bài kiểm tra chưa duyệt, **khi** phát hành, **thì** bị chặn.
4. **Cho** đổi mục tiêu của một bài, **thì** chỉ các câu kiểm bài đó phải kiểm lại, và bài kiểm tra phải duyệt lại.
5. **Cho** người học không đạt, **thì** thấy bài cần học lại nhưng không thấy đáp án; lượt sau gặp câu khác khi còn câu chưa gặp.

## 5. Tiêu chí chấp nhận: Should (rút gọn)

Bổ sung trường hợp biên ngay trước khi làm.

| Story | Tiêu chí chính |
|---|---|
| US-13 | Hỏi cùng ý bằng cách khác vẫn ra đúng đoạn. Đoạn ở khóa đang học đứng trước. Đoạn ở khóa khác vẫn được trả, ghi rõ khóa. Trùng chủ đề mà không trả lời được câu hỏi thì là "không có" |
| US-14 | Hỏi trúng câu đang làm thì kết quả không có đáp án, không có giải thích, chỉ có chỗ xem lại |
| US-15 | Kho trả lời đủ thì không mời tạo ticket. Người học xem trước nội dung gửi đi. Hai người hỏi một điều thì có một ticket, hai người chờ. Code, mã task, tên người không nằm trong ticket |
| US-16 | Từ chối không có lý do thì không gửi được. Thêm bài và tạo khóa mới đều dẫn vào quy trình duyệt bình thường. Gộp thì không mất người hỏi nào |
| US-17 | Chưa phát hành thì chưa báo có câu trả lời. Bấm mở thì vào đúng bài, đúng giây. Khóa mới không tự vào lộ trình. Mỗi sự kiện chỉ báo một lần |
| US-18 | "Chưa đúng ý" mở lại ticket kèm ghi chú và chỉ người đó phải chờ tiếp |
| US-19 | Ẩn thì mọi lượt tìm không trả nữa, người đang học nhận 410 kèm lý do |
| US-20 | Chỉ trả khóa đã phát hành, không bị ẩn, phiên bản mới nhất |
| US-21 | Từ "giữ nguyên" không bị dịch trong bài sinh sau đó |
| US-22 | Có phụ đề hợp lệ thì không gọi nhận dạng giọng nói; phụ đề hỏng thì báo số dòng lỗi |
| US-23 | `ask_at_s` trùng ranh giới giữa hai cảnh, kể cả sau khi dựng lại |
| US-24 | Số hiển thị bằng đúng số mục bị đánh dấu |
| US-25 | Ý rút từ slide có mốc giây lúc slide hiện ra |
| US-26 | Xóa xong không còn file gốc, lời thoại; gói đã phát hành vẫn dùng được. Có khóa đang chờ duyệt thì bị chặn |
