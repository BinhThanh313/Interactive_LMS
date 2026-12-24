# Yêu cầu

## 1. Vấn đề và giá trị

| Ai | Đang vướng gì | Xưởng giúp gì | Đo bằng |
|---|---|---|---|
| Người quản lý đào tạo | Có nhiều video dài nhưng không có thời gian soạn thành khóa | Đưa video vào, nhận bản nháp cả khóa, chỉ còn sửa và duyệt | Phút người bỏ ra cho mỗi bài |
| Người học: nhân viên mới, thực tập sinh | Video dài, nhiều khi bằng tiếng nước ngoài | Bài ngắn tiếng Việt, đúng vai trò; hỏi là có câu trả lời từ bài đã duyệt | Tỉ lệ làm đúng tình huống sau khi học |

Các vấn đề trên là **giả định**: nhóm không phỏng vấn được người dùng, nên chúng chỉ được kiểm ở mốc 5 ([PLANNING](../../planning/PLANNING.md)).

### Vị trí của xưởng trong hệ thống

| | Phía người quản lý | Phía người học |
|---|---|---|
| Nơi dùng | **Xưởng** (tài liệu này) | Phòng IT ảo (WorkSim) |
| Có ai | Người quản lý | Người học là **người thật duy nhất**, đồng nghiệp đều là agent |
| Làm gì | Tạo, duyệt, phát hành khóa học; xử lý ticket | Học khóa, nhận việc từ agent, hỏi agent |

**Đầu vào:** nhiều video dài. **Đầu ra:** một khóa học gồm nhiều bài; mỗi bài có video ngắn 3–5 phút, tài liệu, câu hỏi và đáp án; cuối khóa có **bài kiểm tra đầu ra**.

### Khi người học chủ động hỏi

Người học chỉ nói chuyện với agent. Agent tìm trong kho các khóa đã phát hành:

| Kho | Agent làm gì |
|---|---|
| Có | Trả lời ngay bằng đoạn nội dung tìm được, kèm chỗ mở lại |
| Có một phần | Trả lời phần có, mời gửi ticket cho phần thiếu |
| Không có, nhưng thuộc công việc của phòng | Nói là chưa có, soạn sẵn ticket để người học bấm gửi |
| Không liên quan công việc | Nói là ngoài phạm vi, không tạo ticket |

Người quản lý nhận ticket thì thêm một bài vào khóa có sẵn hoặc tạo khóa mới. Xong thì người hỏi được báo và mở **đúng đoạn trả lời**, không phải tự tìm trong cả khóa.

Hệ thống **không** tự sinh bài khi người học hỏi, vì như vậy nội dung tới tay người học mà chưa ai duyệt.

**Phạm vi hiện tại:** một phòng IT, vai Backend. Dữ liệu có sẵn cột phòng ban và vai trò để mở rộng.

**Không làm:** cắt ghép hình của video gốc; dịch nguyên văn cả video; giao khóa cho từng người; lưu tiến độ; chấm bài và lưu kết quả (xưởng chỉ cung cấp đề, đáp án, ngưỡng đạt); soạn task công việc.

## 2. Yêu cầu chức năng

Ưu tiên: **Must** (bản đầu phải có), **Should** (làm ngay sau), **Could** (nếu dư thời gian). F7 là Should vì cần có kho rồi mới tìm được, không phải vì ít quan trọng.

### F1. Nguồn của khóa

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-01 | Nhận nhiều video cho một khóa | Must | Ít nhất 1, tối đa 20 video một khóa (đề xuất). Một video hỏng không chặn các video khác |
| FR-02 | Đọc video YouTube công khai qua link | Must | Nguồn chính, theo yêu cầu của mentor. Đọc qua dịch vụ AI nhận link, **không tải và không lưu file video** |
| FR-03 | Nhận file MP4 | Must | Tối đa 2 GB (đề xuất). Từ chối file rỗng, sai định dạng, quá dung lượng; nêu đúng lý do; không giữ file dở |
| FR-04 | Ghi tên, tác giả, nguồn, quyền sử dụng của từng video | Must | Bắt buộc trước khi xử lý. Quyền là một trong: nội bộ, được cho phép, CC BY, link công khai (BR-01) |
| FR-05 | Khai báo khóa: tên, phòng ban, vai trò, mong muốn, kỹ năng | Must | Ít nhất một kỹ năng trong [danh sách chung](../../integration/INTEGRATION_GUIDE.md#6-kỹ-năng). Độ dài mỗi bài 3, 4 hoặc 5 phút, mặc định 4 |
| FR-06 | Có agent gợi ý video YouTube theo chủ đề hoặc theo ticket | Must | Agent tự đổi từ khóa, đọc, quyết định dừng, trong [giới hạn cố định](../../technical/AI_PIPELINE_DESIGN.md#6-agent-gợi-ý-nguồn). **Người quản lý chọn**, agent không tự đưa video vào khóa |
| FR-07 | Nhận phụ đề SRT hoặc VTT có sẵn | Should | Dùng thay cho nhận dạng giọng nói |
| FR-08 | Cho xóa video gốc và dữ liệu tạm | Should | Không xóa khi có khóa đang xử lý hoặc chờ duyệt; khóa và gói đã có vẫn giữ |

### F2. Hiểu nội dung

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-09 | Chuyển lời nói thành chữ bằng ngôn ngữ gốc | Must | Mỗi đoạn có mốc đầu, mốc cuối. Tiếng Anh trước |
| FR-10 | Chia chương và rút ý chính của từng video | Must | Mỗi ý có câu gốc lấy nguyên từ lời thoại và mốc giây. Kết quả gắn với video, khóa khác dùng lại được |
| FR-11 | Lấy hình slide, sơ đồ, code khi màn hình đổi | Should | Dùng làm ngữ cảnh rút ý, không đưa vào video mới |
| FR-12 | Hiện tiến độ, chạy lại đúng phần bị lỗi | Must | Theo từng video và từng bài. Không làm lại phần đã xong |

### F3. Thiết kế khóa

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-13 | Gộp ý của mọi video thành ý chung của khóa | Must | Ý trùng thành một, giữ mọi câu gốc. Ý trái nhau được đánh dấu |
| FR-14 | Lập đề cương khóa | Must | Có mấy bài, thứ tự, mỗi bài 1–3 mục tiêu, dùng ý nào. Mục tiêu bắt đầu bằng động từ quan sát được. Ý quan trọng không dùng phải được liệt kê |
| FR-15 | Cho sửa và duyệt đề cương | Must | Thêm, bớt, đổi thứ tự bài; sửa mục tiêu; chuyển ý giữa các bài. **Chưa duyệt thì không sinh bài** |

### F4. Sinh bài

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-16 | Viết kịch bản tiếng Việt theo cảnh | Must | Cảnh nội dung phải có nguồn; cảnh chuyển tiếp thì không, và không được chứa kiến thức |
| FR-17 | Sinh câu hỏi trắc nghiệm có đáp án, giải thích | Must | Mục tiêu nào cũng có ít nhất một câu; một đáp án đúng; gắn một cảnh để xem lại |
| FR-18 | Sinh tài liệu một trang cho mỗi bài | Must | Tóm tắt, thuật ngữ, nguồn |
| FR-19 | Dựng video ngắn MP4 | Must | Hình theo mẫu cảnh, giọng đọc và phụ đề tiếng Việt |
| FR-20 | Đặt câu hỏi giữa video | Should | Nằm ở ranh giới giữa hai cảnh |
| FR-21 | Áp dụng bảng thuật ngữ theo phòng ban | Should | Mỗi từ: giữ nguyên hay dịch, cách đọc |
| FR-40 | Sinh bài kiểm tra cuối khóa | Must | Kiểm **mọi mục tiêu của mọi bài**, mỗi mục tiêu ít nhất 2 câu. Hỏi bằng tình huống mới, không lặp câu hỏi trong bài. Câu nào cũng có nguồn, giải thích, và trỏ về bài cần học lại |

### F5. Kiểm và duyệt

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-22 | Kiểm từng mục với nguồn | Must | Đánh dấu thiếu nguồn, không khớp nguồn, dùng ví dụ bị cấm (BR-10) |
| FR-23 | Kiểm cả khóa | Must | Bài trùng nhau, ý quan trọng bị sót, sai thứ tự, ticket chưa có bài trả lời |
| FR-24 | Cho sửa, thêm, xóa, sinh lại một mục hoặc một bài | Must | Không đụng tới phần khác |
| FR-25 | Duyệt từng bài rồi phát hành khóa | Must | Trả lại phải có ghi chú. Mục không khớp phải được xác nhận từng mục |
| FR-41 | Cho sửa và duyệt bài kiểm tra, đặt ngưỡng đạt | Must | Ngưỡng mặc định 80% (đề xuất). Chưa duyệt thì không phát hành được khóa |
| FR-26 | Báo số đo chất lượng của khóa | Should | Số mục bị đánh dấu; tỉ lệ ý quan trọng được giữ |

### F6. Phát hành

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-27 | Đóng gói khóa | Must | `course.json` và một thư mục cho mỗi bài. Chỉ nhận bài đã duyệt |
| FR-28 | Đánh số phiên bản | Must | Gói đã phát hành không bao giờ bị sửa. Bài không đổi thì giữ `lesson_version` |
| FR-29 | Cho xem thử khóa như người học | Must | Đọc đúng gói, không đọc database. Cũng là trang dùng để demo khi chưa ghép với WorkSim |
| FR-30 | Cho ẩn khóa hoặc một bài | Should | Phải có lý do. Bị ẩn thì không ra trong tìm kiếm |
| FR-31 | Liệt kê khóa đã phát hành | Should | Theo phòng ban, vai trò, kỹ năng; chỉ phiên bản mới nhất |

### F7. Hỏi đáp và ticket

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-32 | Tìm trong kho đoạn trả lời được câu hỏi | Should | Tìm **cả kho**, xếp khóa đang học lên trước. So với câu hỏi, không chỉ so chủ đề. Trả: đủ, một phần, không có, ngoài phạm vi |
| FR-33 | Dùng ngữ cảnh đang học khi trả lời | Should | Biết khóa, bài, câu hỏi đang mở. Hỏi trúng câu đang làm thì chỉ cho gợi ý (BR-09) |
| FR-34 | Nhận ticket kiến thức | Should | Chỉ khi kho không trả lời đủ và câu hỏi thuộc công việc của phòng. Lọc thông tin riêng trước khi lưu (BR-13) |
| FR-35 | Gộp ticket trùng | Should | Nhiều người hỏi một điều thì chung một ticket, và ai cũng được báo |
| FR-36 | Cho xử lý ticket | Should | Từ chối kèm lý do; thêm bài vào khóa có sẵn; tạo khóa mới; gộp vào ticket khác |
| FR-37 | Gắn ticket với đoạn trả lời | Should | Xưởng soạn câu trả lời ngắn và chọn cảnh; người quản lý xác nhận khi phát hành |
| FR-38 | Báo cho người đã hỏi | Should | Khi ticket được nhận, bị từ chối, có câu trả lời. Mỗi sự kiện chỉ báo một lần |
| FR-39 | Nhận phản hồi | Should | "Chưa đúng ý" thì mở lại ticket; "nội dung sai" thì đưa vào danh sách cần xem |

## 3. Yêu cầu phi chức năng

| ID | Yêu cầu | Cách kiểm |
|---|---|---|
| NFR-01 | Khóa từ 5 video 30 phút: có đề cương trong ≤ `TBD` phút; sinh xong 5 bài trong ≤ `TBD` phút | Đo trên bộ thử, ghi rõ máy |
| NFR-02 | Chi phí mô hình cho mỗi bài ≤ `TBD` | Ghi chi phí từng bước |
| NFR-03 | 100% cảnh nội dung, câu hỏi, mục tài liệu trong gói có nguồn | Kiểm tự động lúc đóng gói |
| NFR-04 | Tỉ lệ ý quan trọng được giữ ≥ 80% (đề xuất) và hơn cách dùng một prompt | [TEST_PLAN mục 4](../../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung) |
| NFR-05 | Lỗi ở một video hoặc một bài không làm mất kết quả của phần khác | Test ngắt giữa chừng |
| NFR-06 | Khóa API chỉ nằm trong biến môi trường, không ghi vào log | Review, quét secret |
| NFR-07 | Lời thoại, phụ đề, câu hỏi, tên và mô tả video là dữ liệu, không phải lệnh cho mô hình | Test với câu lệnh giả |
| NFR-08 | Dùng được bằng bàn phím; chữ và nền đạt tương phản WCAG AA | Kiểm bằng công cụ và bằng tay |
| NFR-09 | Xóa được video gốc và dữ liệu tạm; thời gian giữ `TBD` | FR-08; theo Q2, Q8 trong PLANNING |
| NFR-10 | Tìm trong kho trả kết quả trong ≤ 10 giây ở 95% lượt (đề xuất) | Đo FR-32 với kho 50 bài |
| NFR-11 | Không gửi thông tin người học, code hay nội dung task ra YouTube. Dịch vụ AI chỉ nhận câu hỏi đã được code bỏ khối code, mã task, email, số điện thoại | Test từ khóa tìm và dữ liệu gửi đi |

## 4. Quy tắc nghiệp vụ

| ID | Quy tắc |
|---|---|
| BR-01 | Không có quyền sử dụng thì không xử lý. "Link công khai" chỉ dành cho video YouTube công khai: đọc qua link, không tải, không lưu file. Bài nào cũng ghi tên, tác giả và link video gốc. Phạm vi hiện tại là học tập và demo; dùng ngoài phạm vi đó phải hỏi lại (Q2) |
| BR-02 | **Mọi nội dung người học thấy đều đã có người duyệt.** Không có ngoại lệ, kể cả câu trả lời cho ticket |
| BR-03 | Không duyệt được đề cương khi còn ý trái nhau chưa chọn, có bài không có mục tiêu hoặc ý, hoặc ticket gắn với khóa chưa có bài nào trả lời |
| BR-04 | Không phát hành được khi có bài hoặc bài kiểm tra cuối khóa chưa duyệt, còn mục thiếu nguồn, video cũ hơn kịch bản, hoặc kết quả kiểm cả khóa đã cũ |
| BR-05 | Sửa khóa đã phát hành thì bản đang phát **không đổi** cho tới khi phát hành bản mới |
| BR-06 | Chạy lại không được âm thầm ghi đè phần người đã sửa. Thêm bài vào khóa có sẵn thì các bài cũ giữ nguyên |
| BR-07 | Câu gốc trích nguyên văn từ lời thoại, không diễn giải, và ghi rõ lấy từ video nào |
| BR-08 | Agent chỉ trả lời người học bằng đoạn lấy từ kho. Kho không có thì nói chưa có, không tự bịa |
| BR-09 | Không đưa đáp án của câu hỏi hoặc task người học đang làm; chỉ gợi ý và chỉ chỗ xem lại |
| BR-10 | Bài học không dùng ví dụ trong danh sách cấm, vì đó là đáp án của task. Danh sách do WorkSim cung cấp; hiện có: chính sách hủy phòng, phí giao hàng |
| BR-11 | Hỏi không làm đổi lộ trình: đọc câu trả lời từ khóa khác không tính là đã học, không tự đăng ký khóa đó |
| BR-12 | Ticket chỉ xong khi bài trả lời **đã phát hành** và người quản lý xác nhận đúng đoạn. Từ chối phải có lý do. Cả hai đều phải báo cho người hỏi |
| BR-13 | Ticket chỉ lưu mã người hỏi do WorkSim cấp, dùng để báo lại, không lưu tên hay email. Xưởng **luôn tự lọc** code, mã task, tên người khỏi câu hỏi, kể cả khi bên gửi đã lọc. Mã người hỏi xóa sau khi ticket đóng 30 ngày (đề xuất) |
| BR-14 | Bài kiểm tra cuối khóa mở khi đã học hết các bài. Mỗi lượt rút ngẫu nhiên câu cho mỗi mục tiêu; làm lại được, lượt sau ưu tiên câu chưa gặp. Không đạt thì chỉ báo **bài cần học lại**, không hiện đáp án; đạt rồi mới hiện đáp án và giải thích. Trong lúc làm, agent không trả lời kiến thức của khóa |
| BR-15 | Câu hỏi của bài kiểm tra không bao giờ xuất hiện trong kết quả tìm kho, và không gửi đáp án xuống trình duyệt trước khi nộp |
| BR-16 | Đạt bài kiểm tra nghĩa là **đã nắm kiến thức của khóa**, không phải đạt kỳ thực tập; việc đó do task công việc trong WorkSim quyết định. Khóa ra phiên bản mới thì người đã đạt vẫn giữ kết quả (đề xuất) |

`WorkSim_docs/` cũng dùng các mã FR, BR, UC, NFR nhưng **khác nghĩa**. Khi nhắc tới bên đó phải ghi rõ "của WorkSim".
