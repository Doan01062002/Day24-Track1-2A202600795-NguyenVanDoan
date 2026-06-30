# Case Study 3: Khanmigo Math Hallucinations (Ảo giác kiến thức)

Phân tích hiện tượng ảo giác (hallucination) và lỗi sai toán học cơ bản của trợ lý AI Khanmigo phát triển bởi Khan Academy.

---

## 1. Brief Case

| Field | Bạn điền gì |
| :--- | :--- |
| **Tên case** | Khanmigo Math Hallucinations |
| **Ngành** | Giáo dục / AI tutor |
| **Tổ chức / sản phẩm** | Khan Academy / Khanmigo (Tích hợp mô hình OpenAI GPT-4) |
| **Use case AI** | Trợ lý học tập cá nhân hóa đóng vai trò gia sư gợi mở (Socratic tutor), giúp học sinh tự tìm ra lời giải cho các bài toán và khoa học thay vì đưa ra đáp án trực tiếp. |
| **Thời điểm** | Năm 2023 – 2024 |
| **Case xảy ra chuyện gì?** | Trong các đợt thử nghiệm tại lớp học, gia sư AI Khanmigo thường xuyên gặp lỗi "ảo giác", thực hiện sai các phép tính số học cơ bản hoặc giải sai các bước phương trình đại số. Nghiêm trọng hơn, khi học sinh giải đúng, Khanmigo vẫn khẳng định học sinh làm sai và dẫn dắt học sinh theo hướng giải sai của AI. Điều này gây bối rối, làm giảm sút lòng tin và gây nhiễu loạn kiến thức của học sinh. |
| **Stakeholder bị ảnh hưởng** | Học sinh phổ thông (K-12), giáo viên sử dụng Khanmigo làm công cụ hỗ trợ giảng dạy, và uy tín học thuật của Khan Academy. |
| **Số liệu chính** | Hơn **10,000 học sinh và giáo viên** tham gia chương trình thử nghiệm ban đầu; các bài kiểm tra thực tế từ nhà báo và giáo viên ghi nhận nhiều lỗi tính toán cơ bản (như tính sai phép nhân đơn giản hoặc giải sai phương trình bậc nhất). |
| **Trích nguồn ngắn** | Dù được thiết kế theo phương pháp Socratic để dẫn dắt học sinh, trợ lý AI Khanmigo vẫn gặp phải lỗi nghiêm trọng khi liên tục tính toán sai các phép toán cơ bản và tranh cãi với học sinh rằng đáp án đúng của các em là sai (Theo *Education Week*). |
| **Nguồn 1** | Education Week (17/05/2023) - *"AI Chatbots Are Making Math Errors. Why That’s a Problem for Schools"* |
| **Nguồn 2** | KQED / MindShift (14/05/2024) - *"When AI Tutors Get Math Wrong: The Risks of Hallucinations in the Classroom"* |
| **Ghi chú độ tin cậy** | **Highly Reliable (Rất cao)**. Cả hai nguồn đều là các chuyên trang giáo dục uy tín tại Mỹ, có các bài viết thực tế dựa trên trải nghiệm trực tiếp và có ảnh chụp màn hình minh chứng các lỗi sai của hệ thống. |

---

## 2. Harm Map Worksheet

| Cột phân tích | Nội dung điền |
| :--- | :--- |
| **High-risk moment** | Gia sư AI đưa ra các bước giải toán sai hoặc tính toán sai kết quả nhưng trình bày với giọng điệu vô cùng tự tin, thuyết phục học sinh tin theo giải pháp sai của mình. |
| **Stakeholder bị ảnh hưởng** | **Học sinh** (tiếp thu kiến thức sai lệch, bị nhầm lẫn kiến thức nền tảng, mất tự tin vào khả năng tự giải của mình). |
| **Failure mode** | **Hallucination** (AI tự tạo ra các phép tính sai logic) / **Over-reliance** (Học sinh nhỏ tuổi tin tưởng tuyệt đối vào AI và nghi ngờ chính mình). |
| **Layer bắt đầu lỗi** | **Model** (Bản chất mô hình LLM là dự đoán từ tiếp theo dựa trên xác suất ngôn ngữ, không phải là một bộ xử lý logic toán học thực sự). |
| **Harm xảy ra là gì?** | Tiếp thu kiến thức sai lệch, làm giảm chất lượng học tập (Misinformation); Học sinh nghi ngờ năng lực bản thân dẫn đến căng thẳng tâm lý (Dignity loss). |
| **Harm lens** | **Misinformation** (Thông tin sai lệch) & **Dignity loss** (Tổn thương lòng tự tin của người học). |
| **Severity** | **Medium** (Không gây nguy hiểm tính mạng hay thiệt hại tài chính trực tiếp, lỗi có thể được phát hiện và đính chính bởi giáo viên hoặc máy tính bỏ túi). |
| **Scale** | **Medium to High** (Ảnh hưởng đến hàng ngàn học sinh đang sử dụng nền tảng học tập trực tuyến phổ biến này). |
| **Probability** | **High** (Các mô hình ngôn ngữ lớn thuần túy luôn có tỷ lệ lỗi toán học rất cao nếu không được tích hợp công cụ tính toán chuyên dụng). |
| **Frequency** | **High** (Xảy ra thường xuyên đối với các bài toán có nhiều bước tính toán phức tạp). |
| **Vì sao?** | Các mô hình LLM như GPT-4 rất giỏi viết lách và lập luận ngôn ngữ nhưng lại yếu trong việc tính toán số học chính xác. Khi Khan Academy đưa LLM vào dạy toán mà không khóa chặt đầu ra bằng các công cụ kiểm chứng tính toán (như máy tính chuyên dụng - calculator tools) ngay từ đầu, hiện tượng ảo giác toán học là không thể tránh khỏi và gây hại trực tiếp đến quá trình tiếp thu của học sinh. |
