# Case Study 1: LAUSD Ed & AllHere Collapse (Sụp đổ công nghệ & Rủi ro dữ liệu)

Phân tích sự cố chatbot trợ lý học tập "Ed" của Học khu Los Angeles (LAUSD) ngừng hoạt động đột ngột do đối tác phát triển AllHere Education phá sản.

---

## 1. Brief Case

| Field | Bạn điền gì |
| :--- | :--- |
| **Tên case** | LAUSD Ed & AllHere Collapse |
| **Ngành** | Giáo dục / AI tutor |
| **Tổ chức / sản phẩm** | Los Angeles Unified School District (LAUSD) & AllHere Education (Ed AI) |
| **Use case AI** | Trợ lý học tập cá nhân hóa bằng AI dưới dạng chatbot, được thiết kế để hỗ trợ học sinh và phụ huynh theo dõi điểm số, chuyên cần, và gợi ý các tài nguyên học tập phù hợp. |
| **Thời điểm** | Tháng 3 năm 2024 (Ra mắt) – Tháng 6 năm 2024 (Ngừng hoạt động) |
| **Case xảy ra chuyện gì?** | Chỉ 3 tháng sau khi ra mắt hoành tráng cho 500,000 học sinh, đối tác phát triển AllHere Education đột ngột cạn kiệt tài chính, sa thải hầu hết nhân viên và nộp đơn phá sản theo Chương 7 vào tháng 7/2024. Hệ thống AI "Ed" bị ngắt kết nối hoàn toàn. Vụ việc kéo theo cuộc điều tra của FBI đối với ban lãnh đạo học khu và người sáng lập AllHere bị khởi tố hình sự vì tội lừa đảo tài chính vào tháng 11/2024. |
| **Stakeholder bị ảnh hưởng** | Học sinh và phụ huynh tại học khu LAUSD, ban lãnh đạo học khu, người đóng thuế tại địa phương. |
| **Số liệu chính** | Hợp đồng trị giá **6 triệu USD** (học khu đã thanh toán khoảng **3 triệu USD** trước khi sụp đổ); phục vụ hơn **500,000 học sinh**; CEO AllHere bị cáo buộc lừa đảo huy động vốn **10 triệu USD** từ các nhà đầu tư. |
| **Trích nguồn ngắn** | AllHere Education sa thải phần lớn nhân sự và ngừng hoạt động vào tháng 6 năm 2024, khiến chatbot AI giáo dục trị giá hàng triệu đô của học khu LAUSD bị đóng cửa đột ngột và làm dấy lên các lo ngại nghiêm trọng về bảo mật thông tin học sinh (Theo *Los Angeles Times* & *EdWeek*). |
| **Nguồn 1** | Los Angeles Times (14/06/2024) - *"LAUSD's AI student adviser Ed goes dark after tech partner collapses"* |
| **Nguồn 2** | U.S. Department of Justice (19/11/2024) - *"Founder And Former CEO Of Edtech Startup Charged With Securities And Wire Fraud"* |
| **Ghi chú độ tin cậy** | **Highly Reliable (Rất cao)**. Nguồn 1 là cơ quan báo chí địa phương uy tín bám sát sự kiện và thực hiện phỏng vấn trực tiếp. Nguồn 2 là thông cáo báo chí chính thức từ Bộ Tư pháp Hoa Kỳ (DOJ) về việc khởi tố hình sự cựu CEO AllHere. Không có sự mâu thuẫn về số liệu. |

---

## 2. Harm Map Worksheet

| Cột phân tích | Nội dung điền |
| :--- | :--- |
| **High-risk moment** | Nhà cung cấp giải pháp AI bên thứ ba đột ngột tuyên bố phá sản, dừng hoạt động và thanh lý tài sản mà không có kế hoạch chuyển giao công nghệ hoặc bàn giao dữ liệu an toàn. |
| **Stakeholder bị ảnh hưởng** | **Học sinh & Phụ huynh** (mất công cụ hỗ trợ, đối mặt nguy cơ lộ dữ liệu nhạy cảm); **Học khu LAUSD** (thất thoát tài chính công, mất uy tín trước công chúng). |
| **Failure mode** | **Escalation failure** (Học khu không có phương án dự phòng khi hệ thống sụp đổ) / **Privacy leak** (Nguy cơ rò rỉ thông tin cá nhân của trẻ em trong quá trình thanh lý tài sản của startup). |
| **Layer bắt đầu lỗi** | **UX / Safety** (Quy trình thẩm định năng lực nhà cung cấp của học khu bị lỗi; thiết kế hệ thống thiếu cơ chế lưu trữ độc lập hoặc chuyển giao quyền kiểm soát). |
| **Harm xảy ra là gì?** | Gián đoạn nghiêm trọng dịch vụ hỗ trợ học tập của học sinh (Opportunity loss); Thất thoát 3 triệu USD ngân sách công (Financial harm); Rủi ro rò rỉ dữ liệu cá nhân của hơn 500,000 học sinh cho các bên thứ ba trong quá trình phá sản (Privacy loss). |
| **Harm lens** | **Privacy loss** (Mất an toàn dữ liệu) & **Opportunity loss** (Mất cơ hội tiếp cận công cụ học tập). |
| **Severity** | **High** (Tổn thất tài chính công lớn, đe dọa trực tiếp quyền riêng tư của hàng trăm ngàn trẻ em dưới 13 tuổi). |
| **Scale** | **High** (Tác động đến toàn bộ học khu lớn thứ hai nước Mỹ với hơn 500,000 học sinh). |
| **Probability** | **Medium** (Rủi ro startup Edtech phá sản là khá phổ biến nếu mô hình kinh doanh phụ thuộc vào dòng vốn đầu tư mạo hiểm). |
| **Frequency** | **Low** (Sự cố sụp đổ hoàn toàn chỉ xảy ra một lần, nhưng hậu quả pháp lý và bảo mật kéo dài nhiều năm). |
| **Vì sao?** | Việc ký hợp đồng với một startup chưa có nền tảng tài chính bền vững và không thiết lập các điều khoản ràng buộc về quyền sở hữu mã nguồn/dữ liệu khi phá sản đã khiến học khu hoàn toàn bị động, mất trắng số tiền đã đầu tư và đặt dữ liệu học sinh vào tình trạng nguy hiểm khi hệ thống đột ngột ngừng hoạt động. |
