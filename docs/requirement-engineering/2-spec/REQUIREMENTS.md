# Yêu cầu

## 1. Vấn đề và giá trị

| Ai | Đang vướng gì | Xưởng giúp gì | Đo bằng |
|---|---|---|---|
| Người học: nhân viên mới hoặc thực tập sinh | Video đào tạo dài, nhiều khi bằng tiếng nước ngoài | Bài ngắn tiếng Việt, đúng vai trò | Tỉ lệ làm đúng tình huống sau khi học |
| Senior | Phải giảng lại những điều đã có trong video | Chỉ cần duyệt, không phải soạn | Phút người soạn và người duyệt bỏ ra cho một bài |
| Quản lý | Không biết bài đào tạo có đúng và có ích không | Nội dung có nguồn, có người duyệt | Tỉ lệ nội dung có nguồn |

Đối tượng người học **đã chốt**. Các vấn đề trên vẫn là **giả định**: nhóm không phỏng vấn được người dùng, nên chúng chỉ được kiểm khi có người thử ở mốc 5 (xem [PLANNING](../../planning/PLANNING.md)). Nghiên cứu WorkSim dẫn ([01-problem](../../../WorkSim_docs/research/worksim/01-problem.md)) nói về khó khăn giao tiếp và làm quen môi trường của người mới, **không** nói về video đào tạo.

### Hai luồng bài học

Cả hai dùng **chung một xưởng**, chỉ khác ai bắt đầu và có người duyệt trước hay không.

| | Bài được giao | Bài tự hỏi |
|---|---|---|
| Ai bắt đầu | Người soạn chuẩn bị sẵn, Đức (Mentor trong WorkSim) giao | Người học hỏi Đức |
| Nguồn | 1–3 video YouTube (hoặc file) người soạn chọn | Tìm trong kho trước; chưa có mới tự tìm 1–3 video YouTube |
| Người duyệt | Duyệt **trước** khi dùng | Dùng ngay khi máy tự kiểm đạt, gắn nhãn "AI tạo, chưa duyệt"; duyệt sau |
| Dùng ở đâu | Practice của WorkSim | Practice của WorkSim |
| Được Đức chủ động giao | Có | Chỉ sau khi được duyệt |

Người học **không** tải video lên và không phải chọn video. Cả hai luồng có câu hỏi, đáp án, giải thích như nhau.

**Phạm vi hiện tại:** một phòng IT, một vai Backend Intern, khớp với WorkSim v0.3. Dữ liệu vẫn có cột phòng ban và vai trò để thêm phòng khác sau này.

**Không làm:** cắt ghép lại hình của video gốc; quản lý người học; phát bài; dịch nguyên văn cả video; soạn và chấm task, tình huống của kỳ thực tập (thuộc WorkSim).

## 2. Yêu cầu chức năng

Ưu tiên: **Must** (bản đầu phải có), **Should** (làm ngay sau), **Could** (nếu dư thời gian).
F1–F6 ứng với các nhánh 2–7 của [mind map](../../mindmap/xuong-tao-bai-hoc.png); F7 là luồng bài tự hỏi.

### F1. Nguồn bài học

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-01 | Nhận file video MP4 (video nội bộ, hoặc khi không có trên YouTube) | Must | Từ chối file rỗng, sai định dạng, vượt dung lượng; nêu đúng lý do; không giữ file dở |
| FR-02 | Ghi nguồn và quyền sử dụng của từng video | Must | Bắt buộc trước khi xử lý. Quyền là một trong: nội bộ, được cho phép, CC BY, hoặc link công khai (xem BR-01) |
| FR-03 | Cho chọn phòng ban, vai trò, thời lượng | Must | Hiện chỉ có `it` và `backend`. Thời lượng 3, 4 hoặc 5 phút, mặc định 4 |
| FR-04 | Nhận phụ đề SRT hoặc VTT có sẵn | Should | Dùng thay cho nhận dạng giọng nói |
| FR-05 | Đọc video YouTube công khai qua link | Must | Nguồn chính của cả hai luồng, theo yêu cầu của mentor. Đọc qua dịch vụ AI nhận link, **không tải và không lưu file video**. Cách đọc phải đạt ngưỡng thử ở mốc 2 |
| FR-31 | Nhận 1–3 video cho một bài | Should | Một video đủ ý thì chỉ dùng một. Dữ liệu và `lesson.json` hỗ trợ nhiều nguồn ngay từ đầu; bản đầu chạy với một |
| FR-34 | Gắn kỹ năng và câu hỏi bài trả lời được | Must | Ít nhất một kỹ năng trong [danh sách chung](../../integration/INTEGRATION_GUIDE.md#6-kỹ-năng-và-bài-học-cần-có); máy đề xuất, người soạn sửa được |
| FR-27 | Cho xóa video gốc và dữ liệu tạm | Should | Không xóa khi có bài đang xử lý hoặc chờ duyệt; bài và gói đã có vẫn giữ |

### F2. Hiểu nội dung

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-06 | Chuyển lời nói thành chữ bằng ngôn ngữ gốc | Must | Mỗi đoạn có mốc đầu, mốc cuối; người soạn xem được. Tiếng Anh trước |
| FR-07 | Chia chương và rút ý chính | Must | Mỗi ý có câu gốc lấy nguyên từ lời thoại và mốc giây |
| FR-08 | Hiện tiến độ và chạy lại từ bước lỗi | Must | Không làm lại các bước đã xong |
| FR-09 | Lấy hình slide, sơ đồ, code khi màn hình đổi | Should | Dùng làm ngữ cảnh rút ý, không đưa vào video mới |

### F3. Thiết kế bài học

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-10 | Đề xuất 3–5 mục tiêu | Must | Bắt đầu bằng động từ quan sát được; người soạn sửa được |
| FR-11 | Chọn ý theo mục tiêu | Must | Gộp ý trùng, kể cả giữa các video; đánh dấu ý trái nhau (BR-10); tổng thời lượng ước tính vừa mức đã chọn |
| FR-12 | Viết kịch bản tiếng Việt theo cảnh | Must | Cảnh nội dung phải có nguồn; cảnh chuyển tiếp thì không, và không được chứa kiến thức |
| FR-13 | Áp dụng bảng thuật ngữ theo phòng ban | Should | Mỗi từ: giữ nguyên hay dịch, cách đọc |

### F4. Sinh nội dung

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-14 | Dựng video MP4 mới | Must | Hình theo mẫu cảnh, giọng đọc và phụ đề tiếng Việt |
| FR-15 | Sinh câu hỏi trắc nghiệm | Must | Một đáp án đúng, có giải thích, gắn một mục tiêu và một cảnh để xem lại; người soạn thêm, sửa, xóa được |
| FR-16 | Sinh tài liệu một trang | Must | Tóm tắt, thuật ngữ, nguồn |
| FR-17 | Đặt câu hỏi giữa video | Should | Ít nhất một câu, nằm ở ranh giới giữa hai cảnh |
| FR-18 | ~~Sinh tình huống thực hành~~ | Cắt | WorkSim đã có bộ máy kịch bản, task và cách chấm riêng; xưởng không làm trùng |

### F5. Kiểm chất lượng

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-19 | Đánh dấu nội dung thiếu nguồn hoặc không khớp nguồn | Must | Thiếu nguồn: không gửi duyệt được. Không khớp: người duyệt phải xác nhận từng mục |
| FR-20 | Cho người duyệt đối chiếu, duyệt hoặc trả lại | Must | Trả lại phải có ghi chú; ghi chú gắn được vào từng mục |
| FR-21 | Sinh lại riêng một cảnh hoặc một câu hỏi | Should | Không đụng tới phần khác |
| FR-22 | Báo số đo chất lượng của bài | Should | Số mục thiếu nguồn, không khớp; tỉ lệ ý quan trọng được giữ |
| FR-26 | Gửi bài đi duyệt | Must | Khóa sửa trong lúc duyệt; video phải khớp kịch bản mới nhất |

### F6. Giao bài

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-23 | Đóng gói bài | Must | `lesson.json`, video, phụ đề, tài liệu. Chỉ đóng gói bài đã duyệt, hoặc bài tự hỏi đã qua tự kiểm |
| FR-24 | Đánh số phiên bản gói | Must | Gói đã phát hành không bao giờ bị sửa |
| FR-25 | Cho tìm bài đã duyệt theo phòng ban, vai trò, kỹ năng | Should | Chỉ trả phiên bản mới nhất, không trả bài bị ẩn. Đức dùng để chọn bài giao |

### F7. Bài tự hỏi

| ID | Hệ thống phải | Ưu tiên | Quy tắc |
|---|---|---|---|
| FR-28 | Tìm trong kho bài trả lời được câu hỏi | Should | So với câu hỏi, không chỉ so chủ đề. Trả một trong ba: đủ, một phần, không có. Ưu tiên bài đã duyệt |
| FR-29 | Có agent tự tìm và chọn 1–3 video YouTube | Must | Chỉ chạy khi kho không trả lời đủ. Agent tự đổi từ khóa, đọc video, quyết định dừng, trong [giới hạn cố định](../../technical/AI_PIPELINE_DESIGN.md#6-agent-tìm-nguồn). Không có video đạt thì báo, không cố sinh bài |
| FR-30 | Sinh bài theo yêu cầu, chạy nền | Should | Trả mã yêu cầu ngay; cho xem trạng thái. Nếu kho đã có một phần thì chỉ sinh phần còn thiếu |
| FR-32 | Lưu bài tự hỏi vào kho | Should | Chỉ lưu khi máy tự kiểm đạt. Hai người hỏi cùng một điều thì dùng chung một lần sinh |
| FR-33 | Nhận báo sai và cho ẩn bài | Should | Người học báo "chưa đúng ý" hoặc "nội dung sai"; người duyệt ẩn được bài ở mọi trạng thái đã có gói |

## 3. Yêu cầu phi chức năng

| ID | Yêu cầu | Cách kiểm |
|---|---|---|
| NFR-01 | Xử lý video gốc 30 phút trong ≤ `TBD` phút | Đo trên 5 video mẫu, ghi rõ máy |
| NFR-02 | Chi phí mô hình cho mỗi bài ≤ `TBD` | Ghi chi phí từng bước |
| NFR-03 | 100% cảnh nội dung, câu hỏi, mục tài liệu trong gói có nguồn | Kiểm tự động lúc đóng gói |
| NFR-04 | Tỉ lệ ý quan trọng được giữ ≥ `TBD` và hơn cách dùng một prompt | [TEST_PLAN mục 4](../../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung) |
| NFR-05 | Lỗi ở một bước không làm mất kết quả các bước trước | Test ngắt giữa chừng |
| NFR-06 | Khóa API chỉ nằm trong biến môi trường, không ghi vào log | Review, quét secret |
| NFR-07 | Lời thoại và phụ đề là dữ liệu, không phải lệnh cho mô hình | Test với lời thoại chứa câu lệnh giả |
| NFR-08 | Dùng được bằng bàn phím; chữ và nền đạt tương phản WCAG AA | Kiểm bằng công cụ và bằng tay |
| NFR-09 | Xóa được video gốc và dữ liệu tạm; thời gian giữ `TBD` | FR-27; theo Q2, Q8 trong PLANNING |
| NFR-10 | Tìm trong kho trả kết quả trong hạn 30 giây mỗi lượt AI của WorkSim | Đo thời gian FR-28 với kho `TBD` bài |
| NFR-11 | Không gửi thông tin người học hay nội dung task ra YouTube; không lưu người hỏi là ai | Test từ khóa tìm kiếm và bảng `lesson_requests` |

## 4. Quy tắc nghiệp vụ

| ID | Quy tắc |
|---|---|
| BR-01 | Không có quyền sử dụng thì không xử lý. Quyền "link công khai" chỉ dành cho video YouTube công khai: đọc qua link, không tải, không lưu file, luôn ghi tên và link video gốc trong bài. Phạm vi hiện tại là học tập và demo; dùng ngoài phạm vi đó phải hỏi lại (Q2) |
| BR-02 | Bài được giao không phát hành khi chưa được người duyệt. Bài tự hỏi được dùng khi máy tự kiểm đạt, gói ghi rõ `unreviewed` |
| BR-03 | Không gửi duyệt khi còn nội dung thiếu nguồn, còn ý trái nhau chưa chọn, hoặc video cũ hơn kịch bản |
| BR-04 | Sửa bài đã phát hành thì bài quay về bản nháp; gói cũ vẫn dùng được |
| BR-05 | Chạy lại một bước không được âm thầm ghi đè phần người đã sửa |
| BR-06 | Câu gốc phải trích nguyên văn, không được diễn giải, và ghi rõ lấy từ video nào |
| BR-07 | Bài `unreviewed` luôn có nhãn "AI tạo, chưa duyệt", kèm link và mốc giây của nguồn; không được Đức chủ động giao |
| BR-08 | Bài tự hỏi còn mục thiếu nguồn hoặc không khớp nguồn sau 2 lần sinh lại thì `failed`, không vào kho |
| BR-09 | Kết quả câu hỏi trong bài học chỉ để luyện tập, không dùng xét đạt hay trượt kỳ thực tập (theo BR-23, BR-24 của WorkSim) |
| BR-10 | Hai nguồn nói trái nhau: bài được giao thì người soạn phải chọn trước khi gửi duyệt; bài tự hỏi thì nêu cả hai ý kèm nguồn |
| BR-11 | Bài học không giải hộ task đang mở. Yêu cầu sinh bài chỉ nhận chủ đề và mô tả đã lọc, không nhận code hay nội dung ticket |
| BR-12 | Bài học không lấy chính sách hủy phòng (đáp án các task WorkSim) hoặc phí giao hàng (bài đo của WorkSim) làm ví dụ |

`WorkSim_docs/` cũng dùng các mã FR, BR, UC, NFR nhưng **khác nghĩa**. Khi nhắc tới bên đó phải ghi rõ "của WorkSim".
