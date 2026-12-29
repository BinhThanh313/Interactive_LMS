# Thiết kế UX: user story, sơ đồ trang, user flow

Bản nháp, dựa trên [README.md](README.md). Làm theo thứ tự: người dùng cần gì → cần những trang nào → đi qua các trang đó ra sao.

- **User story và sơ đồ trang:** cho cả sản phẩm, đủ 4 giai đoạn.
- **User flow:** mới có giai đoạn 1.
- **GĐ1, GĐ2, GĐ3, GĐ4:** giai đoạn trong lộ trình ở README.
- Chỗ ghi *(đề xuất)* là phần README chưa nói, cần duyệt. Xem [mục 4](#4-cần-chốt).

## 1. User story

Đủ cả 6 vai trò và 4 giai đoạn. Cột **Tính năng** dùng đúng tên trong README để dễ tra.

### Người học

| Mã | GĐ | Tôi muốn… | Để… | Xong khi | Tính năng |
| --- | --- | --- | --- | --- | --- |
| H1 | 1 | xem các bài của mình và trạng thái từng bài | biết cần học bài nào | Mỗi bài ghi rõ: chưa học, đang học, đã xong hoặc đang khóa | Khóa học của người học (User) |
| H2 | 1 | tự chọn cách xử lý trong một tình huống | được thực hành, không chỉ đọc | Mỗi lựa chọn dẫn tới một kết quả riêng, bài có nhiều kết thúc | Tình huống rẽ nhánh |
| H3 | 1 | biết vì sao lựa chọn của mình đúng hay sai | rút kinh nghiệm | Thấy phản hồi, hậu quả và điểm ngay sau khi chọn | Kết quả theo lựa chọn |
| H4 | 1 | dừng giữa chừng rồi học tiếp | học được lúc rảnh | Mở lại bài thì vào đúng màn đang dừng, hoặc chọn làm lại từ đầu | Ghi nhớ trạng thái học |
| H5 | 1 | học trên điện thoại | học ở đâu cũng được | Làm trọn bài trên điện thoại, không phải kéo ngang | Nhiều thiết bị |
| H6 | 1 | biết dữ liệu nào được lưu và yêu cầu xóa | yên tâm khi học | Được hỏi đồng ý trước bài đầu tiên, gửi được yêu cầu xóa | Bảo vệ dữ liệu |
| H7 | 2 | mở bài ngay từ LMS đang dùng | không phải đăng nhập lại | Bấm nút trong LMS là vào thẳng bài, thấy XP và streak trong LMS | Hiển thị trong LMS |
| H8 | 2 | đưa ra lựa chọn ngay trong video | không ngồi xem thụ động | Video dừng ở mốc, mỗi lựa chọn phát một đoạn khác; có chương, phụ đề, tốc độ phát | Video tương tác |
| H9 | 2 | làm quiz trong bài và được chỉ chỗ cần xem lại | sửa được phần chưa hiểu | Trả lời sai thì được đưa về đúng đoạn, rồi được hỏi lại | Quiz trong bài học |
| H10 | 2 | hỏi vì sao mình sai | hiểu bản chất, không chỉ biết đáp án | Lời giải thích dựa trên nội dung gốc của bài | Giải thích lỗi sai |
| H11 | 2 | làm lại những câu từng sai | lấp chỗ hổng | Câu sai tự gom vào một chỗ | Ôn câu sai |
| H12 | 2 | chơi game với kiến thức đã học | ôn mà không chán | Chọn được kiểu chơi, chơi xong biết câu nào sai | Kho game |
| H13 | 2 | nhận XP và huy hiệu | thấy mình có cố gắng | XP cộng ngay sau hoạt động, ghi rõ XP không phải điểm hiểu bài | Điểm và thành tích |
| H14 | 3 | mở app là thấy việc cần làm hôm nay | bắt đầu học ngay | Có nút học tiếp, nhiệm vụ, bài ôn, XP và streak trên một trang | Tổng quan của người học (User) |
| H15 | 3 | bấm, lật thẻ, kéo thả trên slide | tự khám phá nội dung | Mỗi lựa chọn mở đúng slide hoặc lớp thông tin | Slide tương tác |
| H16 | 3 | trả lời bằng nhiều cách: nối cặp, sắp thứ tự, viết, vẽ, nói | thể hiện đúng điều mình biết | Mỗi dạng làm được trên điện thoại và bằng bàn phím; vẽ và nói có cách làm thay thế | Dạng câu hỏi |
| H17 | 3 | quay lại một lựa chọn để thử hướng khác | so sánh các cách xử lý | Thử hướng mới mà không mất kết quả cũ, xem được hai kết quả cạnh nhau | Thử lại lựa chọn |
| H18 | 3 | ghi chú trong lúc học | xem lại sau | Ghi chú gắn với mốc video hoặc slide, xuất ra file được | Ghi chú cá nhân |
| H19 | 3 | thấy tên mình và ví dụ gần với việc của mình | thấy bài học liên quan tới mình | Tên, ví dụ và nội dung đổi theo ngành nghề, vai trò | Cá nhân hóa hiển thị |
| H20 | 3 | học bằng bàn phím hoặc trình đọc màn hình | học được dù khó nhìn, khó nghe, khó dùng chuột | Làm trọn bài không cần chuột; video có phụ đề; chữ đủ tương phản | Hỗ trợ tiếp cận |
| H21 | 3 | có bài ôn ngắn mỗi ngày | nhớ lâu | Bài ôn 3–5 phút, lịch tự xếp theo phần hay quên | Ôn ngắt quãng |
| H22 | 3 | bỏ qua phần đã biết | đỡ mất thời gian | Làm bài kiểm tra đầu vào, đạt phần nào thì được bỏ qua phần đó | Kiểm tra đầu vào |
| H23 | 3 | giữ streak và được nhắc học | tạo thói quen | Chọn được kênh nhắc, tắt được; có cách bảo vệ streak khi bận | Thói quen |
| H24 | 3 | có mục tiêu ngày, tuần và nhiệm vụ nhóm | biết mình cần làm tới đâu | Thấy tiến độ từng nhiệm vụ, riêng và của nhóm | Nhiệm vụ |
| H25 | 3 | được nhắc khi bỏ dở và gợi ý bài kế tiếp | không quên bài | Lời nhắc dẫn thẳng tới chỗ đang dừng | Tự động hóa giữ chân |
| H26 | 3 | thấy game hợp với khóa đang học | không phải tự tìm | Trang chủ game có game theo khóa, nhiệm vụ, streak | Trang chủ game |
| H27 | 3 | đi qua từng điểm trên bản đồ | thấy mình đang tiến lên | Xong một điểm thì điểm sau mở ra | Bản đồ game |
| H28 | 3 | chơi một mình, theo nhóm hoặc đấu 1-1 | chọn cách hợp với mình | Vào được cả ba chế độ | Chế độ chơi |
| H29 | 3 | xem bảng xếp hạng của lớp, của nhóm | có động lực thi đua | Thấy vị trí của mình trong lớp và trong nhóm | Thi đua |
| H30 | 3 | xem lại các lượt đã chơi | biết mình tiến bộ và hay sai câu nào | Có kết quả từng lượt, kỷ lục cá nhân, câu hay sai | Lịch sử chơi |
| H31 | 4 | đi quanh một nơi qua ảnh 360 | làm quen trước khi tới thật | Chuyển được cảnh, bấm điểm để xem thông tin, trả lời câu hỏi trong cảnh | Tham quan ảo và ảnh 360 |
| H32 | 4 | tập thao tác trên phần mềm giả lập | không sợ làm hỏng hệ thống thật | Có ba chế độ: xem mẫu, tập có hướng dẫn, kiểm tra | Mô phỏng thao tác phần mềm |
| H33 | 4 | nhắn tin nhập vai với nhân vật AI | tập xử lý trước khi gặp thật | Nhân vật phản ứng theo câu trả lời, cuối buổi có nhận xét theo tiêu chí | Role-play (nhập vai) văn bản |
| H34 | 4 | nói chuyện nhập vai bằng giọng nói | luyện cách nói | Nghe và xem lại được lượt tập | Role-play giọng nói |
| H35 | 4 | hỏi trợ lý ngay trong bài | gỡ vướng mà không phải rời bài | Câu trả lời có dẫn đoạn liên quan; ngoài nội dung bài thì nói là không biết | Trợ lý trong bài |
| H36 | 4 | nộp bài viết, bài nói và nhận góp ý | biết cần sửa gì | Thấy điểm theo từng tiêu chí, ghi rõ điểm AI chấm nháp hay đã được duyệt | Chấm bài mở |
| H37 | 4 | tham gia giải đấu theo tuần | có mục tiêu dài hơn | Cuối tuần biết mình thăng hay rớt hạng và vì sao | Giải đấu |
| H38 | 4 | được gợi ý bài tiếp theo vừa sức | không quá dễ, không quá khó | Độ khó đổi theo kết quả, có ghi lý do gợi ý | Lộ trình thích ứng |

### Người soạn bài

| Mã | GĐ | Tôi muốn… | Để… | Xong khi | Tính năng |
| --- | --- | --- | --- | --- | --- |
| S1 | 1 | nêu chủ đề và mục tiêu, để AI lập dàn ý | không phải bắt đầu từ trang trắng | Có dàn ý sửa được; AI hỏi lại nếu thiếu thông tin quan trọng | AI thiết kế trọn bài |
| S2 | 1 | duyệt dàn ý trước khi AI dựng bài | sửa hướng đi từ sớm | AI chỉ dựng bài sau khi tôi duyệt | AI thiết kế trọn bài |
| S3 | 1 | sửa bài bằng cách chat với AI | sửa nhanh | Xem được thay đổi trước khi nhận, hoàn tác được | AI thiết kế trọn bài |
| S4 | 1 | tự sửa sơ đồ nhánh | kiểm soát từng chi tiết | Thêm, xóa, nối màn và sửa kết quả của từng lựa chọn | Editor tình huống rẽ nhánh |
| S5 | 1 | được báo lỗi trong bài | không xuất bản bài hỏng | Bấm vào lỗi là tới đúng chỗ cần sửa | Duyệt và xuất bản |
| S6 | 1 | xem thử như người học | chắc chắn bài chạy đúng | Chơi được từ đầu đến mọi kết thúc; lượt xem thử không tính vào kết quả | Duyệt và xuất bản |
| S7 | 1 | xuất bản bài cho đúng người học | họ vào học được | Người học được chọn thấy bài; người khác không thấy | Duyệt và xuất bản |
| S8 | 1 | tìm, lọc, nhân bản bài đã làm | dùng lại bài cũ | Lọc được theo trạng thái nháp, đã xuất bản | Bài tương tác của người soạn (Editor) |
| S9 | 1 | hệ thống ghi lại từng lựa chọn của người học | có số liệu để sửa bài | Mỗi lượt có lựa chọn, kết quả nhận được, thời gian và điểm | Ghi nhận hoạt động |
| S10 | 2 | dùng video, slide, câu hỏi có sẵn trong LMS | không phải tải lên lại | Chọn được nội dung từ khóa trong LMS để đưa vào bài | Lấy dữ liệu |
| S11 | 2 | đặt mốc dừng và lựa chọn trên video | biến video có sẵn thành bài tương tác | AI gợi ý mốc và câu hỏi; tôi nhận, sửa hoặc bỏ từng cái | Editor video tương tác |
| S12 | 2 | soạn quiz với câu hỏi, đáp án và giải thích | kiểm tra đúng mục tiêu | AI sinh bản nháp; mỗi đáp án có giải thích; chấm được từng phần | Editor quiz và game |
| S13 | 3 | mở app là thấy bài cần sửa, bài chờ chấm | biết nên làm gì trước | Mỗi việc bấm vào là tới đúng bài | Tổng quan của người soạn (Editor) |
| S14 | 3 | bắt đầu từ mẫu | làm nhanh và đồng đều | Có mẫu của hệ thống, của tổ chức; xem trước khi dùng | Tạo bài từ mẫu |
| S15 | 3 | đưa slide, tài liệu, video vào để có bài nháp | dùng lại nội dung cũ | Bản nháp mở được trong Editor, ghi phần nào lấy từ trang nào | Chuyển nội dung tĩnh thành tương tác |
| S16 | 3 | gắn nút chọn lên slide | làm slide tương tác mà không cần code | Nối được nút với slide khác, lớp ẩn/hiện, slide phủ | Editor slide tương tác |
| S17 | 3 | có phụ đề và lời thoại cho video | ai cũng theo dõi được | AI chép lời, tôi sửa được; nhập, xuất file VTT, SRT | Lời thoại và phụ đề |
| S18 | 3 | chèn khối có sẵn như tab, thẻ lật, thanh trượt | làm bài sinh động mà nhanh | Kéo vào là chạy, chỉ cần điền nội dung | Khối tương tác có sẵn |
| S19 | 3 | đặt luật "khi… thì… nếu…" | bài phản ứng theo người học | Tả bằng lời thì AI viết luật; chạy thử được từng luật | Trigger và biến |
| S20 | 3 | canh lúc nội dung xuất hiện theo lời đọc | người học dễ theo dõi | Kéo trên timeline, nghe thử ngay tại chỗ | Timeline và hiệu ứng |
| S21 | 3 | thêm giọng đọc hoặc nhân vật thuyết trình | không phải tự quay, tự thu | Chọn giọng AI hoặc tự thu; đổi chữ thì đọc lại được riêng đoạn đó | Giọng đọc và avatar |
| S22 | 3 | dùng chung bộ màu, font, logo | bài nào cũng đúng thương hiệu | Đổi một lần, áp dụng cho cả bài; xem trước theo thiết bị | Giao diện và thương hiệu |
| S23 | 3 | lấy ảnh, icon, nhân vật từ kho chung | không phải tìm bên ngoài | Tìm được theo thẻ, chèn thẳng vào bài | Thư viện tài nguyên |
| S24 | 3 | gắn thẻ chủ đề, kỹ năng, độ khó | dễ tìm và ôn đúng phần | AI gợi ý thẻ, tôi xác nhận | Gắn thẻ |
| S25 | 3 | cùng soạn và nhận góp ý trên bài | không phải gửi file qua lại | Góp ý gắn đúng chỗ; gửi link duyệt được | Cộng tác soạn bài |
| S26 | 3 | xem lịch sử và khôi phục bản cũ | không sợ sửa hỏng | Khôi phục được bản trước và bài đã xóa | Phiên bản và khôi phục |
| S27 | 3 | chia sẻ bài qua link, mã nhúng, mã QR, PDF | người ngoài LMS cũng học được | Mỗi kênh mở đúng bài đã duyệt | Kênh xuất bản |
| S28 | 3 | biết câu nào quá dễ, quá khó, gây nhầm | sửa đúng câu | Từ báo cáo bấm vào là mở câu đó trong Editor | Chất lượng câu hỏi |
| S29 | 3 | thấy người học hay chọn sai ở đâu | sửa đúng chỗ | Có tỷ lệ từng lựa chọn, đường đi phổ biến; so được trước và sau khi sửa | Phân tích lựa chọn |
| S30 | 3 | biết đoạn video nào bị xem lại hoặc bỏ dở | cắt hoặc giảng lại đoạn đó | Thấy số liệu ngay trên dòng thời gian của video | Phân tích video |
| S31 | 4 | ghép ảnh 360 và đặt điểm bấm | tạo chuyến tham quan ảo | Nối được các cảnh, đặt thông tin và câu hỏi trong cảnh | Tham quan ảo và ảnh 360 |
| S32 | 4 | ghi lại thao tác trên phần mềm | tạo bài tập mà không chụp từng màn | Ghi một lần, dùng cho cả ba chế độ; sửa được từng bước | Mô phỏng thao tác phần mềm |
| S33 | 4 | đặt kịch bản, nhân vật và tiêu chí chấm cho role-play | AI đóng vai đúng ý | Thử nói chuyện với nhân vật trước khi xuất bản | Role-play (nhập vai) văn bản; Role-play giọng nói |

### Người thiết kế game

| Mã | GĐ | Tôi muốn… | Để… | Xong khi | Tính năng |
| --- | --- | --- | --- | --- | --- |
| G1 | 2 | chọn bộ câu hỏi và kiểu chơi | có game mà không cần lập trình | Đổi kiểu chơi mà không phải nhập lại câu hỏi; chơi thử trước khi xuất bản | Editor quiz và game; Kho game |
| G2 | 3 | tạo game từ một bài bất kỳ | dùng lại nội dung có sẵn | AI ghép câu hỏi và luật chơi thành bản nháp để tôi duyệt | Tạo game từ nội dung bất kỳ |
| G3 | 3 | bật, tắt và hẹn giờ mở game theo khóa | game khớp với lịch học | Game chỉ hiện trong đúng khóa, đúng thời gian | Quản lý game |
| G4 | 3 | đặt điều kiện mở game và giảm XP khi chơi lại | người học học trước, không cày điểm | Chưa học bài thì game khóa và nói rõ cần học gì | Luật chơi |

### Người hướng dẫn

| Mã | GĐ | Tôi muốn… | Để… | Xong khi | Tính năng |
| --- | --- | --- | --- | --- | --- |
| D1 | 2 | xem tiến độ, điểm mạnh và điểm yếu của từng người | biết ai cần giúp | Lọc được người chậm tiến độ; XP và mức hiểu bài để riêng | Báo cáo học viên |
| D2 | 3 | xem cả lớp đang thiếu kỹ năng gì | biết nên dạy lại phần nào | Có mức tham gia và danh sách kỹ năng còn thiếu của lớp | Báo cáo lớp/nhóm |
| D3 | 3 | chấm bài theo hàng chờ, nhận xét và trả bài | không sót bài nào | Bài chấm xong rời hàng chờ, người học nhận được nhận xét | Chấm và phản hồi |
| D4 | 4 | duyệt lại điểm AI chấm | điểm công bằng | Sửa được điểm từng tiêu chí; điểm chỉ thành chính thức sau khi tôi duyệt | Chấm bài mở |

### Người quản lý

| Mã | GĐ | Tôi muốn… | Để… | Xong khi | Tính năng |
| --- | --- | --- | --- | --- | --- |
| L1 | 3 | so sánh kết quả giữa các lớp, nhóm | biết nơi nào cần hỗ trợ | Chỉ thấy lớp, nhóm mình phụ trách | Báo cáo lớp/nhóm |
| L2 | 3 | biết game có giúp học tốt hơn không | quyết định có đầu tư tiếp | Thấy số lượt chơi tự nguyện và điểm kiểm tra của người chơi, người không chơi | Hiệu quả game |

### Quản trị viên

| Mã | GĐ | Tôi muốn… | Để… | Xong khi | Tính năng |
| --- | --- | --- | --- | --- | --- |
| Q1 | 1 | gán vai trò và nhóm cho từng người | ai cũng chỉ thấy phần của mình | Đổi vai trò thì menu của người đó đổi theo | Phân quyền |
| Q2 | 1 | xử lý yêu cầu xóa dữ liệu | bảo vệ người học | Yêu cầu có trạng thái rõ ràng, nhật ký ghi lại ai đã làm gì | Bảo vệ dữ liệu |
| Q3 | 1 | đặt hạn mức chi phí AI theo bài và theo người | không vượt ngân sách | Hết hạn mức thì AI dừng, bài đang soạn vẫn còn | Quản lý AI |
| Q4 | 1 | lọc dữ liệu cá nhân trước khi gửi cho AI | không lộ thông tin | Nhật ký AI không chứa tên, email, số điện thoại | Quản lý AI |
| Q5 | 2 | nối với LMS và lấy tài khoản, khóa học về | không phải nhập tay | Thấy lần đồng bộ gần nhất, lỗi gì và cách xử lý | Lấy dữ liệu |
| Q6 | 2 | gửi điểm và trạng thái hoàn thành về LMS | số liệu hai bên khớp nhau | Gửi lỗi thì tự gửi lại, không ghi trùng | Trả kết quả |
| Q7 | 3 | thấy tình trạng hệ thống và việc cần xử lý | không bỏ sót | Có tình trạng LMS, số người, chi phí AI, việc đang chờ | Tổng quan của quản trị viên (Admin) |
| Q8 | 3 | đặt mức XP, giới hạn XP mỗi ngày, bật/tắt theo khóa | thi đua lành mạnh | Luật mới áp dụng từ lúc lưu, không đổi XP đã có | Cấu hình luật |

## 2. Sơ đồ trang và menu

README có 11 nhóm chức năng. Nếu đưa cả 11 lên menu thì quá nhiều và ai cũng thấy phần không dùng tới. Vì vậy menu chia theo **bốn khu**, mỗi khu cho một việc *(đề xuất)*:

| Khu | Ai thấy | Menu |
| --- | --- | --- |
| **Học** | Mọi người | Trang chủ, Khóa học, Ôn tập, Trò chơi, Thành tích |
| **Soạn** | Người soạn bài, người thiết kế game | Trang chủ, Bài của tôi, Game, Thư viện |
| **Theo dõi** | Người hướng dẫn, người quản lý, người soạn bài | Báo cáo, Chấm bài |
| **Quản trị** | Quản trị viên | Trang chủ, Người dùng, Dữ liệu, AI, Kết nối LMS, Luật chung |

- Người có nhiều vai trò đổi khu bằng nút ở góc trên. Người chỉ có một khu thì không thấy nút này.
- Tài khoản và quyền riêng tư nằm ở ảnh đại diện, khu nào cũng mở được.
- Mục chưa làm thì ẩn hẳn, không để chữ "sắp ra mắt".
- **Giai đoạn 1 menu rất ngắn:** Học có *Khóa học*; Soạn có *Bài của tôi*; Quản trị có *Người dùng, Dữ liệu, AI*. Vào khu nào thì mở mục đầu tiên của khu đó.

### Khu Học

```mermaid
flowchart LR
  H[Học] --> H0[Trang chủ · GĐ3]
  H --> H1[Khóa học · GĐ1]
  H --> H2[Ôn tập · GĐ2]
  H --> H3[Trò chơi · GĐ2]
  H --> H4[Thành tích · GĐ2]
  H1 --> H11[Danh sách bài · GĐ1]
  H11 --> H12[Màn học · GĐ1]
  H12 --> H13[Kết thúc bài · GĐ1]
  H2 --> H21[Ôn câu sai · GĐ2]
  H2 --> H22[Bài ôn hôm nay · GĐ3]
  H3 --> H31[Kho game · GĐ2]
  H3 --> H32[Bản đồ, thi đua, lịch sử · GĐ3]
  classDef g1 fill:#d6f5e3,stroke:#2e8b57,color:#111
  class H,H1,H11,H12,H13 g1
```

Video, slide, quiz, giải thích lỗi sai và role-play đều nằm **trong Màn học**, không phải trang riêng.

### Khu Soạn

```mermaid
flowchart LR
  S[Soạn] --> S0[Trang chủ · GĐ3]
  S --> S1[Bài của tôi · GĐ1]
  S --> S2[Game · GĐ2]
  S --> S3[Thư viện · GĐ3]
  S1 --> S11[Tạo bài với AI · GĐ1]
  S11 --> S12[Duyệt dàn ý · GĐ1]
  S12 --> S13[Editor · GĐ1]
  S1 --> S13
  S13 --> S14[Xem thử · GĐ1]
  S13 --> S15[Xuất bản · GĐ1]
  S1 --> S16[Tạo từ mẫu hoặc tài liệu · GĐ3]
  S3 --> S31[Mẫu, tài nguyên · GĐ3]
  classDef g1 fill:#d6f5e3,stroke:#2e8b57,color:#111
  class S,S1,S11,S12,S13,S14,S15 g1
```

**Editor** là một trang duy nhất, có ba vùng: sơ đồ nhánh ở giữa, nội dung màn đang chọn bên phải, chat AI và danh sách lỗi bên trái. Editor video, quiz (GĐ2) và slide (GĐ3) mở ngay trong vùng giữa.

### Khu Theo dõi và Quản trị

```mermaid
flowchart LR
  T[Theo dõi] --> T1[Báo cáo · GĐ2]
  T --> T2[Chấm bài · GĐ3]
  T1 --> T11[Theo người học · GĐ2]
  T1 --> T12[Theo lớp, theo nội dung · GĐ3]
  A[Quản trị] --> A0[Trang chủ · GĐ3]
  A --> A1[Người dùng · GĐ1]
  A --> A2[Dữ liệu · GĐ1]
  A --> A3[AI · GĐ1]
  A --> A4[Kết nối LMS · GĐ2]
  A --> A5[Luật chung · GĐ3]
  A1 --> A11[Vai trò và nhóm · GĐ1]
  A2 --> A21[Yêu cầu xóa · GĐ1]
  A2 --> A22[Nhật ký truy cập · GĐ1]
  classDef g1 fill:#d6f5e3,stroke:#2e8b57,color:#111
  class A,A1,A2,A3,A11,A21,A22 g1
```

Ô xanh là trang cần có ở giai đoạn 1. Ngoài ra còn trang **Đăng nhập** và **Tài khoản** dùng chung, GĐ3 thêm **Hộp thư** cho lời nhắc học.

## 3. User flow

### Flow 1. Soạn bài cùng AI (S1–S7, Q3, Q4)

```mermaid
flowchart TD
  A([Bài của tôi]) --> B[Bấm Tạo bài, nhập chủ đề, mục tiêu, người học, thời lượng]
  B --> C{Đủ thông tin?}
  C -- Chưa --> D[AI hỏi lại] --> B
  C -- Đủ --> E[AI lập dàn ý]
  E --> F{Dàn ý ổn?}
  F -- Chưa --> G[Sửa dàn ý] --> F
  F -- Duyệt --> H[AI dựng bài và tự kiểm tra]
  H --> I[Editor: sửa qua chat hoặc sửa tay]
  I --> J[Xem thử như người học]
  J --> K{Vừa ý?}
  K -- Chưa --> I
  K -- Rồi --> L{Còn lỗi chặn?}
  L -- Còn --> M[Bấm vào lỗi, tới đúng chỗ] --> I
  L -- Không --> N[Chọn khóa và nhóm người học]
  N --> O([Xuất bản])
```

Các trường hợp khác:

- **AI lỗi hoặc hết hạn mức:** giữ nguyên yêu cầu, dàn ý và phần đã dựng. Báo lý do; người soạn vẫn sửa tay được.
- **Rời trang giữa chừng:** tự lưu bản nháp, mở lại từ *Bài của tôi*.
- **Lỗi chặn xuất bản** *(đề xuất)*: nhánh cụt, lựa chọn thiếu kết quả. Câu hỏi lệch mục tiêu chỉ nhắc, không chặn.

### Flow 2. Học một bài (H1–H6)

```mermaid
flowchart TD
  A([Đăng nhập]) --> B{Đã trả lời về dữ liệu?}
  B -- Chưa --> C[Đọc dữ liệu nào được lưu, chọn đồng ý hay không] --> D
  B -- Rồi --> D[Khóa học: chọn bài]
  D --> E{Đang học dở?}
  E -- Không --> F[Màn đầu tiên]
  E -- Có --> G{Học tiếp hay làm lại?}
  G -- Học tiếp --> H[Màn đang dừng]
  G -- Làm lại --> F
  F --> I[Đọc tình huống, chọn cách xử lý]
  H --> I
  I --> J[Thấy phản hồi, hậu quả, điểm]
  J --> K{Còn màn tiếp theo?}
  K -- Còn --> I
  K -- Hết --> L([Kết thúc bài: kết quả, làm lại, về khóa học])
```

Các trường hợp khác:

- **Thoát giữa chừng:** lưu sau mỗi lựa chọn, không cần nút Lưu.
- **Mất mạng:** giữ lựa chọn trên máy, có mạng thì gửi lại.
- **Bài đang khóa:** nói rõ cần làm gì để mở.
- **Quay lại một lựa chọn cũ để thử hướng khác** thuộc GĐ3. Ở GĐ1 người học làm lại từ đầu.

### Flow 3. Thêm người và phân quyền (Q1)

```mermaid
flowchart TD
  A([Quản trị: Người dùng]) --> B[Thêm người bằng email]
  B --> C[Chọn vai trò, một hoặc nhiều]
  C --> D[Chọn nhóm]
  D --> E[Gửi lời mời]
  E --> F([Người được mời đăng nhập, thấy đúng khu của mình])
```

### Flow 4. Xóa dữ liệu (H6, Q2)

```mermaid
flowchart TD
  A([Người học: Tài khoản]) --> B[Gửi yêu cầu xóa dữ liệu]
  B --> C[Quản trị: Dữ liệu, xem yêu cầu]
  C --> D{Hợp lệ?}
  D -- Không --> E[Từ chối, ghi lý do] --> G
  D -- Có --> F[Xác nhận lần nữa rồi xóa] --> G[Ghi nhật ký]
  G --> H([Báo kết quả cho người học])
```

## 4. Cần chốt

Khi ghép tính năng thành trang và flow, giai đoạn 1 lộ ra mấy chỗ README chưa nói:

| # | Câu hỏi | Vì sao cần chốt | Đề xuất |
| --- | --- | --- | --- |
| 1 | GĐ1 đăng nhập và tạo khóa ở đâu? | Tài khoản và khóa học lấy từ LMS, nhưng kết nối LMS ở GĐ2 | Đăng nhập bằng email; người soạn tạo khóa ngay lúc xuất bản |
| 2 | GĐ1 người soạn xem kết quả ở đâu? | Hệ thống ghi lại lựa chọn, nhưng báo cáo ở GĐ2 | Thêm một bảng đơn giản trong bài: mỗi lựa chọn có bao nhiêu người chọn |
| 3 | Người học không đồng ý lưu dữ liệu thì sao? | README chỉ ghi "Đồng ý" | Vẫn học được, nhưng không lưu tiến độ và kết quả |
| 4 | Sửa bài khi có người đang học dở? | Màn đang dừng có thể đã bị xóa | Ai đang học thì học hết bản cũ, người mới học bản mới |
| 5 | Ai chấm bài? | README để "bài chờ chấm" ở trang của người soạn, nhưng giao việc chấm cho người hướng dẫn | Để ở khu Theo dõi; người soạn cũng chấm được nếu có vai trò hướng dẫn |

Bước tiếp theo sau khi chốt: vẽ khung (wireframe) cho ba trang quan trọng nhất của giai đoạn 1 là **Editor**, **Màn học** và **Bài của tôi**.
