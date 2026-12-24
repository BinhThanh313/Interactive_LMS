# VinInsight

> Nghiên cứu nhu cầu và khả năng triển khai tại VinSmart Future

Đề xuất thử nghiệm cho Khối Phần mềm dùng chung  •  20/12/2026

## Quyết định đề xuất

Thử nghiệm VinInsight với một nhóm phân tích nghiệp vụ (BA) và hai đơn vị kinh doanh (P&L). Mục tiêu là giúp BA nhận ra khi nào hai đơn vị có thể dùng chung một chức năng, đồng thời chỉ ra những khác biệt cần giữ riêng.

Chỉ mở rộng sau khi so sánh với cách xử lý hiện tại. Nếu công cụ sẵn có giải quyết được vấn đề với ít công sức hơn, ưu tiên cấu hình công cụ đó.

## Ba kết luận chính


| Câu hỏi | Kết luận từ nghiên cứu |
| --- | --- |
| Có nhu cầu thực tế? | Vingroup xác định dịch vụ dùng chung là một mảng trọng tâm. Vinpearl và Vinhomes đã công bố các hoạt động tự động hóa. Chưa xác định được VSF có bỏ sót nhu cầu hay đầu tư trùng lặp hay không. [1–3] |
| Thị trường đã làm gì? | UiPath Automation Hub đã tiếp nhận ý tưởng, liên kết các ý tưởng tương tự và tính lợi ích dự kiến. Bốn sản phẩm khác cung cấp các phương pháp bổ sung để đo quy trình, đánh giá nhu cầu và rà soát ứng dụng. [4–10] |
| VinInsight có thể đóng góp gì? | Giúp BA đối chiếu phản ánh tiếng Việt với quy trình và danh mục phần mềm được phép tra cứu. Mỗi đề xuất đi kèm bằng chứng, ngoại lệ và câu hỏi còn thiếu để người phụ trách quyết định. |

## Phạm vi và phương pháp

Nghiên cứu tại bàn dựa trên ba công bố doanh nghiệp và bảy tài liệu của nhà cung cấp. Báo cáo đối chiếu từng chức năng với quyết định mà BA cần đưa ra. Nguồn được đánh số và gắn liên kết ở mục 05.

Chưa phỏng vấn nhân viên, truy cập hệ thống VSF hay thử nghiệm trực tiếp các sản phẩm thương mại. Các tình huống, ngưỡng đánh giá và kế hoạch thử nghiệm do tác giả đề xuất. VinInsight là tên dự án cá nhân.

# 01   Nhu cầu tại VSF và các P&L

> Có cơ sở để khảo sát khả năng dùng chung. Mức độ trùng lặp và chi phí xử lý hiện tại vẫn cần đo tại từng đơn vị.

## Bằng chứng công khai và giới hạn suy luận


| Nguồn | Điều đã công bố | Điều cần kiểm chứng |
| --- | --- | --- |
| Vingroup, báo cáo 2025 [1] | VSF hướng tới nền tảng hợp nhất. Dịch vụ dùng chung cho quản trị sản xuất kinh doanh là một trong ba mảng trọng tâm. | VSF đang tiếp nhận yêu cầu qua đâu? Ai kiểm tra chức năng tương tự giữa các đơn vị trước khi duyệt dự án? |
| Vinpearl, bản cáo bạch, tr. 70 [2] | Vinpearl mô tả robot kế toán hạch toán doanh thu, chi phí và báo cáo quản trị tự động theo thời gian thực. | Những loại chứng từ và ngoại lệ nào còn cần xử lý thủ công? Có thể dùng lại bộ phận nào của giải pháp? |
| Vinhomes, báo cáo 2024 [3] | VPMS kết nối nhiều hệ thống để tiếp nhận phản ánh khách hàng. Vinhomes cũng số hóa báo cáo vận hành và giảm kiểm đếm giấy ở công trường. | Phản ánh khách hàng khác với sáng kiến của nhân viên. Cần xác minh hai luồng này có chung công cụ hoặc người tiếp nhận hay không. |

Hai công bố của P&L mô tả năng lực tại thời điểm báo cáo. Không có căn cứ từ các nguồn này để quy các hệ thống đó cho VSF hoặc kết luận chúng đang được dùng trên toàn tập đoàn.

## Ba giả thuyết có thể bác bỏ


| Giả thuyết | Cách kiểm tra | Dấu hiệu cần đổi hướng |
| --- | --- | --- |
| H1. BA phải hỏi lại nhiều lần | Đếm số lượt hỏi bổ sung trong 20 hồ sơ gần nhất và phân loại lý do. | Phần lớn thời gian chờ do phê duyệt, yêu cầu đầu vào đã đủ. |
| H2. Nhiều P&L cần cùng chức năng | So sánh bước xử lý, đầu vào, quy tắc và đầu ra giữa hai P&L. | Chỉ giống tên nghiệp vụ, quy tắc và đầu ra khác hẳn. |
| H3. Khó tìm phần mềm đã có | Cho BA tìm mô-đun trong danh mục hiện tại, ghi thời gian và kết quả. | BA đã tìm đúng nhanh. Nút thắt là quyền tích hợp hoặc thiếu chủ sở hữu. |

# 02   Thị trường giải quyết ra sao?

> UiPath Automation Hub là đối chiếu gần nhất cho khâu tiếp nhận và đánh giá cơ hội tự động hóa.

## Năm sản phẩm, năm cách tiếp cận


| Sản phẩm | Cách xử lý đã có tài liệu | Hàm ý cho VinInsight |
| --- | --- | --- |
| UiPath Automation Hub [4–6] | Nhân viên gửi ý tưởng tự động hóa. Người có quyền liên kết ý tưởng tương tự. Công cụ đánh giá tiềm năng và ước tính giờ hoặc giá trị tiết kiệm hằng năm. | Dùng làm chuẩn đối chiếu. Cần chứng minh phỏng vấn thích ứng giúp thu thập thông tin tốt hơn biểu mẫu. |
| Microsoft Power Automate [7] | Process Mining phân tích nhật ký sự kiện. Task Mining dùng bản ghi thao tác để hiểu các bước thực hiện công việc. | Lời kể là đầu mối ban đầu. Khi có dữ liệu được phép sử dụng, đối chiếu thời lượng và ngoại lệ với hoạt động thực tế. |
| ServiceNow Demand Management [8] | Các bên liên quan đánh giá nhu cầu theo danh mục. Điểm đánh giá được tập hợp trong Demand Workbench để xem xét. | Nếu VSF đã có đầu mối xét duyệt, chuyển bản phân tích đến đó và lưu mã hồ sơ gốc. |
| SAP LeanIX [9] | Rà soát ứng dụng theo năng lực nghiệp vụ, vòng đời, mức phù hợp chức năng và kỹ thuật. Có thể phân bổ chi phí theo đơn vị. | Một tên ứng dụng tương tự chưa đủ để kết luận dùng lại được. Cần kiểm tra vòng đời, giới hạn và chủ sở hữu. |
| Jira Product Discovery [10] | Gắn phản hồi và dữ liệu hỗ trợ với ý tưởng để đội sản phẩm có căn cứ thảo luận thứ tự ưu tiên. | Cho người duyệt mở lại bằng chứng gốc và nhận biết nhiều phản ánh của cùng một nhóm. |

## Điểm cần lưu ý khi so sánh

Tài liệu UiPath xác nhận người duyệt có thể tìm và liên kết ý tưởng tương tự. Nguồn [5] chưa đủ để kết luận về khả năng tự động phân cụm tiếng Việt. Tương tự, việc một tính năng không xuất hiện trong trang đã đọc không chứng minh sản phẩm thiếu tính năng đó.

Ưu tiên kiểm tra công cụ VSF đã có quyền sử dụng. Khi chưa biết phiên bản, cấu hình, chi phí và chất lượng dữ liệu nội bộ, chưa thể kết luận tự phát triển rẻ hơn mua hoặc tích hợp.

# 03   Giá trị khác biệt cần chứng minh

> VinInsight giúp BA trả lời câu hỏi “Hai yêu cầu này có thể dùng chung bước nào và vì sao?”

## Tình huống minh họa với hai P&L giả lập

Đơn vị A đề nghị tự động đọc hóa đơn PDF từ email. Đơn vị B đã nhận hóa đơn XML nhưng mất nhiều thời gian để kiểm tra mã nhà cung cấp và phát hiện chứng từ trùng. Cả hai cùng ghi “nhập hóa đơn thủ công” trong phiếu yêu cầu.

Nếu gom hai yêu cầu theo từ khóa rồi đề xuất OCR cho cả hai, hệ thống sẽ bỏ qua dữ liệu có cấu trúc của B. VinInsight cần hỏi người dùng về bước thực sự mất thời gian, định dạng đầu vào và cách xử lý khi thông tin sai.


| Bước phân tích | Kết quả BA cần nhìn thấy |
| --- | --- |
| Tách phần riêng | A cần thử đọc PDF với mẫu chứng từ thực tế. B có thể dùng bộ đọc XML. Mỗi đơn vị giữ quy trình phê duyệt riêng. |
| Tìm phần chung | Cả hai cần chuẩn hóa mã nhà cung cấp và kiểm tra trùng. Chỉ đề xuất dùng chung khi hai bên thống nhất khóa nhận dạng và quy tắc ngoại lệ. |
| Kiểm tra phần mềm | Hiển thị tài liệu và chủ sở hữu của dịch vụ phù hợp. Nếu không tìm được bằng chứng, ghi “chưa xác minh” và chuyển câu hỏi cho người phụ trách. |
| Trình BA quyết định | BA có thể tách nhóm, xác nhận phần dùng chung hoặc bác bỏ gợi ý. Lưu lý do và liên kết tới từng câu trả lời làm căn cứ. |

## Ba lựa chọn triển khai

Cấu hình công cụ hiện có nếu điểm yếu chỉ là thiếu trường dữ liệu hoặc thiếu một bước duyệt. Kiểm tra phương án này đầu tiên bằng một biểu mẫu có cấu trúc.

Tích hợp VinInsight nếu cổng yêu cầu đang hoạt động tốt nhưng BA phải đối chiếu thủ công. Ưu tiên cách này khi có thể giữ nguyên hồ sơ và quy trình phê duyệt.

Xây ứng dụng độc lập khi đã xác nhận chưa có công cụ phù hợp, có đơn vị chịu trách nhiệm vận hành và lợi ích thử nghiệm đủ lớn để bù chi phí duy trì.

# 04   Kế hoạch kiểm chứng trong 10 ngày

> Thử cùng một bộ hồ sơ với cách xử lý hiện tại và VinInsight. Đo thời gian, chất lượng quyết định và lỗi gộp nhầm.


| Thời gian | Người tham gia và việc cần làm | Đầu ra |
| --- | --- | --- |
| Ngày 1–2 | Hai BA, bốn nhân viên từ hai P&L và một chủ hệ thống cùng mô tả lần xử lý gần nhất. Xác định kênh tiếp nhận, công cụ và bước chờ. | Sơ đồ quy trình hiện tại và phương án đối chứng. |
| Ngày 3–4 | Chọn 20 hồ sơ đã ẩn danh nếu được phép. Hai BA đánh dấu độc lập phần dùng chung, phần riêng và trường hợp thiếu dữ liệu. | Bộ tham chiếu thống nhất sau khi xử lý bất đồng. |
| Ngày 5–7 | Dựng bản mẫu phỏng vấn tiếng Việt, đối chiếu hồ sơ và xuất phiếu phân tích có dẫn chứng. Kiểm tra cả tình huống giống tên nhưng khác nghiệp vụ. | Bản demo và nhật ký lỗi. |
| Ngày 8–10 | Chia ngẫu nhiên hồ sơ thành hai nhóm. Mỗi BA dùng hai phương pháp trên hai nhóm khác nhau, BA còn lại làm ngược lại. | Bảng so sánh theo từng hồ sơ và quyết định tiếp tục hoặc dừng. |

## Ngưỡng đề xuất trước khi chạy thử


| Chỉ số | Cách tính | Mục tiêu thăm dò |
| --- | --- | --- |
| Thời gian BA | Trung vị số phút thao tác từ lúc mở đến khi chốt phiếu, gồm cả thời gian sửa gợi ý. | Giảm ít nhất 20% so với đối chứng. |
| Độ chính xác khi gợi ý dùng chung | Số gợi ý được BA xác nhận đúng chia cho tổng số gợi ý. Báo riêng số cơ hội bị bỏ sót. | Ít nhất 8/10 gợi ý đúng. Nếu dưới 10 gợi ý, thu thêm mẫu. |
| Khả năng truy vết | Đếm kết luận có tài liệu hoặc câu trả lời gốc mà người duyệt có quyền xem. | Mọi đề xuất dùng lại đều có nguồn. |

Chỉ mở rộng thử nghiệm nếu cả ba mục tiêu đạt và không lộ thông tin giữa các đơn vị. Với mẫu nhỏ và BA đã đọc hồ sơ, kết quả có thể chịu ảnh hưởng của trí nhớ. Kiểm tra lại trên hồ sơ mới trước khi quyết định đầu tư. Dữ liệu giả lập chỉ kiểm tra được chức năng.

# 05   Câu hỏi phỏng vấn và nguồn

## Bốn câu hỏi để bắt đầu khảo sát

1. Với nhân viên P&L, lần gần nhất anh/chị phải làm lại một thao tác là khi nào? Bước nào mất thời gian nhất và có thể xem một ví dụ đã ẩn thông tin không?

2. Với BA, hãy chọn một yêu cầu vừa hoàn thành. Anh/chị đã hỏi bổ sung điều gì, mất bao lâu để xử lý và bao lâu để chờ phản hồi?

3. Với chủ hệ thống, gần đây có đơn vị nào hỏi dùng lại chức năng đã có? Điều kiện nào khiến anh/chị đồng ý hoặc từ chối?

4. Với quản lý, bằng chứng nào có thể làm anh/chị đổi quyết định từ xây mới sang dùng lại hoặc cải tiến quy trình?

## Tài liệu tham khảo

Chọn tên tài liệu để mở nguồn. Ngày tra cứu 21/12/2026. Các tài liệu sản phẩm mô tả tính năng do nhà cung cấp công bố, chưa phải phép đo độc lập về hiệu quả.

1. [Vingroup • Báo cáo thường niên 2025, tr. 50–51](https://ircdn.vingroup.net/storage/Uploads/0_Bao%20cao%20thuong%20nien/2025/VIE_Vingroup%20AR25_Chap%201-6_260507.pdf#page=26)  
   Vai trò của VSF và ba mảng sản phẩm trọng tâm.

2. [Vinpearl • Bản cáo bạch chào bán cổ phiếu ra công chúng, tr. 70](https://www.ssi.com.vn/upload/files/NganHangDauTu/%5BVinpearl%5D_Ba%CC%89n_ca%CC%81o_ba%CC%A3ch_cha%CC%80o_ba%CC%81n_2024-1-243%20-%20P1.pdf#page=70)  
   Hệ thống vận hành và hỗ trợ dùng chung. Bản lưu trên trang SSI.

3. [Vinhomes • Báo cáo thường niên 2024, chương 4](https://gcp-cdn.vinhomes.vn/cms-data/VIE_Vinhomes%20AR%202024_250411_compressed.pdf#page=44)  
   VPMS, số hóa báo cáo vận hành và quản lý vật tư thiết bị.

4. [UiPath • Automation Hub — Submit a new idea](https://docs.uipath.com/automation-hub/automation-cloud/latest/user-guide/submit-an-idea)  
   Quy trình gửi ý tưởng tự động hóa từ công việc lặp lại.

5. [UiPath • Automation Hub — About Information](https://docs.uipath.com/automation-hub/automation-cloud/latest/user-guide/updating-the-idea-about-information)  
   Quyền tìm và liên kết các ý tưởng tương tự.

6. [UiPath • Automation Hub — Detailed Assessment Algorithm](https://docs.uipath.com/automation-hub/automation-cloud/latest/user-guide/information-about-the-detailed-assessment-algorithm)  
   Cách ước tính tiềm năng tự động hóa và số giờ tiết kiệm.

7. [Microsoft Learn • Overview of process mining and task mining in Power Automate](https://learn.microsoft.com/power-automate/process-advisor-overview)  
   Nguồn dữ liệu cho phân tích quy trình và tác vụ.

8. [ServiceNow • How do I evaluate demands using ServiceNow?](https://www.servicenow.com/community/s/cgfwn76974/attachments/cgfwn76974/strategic-portfolio-management-forum/39875/1/demand-evaluation.pdf#page=3)  
   Hướng dẫn đánh giá và hiển thị điểm nhu cầu trong Demand Workbench.

9. [SAP LeanIX • Application Rationalization](https://www.leanix.net/en/use-cases/application-rationalization)  
   Tiêu chí rà soát ứng dụng theo năng lực, vòng đời và mức phù hợp.

10. [Atlassian • Jira Product Discovery — What are insights?](https://support.atlassian.com/jira-product-discovery/docs/what-are-insights/)  
   Gắn bằng chứng với ý tưởng để hỗ trợ thảo luận ưu tiên.
