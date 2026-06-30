# Bảng So Sánh Risk Profile Liên Ngành & Phân Tích Tổng Hợp

Tài liệu này thực hiện so sánh rủi ro khi áp dụng AI giữa 6 ngành trọng điểm được liệt kê trong bài Lab Ngày 24, đồng thời thảo luận các câu hỏi cốt lõi về quản trị rủi ro AI.

---

## 1. Bảng So Sánh Risk Profile Giữa Các Ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **1. HR / tuyển dụng** | Thiên vị giới tính/sắc tộc, đánh trượt oan ứng viên tài năng. | **Bias / fairness** | **Model / Grounding** | **High** | Quyết định tuyển dụng ảnh hưởng trực tiếp đến quyền bình đẳng và sinh kế của con người. Có rủi ro pháp lý rất cao nếu thuật toán bị chứng minh là phân biệt đối xử. |
| **2. Giáo dục / AI tutor** | Tiếp thu kiến thức sai lệch (ảo giác), học sinh ỷ lại quá mức, rò rỉ dữ liệu trẻ em. | **Hallucination / Over-reliance** | **Model / Grounding / Safety** | **Medium to High** | Đối tượng chịu tác động trực tiếp là trẻ em nhạy cảm. Sai lệch trong chấm điểm hoặc dạy học ảnh hưởng lớn đến cơ hội học tập lâu dài. |
| **3. Y tế / symptom checker / health assistant** | Chẩn đoán sai, đưa ra lời khuyên điều trị sai, làm chậm trễ thời gian cấp cứu. | **Harmful advice / Hallucination** | **Safety / Model** | **Critical** | Liên quan trực tiếp đến sức khỏe và mạng sống con người. Các quyết định sai sót cực kỳ khó đảo ngược và có thể dẫn đến tử vong. |
| **4. Mobility / autonomous driving** | Va chạm giao thông gây thương vong, mất lái do lỗi nhận diện vật cản. | **Physical safety / Escalation failure** | **Model / Safety / UX** | **Critical** | Liên quan trực tiếp đến an toàn vật lý của hành khách và người đi đường trong môi trường thực tế tốc độ cao. |
| **5. Media / news / social / political assistant** | Lan truyền tin giả ở quy mô lớn (deepfake), thao túng tâm lý cử tri, xói mòn lòng tin xã hội. | **Misinformation / Misuse** | **Safety / Model** | **High** | Tác động ở quy mô xã hội cực kỳ lớn (blast radius khổng lồ). Có khả năng can thiệp vào các tiến trình dân chủ hoặc gây bất ổn an ninh. |
| **6. Content creator** | Vi phạm bản quyền hình ảnh/âm thanh, tạo ra nội dung rác, hủy hoại uy tín thương hiệu cá nhân. | **Bias / fairness / Misuse** | **Model / UX** | **Medium** | Thiệt hại chủ yếu mang tính tài chính, sở hữu trí tuệ hoặc uy tín cá nhân, dễ dàng khắc phục và đảo ngược hơn so với các ngành khác. |

---

## 2. Trả Lời Các Câu Hỏi Thảo Luận

### Q1: Ngành nào có Severity (mức độ nghiêm trọng) tiềm năng cao nhất?
* **Trả lời:** Ngành **Y tế (symptom checker)** và **Mobility (autonomous driving)**.
* **Giải thích:** Sai sót trong hai ngành này trực tiếp dẫn đến thương vong vật lý (chấn thương cơ thể hoặc tử vong). Đây là mức độ nghiêm trọng cao nhất theo khung phân tích Harm Map (mức *Critical*), nơi hậu quả không thể đảo ngược được.

### Q2: Ngành nào có Scale (quy mô ảnh hưởng) tiềm năng lớn nhất?
* **Trả lời:** Ngành **Media / news / social / political assistant** và **Giáo dục / AI tutor**.
* **Giải thích:** Một thuật toán phân phối tin tức hoặc một chatbot AI trên mạng xã hội lớn có thể tiếp cận và thao túng suy nghĩ của hàng triệu, thậm chí hàng tỷ người dùng cùng một lúc. Tương tự, một hệ thống AI chấm thi cấp bang hoặc quốc gia sẽ ảnh hưởng đến hàng triệu học sinh trong một đợt triển khai duy nhất.

### Q3: Ngành nào có Probability (khả năng xảy ra) hoặc Frequency (tần suất) cao nhất?
* **Trả lời:** Ngành **Content creator** và **Giáo dục / AI tutor** (ở khía cạnh ảo giác toán học/kiến thức).
* **Giải thích:** Do bản chất của các mô hình ngôn ngữ lớn (LLM) hiện nay là dự đoán từ ngữ dựa trên xác suất, hiện tượng ảo giác (hallucination) xảy ra rất thường xuyên (tần suất hàng ngày). Trong sáng tạo nội dung hoặc giải toán, việc AI viết sai thông tin hoặc vẽ sai chi tiết là việc xảy ra liên tục và rất dễ bắt gặp.

### Q4: Ngành nào xử lý dữ liệu nhạy cảm rõ nhất?
* **Trả lời:** Ngành **Y tế** (dữ liệu bệnh án, chỉ số sinh học) và **Giáo dục** (dữ liệu cá nhân và hành vi của trẻ em dưới 13 tuổi).
* **Giải thích:** Đây là hai nhóm dữ liệu được pháp luật bảo vệ nghiêm ngặt nhất thế giới thông qua các đạo luật chuyên biệt như **HIPAA** (y tế tại Mỹ) và **COPPA** (quy quyền riêng tư trẻ em trực tuyến). Việc rò rỉ dữ liệu ở hai ngành này sẽ dẫn đến các hình phạt pháp lý cực kỳ nặng nề.

### Q5: Ngành nào cần cơ chế Human-in-the-loop (con người giám sát) rõ nhất?
* **Trả lời:** Ngành **Y tế** và **Giáo dục / AI tutor** (đặc biệt là chấm điểm tự động và tuyển sinh).
* **Giải thích:** Trong y tế, AI chỉ nên đóng vai trò hỗ trợ tầm soát, quyết định điều trị cuối cùng bắt buộc phải do bác sĩ chịu trách nhiệm. Trong giáo dục, khi AI chấm điểm tự động đưa ra các điểm số cực đoan (như điểm 0), bắt buộc phải có giáo viên con người chấm lại để đảm bảo tính nhân văn, công bằng và phát hiện kịp thời các lỗi thuật toán cứng nhắc.

### Q6: Ngành nào cần tiêu chuẩn xuất xưởng (Bar “được ship”) cao nhất?
* **Trả lời:** Ngành **Mobility (autonomous driving)** và **Y tế**.
* **Giải thích:** Vì sai số của hệ thống tự lái hoặc chẩn đoán y tế có thể trả giá bằng sinh mạng con người, tiêu chuẩn an toàn của các hệ thống này phải đạt mức gần như tuyệt đối (ví dụ: độ tin cậy 99.9999% hoặc chuẩn an toàn SIL-3/SIL-4) trước khi được cấp phép vận hành thương mại rộng rãi. Các ngành như sáng tạo nội dung hay AI tutor học tập thông thường có tiêu chuẩn xuất xưởng thấp hơn nhiều, cho phép vừa chạy vừa cập nhật sửa lỗi (beta testing).

---

## 3. Đúc Kết Tổng Hợp Về Risk Profile Liên Ngành

Qua việc phân tích 6 ngành, ta thấy một sự đánh đổi rõ rệt giữa **tốc độ phát triển công nghệ** và **mức độ rủi ro đối với con người**:
* Các ngành có rủi ro vật lý thấp như *Sáng tạo nội dung* hay *Hỗ trợ học tập* đang chứng kiến sự bùng nổ và ứng dụng AI cực nhanh vì hậu quả của sai sót có thể dễ dàng chấp nhận và sửa đổi.
* Ngược lại, các ngành như *Y tế* và *Giao thông tự hành* đòi hỏi quy trình kiểm duyệt vô cùng khắt khe, thử nghiệm lâm sàng/thực địa kéo dài nhiều năm vì sai lầm của AI ở đây mang tính định đoạt sinh mạng. 
* Đặc biệt, nhóm ngành liên quan đến *Tuyển dụng* và *Giáo dục* tuy không gây hại thể chất nhưng lại là những "cánh cổng cơ hội" (gatekeepers) quyết định tương lai của con người. Do đó, việc áp dụng AI ở các ngành này cần được giám sát chặt chẽ về mặt đạo đức, chống thiên vị và bảo vệ quyền riêng tư để tránh tạo ra sự bất công mang tính hệ thống.
