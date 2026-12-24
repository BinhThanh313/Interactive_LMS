# Kế hoạch

Chưa có ngày demo nên kế hoạch chia theo **mốc và điều kiện xong**, không ghi ngày. Có ngày rồi thì điền vào cột Hạn.

## 1. Các mốc

| Mốc | Mục tiêu | Xong khi | Hạn |
|---|---|---|---|
| 0 | Chốt tài liệu | Bạn cùng nhóm trả lời 4 câu ở INTEGRATION_GUIDE mục 10; câu nào chưa có trả lời thì làm theo giả định tạm ở mục 4 | `TBD` |
| 1 | Chốt hợp đồng | Bạn cùng nhóm đọc được `lesson.example.json` trong ứng dụng của mình | `TBD` |
| 2 | Có nội dung | Một video tiếng Anh ra kịch bản, câu hỏi, tài liệu có nguồn, bằng dòng lệnh; đã so với cách một prompt | `TBD` |
| 3 | Có video và agent | Video mới 3–5 phút có giọng đọc, đóng thành gói hợp lệ; agent nhận một câu hỏi và tự tìm được nguồn, bằng dòng lệnh | `TBD` |
| 4 | Người khác dùng được | Có giao diện; một người khác tự tạo và duyệt được một bài | `TBD` |
| 5 | Chứng minh có ích | 3–5 người thử, có số đo trước và sau. Đây cũng là lần đầu kiểm vấn đề ở mục 1 của REQUIREMENTS | `TBD` |
| 6 | Bài tự hỏi | Một câu hỏi thật của người học ra được bài: có sẵn trong kho, hoặc mới sinh từ một video | `TBD` |
| 7 | Mở rộng | Ghép 2–3 video cho một bài và các story Should còn lại, xếp lại theo phản hồi ở mốc 5 | `TBD` |

**Hai luồng dùng chung xưởng nên làm lần lượt:** mốc 2–4 là bài được giao, mốc 6 là bài tự hỏi nối với WorkSim. Riêng agent tìm nguồn làm sớm ở mốc 3 vì là yêu cầu của mentor và cần có trong demo. Dữ liệu và `lesson.json` hỗ trợ cả hai ngay từ mốc 1 để không phải sửa lại.

**Demo tối thiểu là hết mốc 3**: một bài được giao chạy trong Practice của WorkSim, hoặc trên trang phát riêng nếu WorkSim chưa kịp (Q10), và agent tìm nguồn chạy cho một câu hỏi. Nếu trễ, cắt giao diện ở mốc 4 trước; đừng cắt kiểm nguồn hoặc mốc 5. Mốc 5 làm được ngay sau mốc 3 vì không cần giao diện.

**Không phỏng vấn người dùng trước khi làm**, vì nhóm không tiếp cận được nhân viên mới. Hệ quả: chưa có bằng chứng người học cần bài học kiểu này, nên thứ tự làm là **0 → 1 → 2 → 3 → 5 → 4 → 6 → 7**: thử với người thật ngay khi có video, trước khi đầu tư giao diện và luồng tự hỏi.

## 2. Việc theo mốc

**Mốc 1**
- [ ] Gửi INTEGRATION_GUIDE cho bạn cùng nhóm, chốt Q5, Q10, Q11
- [ ] Viết bộ kiểm `lesson.json`

**Mốc 2**
- [ ] Thử đọc 3–5 video YouTube qua link, chấm theo TEST_PLAN mục 4. **Làm trước tiên**, vì cả hai luồng phụ thuộc vào kết quả này
- [ ] Chọn đủ 5 video YouTube cho bộ thử; nhờ người chuyên môn liệt kê ý quan trọng
- [ ] Dựng khung LangGraph với hàm giả: 7 nút, ngắt và chạy tiếp được
- [ ] Chạy cách một prompt trước để có mốc so sánh
- [ ] `transcribe` → `extract` → `design` → `script` → `assess` → `verify`, mỗi bước có test
- [ ] Chấm kết quả theo TEST_PLAN mục 4

`assess` cần cảnh để xem lại nên chỉ cần kịch bản, chưa cần video; mốc giây được điền ở mốc 3.

**Mốc 3**
- [ ] So hai cách dựng video và hai giọng đọc trên cùng một cảnh
- [ ] 3 mẫu cảnh đợt 1, bộ hình phòng IT
- [ ] Ghép giọng đọc, phụ đề, mốc giây; đóng gói
- [ ] Agent tìm nguồn với hai công cụ và giới hạn; so với cách tìm một lần
- [ ] Chạy thử trong Practice của WorkSim; chưa có thì làm một trang phát đơn giản đọc `lesson.json`

**Mốc 4**
- [ ] Database, API, hàng đợi (bắt đầu sau khi có kết quả mốc 5)
- [ ] M1 → M3 → M4 → M5 → M6, danh sách M2
- [ ] E18 để Đức tìm bài và giao

**Mốc 6**
- [ ] Tìm trong kho (E25), thử với 5–10 bài trước khi nối YouTube
- [ ] Nối agent vào API, sinh bài chạy nền (E26, E27)
- [ ] Nhãn chưa duyệt, báo sai, ẩn bài, M8
- [ ] Nối với Đức trong Practice

## 3. Rủi ro

| Rủi ro | Dấu hiệu sớm | Cách xử lý |
|---|---|---|
| Người dùng không cần bài học kiểu này | Mốc 5: người thử không làm tốt hơn, hoặc nói không muốn học bài tiếp | Dừng trước mốc 4 và 6, xem lại vấn đề |
| Tác giả hoặc YouTube không cho dùng nội dung như vậy | Muốn dùng ngoài phạm vi học tập và demo | Không tải video; luôn ghi nguồn; ưu tiên CC BY; hỏi lại trước khi mở rộng (Q2) |
| WorkSim chưa có chỗ cho bài học video | Danh mục 47 chức năng không có video hay kho bài học; Practice ở P07 | Chốt Q10 ở mốc 1; nếu chưa kịp thì demo bằng trang phát riêng |
| AI đọc YouTube sai chữ hoặc lệch giây | Kết quả thử ở mốc 2 dưới ngưỡng | Đổi dịch vụ đọc; tạm dùng video có file được phép; báo mentor |
| Bài tự hỏi sai mà người học tin | Bị báo sai nhiều, duyệt thấy lỗi | Nhãn chưa duyệt, tự kiểm nguồn, ẩn bài; không giao bài chưa duyệt |
| Người học chờ bài quá lâu | Thời gian từ lúc hỏi tới lúc có bài | Tìm trong kho trước; chạy nền; chỉ sinh phần còn thiếu |
| Nội dung sai mà không ai biết | `verify` bỏ sót nhiều | Bài được giao bắt buộc có người duyệt; bài tự hỏi có nhãn và nút báo sai; đo tỉ lệ bỏ sót |
| Video đơn điệu, hình không khớp lời | Người xem bỏ giữa chừng | Thêm mẫu cảnh; sửa ví dụ trước khi thêm hiệu ứng |
| Giọng đọc sai từ tiếng Anh | Nghe thử một cảnh | Bảng cách đọc; đổi giọng |
| Hai phần không ghép được | Chưa chốt `lesson.json` | Mốc 1 làm trước mọi thứ khác |
| Làm hạ tầng quá sớm | Có database mà chưa có bài nào tốt | Giai đoạn 1 chỉ dùng dòng lệnh |
| Trùng với công cụ có sẵn | NotebookLM cho kết quả tương đương | Dùng thử cùng video; giữ phần khác biệt là bám nguồn, theo vai trò, và thực hành trong công ty ảo |

## 4. Câu hỏi chờ chốt

Chưa có câu trả lời thì **làm theo giả định tạm**, không chờ. Có câu trả lời khác thì sửa đúng những chỗ ở cột cuối.

| # | Câu hỏi | Hỏi ai | Giả định tạm | Ảnh hưởng tới |
|---|---|---|---|---|
| Q2 | Mentor đã yêu cầu dùng video YouTube. Còn phải rõ: chỉ đọc qua link, không tải video, có đúng ý không? Sản phẩm có dùng ngoài học tập và demo không? | Mentor | Đọc qua link, không tải; chỉ dùng cho học tập và demo | FR-05, FR-29, BR-01 |
| Q5 | `lesson.json` 0.2 đã đủ để phát bài chưa? | Bạn cùng nhóm | Đủ | Mốc 1 |
| Q6 | Ai duyệt chuyên môn? Có bắt buộc khác người soạn không? | Mentor | Bản đầu một người được làm cả hai việc | US-07 |
| Q7 | Ngân sách gọi mô hình và giọng đọc? | Mentor | Chưa đặt trần; ghi chi phí từng bài từ bài đầu tiên | NFR-02, chọn công nghệ |
| Q8 | Có được gửi lời thoại video nội bộ ra dịch vụ AI bên ngoài không? | Mentor | Không. Bộ thử chỉ dùng video công khai được phép | Chọn LLM, NFR-09 |
| Q9 | Ngày demo là khi nào? | Mentor | Chưa có; demo là hết mốc 3 | Cột Hạn ở mục 1 |
| Q10 | WorkSim có thêm chức năng "Bài học trong Practice" không, và làm ở giai đoạn nào? | Bạn cùng nhóm | Có, nhưng muộn. Demo bằng trang phát riêng đọc cùng `lesson.json` | Cả hai luồng, demo |
| Q11 | Danh sách mã kỹ năng dùng chung như [đề xuất](../integration/INTEGRATION_GUIDE.md#6-kỹ-năng-và-bài-học-cần-có) được chưa? | Bạn cùng nhóm | Dùng 7 mã đang đề xuất | FR-34, FR-25, FR-28 |
| Q12 | Kỳ thực tập nên khó tới mức nào? Ý ban đầu là "khó qua nhất"; WorkSim đang chọn không tạo lỗi giả, làm đúng thì qua ngay | Cả nhóm, mentor | Theo WorkSim | Không chặn xưởng |
| Q13 | Chốt làm web tương tác? | Mentor | Làm web, như cả nhóm đang nghiêng và như WorkSim đã thiết kế | Không chặn xưởng |

## 5. Quyết định đã có

| Quyết định | Lý do |
|---|---|
| Người học là nhân viên mới hoặc thực tập sinh (trả lời Q1) | Đã chốt; mục tiêu, ví dụ và người thử bài đều chọn theo nhóm này |
| Làm cả hai luồng: bài được giao và bài tự hỏi | Bài được giao bảo đảm đúng thứ cần dạy; bài tự hỏi lấp chỗ người học còn hổng |
| Hiện chỉ mô phỏng một phòng IT | Đủ để chứng minh cách làm; khớp WorkSim v0.3 |
| Video YouTube là nguồn chính cho cả hai luồng | Yêu cầu của mentor |
| Tìm trong kho trước, chưa có mới tìm YouTube | Nhanh, rẻ, ưu tiên được bài đã duyệt |
| Hệ thống tự chọn nguồn, người học không phải chọn | Người mới khó biết video nào tốt; vẫn xem được nguồn và báo "Chưa đúng ý" |
| Bài mới tự sinh vào kho ngay, trạng thái chưa duyệt | Người sau dùng lại được mà không lẫn với bài chính thức |
| Mỗi bài dùng được 1–3 video, bản đầu chạy với một | Không có lý do giới hạn lâu dài; một nguồn dễ tìm lỗi hơn khi mới làm |
| Task, tình huống và cách chấm thuộc WorkSim (trả lời Q3, Q4) | Theo `WorkSim_docs/`: WorkSim có bộ máy kịch bản và luật chấm riêng; kết quả Practice không tính vào kỳ |
| Không dùng submodular làm lõi | Cần viết nội dung mới theo mục tiêu học, không chỉ chọn đoạn có sẵn |
| Sinh video mới, không cắt video gốc | Yêu cầu của dự án |
| Hình dựng bằng code theo mẫu, không dùng AI sinh video | Chữ tiếng Việt đúng, sửa được từng cảnh, rẻ hơn |
| Xưởng là agent có workflow | Yêu cầu của mentor. Agent lo tìm nguồn, nơi cần tự quyết định; 7 bước sinh bài giữ cố định cho dễ kiểm |
| Dùng LangGraph **(đề xuất)** | Không bắt buộc, nhưng hợp với vòng lặp, rẽ nhánh và chạy tiếp khi bị ngắt |
| Đọc YouTube bằng cách gửi link cho AI, không tải video | Tải video trái điều khoản YouTube khi chưa được phép |
| Mọi nội dung phải có nguồn; bài được giao phải có người duyệt trước khi dùng | LLM có thể viết sai |
| Bỏ phỏng vấn, kiểm vấn đề bằng người thử thật ở mốc 5 | Nhóm không tiếp cận được nhân viên mới để phỏng vấn |
