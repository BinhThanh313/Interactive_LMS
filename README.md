# Interactive LMS

**Nền tảng học tương tác cho bất kỳ ai, học bất kỳ điều gì.**

## 1. Tổng quan sản phẩm

### Vấn đề

Nội dung học trực tuyến chủ yếu là tài liệu, video, slide và câu hỏi kiểm tra. Người học ít được thực hành, ít được tự quyết định và thấy hệ quả của quyết định đó.

Ai muốn làm bài học tương tác thì phải tự nghĩ kịch bản và dựng bài, rất tốn thời gian.

> Đây là giả định ban đầu, cần hỏi người soạn bài và người học để xác nhận.

### Giải pháp

Interactive LMS nhận nội dung có sẵn ở nhiều định dạng, dùng AI giúp người soạn chuyển thành bài học tương tác, tình huống mô phỏng và trò chơi học tập.

- **Ai cũng học được:** không giới hạn tuổi, trình độ, nghề nghiệp hay nơi học. Có thể học một mình, học theo nhóm hoặc học trong một tổ chức.
- **Học gì cũng được:** kỹ năng mềm, ngoại ngữ, nghiệp vụ, y tế, kỹ thuật, tuân thủ, sở thích, kiến thức phổ thông và các chủ đề khác. Không cố định môn học, cấp học hay ngành nghề.
- **Có hai cách dùng:** kết nối với LMS (hệ thống quản lý học tập) đang có, hoặc chạy độc lập như một LMS riêng.

### Giá trị cốt lõi

- **Với người học:** được thử, được sai và biết vì sao sai.
- **Với người soạn bài:** có bài tương tác từ nội dung sẵn có, không phải dựng từ đầu.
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
| Người học | Học, thực hành, chơi và ôn tập |
| Người soạn bài | Tạo, chỉnh sửa và xuất bản bài học tương tác |
| Người thiết kế game | Tạo, cấu hình và xuất bản trò chơi học tập |
| Người hướng dẫn | Giao bài, dẫn buổi học trực tiếp, chấm và phản hồi |
| Người quản lý | Theo dõi và đánh giá hiệu quả học tập |
| Quản trị viên | Quản lý hệ thống, phân quyền, dữ liệu và các loại nội dung |

Vai trò chỉ cho biết một người đang làm gì trong hệ thống, không gắn với nghề nghiệp. Một người có thể giữ nhiều vai trò. Trong tài liệu này, "lớp" là một nhóm người học cùng nhau, không nhất thiết là lớp ở trường.

## 3. Mô hình hoạt động tổng thể

[![Sơ đồ tính năng Interactive LMS](so-do-interactive-lms.png)](so-do-interactive-lms.png)

Bấm vào ảnh để phóng to, hoặc mở file gốc [Interactive_LMS.xmind](Interactive_LMS.xmind) bằng XMind.

**Cách đọc sơ đồ**

- **Chữ đậm:** tính năng ưu tiên làm trước.
- **Cờ xanh:** phần mới thêm so với bản trước.
- **Chữ xanh dương, bắt đầu bằng "AI:":** việc AI hỗ trợ.
- **Dòng tiếng Anh dưới tính năng:** tên chức năng tham khảo từ video YouTube.
- **Mũi tên nét đứt:** nội dung được chuyển từ nhóm này sang nhóm khác.

### Các mối nối chính

**Trình soạn bài tương tác (Editor)** là trung tâm của sản phẩm.

| Từ | Sang | Nội dung được chuyển |
| --- | --- | --- |
| Loại nội dung | Chuyển đổi nội dung | Nội dung bất kỳ |
| Chuyển đổi nội dung | Editor soạn bài | Câu hỏi đã chuẩn hóa |
| Editor soạn bài | Học tương tác | Bài học đã xuất bản |
| Editor soạn bài | Game Center | Bộ câu hỏi, game đã xuất bản |
| Báo cáo | Editor soạn bài | Câu cần sửa, điểm hay chọn sai |

Nội dung đi vào từ nhiều nguồn, rồi chạy theo vòng lặp: **soạn bài → học → báo cáo → cải thiện nội dung**.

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

### Tạo bài học

1. Đưa nội dung vào: tải file lên, dán link hoặc lấy từ LMS.
2. Chọn mẫu và kiểu bài. AI gợi ý kiểu bài phù hợp.
3. AI tạo bản nháp gồm tình huống, lựa chọn và kết quả của từng lựa chọn.
4. Người soạn chỉnh sửa trong Editor. AI báo nhánh cụt và lựa chọn chưa có kết quả.
5. Xem thử dưới vai người học, duyệt và xuất bản.
6. Mở bài cho mọi người học, hoặc đưa vào khóa học rồi giao cho người, lớp hoặc nhóm.

Khi soạn bài, AI chỉ tạo bản nháp. **Người học chỉ thấy bài đã được người soạn duyệt.** Bản dịch cần người soạn duyệt lại, bài mở do AI chấm cần người hướng dẫn duyệt lại.

### Tham gia bài học

1. Mở bài từ LMS (không phải đăng nhập lại), từ link hoặc từ không gian người học.
2. Đọc tình huống, xem video hoặc slide, rồi chọn cách xử lý.
3. Nhận kết quả của lựa chọn và đi tiếp.
4. Quay lại điểm đã chọn để thử hướng khác. Nếu dừng giữa chừng, lần sau học tiếp đúng chỗ đó.
5. Ôn phần còn yếu bằng bài ôn hoặc game.

### Dẫn buổi học trực tiếp

1. Mở bài đã soạn ở chế độ buổi học trực tiếp. Màn hình người học đi theo nhịp của người hướng dẫn.
2. Cả lớp trả lời, bình chọn hoặc bỏ phiếu chọn nhánh tiếp theo của tình huống.
3. Xem câu trả lời ngay trong buổi, hiện hoặc ẩn tên người trả lời.
4. Sau buổi học, người học có thể tự học lại chính bài đó.

### Đánh giá và cải thiện nội dung

1. Xem báo cáo về lựa chọn hay sai, câu hỏi gây nhầm và đoạn video hay bị bỏ dở.
2. Mở nội dung đó trong Editor để sửa.
3. Xuất bản lại và so sánh kết quả trước, sau khi sửa.

## 5. Các nhóm chức năng

Sản phẩm có 15 nhóm chức năng, chia thành bốn mảng:

| Mảng | Nhóm chức năng |
| --- | --- |
| **1. Xây dựng nội dung** | [Loại nội dung](#loại-nội-dung), [Chuyển đổi nội dung](#chuyển-đổi-nội-dung), [Editor soạn bài](#editor-soạn-bài), [Khóa học và lộ trình](#khóa-học-và-lộ-trình) |
| **2. Trải nghiệm học tập** | [Học tương tác](#học-tương-tác), [Lớp học trực tiếp](#lớp-học-trực-tiếp), [Game Center](#game-center), [Thực hành với AI](#thực-hành-với-ai), [Trải nghiệm và tiếp cận](#trải-nghiệm-và-tiếp-cận) |
| **3. Cá nhân hóa và tạo động lực** | [Ôn tập cá nhân hóa](#ôn-tập-cá-nhân-hóa), [Tạo động lực](#tạo-động-lực) |
| **4. Quản lý và vận hành** | [Kết nối LMS](#kết-nối-lms), [Báo cáo](#báo-cáo), [Quản trị](#quản-trị), [Thương mại (tùy chọn)](#thương-mại-tùy-chọn) |

Trong các bảng dưới đây, tính năng **in đậm** là tính năng ưu tiên làm trước, giống trên sơ đồ.

### Mảng 1. Xây dựng nội dung

#### Loại nội dung

Những gì có thể đưa vào hệ thống để học.

| Tính năng | Mô tả |
| --- | --- |
| Mọi lĩnh vực | Không cố định môn học, cấp học hay ngành nghề |
| **Mọi định dạng** | Video, audio, slide, văn bản, PDF, hình ảnh, GIF, link web |
| Nội dung từ công cụ khác | Nhận gói SCORM, xAPI, H5P; nhúng trang web và nội dung tương tác bất kỳ |
| Sách và module tương tác | Ebook, chương mục, câu hỏi xen giữa nội dung |
| Tham quan ảo và ảnh 360 | Di chuyển giữa các cảnh, điểm bấm mở thông tin, câu hỏi trong cảnh |
| Mô phỏng thao tác phần mềm | Ghi từng bước, vùng bấm đúng/sai, bước đăng nhập giả lập. Ba chế độ: xem mẫu, tập có hướng dẫn, kiểm tra |
| Loại nội dung tự định nghĩa | Quản trị viên tạo loại mới: trường dữ liệu, cách hiển thị, cách tính hoàn thành |

*SCORM, xAPI và H5P là các chuẩn đóng gói bài học và trao đổi kết quả học giữa các hệ thống.*

#### Chuyển đổi nội dung

Biến nội dung có sẵn thành nguyên liệu để soạn bài.

| Tính năng | Mô tả | AI hỗ trợ |
| --- | --- | --- |
| **Chuẩn hóa câu hỏi** | Định dạng chung, báo câu trùng, báo câu thiếu đáp án; nhập hàng loạt từ CSV, xem trước lỗi trước khi lưu | |
| Gắn thẻ | Chủ đề, kỹ năng, độ khó, loại kiến thức | Gợi ý thẻ, người soạn xác nhận |
| Tách nội dung thành khối | Chia video, slide, tài liệu thành đoạn nhỏ để gắn tương tác | Tách đoạn theo chủ đề, tóm tắt từng đoạn |
| Lời thoại và phụ đề | Tạo transcript (bản ghi lời thoại), xuất/nhập VTT, SRT | Chuyển lời nói thành văn bản |
| Dịch nội dung | Nhiều phiên bản ngôn ngữ cho cùng một bài | Dịch bài, người soạn duyệt lại |
| Chuyển nội dung tĩnh thành tương tác | Từ slide, tài liệu, video sang bài tương tác bản nháp | Sinh khóa học nháp từ tài liệu gốc |

#### Editor soạn bài

Nơi người soạn tạo, chỉnh sửa và xuất bản bài học.

**Các trình soạn bài**

| Tính năng | Người soạn thực hiện | AI hỗ trợ |
| --- | --- | --- |
| **Tạo bài từ mẫu** | Chọn câu hỏi, chọn kiểu bài, xem trước; dùng mẫu của hệ thống, mẫu riêng của tổ chức hoặc nhân bản bài có sẵn | Gợi ý kiểu bài phù hợp với nội dung |
| **Editor tình huống rẽ nhánh** | Kéo thả sơ đồ nhánh, nhập kết quả cho từng lựa chọn, nối sang màn tiếp theo; chọn nhân vật, bối cảnh, lồng tiếng; đặt thanh đo mức thành công, điểm theo từng kết thúc | Sinh tình huống, sinh lựa chọn, sinh kết quả cho từng lựa chọn |
| **Editor video tương tác** | Đặt mốc dừng, gắn lựa chọn, chọn đoạn phát tiếp; thêm nút, hotspot (điểm bấm), hình, chữ, nét vẽ, clip; chia chương, chặn tua, đặt câu hỏi chấm điểm giữa video | Gợi ý mốc dừng và câu hỏi từ lời thoại |
| Editor slide tương tác | Gắn nút chọn lên slide, nối sang slide khác; dùng lớp nội dung ẩn/hiện, trạng thái đối tượng, slide phủ | Gợi ý điểm tương tác theo nội dung slide |
| **Editor quiz và game** | Soạn câu hỏi, chọn bộ câu hỏi, chọn kiểu chơi; lấy ngẫu nhiên từ ngân hàng câu hỏi theo mục tiêu, chấm điểm từng phần, thêm gợi ý | Sinh câu hỏi, đáp án nhiễu, giải thích từng đáp án |

**Công cụ dùng chung khi soạn bài**

| Tính năng | Mô tả | AI hỗ trợ |
| --- | --- | --- |
| **Khối tương tác có sẵn** | Bấm để hiện, accordion, tab, carousel, thẻ lật, hotspot, thanh trượt, dòng thời gian, so sánh ảnh | |
| Trigger và biến | Đặt luật "Khi… thì… nếu…", lưu biến, hiển thị nội dung theo biến, không cần code | Viết luật từ mô tả bằng lời |
| Timeline và hiệu ứng | Canh thời điểm xuất hiện, khớp với lời đọc, hiệu ứng chuyển động | |
| Giọng đọc và avatar | Thu âm trực tiếp, thuyết minh từng phần | Giọng đọc, avatar thuyết trình, video/audio từ kịch bản |
| Giao diện và thương hiệu | Bộ màu, font, logo, đầu/chân trang dùng chung, xem trước theo thiết bị | |
| Thư viện tài nguyên | Ảnh, icon, nhân vật, video, audio dùng chung; tìm theo thẻ | |

**Làm việc nhóm và xuất bản**

| Tính năng | Mô tả | AI hỗ trợ |
| --- | --- | --- |
| Cộng tác soạn bài | Nhiều người cùng làm, góp ý trên bài, gửi link duyệt | |
| Phiên bản và khôi phục | Lịch sử chỉnh sửa, khôi phục bài đã xóa | |
| **Duyệt và xuất bản** | Xem trước, xem thử dưới vai người học, sửa, duyệt nội dung AI, gắn vào bài học gốc | Báo nhánh cụt, báo lựa chọn chưa có kết quả |
| Kênh xuất bản | Trong LMS, link chia sẻ, mã nhúng, mã QR, gói SCORM, PDF tương tác | |

*Đáp án nhiễu là đáp án sai nhưng dễ nhầm với đáp án đúng. Nhánh cụt là lựa chọn chưa nối tới màn nào.*

#### Khóa học và lộ trình

Sắp xếp các bài đã soạn thành khóa học và giao cho người học.

| Tính năng | Mô tả |
| --- | --- |
| Cấu trúc khóa học | Chương, bài, hoạt động; kéo thả sắp xếp, dùng lại bài giữa các khóa |
| Chương trình học | Gộp nhiều khóa, thứ tự bắt buộc hoặc tự chọn |
| Điều kiện mở bài | Học xong bài trước, đạt điểm tối thiểu, theo lịch, nhập mã xác nhận |
| Giao bài | Giao theo người, lớp, nhóm; hạn nộp, số lần làm |
| Chứng nhận | Mẫu chứng nhận, tải PDF, in |
| Kiểu truy cập | Công khai, riêng tư, theo lời mời, theo đơn vị |

### Mảng 2. Trải nghiệm học tập

#### Học tương tác

Người học đưa ra lựa chọn và thấy kết quả ngay trong bài.

| Tính năng | Mô tả |
| --- | --- |
| **Tình huống rẽ nhánh** | Tình huống, các lựa chọn, kết quả riêng cho từng lựa chọn, nhiều kết thúc |
| **Kết quả theo lựa chọn** | Phản hồi riêng, hậu quả, điểm, màn tiếp theo |
| **Video tương tác** | Chọn tại mốc thời gian, mỗi lựa chọn phát một đoạn khác; có chương, phụ đề, transcript, tốc độ phát |
| Slide tương tác | Chọn ngay trên slide, mỗi lựa chọn mở một slide khác; bấm mở lớp thông tin, thẻ lật, hotspot, kéo thả |
| **Quiz trong bài học** | Mỗi đáp án có giải thích riêng, gợi ý xem lại đoạn liên quan. Trả lời sai thì được đưa về đúng đoạn cần học lại, rồi hỏi lại |
| **Dạng câu hỏi** | Trắc nghiệm, đúng/sai, điền từ, dropdown, nối cặp, sắp thứ tự, kéo thả, chọn điểm trên ảnh, trả lời ngắn, viết luận, vẽ, thu âm, nói, thang mức độ |
| Thử lại lựa chọn | Quay lại điểm đã chọn, thử hướng khác, so sánh kết quả |
| **Ghi nhớ trạng thái học** | Học tiếp đúng chỗ dừng, giữ lựa chọn cũ hoặc làm lại từ đầu |
| Ghi chú cá nhân | Ghi chú theo mốc video, theo slide; xuất ra file |
| Cá nhân hóa hiển thị | Gọi tên người học, ví dụ theo ngành nghề, nội dung theo vai trò |

#### Lớp học trực tiếp

Dùng chính bài đã soạn để cả lớp cùng học một lúc.

| Tính năng | Mô tả |
| --- | --- |
| Buổi học đồng bộ | Người dẫn điều khiển nhịp, màn hình người học đi theo |
| Tự học theo nhịp riêng | Cùng một bài, chuyển qua lại giữa học trực tiếp và tự học |
| Tương tác cả lớp | Bình chọn, câu hỏi mở, bảng cộng tác, vẽ trả lời |
| Bỏ phiếu chọn nhánh | Cả lớp bình chọn, kịch bản đi theo phương án nhiều phiếu nhất |
| Kết quả tức thì | Xem câu trả lời ngay trong buổi, hiện hoặc ẩn tên người trả lời |
| Kết nối họp trực tuyến | Microsoft Teams, BigBlueButton và công cụ họp khác |

#### Game Center

Không gian để người học chơi và củng cố kiến thức đã học.

| Tính năng | Mô tả |
| --- | --- |
| Trang chủ game | Game theo khóa đang học, nhiệm vụ hôm nay, streak |
| Kho game | Nhập vai xử lý tình huống, quiz tốc độ, ghép cặp, sắp xếp thứ tự, ô chữ, tìm từ, lật thẻ nhớ, flashcard, đoán hình, săn điểm trên ảnh |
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
| Giải thích lỗi sai | Trả lời dựa trên nội dung gốc của bài |
| Role-play (đóng vai) văn bản | Nhân vật phản ứng theo từng câu trả lời, kịch bản, chấm theo tiêu chí |
| Role-play giọng nói | Hội thoại nói, xem lại lượt tập |
| Trợ lý trong bài | Hỏi đáp dựa trên nội dung đang học, dẫn nguồn đoạn liên quan |
| Chấm bài mở | Bài viết, bài nói; chấm theo tiêu chí, người hướng dẫn duyệt lại |

#### Trải nghiệm và tiếp cận

Để ai cũng học được, trên thiết bị nào cũng được.

| Tính năng | Mô tả |
| --- | --- |
| **Nhiều thiết bị** | Tự co giãn trên điện thoại, máy tính bảng, máy tính |
| Ứng dụng di động | App mang thương hiệu riêng, thông báo, hộp thư |
| Hỗ trợ tiếp cận | Dùng bằng bàn phím, trình đọc màn hình, phụ đề, độ tương phản, đặt ngôn ngữ trợ năng |
| Giao diện đa ngôn ngữ | Chọn ngôn ngữ hiển thị, tách khỏi ngôn ngữ nội dung |
| Không gian người học | Trang riêng: bài đang học, việc cần làm, thành tích |

### Mảng 3. Cá nhân hóa và tạo động lực

#### Ôn tập cá nhân hóa

Chọn nội dung ôn dựa trên mức độ nắm vững của từng người học.

| Tính năng | Mô tả |
| --- | --- |
| Ôn câu sai | Tự gom câu sai, làm lại |
| Ôn ngắt quãng | Lịch ôn tự động, bài ôn hôm nay 3–5 phút, thẻ ghi nhớ tạo từ chính nội dung đã học |
| Kiểm tra đầu vào | Bỏ qua phần đã biết |
| Lộ trình thích ứng | Gợi ý bài tiếp theo, chỉnh độ khó |

#### Tạo động lực

Khuyến khích người học duy trì việc học.

| Tính năng | Mô tả |
| --- | --- |
| Điểm và thành tích | XP (điểm kinh nghiệm), huy hiệu |
| Thói quen | Streak (số ngày học liên tiếp), bảo vệ streak, nhắc học qua thông báo app, email, hộp thư trong app |
| Nhiệm vụ | Mục tiêu ngày/tuần, nhiệm vụ nhóm |
| Tự động hóa giữ chân | Nhắc khi bỏ dở, chúc mừng khi hoàn thành, gợi ý bài kế tiếp. AI viết nội dung nhắc theo từng người |

XP phản ánh **mức độ tham gia**, không phản ánh mức độ hiểu bài. Hai chỉ số này cần tách riêng trong báo cáo.

### Mảng 4. Quản lý và vận hành

#### Kết nối LMS

Nhận dữ liệu từ LMS đang dùng và trả kết quả học tập về. Khách chưa có LMS thì dùng hệ thống độc lập.

| Tính năng | Mô tả |
| --- | --- |
| **Lấy dữ liệu** | Tài khoản, khóa học, video, slide, bài giảng, câu hỏi, đáp án; nhập từ PowerPoint, Google Slides, link YouTube/Vimeo, file CSV |
| **Trả kết quả** | Điểm, trạng thái hoàn thành, theo chuẩn SCORM 1.2/2004, xAPI |
| **Hiển thị trong LMS** | Đăng nhập một lần, nút mở bài, widget (ô nhỏ) hiện XP/streak; mở và giao bài ngay trong Canvas, Moodle, Google Classroom, Teams |
| Chạy độc lập | Dùng như một LMS riêng: tự quản lý tài khoản, khóa học, kết quả |
| Kết nối ứng dụng ngoài | Webhook, API, Zapier, CRM, Google Analytics |
| Đồng bộ danh sách lớp | Nhập người học hàng loạt, đồng bộ nhóm/lớp |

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
| Xuất và gửi báo cáo | CSV, gửi email định kỳ, đẩy sang hệ thống khác |

#### Quản trị

Phân quyền, đặt luật chung và bảo vệ dữ liệu.

| Tính năng | Mô tả |
| --- | --- |
| **Phân quyền** | Theo vai trò, theo lớp, theo đơn vị |
| Nhiều tổ chức | Mỗi khách một không gian riêng: thương hiệu, tên miền, người dùng, nội dung |
| Cấu hình luật | Mức XP, giới hạn XP/ngày, bật/tắt theo khóa |
| **Bảo vệ dữ liệu** | Đồng ý, xóa dữ liệu, nhật ký truy cập |
| Quản lý AI | Hạn mức chi phí, lọc dữ liệu cá nhân, nhật ký |
| Bảng điều khiển | Mức sử dụng, nội dung nổi bật, người học đang hoạt động |
| Thông tin đăng ký tùy chỉnh | Tự thêm trường khi đăng ký: vị trí, đơn vị, mục tiêu học |

#### Thương mại (tùy chọn)

Chỉ cần khi đơn vị muốn bán khóa học ra ngoài.

| Tính năng | Mô tả |
| --- | --- |
| Trang giới thiệu | Dựng website, landing page từ mẫu |
| Bán nội dung | Bán lẻ, gói thuê bao, gói gộp, mã giảm giá, giỏ hàng |
| Thu khách hàng tiềm năng | Form trong video, bài học thử, đẩy sang CRM |

## 6. Lộ trình triển khai

Giai đoạn 1 và 2 gồm đúng 22 tính năng in đậm trên sơ đồ. Sơ đồ chỉ đánh dấu tính năng nào làm trước, còn cách chia giai đoạn dưới đây là đề xuất.

| Giai đoạn | Phạm vi | Tiêu chí hoàn thành |
| --- | --- | --- |
| **1. Kiểm chứng giá trị cốt lõi** | **Soạn:** mọi định dạng, tạo bài từ mẫu, Editor tình huống rẽ nhánh, duyệt và xuất bản<br>**Học:** tình huống rẽ nhánh, kết quả theo lựa chọn, ghi nhớ trạng thái học, nhiều thiết bị<br>**Vận hành:** ghi nhận hoạt động, phân quyền, bảo vệ dữ liệu | Người soạn tự tạo và xuất bản được một bài từ nội dung của mình. Người học hoàn thành bài và hệ thống ghi lại từng lựa chọn |
| **2. Dùng với khóa học thật** | **Soạn:** chuẩn hóa câu hỏi, Editor video tương tác, Editor quiz và game, khối tương tác có sẵn<br>**Học:** video tương tác, quiz trong bài học, dạng câu hỏi<br>**Vận hành:** lấy dữ liệu, trả kết quả, hiển thị trong LMS, báo cáo học viên | Nhập được nội dung từ LMS, xuất bản bài tương tác và đồng bộ kết quả về LMS |
| **3. Duy trì việc học** | Khóa học và lộ trình, Game Center, Tạo động lực, Ôn tập cá nhân hóa, cấu hình luật, quản lý AI; phần còn lại của Chuyển đổi nội dung, Editor soạn bài, Học tương tác và Báo cáo | Đo được tỷ lệ người học tự nguyện quay lại ôn trong 7 ngày |
| **4. Mở rộng** | Thực hành với AI, Lớp học trực tiếp, giải đấu, lộ trình thích ứng; phần còn lại của Loại nội dung, Kết nối LMS, Quản trị, Trải nghiệm và tiếp cận; Thương mại nếu cần | Người học hoàn thành phiên thực hành với AI và nhận đánh giá theo tiêu chí xác định. Người hướng dẫn tổ chức được một buổi học trực tiếp bằng bài đã soạn |

"Mọi lĩnh vực" là nguyên tắc chung, áp dụng ngay từ giai đoạn 1.

## 7. Chỉ số đánh giá hiệu quả

| Mục tiêu | Chỉ số | Cách đo |
| --- | --- | --- |
| Giảm thời gian soạn bài | Thời gian từ lúc chọn tài liệu đến lúc xuất bản | So với cách làm hiện tại của người soạn |
| AI hỗ trợ hiệu quả | Tỷ lệ nội dung AI được giữ lại sau khi duyệt | So bản nháp với bản xuất bản |
| Tăng thực hành | Tỷ lệ hoàn thành bài, số lần thử lại lựa chọn | Dữ liệu ghi nhận hoạt động |
| Cải thiện kiến thức yếu | Tỷ lệ làm đúng khi gặp lại câu từng sai, điểm kiểm tra trước và sau | So trên cùng người học, cùng phần kiến thức |
| Cải thiện nội dung | Tỷ lệ chọn sai trước và sau khi người soạn sửa | So hai phiên bản của cùng nội dung |
| Duy trì việc học | Tỷ lệ tự nguyện quay lại ôn trong 7 ngày | Chỉ tính lượt không bắt buộc |

Chưa đặt con số mục tiêu. Giai đoạn 1 dùng để đo mức ban đầu, sau đó mới đặt mục tiêu cho từng chỉ số.
