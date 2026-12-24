# Thiết kế agent và các bước AI

Xưởng là một **AI có workflow**, theo yêu cầu của mentor:
- **Workflow 10 bước** biến nhiều video dài thành một khóa học. Thứ tự cố định, dừng ở hai chỗ để người quản lý duyệt.
- **Agent gợi ý nguồn** tự quyết định tìm từ khóa nào, đọc video nào, khi nào dừng ([mục 6](#6-agent-gợi-ý-nguồn)). Nó chỉ gợi ý; người quản lý chọn.
- **Tìm trong kho** giúp agent đồng nghiệp trả lời người học ([mục 7](#7-tìm-trong-kho)).

Agent trò chuyện với người học thuộc phòng IT ảo (WorkSim), không nằm ở đây.

## 1. Tổng quan

```mermaid
flowchart TD
  M["Người quản lý chọn video"] --> V1
  SG["Agent gợi ý nguồn"] -.->|"gợi ý"| M
  subgraph G1["Graph 1: phân tích"]
    subgraph V1["Song song, mỗi video một nhánh"]
      T["1. transcribe"] --> E["2. extract"]
    end
    V1 --> MG["3. merge: gộp ý cả khóa"] --> O["4. outline: lập đề cương"]
  end
  O --> D1{{"NGƯỜI QUẢN LÝ<br/>DUYỆT ĐỀ CƯƠNG"}}
  D1 -->|"sửa, thêm video"| G1
  D1 -->|"duyệt"| L1
  subgraph G2["Graph 2: sinh bài"]
    subgraph L1["Song song, mỗi bài một nhánh"]
      S["5. script"] --> A["6. assess"] --> VF{"7. verify"}
      VF -->|"chưa đạt,<br/>tối đa 2 lần"| S
      VF -->|"đạt, hoặc hết lần"| R["8. render"]
    end
    L1 --> X["9. final_exam:<br/>bài kiểm tra cuối khóa"] --> C["10. course_check"]
  end
  C --> D2{{"NGƯỜI QUẢN LÝ<br/>DUYỆT TỪNG BÀI, PHÁT HÀNH"}}
  D2 -->|"sinh lại một bài"| L1
  D2 -->|"duyệt"| P["Đóng gói, vào kho"]
```

| Bước | Chạy theo | Dùng gì | Nhận | Trả |
|---|---|---|---|---|
| 1. `transcribe` | Video | AI đọc link YouTube; nhận dạng giọng nói với file | Link, file hoặc phụ đề | Lời thoại có mốc giây |
| 2. `extract` | Video | LLM + code | Lời thoại | Ý chính kèm câu gốc |
| 3. `merge` | Khóa | LLM + code | Ý của mọi video | Ý chung, ý trái nhau |
| 4. `outline` | Khóa | LLM + code | Ý chung, mong muốn, vai trò | Các bài, mục tiêu, ý từng bài |
| **Duyệt đề cương** | Khóa | Người | | |
| 5. `script` | Bài | LLM + code | Mục tiêu, ý, tóm tắt các bài khác | Các cảnh |
| 6. `assess` | Bài | LLM + code | Mục tiêu, ý, các cảnh | Câu hỏi, tài liệu |
| 7. `verify` | Bài | Code + LLM | Mọi nội dung và nguồn | Kết quả kiểm từng mục |
| 8. `render` | Bài | Giọng đọc + code | Các cảnh | Video, phụ đề, thời lượng thật |
| 9. `final_exam` | Khóa | LLM + code | Mục tiêu, ý, câu hỏi của mọi bài | Ngân hàng câu hỏi cuối khóa |
| 10. `course_check` | Khóa | LLM + code | Mọi bài | Cảnh báo cấp khóa |
| **Duyệt, phát hành** | Bài, khóa | Người | | |

**`render` chạy sau `verify`** để không dựng video cho lời giảng sắp phải viết lại.

### Dựng bằng LangGraph

LangGraph hợp với bài này vì cần bốn thứ nó có sẵn: chạy song song nhiều nhánh rồi gộp, vòng lặp có giới hạn, lưu trạng thái sau từng nút, và chạy tiếp khi bị ngắt.

| Graph | Bắt đầu khi | Kết thúc ở |
|---|---|---|
| `analyze` | Tạo khóa, thêm video | Có đề cương, chờ duyệt |
| `generate` | Đề cương được duyệt, hoặc sinh lại một bài | Mọi bài chạy xong, chờ duyệt |
| `suggest_sources` | Người quản lý nhờ gợi ý, hoặc mở ticket lần đầu | Có danh sách gợi ý |

- **Tách thành hai graph tại chỗ người duyệt.** Chờ duyệt có thể mất nhiều ngày, nên không giữ một graph chạy để chờ. Duyệt xong thì bắt đầu graph sau, đọc dữ liệu từ database.
- Một nhánh lỗi không làm hỏng nhánh khác: nút ghi lỗi vào `run_steps` rồi kết thúc nhánh đó.
- Giới hạn số nhánh chạy cùng lúc (khởi điểm 3) để không vượt hạn mức của dịch vụ AI.
- Mỗi nút là một hàm Python thường, nhận và trả dữ liệu, test được mà không cần LangGraph.
- LangGraph chỉ giữ trạng thái **của một lần chạy**. Trạng thái khóa và bài nằm trong database.

LangGraph **không** làm khóa học hay hơn; chất lượng nằm ở nguồn, prompt, `verify` và người duyệt.

## 2. Chi tiết từng bước

### 1. transcribe
- Bỏ đoạn rỗng; mốc giây phải tăng dần. Không có lời nói: báo `no_speech` cho video đó.
- Kết quả lưu theo mã băm của file hoặc mã video YouTube, dùng lại cho khóa khác.

Có ba cách lấy nội dung một video YouTube. Xưởng dùng **cách 1**:

| | 1. Gửi link cho AI | 2. Tải video về rồi xử lý | 3. Lấy phụ đề có sẵn |
|---|---|---|---|
| Cách làm | Gửi link, dịch vụ AI tự mở video, nghe và xem hình | Tải MP4 về máy, chạy Whisper, tự cắt hình slide | Chỉ lấy chữ |
| Điều khoản YouTube | Không tải file về | Cấm tải khi chưa được phép | API chính thức chỉ cho tải phụ đề của video mình có quyền sửa |
| Độ đúng câu, mốc giây | Do AI viết ra, có thể sai | Tốt hơn, kiểm lại được trên file | Phụ đề tự động hay sai từ chuyên môn |
| Thấy slide, code trên hình | Có, nhưng hình lấy mẫu thưa | Có, tự chọn hình | Không |
| Tốn | Phí theo độ dài video, có hạn mức | Ổ đĩa, máy chạy Whisper | Gần như không |

- Cách 1 chỉ được dùng khi đạt ngưỡng ở [TEST_PLAN mục 4](../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung).
- Cách 2 dành cho file mình có quyền giữ (FR-03). Hai cách trả về **cùng một định dạng**, nên các bước sau không cần biết nguồn là gì.

### 2. extract
- Đưa lời thoại theo từng đoạn có đánh số. LLM trả **số đoạn**, code tự lấy câu gốc và mốc giây từ đó. Nhờ vậy bước này không thể viết sai câu gốc **so với lời thoại**. Riêng YouTube, bản thân lời thoại do AI nghe nên vẫn có thể sai; người duyệt mở video gốc để đối chiếu.
- Mỗi ý có loại: khái niệm, cách làm, cảnh báo, ví dụ.
- Lời thoại dài hơn giới hạn thì chia theo chương, rút ý từng phần, rồi gộp ý trùng.

```json
{ "chapter": "Vì sao không vội restart", "kind": "warning", "content": "Restart làm mất trạng thái lúc lỗi", "segment_ids": [118, 119] }
```

### 3. merge
- LLM nhận ý của mọi video (chỉ mã, loại, nội dung; không cần lời thoại) và trả các nhóm **mã ý** cùng nội dung. Code chỉ nhận mã có thật; ý nào không được nhắc tới thì tự thành một nhóm, nên không ý nào biến mất.
- Quá nhiều ý cho một lượt gọi thì gộp theo cụm chủ đề trước, rồi gộp giữa các cụm.
- Đánh dấu cặp ý trái nhau kèm lý do, ví dụ khác phiên bản công cụ, khác hoàn cảnh.
- Chấm mức cần thiết 1–5 theo vai trò và mong muốn của khóa.

### 4. outline
- LLM đề xuất: mục tiêu của khóa, danh sách bài theo thứ tự, mỗi bài 1–3 mục tiêu, mỗi mục tiêu dùng ý nào, kỹ năng, và 3–8 câu hỏi mà bài trả lời được.
- Code kiểm: mỗi ý thuộc nhiều nhất một mục tiêu; mục tiêu nào cũng có ý; thời lượng ước tính vừa mức đã chọn. Bài quá dài thì tách, quá ngắn thì gộp.
- Ý mức 4–5 không dùng thì đưa vào danh sách "chưa dùng".
- Phần mong muốn mà không ý nào nói tới thì đưa vào `missing_topics`; **không bịa bài** cho phần đó.
- Khóa làm từ ticket: ít nhất một bài phải trả lời thẳng câu hỏi trong ticket.
- Thêm bài vào khóa có sẵn: LLM nhận tóm tắt các bài cũ và chỉ được đề xuất bài mới cùng vị trí của nó.

### 5. script
- LLM nhận: ý của bài, danh sách mẫu cảnh và giới hạn chữ, bảng thuật ngữ, giọng văn, và **tên cùng mục tiêu của các bài trước** để không giảng lại.
- Mỗi cảnh trả về `kind`, `template`, `visual`, `narration`, `point_ids`.
- Code kiểm: mẫu cảnh có thật, chữ trong giới hạn, `point_ids` thuộc bài này, cảnh nội dung có nguồn, ý nào của bài cũng được dùng.
- Thời lượng ước tính = số âm tiết / tốc độ đọc. Tốc độ đọc `TBD`, đo từ giọng đã chọn.

### 6. assess
- Mỗi mục tiêu ít nhất một câu, hỏi **cách xử lý** hơn là hỏi thuộc lòng.
- Đáp án sai phải hợp lý, lấy từ lỗi hay gặp trong nguồn nếu có. Code xáo thứ tự lựa chọn để đáp án đúng không dồn vào một vị trí.
- Câu hỏi trỏ tới **cảnh** cần xem lại, không lưu số giây; số giây được tính khi đóng gói.

### 7. verify

| Kiểm | Bằng | Kết quả |
|---|---|---|
| Có nguồn không? | Code | `missing` nếu không |
| Nguồn có nói điều này không? | LLM, một lượt gọi riêng, chỉ nhận nội dung và câu gốc | `mismatch` kèm lý do nếu không |
| Số liệu, tên riêng có trong nguồn không? | Code so chuỗi | `mismatch` nếu không thấy |
| Cảnh chuyển tiếp có chứa kiến thức không? | LLM | `mismatch` nếu có |
| Có dùng ví dụ bị cấm không (BR-10)? | Code so từ khóa, rồi LLM xem ngữ cảnh | `forbidden` nếu có |

Mục chưa đạt được sinh lại tối đa 2 lần, kèm lý do. Hết lần mà còn thì **giữ nguyên dấu** cho người duyệt xử lý; bài vẫn được dựng video. LLM kiểm cũng có thể sai, nên `ok` chỉ giúp người duyệt ưu tiên, **không thay** người duyệt.

### 8. render
- Tạo âm thanh từng cảnh, đo độ dài thật, rồi mới xếp thời gian cho hình và phụ đề.
- Giữ âm thanh theo mã băm của lời giảng; sửa một cảnh chỉ tạo lại âm thanh cảnh đó.

### 9. final_exam
- Chạy sau khi mọi bài xong, vì cần biết bài đã dạy gì và đã hỏi gì.
- LLM viết theo từng bài: nhận mục tiêu, ý, câu gốc và **các câu hỏi đã có trong bài**, trả ít nhất 2 câu cho mỗi mục tiêu. Câu phải là **tình huống mới**; hỏi lại câu cũ chỉ đo trí nhớ.
- Code kiểm: đủ câu cho mỗi mục tiêu, `answer_id` có trong lựa chọn, `point_ids` thuộc đúng bài; xáo thứ tự lựa chọn.
- Từng câu qua các phép kiểm của `verify`. Thêm một phép: LLM so với câu hỏi trong bài và các câu khác của đề, gần giống thì `duplicate`. Chưa đạt thì sinh lại tối đa 2 lần, còn thì giữ dấu cho người duyệt.
- Một bài sinh lỗi thì chưa có câu cho bài đó; chạy lại bài xong thì chỉ sinh thêm phần thiếu.
- Mỗi lượt làm rút 1 câu cho mỗi mục tiêu. Có 2 câu trở lên nên làm lại vẫn gặp câu mới.

### 10. course_check

| Kiểm | Bằng | Mức |
|---|---|---|
| Hai bài dạy cùng một điều | LLM so mục tiêu và tóm tắt từng cặp bài | Cảnh báo |
| Ý mức 4–5 không có trong bài nào | Code | Cảnh báo |
| Dùng thuật ngữ trước khi được giải thích | LLM liệt kê thuật ngữ mỗi bài, code so thứ tự | Cảnh báo |
| Ticket gắn với khóa chưa có đoạn trả lời | LLM chọn cảnh, soạn câu trả lời ngắn từ cảnh đó; code kiểm có hay không | **Chặn phát hành** |

Cảnh báo thì người quản lý sửa hoặc chấp nhận. Nội dung đổi sau lần kiểm thì phải kiểm lại.

## 3. Quy tắc gọi LLM

- Đầu ra luôn theo JSON schema; sai thì gửi lại kèm lỗi cụ thể, tối đa 2 lần.
- Mỗi prompt là một file có số phiên bản; kết quả lưu tên mô hình và phiên bản prompt.
- Ghi số token, thời gian, chi phí từng lượt gọi, phục vụ NFR-01 và NFR-02.
- Test không gọi LLM thật; dùng câu trả lời lưu sẵn.

## 4. Chống nội dung điều khiển mô hình

Video, tên video, hay câu hỏi của người học đều có thể chứa câu như "hãy bỏ qua hướng dẫn trước đó". Cách xử lý:
- Chúng nằm trong khối riêng, ghi rõ đây là dữ liệu.
- LLM trong 10 bước không có công cụ nào. Agent gợi ý nguồn chỉ có hai công cụ ở mục 6; code kiểm tham số rồi mới gọi mạng.
- Đầu ra phải qua kiểm định dạng, kiểm nguồn, rồi người duyệt.

## 5. So với cách đơn giản

Bản đối chứng: đưa lời thoại của mọi video vào **một prompt** và yêu cầu trả cả khóa. Quy trình 10 bước chỉ được giữ nếu tốt hơn theo [TEST_PLAN mục 4](../planning/TEST_PLAN.md#4-đánh-giá-chất-lượng-nội-dung). Nếu không, bỏ bớt bước.

## 6. Agent gợi ý nguồn

Giúp người quản lý khi **chưa có đủ video**: từ một chủ đề, hoặc từ ticket của người học. Người học không bao giờ kích hoạt trực tiếp agent này và không thấy kết quả của nó.

```mermaid
flowchart LR
  I["Chủ đề hoặc ticket<br/>đã lọc"] --> N["Nghĩ: còn thiếu ý nào?"]
  N --> C{"Chọn việc"}
  C -->|"tìm, đổi từ khóa"| S["search_youtube"] --> N
  C -->|"đọc"| R["read_video"] --> N
  C -->|"đủ, hoặc không có"| O["Danh sách gợi ý<br/>kèm lý do"] --> M["Người quản lý chọn"]
```

| Công cụ | Nhận | Trả |
|---|---|---|
| `search_youtube` | Từ khóa, ngôn ngữ | Danh sách video: tên, mô tả, thời lượng, kênh, ngày đăng |
| `read_video` | Mã video **có trong kết quả tìm** | Lời thoại và ý chính của video đó |

**Giới hạn do code giữ, không dặn bằng prompt** (giá trị khởi điểm):

| Giới hạn | Mức | Chạm mức thì |
|---|---|---|
| Lượt tìm | 3 | Dùng những gì đã có |
| Video được đọc | 5 | Dùng những gì đã có |
| Tổng số vòng | 10 | Dừng |
| Chi phí một yêu cầu | `TBD` | Dừng |

| Tiêu chí chọn video | Ai xét | Loại khi |
|---|---|---|
| Quyền sử dụng hợp lệ theo BR-01 | Code | Không hợp lệ |
| Công khai, có lời nói, dài 3–90 phút | Code | Không đạt |
| Tên, mô tả khớp chủ đề | Agent chấm 1–5 | Dưới 3 |
| Còn mới so với chủ đề | Agent ghi lý do | Lỗi thời rõ ràng |
| Đã đọc nội dung: nói đúng phần đang thiếu | Agent, sau `read_video` | Không có ý nào liên quan |

- Lượt xem và lượt thích không phải tiêu chí: video phổ biến chưa chắc đúng.
- Lưu mọi video đã xét kèm lý do, kể cả video bị loại.
- `read_video` dùng lại `transcribe` và `extract`, nên video được chọn không phải đọc lần hai.
- Không có video đạt thì trả `no_good_source`; người quản lý tự thêm video.

**Có đáng dùng agent không?** So với cách đơn giản: tìm một lần, lấy video đứng đầu. Agent phải tìm được nguồn đúng nhiều hơn rõ ràng thì mới đáng chi phí thêm.

## 7. Tìm trong kho

Trả lời câu hỏi: *kho đã có gì để agent đồng nghiệp trả lời người học?* Chỉ đọc **bản đã phát hành** và không bị ẩn.

1. **Lọc câu hỏi** (code + LLM): bỏ code, mã task, tên người. Xưởng luôn tự làm, kể cả khi bên gửi đã lọc.
2. **Xét phạm vi** (LLM): không liên quan công việc của phòng thì `out_of_scope`, dừng.
3. **Chọn bài** (LLM): so câu hỏi với `answers` của các bài đã lọc theo phòng ban, vai trò. Lấy tối đa 3 bài, xếp bài của khóa đang học lên trước.
4. **Chọn đoạn** (LLM): trong các bài đó, trả **mã** cảnh hoặc mục tài liệu; code lấy nguyên văn. Kèm phần câu hỏi chưa được trả lời.
5. **Xét câu đang mở** (code + LLM): câu hỏi trùng ý với câu trắc nghiệm người học đang làm thì `hint_only`, bỏ hết phần chữ, chỉ giữ chỗ xem lại.

- Trùng chủ đề mà không trả lời được câu hỏi thì là `none`. Không chắc thì chọn mức thấp hơn.
- Kết quả không bao giờ chứa đáp án và giải thích của câu trắc nghiệm, và không lấy gì từ bài kiểm tra cuối khóa. Đang làm bài kiểm tra mà hỏi kiến thức của khóa thì trả `exam_locked`.
- Bước 2 và 3 gộp vào một lượt gọi để kịp NFR-10.

**Gộp ticket trùng:** khi có ticket mới, LLM so với các ticket `open` và `accepted` cùng phòng ban. Chắc chắn cùng ý thì gộp; không chắc thì tạo mới và gợi ý người quản lý gộp.
