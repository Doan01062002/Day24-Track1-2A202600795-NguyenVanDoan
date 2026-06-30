# Case Study 2: Texas STAAR AI Grading Spike (Chấm điểm tự động cứng nhắc)

Phân tích hệ thống chấm bài tự luận tự động bằng AI (Automated Scoring Engine) của bang Texas năm 2024 dẫn đến tỷ lệ điểm 0 tăng vọt bất thường ở môn viết.

---

## 1. Brief Case

| Field | Bạn điền gì |
| :--- | :--- |
| **Tên case** | Texas STAAR AI Grading Spike |
| **Ngành** | Giáo dục / AI tutor (AI chấm điểm - AI Assessor) |
| **Tổ chức / sản phẩm** | Texas Education Agency (TEA) / Automated Scoring Engine (ASE) |
| **Use case AI** | Tự động chấm điểm các câu trả lời tự luận ngắn và bài viết mở trong kỳ thi đánh giá năng lực học sinh bang Texas (STAAR). |
| **Thời điểm** | Mùa xuân năm 2024 |
| **Case xảy ra chuyện gì?** | Bang Texas áp dụng rộng rãi công nghệ AI để chấm điểm bài viết tự luận của học sinh nhằm cắt giảm chi phí. Ngay sau đó, kết quả thi ghi nhận số lượng học sinh bị điểm 0 (zero score) ở phần viết tăng đột biến trên toàn bang. Giáo viên và phụ huynh cáo buộc thuật toán AI quá máy móc, không có khả năng hiểu các cách diễn đạt sáng tạo, ngôn ngữ phi chuẩn hoặc lỗi chính tả nhỏ của học sinh, dẫn đến việc đánh trượt oan hàng loạt. |
| **Stakeholder bị ảnh hưởng** | Học sinh phổ thông tại Texas (đối mặt nguy cơ phải học lại lớp hoặc không đủ điều kiện tốt nghiệp), giáo viên, phụ huynh học sinh và các học khu lớn tại Texas. |
| **Số liệu chính** | Khoảng **35% học sinh** trên toàn bang nhận điểm 0 ở phần viết năm 2024 (tăng từ mức 30% của năm 2023, tương đương tăng thêm khoảng **140,000 học sinh** bị điểm 0); Hệ thống giúp bang tiết kiệm khoảng **15-20 triệu USD** chi phí thuê giám khảo con người. |
| **Trích nguồn ngắn** | Quyết định thay thế giám khảo con người bằng công cụ chấm thi AI của Texas đã dẫn đến tỷ lệ điểm tuyệt đối 0 tăng vọt lên 35% đối với các bài luận của học sinh, gây ra sự lo ngại sâu sắc từ các nhà giáo dục về tính công bằng của công nghệ này (Theo *The Texas Tribune*). |
| **Nguồn 1** | The Texas Tribune (09/04/2024) - *"Texas’ new STAAR test grader is an AI chatbot. Educators are worried."* |
| **Nguồn 2** | Texas Standard (24/07/2024) - *"Why did so many Texas students get a zero on the STAAR writing test this year?"* |
| **Ghi chú độ tin cậy** | **Highly Reliable (Rất cao)**. Cả hai nguồn đều là các tổ chức báo chí phi lợi nhuận uy tín của bang Texas, thực hiện phân tích số liệu trực tiếp từ báo cáo của Cơ quan Giáo dục Texas (TEA). |

---

## 2. Harm Map Worksheet

| Cột phân tích | Nội dung điền |
| :--- | :--- |
| **High-risk moment** | Thuật toán AI chấm điểm tự động đánh giá sai lệch, áp dụng các tiêu chí chấm điểm quá cứng nhắc đối với các bài viết tự luận của học sinh và gán điểm 0 mà không có sự kiểm tra kỹ lưỡng của con người. |
| **Stakeholder bị ảnh hưởng** | **Học sinh** (bị ảnh hưởng kết quả học tập, mất cơ hội lên lớp hoặc tốt nghiệp, chịu áp lực tâm lý); **Nhà trường/Học khu** (bị giảm điểm thi đua, tốn chi phí yêu cầu phúc khảo). |
| **Failure mode** | **Bias / fairness** (Mô hình thiên lệch, cứng nhắc, không dung hợp được sự đa dạng trong cách hành văn của học sinh) / **Hallucination** (AI đánh giá sai năng lực thực tế của học sinh). |
| **Layer bắt đầu lỗi** | **Model / Grounding** (Mô hình được huấn luyện dựa trên tập dữ liệu chuẩn mực cũ, thiếu khả năng thích ứng với ngôn ngữ tự nhiên thực tế của học sinh K-12). |
| **Harm xảy ra là gì?** | Học sinh bị mất cơ hội học tập chính đáng, phải thi lại hoặc học lại oan (Opportunity loss); Tổn hại lòng tự trọng và gây căng thẳng tâm lý cho học sinh nhỏ tuổi (Dignity loss). |
| **Harm lens** | **Opportunity loss** (Tước đoạt cơ hội học tập) & **Dignity loss** (Tổn hại tinh thần và sự tự tin của người học). |
| **Severity** | **High** (Mặc dù không gây thương tích vật lý, nhưng ảnh hưởng trực tiếp và lâu dài đến lộ trình học tập và tương lai của học sinh). |
| **Scale** | **High** (Tác động đến quy mô toàn bang với hàng trăm ngàn học sinh tham gia kỳ thi STAAR hàng năm). |
| **Probability** | **High** (Nếu không có bộ lọc giám sát hiệu quả, các thuật toán chấm điểm tự động bằng ngôn ngữ luôn có xu hướng phạt nặng các bài viết khác biệt với dữ liệu mẫu). |
| **Frequency** | **High** (Xảy ra liên tục trên mọi bài thi tự luận được chấm bởi hệ thống trong suốt kỳ thi). |
| **Vì sao?** | Công nghệ chấm thi bằng AI thiếu đi sự thấu cảm và linh hoạt của con người để hiểu được ẩn dụ, sáng tạo hoặc ngữ cảnh địa phương. Khi TEA áp dụng AI trên diện rộng mà không có quy trình đối chiếu con người (human-in-the-loop) mặc định cho các điểm số cực đoan (như điểm 0), hệ thống đã tạo ra sai số hàng loạt gây bất công lớn cho học sinh. |
