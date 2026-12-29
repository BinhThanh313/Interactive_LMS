# Thiết kế UX: user story, sơ đồ trang, user flow

Bản nháp, dựa trên [README.md](README.md). Làm theo thứ tự: người dùng cần gì → cần những trang nào → đi qua các trang đó ra sao.

- **User story và user flow:** chỉ cho giai đoạn 1.
- **Sơ đồ trang:** cho cả sản phẩm, để các giai đoạn sau thêm trang mà không phải đổi menu.
- **GĐ1, GĐ2, GĐ3, GĐ4:** giai đoạn trong lộ trình ở README.
- Chỗ ghi *(đề xuất)* là phần README chưa nói, cần duyệt. Xem [mục 4](#4-cần-chốt).

## 1. User story

### Người học

| Mã | Tôi muốn… | Để… | Xong khi |
| --- | --- | --- | --- |
| H1 | xem các bài của mình và trạng thái từng bài | biết cần học bài nào | Mỗi bài ghi rõ: chưa học, đang học, đã xong hoặc đang khóa |
| H2 | tự chọn cách xử lý trong một tình huống | được thực hành, không chỉ đọc | Mỗi lựa chọn dẫn tới một kết quả riêng |
| H3 | biết vì sao lựa chọn của mình đúng hay sai | rút kinh nghiệm | Thấy phản hồi, hậu quả và điểm ngay sau khi chọn |
| H4 | dừng giữa chừng rồi học tiếp | học được lúc rảnh | Mở lại bài thì vào đúng màn đang dừng, hoặc chọn làm lại từ đầu |
| H5 | học trên điện thoại | học ở đâu cũng được | Làm trọn bài trên điện thoại, không phải kéo ngang |
| H6 | biết dữ liệu nào được lưu và yêu cầu xóa | yên tâm khi học | Được hỏi đồng ý trước bài đầu tiên, gửi được yêu cầu xóa |

### Người soạn bài

| Mã | Tôi muốn… | Để… | Xong khi |
| --- | --- | --- | --- |
| S1 | nêu chủ đề và mục tiêu, để AI lập dàn ý | không phải bắt đầu từ trang trắng | Có dàn ý sửa được; AI hỏi lại nếu thiếu thông tin quan trọng |
| S2 | duyệt dàn ý trước khi AI dựng bài | sửa hướng đi từ sớm | AI chỉ dựng bài sau khi tôi duyệt |
| S3 | sửa bài bằng cách chat với AI | sửa nhanh | Xem được thay đổi trước khi nhận, hoàn tác được |
| S4 | tự sửa sơ đồ nhánh | kiểm soát từng chi tiết | Thêm, xóa, nối màn và sửa kết quả của từng lựa chọn |
| S5 | được báo lỗi trong bài | không xuất bản bài hỏng | Bấm vào lỗi là tới đúng chỗ cần sửa |
| S6 | xem thử như người học | chắc chắn bài chạy đúng | Chơi được từ đầu đến mọi kết thúc; lượt xem thử không tính vào kết quả |
| S7 | xuất bản bài cho đúng người học | họ vào học được | Người học được chọn thấy bài; người khác không thấy |
| S8 | tìm, lọc, nhân bản bài đã làm | dùng lại bài cũ | Lọc được theo trạng thái nháp, đã xuất bản |

### Quản trị viên

| Mã | Tôi muốn… | Để… | Xong khi |
| --- | --- | --- | --- |
| Q1 | gán vai trò và nhóm cho từng người | ai cũng chỉ thấy phần của mình | Đổi vai trò thì menu của người đó đổi theo |
| Q2 | xử lý yêu cầu xóa dữ liệu | bảo vệ người học | Yêu cầu có trạng thái rõ ràng, nhật ký ghi lại ai đã làm gì |
| Q3 | đặt hạn mức chi phí AI | không vượt ngân sách | Hết hạn mức thì AI dừng, bài đang soạn vẫn còn |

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

Ô xanh là trang cần có ở giai đoạn 1. Ngoài ra còn trang **Đăng nhập** và **Tài khoản** dùng chung.

## 3. User flow

### Flow 1. Soạn bài cùng AI (S1–S7, Q3)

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
