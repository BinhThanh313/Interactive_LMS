# Kế hoạch

Chưa có ngày demo nên kế hoạch chia theo **mốc và điều kiện xong**, không ghi ngày. Có ngày rồi thì điền vào cột Hạn.

## 1. Các mốc

| Mốc | Mục tiêu | Xong khi | Hạn |
|---|---|---|---|
| 0 | Chốt tài liệu | Bạn cùng nhóm trả lời các câu ở INTEGRATION_GUIDE mục 9; câu nào chưa có thì làm theo giả định tạm ở mục 4 | `TBD` |
| 1 | Chốt hợp đồng | Đọc được gói mẫu `course.json` bằng trang xem thử (M8) | `TBD` |
| 2 | Nhiều video ra một đề cương | 3–5 video tiếng Anh ra một đề cương khóa có nguồn, bằng dòng lệnh; người quản lý sửa và duyệt được | `TBD` |
| 3 | Một bài hoàn chỉnh | Từ đề cương ra một bài có video, câu hỏi, tài liệu; đã qua `verify` | `TBD` |
| 4 | **Một khóa hoàn chỉnh** | Ít nhất 3 bài sinh song song, có bài kiểm tra cuối khóa, đã kiểm cả khóa, duyệt, đóng gói, xem được trọn khóa ở M8. Agent gợi ý video chạy bằng dòng lệnh | `TBD` |
| 5 | Chứng minh có ích | 3–5 người học thử, có số đo trước và sau | `TBD` |
| 6 | Người khác dùng được | Có giao diện; một người khác tự tạo, duyệt và phát hành được một khóa | `TBD` |
| 7 | Hỏi đáp và ticket | Người học hỏi: có thì được trả lời, chưa có thì gửi ticket, và được báo khi bài phát hành | `TBD` |
| 8 | Mở rộng | Các story Should còn lại, xếp theo phản hồi ở mốc 5 | `TBD` |

**Demo tối thiểu là hết mốc 4**: một khóa thật chạy trên M8, kể lại được đường đi từ video dài tới khóa học. Nếu trễ, giảm số bài; đừng bỏ hai chỗ người duyệt hoặc kiểm nguồn. Muốn demo cả hỏi đáp thì kéo `xuong ask` lên cùng mốc 4 (Q9).

**Vì sao mốc 5 trước mốc 6:** nhóm không phỏng vấn được người dùng, nên thử với người thật ngay khi có khóa đầu tiên, trước khi đầu tư giao diện.

**Vì sao mốc 7 sau cùng:** phải có khóa trong kho thì mới có gì để tìm. Bảng dữ liệu và `answers` của từng bài vẫn làm ngay từ mốc 3 để không phải sửa lại.

## 2. Việc theo mốc

**Mốc 1**
- [ ] Gửi INTEGRATION_GUIDE cho bạn cùng nhóm, chốt Q5, Q10, Q11, Q14
- [ ] Bộ kiểm gói: schema và tham chiếu chéo
- [ ] M8 đọc gói mẫu, dùng một MP4 tạm

**Mốc 2**
- [ ] Thử đọc 3–5 video YouTube qua link, chấm theo TEST_PLAN mục 4. **Làm trước tiên**, vì mọi thứ phụ thuộc vào kết quả này
- [ ] Chọn chủ đề khóa đầu tiên và các video của nó (bảng ở mục 3)
- [ ] Dựng khung LangGraph với hàm giả: 3 nhánh song song, một nhánh lỗi, ngắt rồi chạy tiếp
- [ ] Chạy cách một prompt trước để có mốc so sánh
- [ ] `transcribe` → `extract` → `merge` → `outline`, mỗi bước có test
- [ ] Lệnh `approve-outline`

**Mốc 3**
- [ ] `script` → `assess` → `verify`
- [ ] So hai cách dựng video và hai giọng đọc trên cùng một cảnh
- [ ] 3 mẫu cảnh đợt 1, bộ hình phòng IT; `render`

**Mốc 4**
- [ ] Sinh nhiều bài song song; `final_exam`; `course_check`
- [ ] Lệnh `approve`, `publish`; thử sửa file sau khi duyệt xem có bị chặn không
- [ ] Agent gợi ý nguồn với hai công cụ và giới hạn; so với cách tìm một lần
- [ ] Chấm kết quả theo TEST_PLAN mục 4

**Mốc 6**
- [ ] Database, API, hàng đợi
- [ ] M2 → M3 → M4 → M5 → M10 → M6 → M1

**Mốc 7**
- [ ] E28, thử với kho 5–10 bài và 30 câu hỏi
- [ ] E29–E34, M7
- [ ] Nối với agent của WorkSim

## 3. Nội dung khóa đầu tiên

Điền trước khi bắt đầu mốc 2. Đề xuất chủ đề **"Những thói quen đầu tiên của Backend"**, vì gần với việc người mới làm ngay và khớp gói mẫu.

| Bài dự kiến | Kỹ năng | Video nguồn (link, tác giả, quyền) | Ai chọn |
|---|---|---|---|
| Làm rõ yêu cầu trước khi viết code | `clarify_requirements` | Chưa có | `TBD` |
| Thử đúng ngay tại ngưỡng | `boundary_testing` | Chưa có | `TBD` |
| Tìm nguyên nhân thay vì đoán | `root_cause` | Chưa có | `TBD` |
| Báo sớm khi có nguy cơ trễ | `estimate_and_report` | Chưa có | `TBD` |

Đây chỉ là định hướng để tìm video. Đề cương thật do bước `outline` đề xuất từ nội dung video và người quản lý duyệt.

## 4. Câu hỏi chờ chốt

Chưa có câu trả lời thì **làm theo giả định tạm**, không chờ.

| # | Câu hỏi | Hỏi ai | Giả định tạm | Ảnh hưởng tới |
|---|---|---|---|---|
| Q2 | Mentor đã yêu cầu dùng video YouTube. Chỉ đọc qua link, không tải, có đúng ý không? Sản phẩm có dùng ngoài học tập và demo không? | Mentor | Đọc qua link, không tải; chỉ dùng cho học tập và demo | FR-02, BR-01 |
| Q5 | `course.json`, `lesson.json` 0.3 đã đủ để phát khóa chưa? | Bạn cùng nhóm | Đủ | Mốc 1 |
| Q6 | Người quản lý tự duyệt chuyên môn, hay cần thêm người duyệt riêng? | Mentor | Người quản lý làm cả hai việc; dữ liệu có sẵn tên người duyệt và luồng trả lại | US-09 |
| Q7 | Ngân sách gọi mô hình và giọng đọc? | Mentor | Chưa đặt trần; ghi chi phí từng bài từ bài đầu tiên | NFR-02 |
| Q8 | Có được gửi lời thoại video nội bộ ra dịch vụ AI bên ngoài không? | Mentor | Không. Bộ thử chỉ dùng video công khai | Chọn LLM, NFR-09 |
| Q9 | Ngày demo là khi nào? Demo có cần luồng hỏi và ticket không? | Mentor | Chưa có ngày; demo là hết mốc 4, chưa có hỏi đáp | Mục 1 |
| Q10 | WorkSim có chỗ cho người học xem khóa học không, làm khi nào? | Bạn cùng nhóm | Có, nhưng muộn. Demo bằng M8 | Demo |
| Q11 | Danh sách mã kỹ năng như [đề xuất](../integration/INTEGRATION_GUIDE.md#6-kỹ-năng) được chưa? | Bạn cùng nhóm | Dùng 7 mã đang đề xuất | FR-05, FR-31 |
| Q14 | Agent gọi E28 trước khi trả lời, và đọc E33 định kỳ, có được không? | Bạn cùng nhóm | Được | Mốc 7 |
| Q16 | Bài kiểm tra cuối khóa: ngưỡng đạt bao nhiêu, làm lại mấy lần, có dùng kết quả để xét gì không? WorkSim có chấm và lưu điểm không? | Mentor, bạn cùng nhóm | 80%, làm lại không giới hạn, chỉ để hoàn thành khóa; WorkSim chấm và lưu | FR-40, FR-41, BR-14, BR-16 |
| Q15 | Agent gợi ý video cho **người quản lý** (thay vì tự soạn bài khi người học hỏi) có đúng ý mentor về agent không? | Mentor | Đúng. Vẫn là agent tự quyết định cách tìm, chỉ đổi người dùng kết quả | FR-06 |

## 5. Rủi ro

| Rủi ro | Dấu hiệu sớm | Cách xử lý |
|---|---|---|
| AI đọc YouTube sai chữ hoặc lệch giây | Kết quả thử ở mốc 2 dưới ngưỡng | Đổi dịch vụ đọc; tạm dùng video có file được phép; báo mentor |
| Gộp ý sai: mất ý hoặc gộp nhầm hai ý khác nhau | Người quản lý phải sửa nhiều ở đề cương | Code giữ mọi ý, không cho biến mất; gộp theo cụm nhỏ; sửa prompt trước khi thêm video |
| Các bài rời rạc, lặp lại nhau | `course_check` cảnh báo nhiều; người thử nói "bài này nói rồi" | Đưa mục tiêu các bài trước vào `script`; sửa ở đề cương |
| Người học đạt nhờ thử nhiều lần, không nhờ hiểu bài | Nhiều lượt làm sát nhau, điểm tăng dần | Lượt sau rút câu khác; không hiện đáp án khi chưa đạt; thêm câu cho mỗi mục tiêu |
| Người quản lý duyệt cho có vì khóa dài | Duyệt rất nhanh, sau đó bị báo sai | Hiện mục cần xem trước; duyệt từng bài; đo phút duyệt mỗi bài |
| Người học chờ ticket quá lâu | Ticket mở quá 7 ngày tăng lên | Sắp theo số người hỏi; ưu tiên thêm một bài thay vì cả khóa; từ chối sớm, có lý do |
| Người dùng không cần khóa kiểu này | Mốc 5 dưới ngưỡng ở TEST_PLAN mục 5 | Dừng trước mốc 6, xem lại vấn đề |
| Tác giả hoặc YouTube không cho dùng nội dung như vậy | Muốn dùng ngoài học tập và demo | Không tải video; luôn ghi nguồn; ưu tiên CC BY; hỏi lại trước khi mở rộng (Q2) |
| Chi phí tăng theo số video và số bài | Chi phí khóa đầu tiên | Dùng lại kết quả đọc video; dựng video sau khi kiểm; duyệt đề cương trước khi sinh |
| Video đơn điệu, giọng đọc sai từ tiếng Anh | Người xem bỏ giữa chừng | Thêm mẫu cảnh; bảng cách đọc; đổi giọng |
| Hai phần không ghép được | Chưa chốt gói khóa học | Mốc 1 làm trước mọi thứ khác |
| Trùng với công cụ có sẵn | NotebookLM cho kết quả tương đương | Dùng thử cùng bộ video; giữ phần khác biệt là bám nguồn, có người duyệt, và nối với phòng IT ảo |

## 6. Quyết định đã có

| Quyết định | Lý do |
|---|---|
| Xưởng là công cụ của **người quản lý**, người học không vào | Người học là người thật duy nhất trong phòng IT ảo; mọi điều họ hỏi đều do agent trả lời |
| Đơn vị là **khóa học**: nhiều video dài ra nhiều bài | Đúng với cách làm một khóa đào tạo thật |
| Khóa học kết thúc bằng **bài kiểm tra đầu ra** | Câu hỏi trong bài chỉ để luyện; cần biết người học có nắm được cả khóa không |
| Quản lý duyệt **hai lần**: đề cương, rồi nội dung | Sửa ở đề cương rẻ hơn nhiều so với sửa video đã dựng |
| **Bỏ** việc tự sinh bài khi người học hỏi, và bỏ nhãn "chưa duyệt" | Chạy thẳng workflow thì không có người đánh giá. Giờ mọi nội dung tới người học đều đã duyệt |
| Kho chưa có thì gửi ticket; người quản lý thấy hợp lý mới làm bài | Con người quyết định cái gì đáng đưa vào kho |
| Agent tìm YouTube phục vụ người quản lý | Giữ được agent tự tìm nguồn theo yêu cầu của mentor mà không để nội dung chưa duyệt tới người học |
| Người học hỏi thì tìm **cả kho**, không chỉ khóa đang học | Kho có mà không trả lời thì vô lý và sinh ticket thừa. Hỏi không làm đổi lộ trình |
| Ticket xong thì mở **đúng đoạn trả lời**, cả khóa chỉ là lời mời | Người học hỏi một câu, không phải xin học một khóa |
| Dùng LangGraph | Cần chạy song song theo video và theo bài, vòng lặp, chạy tiếp khi bị ngắt |
| Video YouTube là nguồn chính, đọc qua link, không tải | Yêu cầu của mentor; tải video trái điều khoản YouTube khi chưa được phép |
| Sinh video mới bằng mẫu cảnh, không cắt video gốc, không dùng AI sinh video | Chữ tiếng Việt đúng, sửa được từng cảnh, rẻ hơn |
| Hiện chỉ một phòng IT, vai Backend | Đủ để chứng minh cách làm |
| Task, tình huống và cách chấm thuộc WorkSim | Xưởng không làm trùng |
| Không dùng submodular làm lõi | Cần viết nội dung mới theo mục tiêu học, không chỉ chọn đoạn có sẵn |
| Bỏ phỏng vấn, kiểm vấn đề bằng người thử thật ở mốc 5 | Nhóm không tiếp cận được nhân viên mới để phỏng vấn |
