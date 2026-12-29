# Interactive LMS

**Nền tảng học tương tác cho bất kỳ ai, học bất kỳ điều gì.**

> **Trạng thái:** đang ở bước ý tưởng và thiết kế, **chưa có bản chạy được**. Mọi tính năng, luồng sử dụng và lộ trình dưới đây là kế hoạch. Những điểm chưa quyết định nằm ở [mục 8](#8-những-điểm-chưa-chốt).

## 1. Tổng quan sản phẩm

### Vấn đề

Nội dung học trực tuyến chủ yếu là tài liệu, video, slide và câu hỏi kiểm tra. Người học ít được thực hành, ít được tự quyết định và thấy hệ quả của quyết định đó.

Ai muốn làm bài học tương tác thì phải tự nghĩ kịch bản và dựng bài, rất tốn thời gian.

> Đây là giả định ban đầu, cần hỏi người soạn bài và người học để xác nhận.

### Giải pháp

Interactive LMS sẽ giúp người soạn tạo bài học tương tác, tình huống mô phỏng và trò chơi học tập theo hai cách:

- **Từ nội dung có sẵn:** lấy video, slide, tài liệu, câu hỏi rồi chuyển thành bài tương tác.
- **Từ một yêu cầu:** nêu chủ đề và mục tiêu, AI dựng trọn bài nháp để người soạn sửa và duyệt.

Ba đặc điểm chính mà sản phẩm hướng tới:

- **Ai cũng học được:** không giới hạn tuổi, trình độ hay nghề nghiệp. Có thể học một mình hoặc học theo nhóm.
- **Học gì cũng được:** kỹ năng mềm, ngoại ngữ, nghiệp vụ, y tế, kỹ thuật, tuân thủ, sở thích, kiến thức phổ thông và các chủ đề khác. Không cố định môn học, cấp học hay ngành nghề.
- **Dùng cùng LMS đang có:** lấy tài khoản, khóa học và nội dung từ LMS (hệ thống quản lý học tập), rồi trả điểm và trạng thái hoàn thành về.

### Giá trị cốt lõi

- **Với người học:** được thử, được sai và biết vì sao sai.
- **Với người soạn bài:** có bài nháp để sửa, không phải dựng từ đầu.
- **Với đơn vị tổ chức việc học:** biết người học hay quyết định sai ở đâu để sửa nội dung.

### Mục tiêu

- Giảm thời gian xây dựng bài học tương tác.
- Tăng cơ hội thực hành và vận dụng kiến thức.
- Giúp người học nhận ra và cải thiện phần kiến thức còn yếu.
- Giúp người soạn đánh giá và cải thiện nội dung.

## 2. Đối tượng sử dụng

**Người học là bất kỳ ai muốn học một điều gì đó.** Sản phẩm không thiết kế riêng cho học sinh, nhân viên hay một ngành nào. Vài ví dụ:

| Người học | Muốn học |
| --- | --- |
| Người đi làm | Xử lý tình huống với khách hàng |
| Học sinh, sinh viên | Ôn một phần kiến thức còn yếu |
| Người sắp đi du lịch | Giao tiếp cơ bản bằng ngoại ngữ |
| Người lớn tuổi | Dùng điện thoại thông minh |
| Người có sở thích riêng | Nấu ăn, chụp ảnh, chơi nhạc |

Đây chỉ là ví dụ, không phải danh sách giới hạn.

### Các vai trò trong hệ thống

| Vai trò | Nhu cầu chính |
| --- | --- |
| Người học (User) | Học, thực hành, chơi và ôn tập |
| Người soạn bài (Editor) | Tạo, chỉnh sửa và xuất bản bài học tương tác |
| Người thiết kế game | Tạo, cấu hình và xuất bản trò chơi học tập |
| Người hướng dẫn | Theo dõi người học, chấm và phản hồi |
| Người quản lý | Theo dõi và đánh giá hiệu quả học tập |
| Quản trị viên (Admin) | Quản lý kết nối LMS, phân quyền, dữ liệu và chi phí AI |

Tên trong ngoặc là tên vai trò trên sơ đồ. Vai trò chỉ cho biết một người đang làm gì trong hệ thống, không gắn với nghề nghiệp. Một người có thể giữ nhiều vai trò. Trong tài liệu này, "lớp" là một nhóm người học cùng nhau, không nhất thiết là lớp ở trường.

## 3. Mô hình hoạt động tổng thể

[![Sơ đồ tính năng Interactive LMS](so-do-interactive-lms.png)](so-do-interactive-lms.png)

Bấm vào ảnh để phóng to, hoặc mở file gốc [Interactive_LMS.xmind](Interactive_LMS.xmind) bằng XMind.

**Cách đọc sơ đồ**

- **Chữ đậm:** tính năng ưu tiên làm trước.
- **Cờ xanh:** phần mới thêm.
- **Chữ xanh dương, bắt đầu bằng "AI:":** việc AI hỗ trợ.
- **Dòng tiếng Anh dưới tính năng:** tên chức năng tham khảo từ video YouTube. Trong file XMind, bấm biểu tượng ghi chú để xem giải thích.
- **Mũi tên nét đứt:** nội dung được chuyển từ nhóm này sang nhóm khác.

### Các mối nối chính

**Trình soạn bài tương tác (Editor soạn bài)** là trung tâm của sản phẩm.

| Từ | Sang | Nội dung được chuyển |
| --- | --- | --- |
| Kết nối LMS | Editor soạn bài | Nội dung có sẵn trong LMS |
| Editor soạn bài | Học tương tác | Bài học đã xuất bản |
| Editor soạn bài | Game Center | Bộ câu hỏi, game đã xuất bản |
| Báo cáo | Editor soạn bài | Câu cần sửa, điểm hay chọn sai |

Các mối nối này tạo thành vòng lặp: **soạn bài → học → báo cáo → cải thiện nội dung**.

### Kết quả lựa chọn (Outcome)

Mỗi lựa chọn của người học dẫn tới một kết quả riêng. Trên sơ đồ, phần này ghi là "output". Một kết quả có thể gồm bốn thành phần:

| Thành phần | Ý nghĩa |
| --- | --- |
| Phản hồi | Lời giải thích đúng, sai và lý do |
| Hậu quả | Điều xảy ra trong tình huống |
| Điểm | Cộng hoặc trừ điểm |
| Màn tiếp theo | Tình huống được chuyển tới |

Cách này dùng được cho mọi chủ đề, từ giao tiếp, sơ cứu đến nấu ăn. **Ví dụ** với chủ đề bán hàng: khách báo hàng giao tới bị vỡ, bạn làm gì?

| Lựa chọn | Phản hồi | Hậu quả | Điểm | Màn tiếp theo |
| --- | --- | --- | --- | --- |
| Xin lỗi, hỏi mã đơn | Đúng, cần có thông tin trước khi xử lý | Khách bình tĩnh lại | Cộng | Kiểm tra đơn hàng |
| Bảo khách tự gọi bên giao hàng | Chưa đúng, đây là việc của cửa hàng | Khách bực hơn | Trừ | Khách đòi gặp quản lý |
| Hứa đổi hàng ngay | Hơi vội, chưa kiểm tra đơn | Khách vui, nhưng có thể không đổi được | Không đổi | Phát hiện đơn đã quá hạn đổi |

## 4. Luồng sử dụng chính

Các luồng dưới đây là khi sản phẩm đã đủ tính năng. Phần nào làm ở giai đoạn nào thì xem [lộ trình](#6-lộ-trình-triển-khai).

### Tạo bài học cùng AI

1. Nhập yêu cầu: chủ đề, mục tiêu, người học, thời lượng. Tài liệu gốc không bắt buộc. AI hỏi lại nếu thiếu thông tin quan trọng.
2. AI lập dàn ý và chọn kiểu tương tác cho từng phần. Người soạn duyệt hoặc sửa dàn ý.
3. AI dựng trọn bài: nội dung, nhánh, quiz, trigger (luật "khi A thì làm B"), giọng đọc, giao diện, thẻ.
4. AI tự kiểm tra nhánh cụt, lựa chọn thiếu kết quả và câu hỏi lệch mục tiêu.
5. Người soạn sửa qua chat, ví dụ "Rút bài còn 10 phút", hoặc mở trong Editor để sửa tay. Có thể xem trước thay đổi và hoàn tác.
6. Xem thử dưới vai người học, duyệt và xuất bản.

### Tự soạn bài

1. Chọn mẫu và kiểu bài, hoặc đưa slide, tài liệu, video có sẵn vào để tạo bản nháp.
2. Soạn trong Editor: tình huống rẽ nhánh, video, slide, quiz hoặc game. AI gợi ý ở từng bước.
3. AI báo nhánh cụt và lựa chọn chưa có kết quả.
4. Xem thử dưới vai người học, duyệt và xuất bản.

Dù soạn cách nào, AI chỉ tạo bản nháp. **Người học chỉ thấy bài đã được người soạn duyệt.** Bài mở do AI chấm cũng cần người hướng dẫn duyệt lại.

### Tham gia bài học

1. Mở bài từ LMS (không phải đăng nhập lại), từ link hoặc từ trang tổng quan.
2. Đọc tình huống, xem video hoặc slide, rồi chọn cách xử lý.
3. Nhận kết quả của lựa chọn và đi tiếp.
4. Quay lại điểm đã chọn để thử hướng khác. Nếu dừng giữa chừng, lần sau học tiếp đúng chỗ đó.
5. Ôn phần còn yếu bằng bài ôn hoặc game.

### Đánh giá và cải thiện nội dung

1. Xem báo cáo về lựa chọn hay sai, câu hỏi gây nhầm và đoạn video hay bị bỏ dở.
2. Mở nội dung đó trong Editor để sửa.
3. Xuất bản lại và so sánh kết quả trước, sau khi sửa.

## 5. Các nhóm chức năng

Sản phẩm dự kiến có 11 nhóm chức năng, chia thành bốn mảng:

| Mảng | Nhóm chức năng |
| --- | --- |
| **1. Xây dựng nội dung** | [Editor soạn bài](#editor-soạn-bài) |
| **2. Trải nghiệm học tập** | [Học tương tác](#học-tương-tác), [Game Center](#game-center), [Thực hành với AI](#thực-hành-với-ai), [Trải nghiệm và tiếp cận](#trải-nghiệm-và-tiếp-cận) |
| **3. Cá nhân hóa và tạo động lực** | [Ôn tập cá nhân hóa](#ôn-tập-cá-nhân-hóa), [Tạo động lực](#tạo-động-lực) |
| **4. Quản lý và vận hành** | [Tổng quan](#tổng-quan), [Kết nối LMS](#kết-nối-lms), [Báo cáo](#báo-cáo), [Quản trị](#quản-trị) |

Trong các bảng dưới đây, tính năng **in đậm** là tính năng ưu tiên làm trước, giống trên sơ đồ.

### Mảng 1. Xây dựng nội dung

#### Editor soạn bài

Nơi người soạn tạo, chỉnh sửa và xuất bản bài học.

**Bắt đầu một bài**

| Tính năng | Người soạn thực hiện | AI hỗ trợ |
| --- | --- | --- |
| **AI thiết kế trọn bài** | Nhập yêu cầu, duyệt dàn ý, xem trước thay đổi, hoàn tác, mở trong Editor để sửa tay, duyệt trước khi xuất bản | Hỏi lại khi thiếu thông tin, lập dàn ý, dựng trọn bài, tự kiểm tra, sửa cả bài hoặc từng phần qua chat |
| Tạo bài từ mẫu | Chọn câu hỏi, chọn kiểu bài, xem trước; dùng mẫu của hệ thống, mẫu riêng của tổ chức hoặc nhân bản bài có sẵn | Gợi ý kiểu bài phù hợp với nội dung |
| Chuyển nội dung tĩnh thành tương tác | Đưa slide, tài liệu, video vào để có bài tương tác bản nháp | Sinh khóa học nháp từ tài liệu gốc |

**Các trình soạn bài**

| Tính năng | Người soạn thực hiện | AI hỗ trợ |
| --- | --- | --- |
| **Editor tình huống rẽ nhánh** | Kéo thả sơ đồ nhánh, nhập kết quả cho từng lựa chọn, nối sang màn tiếp theo; chọn nhân vật, bối cảnh, lồng tiếng; đặt thanh đo mức thành công, điểm theo từng kết thúc | Sinh tình huống, sinh lựa chọn, sinh kết quả cho từng lựa chọn |
| **Editor video tương tác** | Đặt mốc dừng, gắn lựa chọn, chọn đoạn phát tiếp; thêm nút, hotspot (vùng bấm được), hình, chữ, nét vẽ, clip video/audio; chia chương, chặn tua, đặt câu hỏi chấm điểm giữa video | Gợi ý mốc dừng và câu hỏi từ lời thoại |
| Editor slide tương tác | Gắn nút chọn lên slide, nối sang slide khác; dùng lớp nội dung ẩn/hiện, trạng thái đối tượng, slide phủ | Gợi ý điểm tương tác theo nội dung slide |
| **Editor quiz và game** | Soạn câu hỏi, chọn bộ câu hỏi, chọn kiểu chơi; lấy ngẫu nhiên từ ngân hàng câu hỏi theo mục tiêu, chấm điểm từng phần, thêm gợi ý | Sinh câu hỏi, đáp án nhiễu, giải thích từng đáp án |

**Công cụ dùng chung khi soạn bài**

| Tính năng | Mô tả | AI hỗ trợ |
| --- | --- | --- |
| Lời thoại và phụ đề | Tạo transcript (toàn bộ lời thoại dạng văn bản), xuất/nhập file phụ đề VTT, SRT | Chuyển lời nói thành văn bản |
| Khối tương tác có sẵn | Bấm để hiện, accordion (các mục xếp dọc, bấm để mở), tab, carousel (nội dung trượt ngang), thẻ lật, hotspot, thanh trượt, dòng thời gian, so sánh ảnh | |
| Trigger và biến | Đặt luật "Khi… thì… nếu…", lưu biến, hiển thị nội dung theo biến, không cần code | Viết luật từ mô tả bằng lời |
| Timeline và hiệu ứng | Canh thời điểm xuất hiện, khớp với lời đọc, hiệu ứng chuyển động | |
| Giọng đọc và avatar | Thu âm trực tiếp, thuyết minh từng phần | Giọng đọc, avatar (nhân vật) thuyết trình, video/audio từ kịch bản |
| Giao diện và thương hiệu | Bộ màu, font, logo, đầu/chân trang dùng chung, xem trước theo thiết bị | |
| Thư viện tài nguyên | Ảnh, icon, nhân vật, video, audio dùng chung; tìm theo thẻ | |
| Gắn thẻ | Chủ đề, kỹ năng, độ khó, loại kiến thức | Gợi ý thẻ, người soạn xác nhận |

**Làm việc nhóm và xuất bản**

| Tính năng | Mô tả | AI hỗ trợ |
| --- | --- | --- |
| Cộng tác soạn bài | Nhiều người cùng làm, góp ý trên bài, gửi link duyệt | |
| Phiên bản và khôi phục | Lịch sử chỉnh sửa, khôi phục bài đã xóa | |
| **Duyệt và xuất bản** | Xem trước, xem thử dưới vai người học, sửa, duyệt nội dung AI, gắn vào bài học gốc | Báo nhánh cụt, báo lựa chọn chưa có kết quả |
| Kênh xuất bản | Trong LMS, link chia sẻ, mã nhúng, mã QR, PDF tương tác | |

*Trigger là luật "khi xảy ra A thì làm B". Biến là chỗ lưu dữ liệu trong bài, như tên hoặc điểm. Đáp án nhiễu là đáp án sai nhưng dễ nhầm với đáp án đúng. Nhánh cụt là lựa chọn chưa nối tới màn nào.*

### Mảng 2. Trải nghiệm học tập

#### Học tương tác

Người học đưa ra lựa chọn và thấy kết quả ngay trong bài.

| Tính năng | Mô tả |
| --- | --- |
| **Tình huống rẽ nhánh** | Tình huống, các lựa chọn, kết quả riêng cho từng lựa chọn, nhiều kết thúc |
| **Kết quả theo lựa chọn** | Phản hồi riêng, hậu quả, điểm, màn tiếp theo |
| **Video tương tác** | Chọn tại mốc thời gian, mỗi lựa chọn phát một đoạn khác; có chương, phụ đề, transcript, tốc độ phát |
| Slide tương tác | Chọn ngay trên slide, mỗi lựa chọn mở một slide khác; bấm mở lớp thông tin, thẻ lật, hotspot, kéo thả |
| Tham quan ảo và ảnh 360 | Di chuyển giữa các cảnh, điểm bấm mở thông tin, câu hỏi trong cảnh |
| Mô phỏng thao tác phần mềm | Ghi từng bước, vùng bấm đúng/sai, bước đăng nhập giả lập. Ba chế độ: xem mẫu, tập có hướng dẫn, kiểm tra |
| **Quiz trong bài học** | Mỗi đáp án có giải thích riêng, gợi ý xem lại đoạn liên quan. Trả lời sai thì được đưa về đúng đoạn cần học lại, rồi hỏi lại |
| Dạng câu hỏi | Trắc nghiệm, đúng/sai, điền từ, dropdown (danh sách thả xuống), nối cặp, sắp thứ tự, kéo thả, chọn điểm trên ảnh, trả lời ngắn, viết luận, vẽ, thu âm, nói, thang mức độ |
| Thử lại lựa chọn | Quay lại điểm đã chọn, thử hướng khác, so sánh kết quả |
| **Ghi nhớ trạng thái học** | Học tiếp đúng chỗ dừng, giữ lựa chọn cũ hoặc làm lại từ đầu |
| Ghi chú cá nhân | Ghi chú theo mốc video, theo slide; xuất ra file |
| Cá nhân hóa hiển thị | Gọi tên người học, ví dụ theo ngành nghề, nội dung theo vai trò |

#### Game Center

Không gian để người học chơi và củng cố kiến thức đã học.

| Tính năng | Mô tả |
| --- | --- |
| Trang chủ game | Game theo khóa đang học, nhiệm vụ hôm nay, streak |
| **Kho game** | Nhập vai xử lý tình huống, quiz tốc độ, ghép cặp, sắp xếp thứ tự, ô chữ, tìm từ, lật thẻ nhớ, flashcard, đoán hình, săn điểm trên ảnh |
| Bản đồ game | Mỗi điểm là một hoạt động, mở dần theo tiến độ |
| Tạo game từ nội dung bất kỳ | Chọn bài, chọn kiểu chơi, hệ thống tự ghép câu hỏi. AI sinh bộ câu hỏi và luật chơi từ nội dung |
| Chế độ chơi | Luyện một mình, thử thách nhóm, đấu 1-1 |
| Thi đua | Bảng xếp hạng theo lớp, bảng xếp hạng theo nhóm |
| Giải đấu | Thăng/rớt hạng theo tuần |
| Lịch sử chơi | Kết quả từng lượt, kỷ lục cá nhân, câu hay sai |
| Quản lý game | Chọn bộ câu hỏi, bật/tắt theo khóa, đặt thời gian mở |
| Luật chơi | Mở game theo bài đã học, số câu hỏi tối thiểu, giảm XP khi chơi lại |

#### Thực hành với AI

Người học luyện tập trực tiếp với AI và nhận góp ý.

| Tính năng | Mô tả |
| --- | --- |
| **Giải thích lỗi sai** | Trả lời dựa trên nội dung gốc của bài |
| Role-play (nhập vai) văn bản | Nhân vật phản ứng theo từng câu trả lời, kịch bản, chấm theo tiêu chí |
| Role-play giọng nói | Hội thoại nói, xem lại lượt tập |
| Trợ lý trong bài | Hỏi đáp dựa trên nội dung đang học, dẫn nguồn đoạn liên quan |
| Chấm bài mở | Bài viết, bài nói; chấm theo tiêu chí, người hướng dẫn duyệt lại |

#### Trải nghiệm và tiếp cận

Để ai cũng học được, trên thiết bị nào cũng được.

| Tính năng | Mô tả |
| --- | --- |
| **Nhiều thiết bị** | Tự co giãn trên điện thoại, máy tính bảng, máy tính |
| Hỗ trợ tiếp cận | Dùng bằng bàn phím, trình đọc màn hình, phụ đề, độ tương phản, đặt ngôn ngữ trợ năng |

### Mảng 3. Cá nhân hóa và tạo động lực

#### Ôn tập cá nhân hóa

Chọn nội dung ôn dựa trên mức độ nắm vững của từng người học.

| Tính năng | Mô tả |
| --- | --- |
| **Ôn câu sai** | Tự gom câu sai, làm lại |
| Ôn ngắt quãng | Lịch ôn tự động, bài ôn hôm nay 3–5 phút, thẻ ghi nhớ tạo từ chính nội dung đã học |
| Kiểm tra đầu vào | Bỏ qua phần đã biết |
| Lộ trình thích ứng | Gợi ý bài tiếp theo, chỉnh độ khó |

#### Tạo động lực

Khuyến khích người học duy trì việc học.

| Tính năng | Mô tả |
| --- | --- |
| **Điểm và thành tích** | XP (điểm kinh nghiệm), huy hiệu |
| Thói quen | Streak (số ngày học liên tiếp), bảo vệ streak, nhắc học qua thông báo app, email, hộp thư trong app |
| Nhiệm vụ | Mục tiêu ngày/tuần, nhiệm vụ nhóm |
| Tự động hóa giữ chân | Nhắc khi bỏ dở, chúc mừng khi hoàn thành, gợi ý bài kế tiếp. AI viết nội dung nhắc theo từng người |

XP phản ánh **mức độ tham gia**, không phản ánh mức độ hiểu bài. Hai chỉ số này cần tách riêng trong báo cáo.

### Mảng 4. Quản lý và vận hành

#### Tổng quan

Màn hình đầu tiên của từng vai trò, cho biết cần làm gì tiếp theo.

| Tính năng | Mô tả |
| --- | --- |
| Tổng quan của người học (User) | Học tiếp, khóa của tôi, tiến độ; nhiệm vụ hôm nay, bài ôn hôm nay, XP và streak |
| **Khóa học của người học (User)** | Danh sách bài, trạng thái từng bài, bài đang khóa; vào học đúng chỗ đang dừng |
| Tổng quan của người soạn (Editor) | Bài nháp, bài đã xuất bản, bài chờ chấm; bài cần sửa theo báo cáo, tạo bài mới |
| **Bài tương tác của người soạn (Editor)** | Tìm, lọc theo trạng thái, sửa, nhân bản, xem báo cáo |
| Tổng quan của quản trị viên (Admin) | Tình trạng kết nối LMS, số người theo vai trò, chi phí AI. Việc cần xử lý: khóa chưa kết nối, bài chờ duyệt, yêu cầu xóa dữ liệu |

#### Kết nối LMS

Nhận dữ liệu từ LMS đang dùng và trả kết quả học tập về.

| Tính năng | Mô tả |
| --- | --- |
| **Lấy dữ liệu** | Tài khoản, khóa học, video, slide, bài giảng, câu hỏi, đáp án |
| **Trả kết quả** | Điểm, trạng thái hoàn thành |
| **Hiển thị trong LMS** | Đăng nhập một lần, nút mở bài, widget (khối nhỏ) hiện XP/streak |

#### Báo cáo

Xác định người học cần hỗ trợ và nội dung cần cải thiện.

| Tính năng | Mô tả |
| --- | --- |
| **Ghi nhận hoạt động** | Lựa chọn đã chọn, kết quả nhận được, thời gian, điểm đạt được |
| **Báo cáo học viên** | Tiến độ, điểm mạnh/yếu |
| Báo cáo lớp/nhóm | Mức tham gia, kỹ năng còn thiếu |
| Chất lượng câu hỏi | Câu quá dễ, câu quá khó, câu hay gây nhầm |
| Phân tích lựa chọn | Tỷ lệ chọn từng phương án, đường đi phổ biến, điểm hay chọn sai |
| Phân tích video | Đoạn xem lại nhiều, điểm bỏ dở, tỷ lệ trả lời từng câu |
| Hiệu quả game | Lượt chơi tự nguyện, so sánh điểm kiểm tra |
| Chấm và phản hồi | Hàng chờ chấm bài, nhận xét, trả bài |

#### Quản trị

Phân quyền, đặt luật chung và bảo vệ dữ liệu.

| Tính năng | Mô tả |
| --- | --- |
| **Phân quyền** | Theo vai trò, theo lớp, theo đơn vị |
| Cấu hình luật | Mức XP, giới hạn XP/ngày, bật/tắt theo khóa |
| **Bảo vệ dữ liệu** | Đồng ý, xóa dữ liệu, nhật ký truy cập |
| Quản lý AI | Hạn mức chi phí, lọc dữ liệu cá nhân, nhật ký; hạn mức riêng cho AI thiết kế trọn bài, theo bài và theo người dùng |

## 6. Lộ trình triển khai

Giai đoạn 1 và 2 gồm đúng 24 tính năng in đậm trên sơ đồ. Sơ đồ chỉ đánh dấu tính năng nào làm trước, còn cách chia giai đoạn dưới đây là đề xuất.

| Giai đoạn | Phạm vi | Tiêu chí hoàn thành |
| --- | --- | --- |
| **1. Kiểm chứng giá trị cốt lõi** | **Soạn:** AI thiết kế trọn bài, Editor tình huống rẽ nhánh, duyệt và xuất bản, bài tương tác của người soạn (Editor)<br>**Học:** tình huống rẽ nhánh, kết quả theo lựa chọn, ghi nhớ trạng thái học, khóa học của người học (User), nhiều thiết bị<br>**Vận hành:** ghi nhận hoạt động, phân quyền, bảo vệ dữ liệu | Người soạn tạo, sửa và xuất bản được một bài từ yêu cầu của mình. Người học hoàn thành bài và hệ thống ghi lại từng lựa chọn |
| **2. Dùng với khóa học thật** | **Soạn:** Editor video tương tác, Editor quiz và game<br>**Học:** video tương tác, quiz trong bài học, giải thích lỗi sai, ôn câu sai, kho game, điểm và thành tích<br>**Vận hành:** lấy dữ liệu, trả kết quả, hiển thị trong LMS, báo cáo học viên | Nhập được nội dung từ LMS, xuất bản bài tương tác và đồng bộ kết quả về LMS |
| **3. Duy trì việc học** | Phần còn lại của các nhóm, trừ những mục ở giai đoạn 4 | Đo được tỷ lệ người học tự nguyện quay lại ôn trong 7 ngày |
| **4. Nâng cao** | Role-play văn bản và giọng nói, trợ lý trong bài, chấm bài mở, tham quan ảo và ảnh 360, mô phỏng thao tác phần mềm, giải đấu, lộ trình thích ứng | Người học hoàn thành phiên thực hành với AI và nhận đánh giá theo tiêu chí xác định |

**Lưu ý:** Quản lý AI chưa được in đậm trên sơ đồ, nhưng AI thiết kế trọn bài được dùng ngay từ giai đoạn 1. Nên có hạn mức chi phí và lọc dữ liệu cá nhân ở mức cơ bản từ giai đoạn này.

## 7. Chỉ số đánh giá hiệu quả

| Mục tiêu | Chỉ số | Cách đo | Đo được từ |
| --- | --- | --- | --- |
| Giảm thời gian soạn bài | Thời gian từ lúc bắt đầu soạn đến lúc xuất bản | So với cách làm hiện tại của người soạn | Giai đoạn 1 |
| AI hỗ trợ hiệu quả | Tỷ lệ nội dung AI được giữ lại sau khi duyệt | So bản nháp với bản xuất bản | Giai đoạn 1 |
| Tăng thực hành | Tỷ lệ hoàn thành bài | Dữ liệu ghi nhận hoạt động | Giai đoạn 1 |
| Tăng thực hành | Số lần thử lại lựa chọn | Dữ liệu ghi nhận hoạt động | Giai đoạn 3 |
| Cải thiện kiến thức yếu | Tỷ lệ làm đúng khi gặp lại câu từng sai | So trên cùng người học, cùng phần kiến thức | Giai đoạn 2 |
| Cải thiện kiến thức yếu | Điểm kiểm tra trước và sau | So trên cùng người học, cùng phần kiến thức | Giai đoạn 3 |
| Cải thiện nội dung | Tỷ lệ chọn sai trước và sau khi người soạn sửa | So hai phiên bản của cùng nội dung | Giai đoạn 3 |
| Duy trì việc học | Tỷ lệ tự nguyện quay lại ôn trong 7 ngày | Chỉ tính lượt không bắt buộc | Giai đoạn 3 |

Chưa đặt con số mục tiêu. Mỗi chỉ số cần đo mức ban đầu ở giai đoạn đầu tiên đo được, sau đó mới đặt mục tiêu.

## 8. Những điểm chưa chốt

| Điểm chưa chốt | Vì sao cần chốt |
| --- | --- |
| Giai đoạn 1 đăng nhập và tạo khóa bằng cách nào? | Tài khoản và khóa học lấy từ LMS, nhưng giai đoạn 2 mới kết nối LMS |
| Có đưa "Phân tích lựa chọn" và "Thử lại lựa chọn" lên giai đoạn 1 không? | Hai phần này gắn với giá trị cốt lõi, nhưng đang ở giai đoạn 3 |
| Giai đoạn 1 AI dựng những phần nào của bài? | AI dựng cả quiz, trigger, giọng đọc, nhưng công cụ sửa các phần đó làm ở giai đoạn sau |
| Ai duyệt bài trước khi xuất bản? | Người soạn tự duyệt, nhưng "bài chờ duyệt" lại nằm ở trang của quản trị viên |
| Ai chấm bài? | Người hướng dẫn chấm, nhưng "bài chờ chấm" lại nằm ở trang của người soạn |
| Thử với nhóm người dùng nào trước? | "Bất kỳ ai" là tầm nhìn, còn giai đoạn 1 cần một nhóm cụ thể để kiểm chứng |
| Người học là trẻ em thì ai đồng ý cho lưu dữ liệu? | Người học có cả học sinh |

## 9. Trong repo có gì

| Mục | Nội dung |
| --- | --- |
| `README.md` | Tài liệu mô tả sản phẩm |
| `Interactive_LMS.xmind`, `so-do-interactive-lms.png` | Sơ đồ tính năng, bản gốc và bản ảnh |
| `zip/` | Ảnh cắt từ các video hướng dẫn trên YouTube, dùng để tham khảo tính năng. Nặng khoảng 1,6 GB nên tải repo về sẽ lâu |

Chưa có mã nguồn.
