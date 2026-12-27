# Năm sản phẩm giáo dục

**Mỗi sản phẩm giải quyết việc gì?**

Năm sản phẩm đặt trọng tâm vào năm công việc khác nhau. Đó là vận hành học viện, sản xuất học liệu, tổ chức đào tạo nội bộ, luyện hành vi nghề nghiệp và duy trì việc tự học. Mỗi công việc cần một cách đánh giá kết quả riêng.

Bản PDF: [README.pdf](README.pdf)

| Sản phẩm | Câu hỏi trung tâm |
|---|---|
| [LearnHouse](#learnhouse) | Một tổ chức tự vận hành học viện và xác nhận tiến độ của từng người như thế nào? |
| [Articulate 360](#articulate-360) | Nhóm thiết kế biến tài liệu chuyên môn thành bài học tương tác có thể duyệt và phát hành ra sao? |
| [360Learning](#360learning) | Nhu cầu của nhân viên đi qua những ai trước khi trở thành khóa học được cập nhật thường xuyên? |
| [Attensi](#attensi) | Làm sao để nhân viên tập ra quyết định, xem hệ quả và thử lại trước khi làm việc thật? |
| [Duolingo](#duolingo) | Ứng dụng chọn bài tiếp theo, sắp xếp việc ôn và giúp người tự học quay lại mỗi ngày ra sao? |

## Phạm vi và cách đọc

Mỗi chương đi từ mục tiêu, người dùng và cách thu phí đến cấu trúc chức năng, quy trình thực tế và giới hạn của dữ liệu. Các số trong ngoặc vuông trỏ tới nguồn ở cuối từng phần. Chọn tên sản phẩm ở trên để mở chương.

Báo cáo dựa trên tài liệu công khai, hướng dẫn của đơn vị triển khai và nghiên cứu đã công bố. Các nhận định về giá trị và đánh đổi là phân tích của người viết. Chưa dùng thử có kiểm soát trên các tài khoản trả phí. Các mức giá minh họa dùng đơn vị tính riêng của từng nhà cung cấp.

---

## LearnHouse

*Hệ thống quản lý học tập*

**Một tổ chức có thể mở học viện mang tên mình, quản lý người học và quy định khi nào một khóa học được công nhận là hoàn tất.** <sup>[[1](https://docs.learnhouse.app/getting-started/key-concepts), [2](https://github.com/learnhouse/learnhouse)]</sup>

### Ai vận hành học viện?

Đơn vị đào tạo quản lý thành viên, thương hiệu và quyền truy cập. Tác giả xây khóa, giáo viên xem bài nộp, học viên theo dõi phần còn thiếu. Đội kỹ thuật có thể dùng giao diện sẵn có hoặc đưa nội dung vào ứng dụng riêng qua API. <sup>[[1](https://docs.learnhouse.app/getting-started/key-concepts), [2](https://github.com/learnhouse/learnhouse), [3](https://docs.learnhouse.app/self-hosting)]</sup>

| Cấu trúc sản phẩm | |
|---|---|
| **Tổ chức** | Mỗi tổ chức có người dùng, cấu hình và các khóa học riêng. Một hệ thống LearnHouse có thể phục vụ nhiều tổ chức. <sup>[[1](https://docs.learnhouse.app/getting-started/key-concepts)]</sup> |
| **Khóa và hoạt động** | Một khóa gồm các chương. Mỗi chương chứa hoạt động như trang tương tác, video hoặc bài tập. Tác giả có thể cùng sửa trang bằng các khối nội dung. <sup>[[1](https://docs.learnhouse.app/getting-started/key-concepts), [2](https://github.com/learnhouse/learnhouse)]</sup> |
| **Lộ trình và tiến độ** | Learning Path ghép nhiều khóa theo quy tắc bắt buộc và tự chọn. Trail lưu những gì từng người đã làm trong một khóa. Hai thành phần này trả lời hai câu hỏi khác nhau. <sup>[[1](https://docs.learnhouse.app/getting-started/key-concepts), [4](https://docs.learnhouse.app/platform/paths)]</sup> |
| **Hỗ trợ dạy và học** | AI hỗ trợ phác thảo khóa và giải đáp theo nội dung bài. Giáo viên có thể chấm bài nộp. Học viên có thể tham gia thảo luận nếu khóa gắn với cộng đồng. <sup>[[2](https://github.com/learnhouse/learnhouse), [5](https://docs.learnhouse.app/platform/courses/taking-a-course)]</sup> |

> **Chi phí và quyền kiểm soát**
>
> Bản Community cho phép tự triển khai miễn phí. Đơn vị vận hành lo máy chủ, cập nhật và sao lưu. Các tính năng như đăng nhập một lần và SCORM cần giấy phép Enterprise khi tự triển khai. Với dịch vụ Cloud, gói Standard niêm yết 564 USD/năm. Learning Paths cần từ gói Pro. <sup>[[3](https://docs.learnhouse.app/self-hosting), [4](https://docs.learnhouse.app/platform/paths), [6](https://www.learnhouse.app/pricing)]</sup>

**Nguồn đối chiếu**

1. [LearnHouse · Khái niệm và cấu trúc](https://docs.learnhouse.app/getting-started/key-concepts)
2. [GitHub · LearnHouse và các phiên bản](https://github.com/learnhouse/learnhouse)
3. [LearnHouse · Tự triển khai](https://docs.learnhouse.app/self-hosting)
4. [LearnHouse · Learning Paths](https://docs.learnhouse.app/platform/paths)
5. [LearnHouse · Giao diện học viên](https://docs.learnhouse.app/platform/courses/taking-a-course)
6. [LearnHouse · Giá và quyền theo gói](https://www.learnhouse.app/pricing)

### Khi nào một khóa học được tính là xong?

**Trong LearnHouse, đánh dấu một hoạt động đã xong, đạt yêu cầu của bài tập và nhận chứng chỉ là ba mốc riêng.** <sup>[[1](https://docs.learnhouse.app/platform/paths), [2](https://docs.learnhouse.app/platform/courses/taking-a-course), [3](https://docs.learnhouse.app/platform/assignments/grading)]</sup>

#### Một lộ trình gồm ba khóa

Ví dụ minh họa theo quy tắc của LearnHouse. Học viện yêu cầu hai khóa bắt buộc và một khóa tự chọn. Nếu người học đã học xong khóa bắt buộc đầu tiên từ trước, phần đó vẫn được tính. Họ còn phải hoàn tất một khóa bắt buộc và một khóa tự chọn. <sup>[[1](https://docs.learnhouse.app/platform/paths)]</sup>

| Từ lúc công bố đến lúc xét hoàn thành | |
|---|---|
| **1. Xếp lộ trình** | Tác giả chọn các khóa, đặt số khóa tự chọn rồi công bố. Chế độ học theo thứ tự chỉ khóa bước trong giao diện lộ trình. Trang riêng của mỗi khóa vẫn có thể mở nếu người học có quyền. <sup>[[1](https://docs.learnhouse.app/platform/paths)]</sup> |
| **2. Tiếp tục học** | Khi học viên bắt đầu một khóa, hệ thống tạo Trail. Học viên quay lại đúng chỗ đã dừng, xem tài liệu, đặt câu hỏi và đánh dấu hoạt động đã làm. <sup>[[2](https://docs.learnhouse.app/platform/courses/taking-a-course), [4](https://docs.learnhouse.app/platform/courses/trails)]</sup> |
| **3. Xử lý bài nộp** | Bài có tệp đính kèm cần giáo viên chấm. Với các nhiệm vụ đủ điều kiện chấm tự động, hệ thống có thể chấm ngay khi nộp. Tác giả đặt ngưỡng đạt và quyền làm lại. <sup>[[3](https://docs.learnhouse.app/platform/assignments/grading), [5](https://docs.learnhouse.app/platform/assignments)]</sup> |
| **4. Xét kết quả** | Dù đã xem hết nội dung, học viên vẫn thiếu điều kiện nếu trượt một bài tập có chấm điểm. Lộ trình chỉ hoàn tất khi học viên đạt các khóa bắt buộc đã xuất bản và đủ số khóa tự chọn. <sup>[[1](https://docs.learnhouse.app/platform/paths)]</sup> |

> **Đọc đúng tỷ lệ đạt**
>
> Tỷ lệ đạt chỉ tính trên số học viên đã có điểm. Giả sử lớp có 20 người, 10 người đã có điểm và 8 người đạt. Báo cáo hiển thị 80%, trong khi mới có 40% cả lớp được xác nhận đạt. Tỷ lệ cao vẫn có thể đi cùng một lượng lớn bài đang chờ giáo viên chấm. <sup>[[6](https://docs.learnhouse.app/platform/assignments/analytics)]</sup>

**Nguồn đối chiếu**

1. [LearnHouse · Điều kiện của lộ trình](https://docs.learnhouse.app/platform/paths)
2. [LearnHouse · Học và nhận chứng chỉ](https://docs.learnhouse.app/platform/courses/taking-a-course)
3. [LearnHouse · Chấm và trả bài](https://docs.learnhouse.app/platform/assignments/grading)
4. [LearnHouse · Theo dõi tiến độ cá nhân](https://docs.learnhouse.app/platform/courses/trails)
5. [LearnHouse · Quy tắc bài tập](https://docs.learnhouse.app/platform/assignments)
6. [LearnHouse · Chỉ số bài tập](https://docs.learnhouse.app/platform/assignments/analytics)

---

## Articulate 360

*Bộ công cụ sản xuất học liệu*

**Articulate 360 giúp nhóm thiết kế chuyển kiến thức chuyên môn thành bài học tương tác, tổ chức duyệt bản thảo và đưa nội dung đến người học.** <sup>[[1](https://www.articulate.com/360/pricing/)]</sup>

### Ai làm việc trên sản phẩm?

Chuyên gia cung cấp nội dung. Người thiết kế chọn cấu trúc bài và phản hồi cho từng thao tác. Người duyệt góp ý ngay trên phiên bản cần sửa. Nhóm đào tạo quyết định nơi phát hành và dữ liệu cần thu. AI có thể dựng bản nháp từ tài liệu đầu vào. <sup>[[1](https://www.articulate.com/360/pricing/), [2](https://www.articulate.com/360/review/)]</sup>

| Cấu trúc sản phẩm | |
|---|---|
| **Rise 360** | Tác giả ghép văn bản, hình ảnh, câu hỏi và tương tác thành bài ngay trong trình duyệt. Bố cục tự thích ứng với màn hình. Các khối dùng chung giúp nhiều người giữ cách trình bày nhất quán. <sup>[[3](https://www.articulate.com/360/rise/all)]</sup> |
| **Storyline 360** | Tác giả kiểm soát từng màn hình và đối tượng. Biến lưu lựa chọn trước đó. Quy tắc kích hoạt quyết định khi nào hiển thị phản hồi, đổi trạng thái hoặc chuyển sang một nhánh khác. <sup>[[4](https://www.articulate.com/360/storyline/all/), [5](https://www.articulatesupport.com/article/Storyline-360-Working-with-Variables)]</sup> |
| **Review 360** | Người duyệt mở liên kết trên trình duyệt, nhận xét đúng vị trí và trao đổi với tác giả. Nhóm có thể xem lại các phiên bản và xử lý từng góp ý trước khi phát hành. <sup>[[2](https://www.articulate.com/360/review/)]</sup> |
| **Phân phối** | Reach quản lý người học, giao bài và theo dõi kết quả. Nhóm cũng có thể chia sẻ liên kết có theo dõi hoặc xuất gói học liệu cho hệ thống quản lý học tập (LMS) khác. <sup>[[1](https://www.articulate.com/360/pricing/), [3](https://www.articulate.com/360/rise/all), [6](https://www.articulate.com/360/reach/)]</sup> |

> **Mô hình thương mại**
>
> Articulate 360 AI tính theo số tài khoản soạn bài. Mức niêm yết cho lựa chọn Teams là 1.749 USD mỗi tài khoản một năm. Một số chức năng nâng cao như dịch tự động dùng tín dụng mua thêm. Số người học là một đại lượng khác với số người soạn. <sup>[[1](https://www.articulate.com/360/pricing/)]</sup>

**Nguồn đối chiếu**

1. [Articulate · Gói 360 AI và bảng giá](https://www.articulate.com/360/pricing/)
2. [Articulate · Review](https://www.articulate.com/360/review/)
3. [Articulate · Các tính năng của Rise](https://www.articulate.com/360/rise/all)
4. [Articulate · Trạng thái và thao tác](https://www.articulate.com/360/storyline/all/)
5. [Articulate Support · Biến trong Storyline](https://www.articulatesupport.com/article/Storyline-360-Working-with-Variables)
6. [Articulate · Phân phối bằng Reach](https://www.articulate.com/360/reach/)

### Bài tương tác gửi gì về hệ thống học?

**Một bài học có thể chạy đúng nhưng báo cáo vẫn thiếu dữ liệu. Để hiểu nguyên nhân, cần xem tác giả đã cài điều kiện hoàn thành nào khi xuất bản.** <sup>[[1](https://www.articulatesupport.com/article/Rise-360-When-a-Course-Communicates-Completion-to-an-LMS), [2](https://www.articulatesupport.com/article/Rise-Quiz-Data-Sent-to-an-LMS)]</sup>

#### Tình huống minh họa

Nhóm đào tạo soạn bài hướng dẫn xử lý yêu cầu đổi hàng. Phần giải thích chính sách dùng Rise. Ở phần thực hành, người học phải quyết định có kiểm tra hóa đơn trước khi đề xuất phương án xử lý hay không. <sup>[[3](https://www.articulatesupport.com/article/Storyline-360-Working-with-Variables), [4](https://www.articulatesupport.com/article/Rise-How-to-Track-Course-Completion-with-a-Storyline-Block)]</sup>

| Từ bản thảo đến báo cáo | |
|---|---|
| **1. Thiết kế** | Tác giả tạo cảnh trong Storyline, lưu việc đã kiểm tra hóa đơn vào một biến và dùng giá trị đó để chọn phản hồi ở màn hình sau. Sau đó tác giả nhúng phần thực hành vào bài Rise. <sup>[[3](https://www.articulatesupport.com/article/Storyline-360-Working-with-Variables), [4](https://www.articulatesupport.com/article/Rise-How-to-Track-Course-Completion-with-a-Storyline-Block)]</sup> |
| **2. Duyệt bài** | Chuyên gia thử cả hai nhánh, chỉ ra phản hồi sai trong Review. Tác giả sửa rồi gửi lại. Kiểm tra điều hướng bằng bàn phím giúp phát hiện bước mà một số người học khó vượt qua. <sup>[[5](https://www.articulate.com/360/review/), [6](https://www.washington.edu/accesstech/e-learning/)]</sup> |
| **3. Phát hành** | Khi xuất Rise sang LMS ngoài, tác giả chọn một cách theo dõi, chẳng hạn tỷ lệ bài đã xem, kết quả một bài kiểm tra hoặc tương tác với khối Storyline. Với Reach, có thể kết hợp tiến độ và kết quả kiểm tra. <sup>[[1](https://www.articulatesupport.com/article/Rise-360-When-a-Course-Communicates-Completion-to-an-LMS)]</sup> |
| **4. Đọc báo cáo** | Nếu câu hỏi nằm trong khối Storyline nhúng vào Rise, Rise không gửi chi tiết các câu hỏi đó cho LMS ngoài. Chỉ từ trạng thái hoàn tất, người quản lý chưa thể biết học viên sai ở bước nào. <sup>[[2](https://www.articulatesupport.com/article/Rise-Quiz-Data-Sent-to-an-LMS)]</sup> |

> **Đánh đổi khi thiết kế**
>
> Rise giảm công việc trình bày lặp lại. Storyline cho phép tác giả mô tả tình huống chi tiết hơn, đồng thời tăng số nhánh phải kiểm tra. Với ví dụ trên, phép thử có giá trị là chạy thử hai lựa chọn và đối chiếu dữ liệu thực nhận ở LMS.

**Nguồn đối chiếu**

1. [Articulate Support · Điều kiện hoàn thành](https://www.articulatesupport.com/article/Rise-360-When-a-Course-Communicates-Completion-to-an-LMS)
2. [Articulate Support · Dữ liệu gửi về LMS](https://www.articulatesupport.com/article/Rise-Quiz-Data-Sent-to-an-LMS)
3. [Articulate Support · Biến và điều kiện](https://www.articulatesupport.com/article/Storyline-360-Working-with-Variables)
4. [Articulate Support · Nhúng Storyline vào Rise](https://www.articulatesupport.com/article/Rise-How-to-Track-Course-Completion-with-a-Storyline-Block)
5. [Articulate · Nhận xét trên bản thảo](https://www.articulate.com/360/review/)
6. [Đại học Washington · Khả năng tiếp cận](https://www.washington.edu/accesstech/e-learning/)

---

## 360Learning

*Nền tảng đào tạo doanh nghiệp*

**360Learning giúp doanh nghiệp tìm nhu cầu học, huy động chuyên gia nội bộ biên soạn và mở các đợt đào tạo theo nhóm.** <sup>[[1](https://support.360learning.com/hc/en-us/articles/360041650032-Create-a-learning-need), [2](https://support.360learning.com/hc/en-us/articles/360059839252-Create-a-project), [3](https://360learning.com/pricing/)]</sup>

### Ai nắm kiến thức, ai chịu trách nhiệm?

Nhân viên có thể nêu nhu cầu. Quản trị viên quyết định nhu cầu nào thành dự án. Người có chuyên môn cùng biên soạn và phản biện. Bộ phận đào tạo tổ chức các đợt học, còn quản lý trực tiếp có thể được giao đánh giá học viên. <sup>[[1](https://support.360learning.com/hc/en-us/articles/360041650032-Create-a-learning-need), [2](https://support.360learning.com/hc/en-us/articles/360059839252-Create-a-project), [4](https://support.360learning.com/hc/en-us/articles/4404688221588-Create-a-path-session), [5](https://support.360learning.com/hc/en-us/articles/29133158588308-Add-an-assessment-to-a-path)]</sup>

| Cấu trúc sản phẩm | |
|---|---|
| **Nhu cầu học** | Khi quản trị viên bật Learning Needs và hiển thị mục này, thành viên có thể nêu vấn đề, ủng hộ đề xuất và giới thiệu chuyên gia. Nhu cầu gắn với một nhóm có phạm vi hiển thị cụ thể. <sup>[[1](https://support.360learning.com/hc/en-us/articles/360041650032-Create-a-learning-need)]</sup> |
| **Dự án nội dung** | Quản trị viên có thể tạo dự án trực tiếp từ một nhu cầu. Người đề xuất có thể theo dõi tiến độ, còn nhóm dự án thấy danh sách tình nguyện viên. Người phản biện góp ý nội bộ theo hoạt động. <sup>[[2](https://support.360learning.com/hc/en-us/articles/360059839252-Create-a-project), [6](https://support.360learning.com/hc/en-us/articles/4416209057172-Review-a-project-course)]</sup> |
| **Soạn khóa học** | Tác giả soạn thủ công hoặc dùng AI tạo nháp từ chỉ dẫn, tệp và nội dung đã có trong phạm vi được phép. Tác giả có thể xem lại và sửa trước khi chia sẻ. <sup>[[3](https://360learning.com/pricing/), [7](https://support.360learning.com/hc/en-us/articles/18756214814228-Create-a-course-using-AI)]</sup> |
| **Chương trình** | Path sắp xếp các bước như khóa học, lớp, bài kiểm tra và đánh giá. Path Session là một đợt triển khai chương trình cho những người cụ thể, với người phụ trách và lịch riêng. <sup>[[4](https://support.360learning.com/hc/en-us/articles/4404688221588-Create-a-path-session), [8](https://support.360learning.com/hc/en-us/articles/360056138772-Create-a-path)]</sup> |

> **Đơn vị tính phí**
>
> Gói Team có giá niêm yết 8 USD/người/tháng, tối đa 100 người. Gói Business và Enterprise báo giá riêng, có thể kết hợp tài khoản đăng ký với người hoạt động hằng tháng. Quyền dùng một số chức năng, như số dự án theo nhóm, phụ thuộc gói. <sup>[[2](https://support.360learning.com/hc/en-us/articles/360059839252-Create-a-project), [3](https://360learning.com/pricing/)]</sup>

**Nguồn đối chiếu**

1. [360Learning · Đề xuất nhu cầu](https://support.360learning.com/hc/en-us/articles/360041650032-Create-a-learning-need)
2. [360Learning · Tạo dự án từ nhu cầu](https://support.360learning.com/hc/en-us/articles/360059839252-Create-a-project)
3. [360Learning · Gói dịch vụ](https://360learning.com/pricing/)
4. [360Learning · Mở đợt học](https://support.360learning.com/hc/en-us/articles/4404688221588-Create-a-path-session)
5. [360Learning · Đánh giá thủ công](https://support.360learning.com/hc/en-us/articles/29133158588308-Add-an-assessment-to-a-path)
6. [360Learning · Phản biện trong dự án](https://support.360learning.com/hc/en-us/articles/4416209057172-Review-a-project-course)
7. [360Learning · Soạn bài có AI hỗ trợ](https://support.360learning.com/hc/en-us/articles/18756214814228-Create-a-course-using-AI)
8. [360Learning · Thiết kế lộ trình](https://support.360learning.com/hc/en-us/articles/360056138772-Create-a-path)

### Ai quyết định người học đã đạt?

**360Learning cho phép tách điều kiện học tiếp, xác nhận của người phụ trách và phản hồi về chất lượng khóa. Mỗi tín hiệu phục vụ một quyết định khác nhau.** <sup>[[1](https://schoolsoutwashington.org/wp-content/uploads/2026/01/Frequently-Asked-Questions-FAQ-School-Age-Basics.pdf#page=2), [2](https://support.360learning.com/hc/en-us/articles/29133158588308-Add-an-assessment-to-a-path), [3](https://support.360learning.com/hc/en-us/articles/360056263611-Track-course-reaction-scores)]</sup>

#### Quy tắc riêng của một đơn vị đào tạo

Trong chương trình School-Age Basics, School’s Out Washington cho người học 6 tuần để hoàn thành 10 chương. Học viên cần đúng 100% câu hỏi để sang khóa tiếp theo và được làm lại nhiều lần. Giảng viên vẫn phải duyệt bài để cấp chứng nhận. Đây là quy định của chương trình này. <sup>[[1](https://schoolsoutwashington.org/wp-content/uploads/2026/01/Frequently-Asked-Questions-FAQ-School-Age-Basics.pdf#page=2)]</sup>

| Quyết định ở từng bước | |
|---|---|
| **1. Mở đợt học** | Một lộ trình có thể dùng cho nhiều đợt. Người phụ trách ghi danh cá nhân hoặc cả nhóm vào từng đợt. Vì vậy, chỉnh cấu trúc chương trình và quản lý danh sách người học là hai công việc riêng. <sup>[[4](https://support.360learning.com/hc/en-us/articles/360056138772-Create-a-path), [5](https://support.360learning.com/hc/en-us/articles/4404688221588-Create-a-path-session)]</sup> |
| **2. Kiểm tra kết quả** | Bên cạnh điểm tự động, tác giả có thể đặt bước đánh giá thủ công. Giảng viên của đợt học hoặc quản lý của người học thực hiện bước này. Trong lộ trình tuần tự, bước chờ duyệt có thể chặn việc học tiếp. <sup>[[2](https://support.360learning.com/hc/en-us/articles/29133158588308-Add-an-assessment-to-a-path)]</sup> |
| **3. Tìm nơi cần sửa** | Báo cáo cho biết mức hoàn thành, điểm và thời lượng theo nhóm hoặc cá nhân. Reaction Score còn tổng hợp lượt xem và phản hồi tích cực, tiêu cực, kể cả dấu hiệu nội dung lỗi thời. <sup>[[3](https://support.360learning.com/hc/en-us/articles/360056263611-Track-course-reaction-scores), [6](https://support.360learning.com/hc/en-us/articles/4408091435412-Track-course-results)]</sup> |
| **4. Phân công sửa** | Ví dụ, một bài có tỷ lệ đạt cao nhưng nhiều người báo nội dung cũ. Việc hợp lý là giao chuyên gia kiểm tra phiên bản quy trình, sau đó xem phản hồi của đợt học kế tiếp. Đây là một cách vận hành có thể áp dụng. |

> **Điều kiện để cộng tác có giá trị**
>
> Lượt ủng hộ phản ánh nhu cầu được nêu ra. Điểm phản hồi phản ánh cảm nhận của người học. Cả hai có thể bỏ sót chủ đề ít người gặp nhưng ảnh hưởng lớn. Việc phân loại mức độ quan trọng và xử lý phản hồi vẫn cần người chịu trách nhiệm.

**Nguồn đối chiếu**

1. [School’s Out Washington · School-Age Basics](https://schoolsoutwashington.org/wp-content/uploads/2026/01/Frequently-Asked-Questions-FAQ-School-Age-Basics.pdf#page=2)
2. [360Learning · Điều kiện đánh giá](https://support.360learning.com/hc/en-us/articles/29133158588308-Add-an-assessment-to-a-path)
3. [360Learning · Cách tính Reaction Score](https://support.360learning.com/hc/en-us/articles/360056263611-Track-course-reaction-scores)
4. [360Learning · Path](https://support.360learning.com/hc/en-us/articles/360056138772-Create-a-path)
5. [360Learning · Path Session](https://support.360learning.com/hc/en-us/articles/4404688221588-Create-a-path-session)
6. [360Learning · Báo cáo kết quả khóa học](https://support.360learning.com/hc/en-us/articles/4408091435412-Track-course-results)

---

## Attensi

*Đào tạo qua mô phỏng*

**Attensi cho nhân viên luyện một hành vi trong bối cảnh mô phỏng. Một lần thử tạo ra kết quả và phản hồi để người học điều chỉnh lần tiếp theo.** <sup>[[1](https://attensi.com/platform/ai-roleplay/), [2](https://attensi.com/platform/experiential-learning/)]</sup>

### Bắt đầu từ hành vi nào?

Doanh nghiệp xác định kỹ năng cần luyện, chẳng hạn tìm hiểu nhu cầu của khách hoặc thao tác đúng trên phần mềm mới. Chuyên gia nghiệp vụ xác định phản ứng phù hợp. Nhân viên tập xử lý và quản lý theo dõi những kỹ năng còn yếu. <sup>[[1](https://attensi.com/platform/ai-roleplay/), [2](https://attensi.com/platform/experiential-learning/), [3](https://attensi.com/platform/insights-analytics/)]</sup>

| Cấu trúc sản phẩm | |
|---|---|
| **Thiết kế bài tập** | Embla hỗ trợ biến mô tả công việc thành bản nháp có mục tiêu, tình huống và nhân vật. Người tạo có thể chỉnh độ khó, lời thoại và bối cảnh trước khi phân phối. <sup>[[4](https://attensi.com/platform/content-creation/)]</sup> |
| **Kiến thức và quyết định** | Attensi Skills dùng các bài ngắn có thể lặp lại. Trong tình huống phân nhánh, lựa chọn của nhân viên làm thay đổi diễn biến. Mô phỏng 3D còn cho phép luyện trong bối cảnh giống nơi làm việc. <sup>[[2](https://attensi.com/platform/experiential-learning/), [5](https://attensi.com/platform/experiential-learning/skills/)]</sup> |
| **Hội thoại và thao tác** | RealTalk cho người học đối thoại với nhân vật AI phản ứng theo câu trả lời. Với phần mềm, Attensi Process mô phỏng các bước thao tác, có thể bỏ gợi ý khi đánh giá độc lập. <sup>[[1](https://attensi.com/platform/ai-roleplay/), [2](https://attensi.com/platform/experiential-learning/), [6](https://attensi.com/platform/experiential-learning/process/)]</sup> |
| **Quản lý và phân tích** | Người quản lý có thể tổ chức chương trình, theo dõi số lần tự luyện, xem mức tiến bộ từ lần đầu đến lần tốt nhất và tìm phần còn yếu theo vai trò hoặc địa điểm. <sup>[[3](https://attensi.com/platform/insights-analytics/), [7](https://attensi.com/products/manager/)]</sup> |

> **Phạm vi triển khai**
>
> Hãng cho thử tạo và chơi tình huống hội thoại AI miễn phí. Hợp đồng doanh nghiệp tính theo năm và báo giá theo phạm vi. Mô phỏng càng bám sát một quy trình riêng, đội nghiệp vụ càng cần tham gia kiểm tra và cập nhật khi quy trình thay đổi. <sup>[[8](https://attensi.com/ai-info/)]</sup>

**Nguồn đối chiếu**

1. [Attensi · RealTalk](https://attensi.com/platform/ai-roleplay/)
2. [Attensi · Các hình thức mô phỏng](https://attensi.com/platform/experiential-learning/)
3. [Attensi · Insights](https://attensi.com/platform/insights-analytics/)
4. [Attensi · Tạo nội dung cùng Embla](https://attensi.com/platform/content-creation/)
5. [Attensi · Skills](https://attensi.com/platform/experiential-learning/skills/)
6. [Attensi · Process](https://attensi.com/platform/experiential-learning/process/)
7. [Attensi · Manager](https://attensi.com/products/manager/)
8. [Attensi · Mô hình triển khai và giá](https://attensi.com/ai-info/)

### Điểm mô phỏng cho biết điều gì?

**Sau nhiều lần tập, một nhân viên có thể đạt điểm cao. Họ sẽ xử lý ra sao nếu gặp tình huống mới mà không còn gợi ý?**

#### Ví dụ trong chính sản phẩm

Trong bản minh họa Guest Complaint của Attensi, người học gặp một vị khách đang bất bình. Mục tiêu là làm dịu tình huống và tránh hứa quá khả năng thực hiện. Hai yêu cầu này có thể xung đột khi người học muốn làm khách hài lòng ngay lập tức. <sup>[[1](https://attensi.com/)]</sup>

| Từ hành động đến bằng chứng | |
|---|---|
| **1. Ra quyết định** | Nhân viên chọn cách hỏi, giải thích và đề xuất hướng xử lý. Trong RealTalk, đối tác AI phản ứng theo những gì người học nói. Mỗi lượt kết thúc bằng điểm và phản hồi, tạo cơ hội thử một cách xử lý khác. <sup>[[2](https://attensi.com/platform/ai-roleplay/)]</sup> |
| **2. Đọc điểm tập** | Attensi so sánh kết quả lần đầu với lần tốt nhất. Nếu một người đạt 50, 90 rồi 65 điểm, cặp đầu và tốt nhất là 50 và 90. Ví dụ giả định này cho thấy vì sao cần xem thêm các lần thử sau. <sup>[[3](https://attensi.com/platform/insights-analytics/)]</sup> |
| **3. Kiểm tra ứng dụng** | Cơ quan Y tế Na Uy hướng dẫn nhân viên dùng trò chơi Forbedringspillet trên Attensi Skills để luyện cải tiến chất lượng. Cơ quan này gợi ý kết hợp trò chơi với công việc cải tiến đang diễn ra tại đơn vị. <sup>[[4](https://www.helsedirektoratet.no/forebygging-diagnose-og-behandling/pasientsikkerhet-prioritering-og-personell/pasientsikkerhet-og-kvalitetsforbedring/forbedringspillet-spill-deg-til-bedre-kunnskap-om-forbedringsarbeid)]</sup> |
| **4. Doanh số** | Trong trường hợp BSH, bài viết do Attensi đăng lại báo cáo chênh lệch doanh số thiết bị 26,2% khi so 10 cửa hàng được đào tạo với 10 cửa hàng không dùng ứng dụng. Bối cảnh là bán máy giặt cao cấp. <sup>[[5](https://attensi.com/customers/retail/gamified-training-boosts-bshs-appliance-sales-26-2/)]</sup> |

> **Giới hạn của bằng chứng**
>
> Bài viết về BSH chưa mô tả đủ cách phân nhóm và kiểm soát khuyến mại hay lưu lượng khách. Kết quả có giá trị tham khảo trong bối cảnh đó. Muốn biết kỹ năng có bền hay không, cần thêm lần kiểm tra sau một thời gian với tình huống mới hoặc quan sát công việc thật.

**Nguồn đối chiếu**

1. [Attensi · Các tình huống dùng thử](https://attensi.com/)
2. [Attensi · Phản hồi trong RealTalk](https://attensi.com/platform/ai-roleplay/)
3. [Attensi · Dữ liệu lần đầu và lần tốt nhất](https://attensi.com/platform/insights-analytics/)
4. [Helsedirektoratet · Forbedringspillet](https://www.helsedirektoratet.no/forebygging-diagnose-og-behandling/pasientsikkerhet-prioritering-og-personell/pasientsikkerhet-og-kvalitetsforbedring/forbedringspillet-spill-deg-til-bedre-kunnskap-om-forbedringsarbeid)
5. [Attensi / Retail TouchPoints · Thử nghiệm BSH](https://attensi.com/customers/retail/gamified-training-boosts-bshs-appliance-sales-26-2/)

---

## Duolingo

*Ứng dụng tự học*

**Duolingo sắp xếp bài học ngắn cho người tự học, chọn nội dung cần ôn và tạo lý do để họ quay lại. Ngoại ngữ là trọng tâm. Ứng dụng còn có Toán, Âm nhạc và Cờ vua.** <sup>[[1](https://investors.duolingo.com/static-files/f19d76fb-dee4-4f13-96ae-138ebfd0f2d3#page=8), [2](https://blog.duolingo.com/duolingo-101-how-to-learn-a-language-on-duolingo/)]</sup>

### Người học tự quyết định điều gì?

Người học chọn môn và điểm xuất phát. Với ngoại ngữ, họ có thể bắt đầu từ đầu hoặc làm bài xếp trình độ. Ứng dụng đề xuất bài kế tiếp theo giáo trình. Người dùng vẫn có thể chuyển sang phần luyện tập để tập trung vào một kỹ năng cụ thể. <sup>[[2](https://blog.duolingo.com/duolingo-101-how-to-learn-a-language-on-duolingo/), [3](https://blog.duolingo.com/guide-to-duolingo-practice-hub/)]</sup>

| Cấu trúc sản phẩm | |
|---|---|
| **Giáo trình** | Mỗi cụm bài tập trung vào một số chủ đề. Bài đầu có thể yêu cầu nhận ra một từ, bài sau yêu cầu tự viết từ đó. Độ khó tăng khi học viên phải tự tạo câu trả lời với ít gợi ý hơn. <sup>[[2](https://blog.duolingo.com/duolingo-101-how-to-learn-a-language-on-duolingo/)]</sup> |
| **Phản hồi và ôn** | Ứng dụng đưa lỗi trở lại ở cuối bài. Các bài luyện cá nhân hóa dùng độ chính xác và khoảng thời gian giữa các lần ôn để chọn phần từ vựng hoặc ngữ pháp cần luyện lại. <sup>[[4](https://blog.duolingo.com/spaced-repetition-for-learning/)]</sup> |
| **Luyện theo nhu cầu** | Mục Practice có các lựa chọn miễn phí như luyện nghe, nói và sửa lỗi tùy khóa. Ở môn cờ vua, Game Review cho người học xem lại các nước đi trong ván vừa chơi. <sup>[[3](https://blog.duolingo.com/guide-to-duolingo-practice-hub/), [5](https://blog.duolingo.com/chess-game-review/)]</sup> |
| **Duy trì thói quen** | Chuỗi ngày học tạo lý do quay lại. Nhiệm vụ đặt mục tiêu ngắn hạn. Bảng xếp hạng theo điểm kinh nghiệm (XP) tạo động lực cạnh tranh, đôi khi khiến người dùng ưu tiên hoạt động dễ kiếm điểm. <sup>[[6](https://blog.duolingo.com/how-duolingo-streak-builds-habit/), [7](https://blog.duolingo.com/time-spent-learning-well/)]</sup> |

> **Miễn phí và thu phí**
>
> Ứng dụng có thuê bao, quảng cáo và mua vật phẩm trong ứng dụng. Thư cổ đông quý III/2026 thông báo kế hoạch ngừng bán mới gói Max và mở rộng Video Call sang Super. Đây là thông báo chuyển đổi. Quyền sử dụng cụ thể có thể khác giữa các tài khoản. <sup>[[8](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069692/duol-20260930.htm), [9](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)]</sup>

**Nguồn đối chiếu**

1. [Duolingo · Báo cáo thường niên 2025](https://investors.duolingo.com/static-files/f19d76fb-dee4-4f13-96ae-138ebfd0f2d3#page=8)
2. [Duolingo · Chọn trình độ và học theo bài](https://blog.duolingo.com/duolingo-101-how-to-learn-a-language-on-duolingo/)
3. [Duolingo · Mục Practice](https://blog.duolingo.com/guide-to-duolingo-practice-hub/)
4. [Duolingo · Ôn cách quãng](https://blog.duolingo.com/spaced-repetition-for-learning/)
5. [Duolingo · Xem lại ván cờ](https://blog.duolingo.com/chess-game-review/)
6. [Duolingo · Chuỗi ngày học](https://blog.duolingo.com/how-duolingo-streak-builds-habit/)
7. [Duolingo · Cách khuyến khích tiến bộ](https://blog.duolingo.com/time-spent-learning-well/)
8. [SEC · Duolingo, báo cáo quý III/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069692/duol-20260930.htm)
9. [SEC · Duolingo, thư cổ đông quý III/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)

### Duy trì thói quen có đồng nghĩa với tiến bộ?

**Chuỗi ngày học cho biết người dùng duy trì thói quen ra sao. Để kết luận về kỹ năng, cần xem họ làm được gì khi gặp một nhiệm vụ mới.**

#### Vì sao hai người có cùng số XP vẫn tiến bộ khác nhau?

Người thứ nhất làm lại bài quen. Người thứ hai tiến sang bài mới khó hơn. Duolingo từng mô tả cách họ điều chỉnh nhiệm vụ và phần thưởng để khuyến khích tiến lên trong giáo trình, sau khi nhận thấy người dùng có thể dồn việc kiếm XP vào cuối tháng. <sup>[[1](https://blog.duolingo.com/time-spent-learning-well/)]</sup>

| Từ dữ liệu trên ứng dụng đến kiểm tra kỹ năng | |
|---|---|
| **1. Thói quen** | Streak đếm chuỗi ngày học. Bảng xếp hạng dùng XP để xếp người học theo số điểm họ tích lũy trong tuần. <sup>[[1](https://blog.duolingo.com/time-spent-learning-well/), [2](https://blog.duolingo.com/how-duolingo-streak-builds-habit/), [3](https://blog.duolingo.com/duolingo-leagues-leaderboards/)]</sup> |
| **2. Tiến độ** | Duolingo Score cho biết vị trí trong giáo trình gắn với Khung tham chiếu châu Âu (CEFR). Kết quả kỳ thi Duolingo English Test được xác định riêng. <sup>[[4](https://blog.duolingo.com/duolingo-score/)]</sup> |
| **3. Nghiên cứu nhỏ** | Loewen và cộng sự theo dõi 9 người học tiếng Thổ Nhĩ Kỳ trong một học kỳ. Nhóm có tiến bộ, đồng thời ghi nhận động lực thất thường và sự khó chịu với một số học liệu. Nghiên cứu công bố năm 2019, trên phiên bản cũ. <sup>[[5](https://doi.org/10.1017/S0958344019000065)]</sup> |
| **4. So sánh ba nhóm** | Kim và cộng sự (2026) theo dõi 183 người mới học tiếng Pháp trong 16 tuần. Ba nhóm học trên lớp, chỉ dùng ứng dụng và kết hợp có mức tiến bộ gần nhau ở phần lớn phép đo. Nhóm kết hợp tiến bộ hơn ở cách dùng “tu” và “vous”. <sup>[[6](https://doi.org/10.1017/S0272263126101521)]</sup> |

> **Phạm vi kết luận**
>
> Nghiên cứu tiếng Pháp nhận tài trợ từ chương trình nghiên cứu của Duolingo. Trong nghiên cứu bán thực nghiệm này, giáo trình và thời lượng giữa các lớp còn khác nhau. Kết quả ủng hộ khả năng tiến bộ ở người mới học trong bối cảnh này. Chưa thể khái quát cho mọi ngoại ngữ, trình độ hoặc khả năng giao tiếp ngoài đời. <sup>[[6](https://doi.org/10.1017/S0272263126101521)]</sup>

**Nguồn đối chiếu**

1. [Duolingo · Time Spent Learning Well](https://blog.duolingo.com/time-spent-learning-well/)
2. [Duolingo · Cơ chế duy trì chuỗi ngày](https://blog.duolingo.com/how-duolingo-streak-builds-habit/)
3. [Duolingo · Bảng xếp hạng hằng tuần](https://blog.duolingo.com/duolingo-leagues-leaderboards/)
4. [Duolingo · Cách hiểu Duolingo Score](https://blog.duolingo.com/duolingo-score/)
5. [Loewen và cộng sự (2019) · ReCALL](https://doi.org/10.1017/S0958344019000065)
6. [Kim và cộng sự (2026) · Nghiên cứu tiếng Pháp](https://doi.org/10.1017/S0272263126101521)
