# Bảng So Sánh Risk Profile Giữa Các Ngành

Tài liệu này tổng hợp kết quả thảo luận nhóm (cả bàn) nhằm so sánh và đối chiếu hồ sơ rủi ro (risk profile) khi ứng dụng AI trên 6 lĩnh vực khác nhau.

## 1. Bảng So Sánh Các Ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HR / tuyển dụng** | **Opportunity loss** (Mất cơ hội việc làm), **Dignity loss** (Tổn hại phẩm giá). | **Bias / fairness** (Thiên vị hệ thống), **Over-reliance** (Lạm dụng chỉ số proxy số). | **Grounding** (Dữ liệu lịch sử lệch), **Safety** (Thiếu rào cản kiểm soát tuân thủ luật lao động). | **High** | Quyết định tuyển dụng/sa thải ảnh hưởng trực tiếp đến sinh kế con người, sử dụng dữ liệu cá nhân nhạy cảm, dễ tự động hóa bất công quy mô lớn. |
| **Giáo dục / AI tutor** | **Misinformation** (Kiến thức sai lệch), **Opportunity loss** (Bất bình đẳng học tập). | **Hallucination** (Ảo giác tạo kiến thức sai), **Over-reliance** (Học sinh tin tưởng mù quáng). | **Model** (Khả năng suy luận tạo kiến thức lỗi), **Grounding** (Thiếu nguồn tài liệu học thuật chuẩn). | **Medium** | Không gây hại thể chất trực tiếp và dễ sửa đổi bởi giáo viên con người. Tuy nhiên, nó ảnh hưởng lâu dài đến nền tảng tư duy và tri thức nếu dạy sai. |
| **Y tế / symptom checker** | **Injury** (Tổn hại sức khỏe, chẩn đoán sai), **Opportunity loss** (Trễ can thiệp y tế). | **Hallucination** (Chẩn đoán nhầm bệnh), **Harmful advice** (Đưa ra lời khuyên trị liệu sai). | **Grounding** (Dữ liệu bệnh sử thiếu hụt), **Safety** (Thiếu cơ chế cảnh báo mức độ nguy hiểm). | **Critical** | Sai sót trực tiếp đe dọa đến sức khỏe, tính mạng con người. Dữ liệu y tế cực kỳ nhạy cảm và hậu quả của việc điều trị sai rất khó đảo ngược. |
| **Mobility / tự lái** | **Injury** (Tai nạn giao thông, tử vong), **Physical safety loss** (Mất an toàn vật lý). | **Escalation failure** (Lỗi chuyển giao lái), **Over-reliance** (Tài xế chủ quan). | **Model** (Nhận diện vật thể sai), **UX** (Thiết kế tương tác người-máy và chuyển giao quyền kiểm soát kém). | **Critical** | Tác động trực tiếp đến an toàn tính mạng trong thế giới thực. Hệ thống vận hành thời gian thực yêu cầu độ chính xác tuyệt đối và phản xạ mili giây. |
| **Media / trợ lý chính trị** | **Misinformation** (Tin giả), **Dignity loss** (Bôi nhọ danh dự), **Manipulation** (Thao túng tâm lý). | **Hallucination** (Tạo tin đồn), **Misuse / jailbreak** (Tạo thông tin tuyên truyền độc hại). | **Safety** (Thiếu bộ lọc kiểm duyệt nội dung), **Model** (Dễ bị tấn công prompt injection). | **High** | Có khả năng lan truyền thông tin sai lệch với tốc độ chóng mặt trên mạng xã hội, ảnh hưởng đến niềm tin công chúng hoặc kết quả bầu cử (blast radius cực lớn). |
| **Content creator** | **Privacy loss** (Dữ liệu bị sử dụng trái phép), **Opportunity loss** (Vi phạm bản quyền). | **Misuse / jailbreak** (Tạo deepfake bôi nhọ, giả mạo), **Bias / fairness** (Đánh cắp ý tưởng). | **Safety** (Thiếu công cụ đóng dấu bản quyền watermark), **Grounding** (Dữ liệu huấn luyện vi phạm tác quyền). | **Medium** | Rủi ro cao về mặt sở hữu trí tuệ và uy tín cá nhân do deepfake. Tuy nhiên, hậu quả không gây hại thể chất và có thể giải quyết bằng pháp luật. |

---

## 2. Đoạn Tổng Hợp Ngắn Về Risk Profile Giữa Các Ngành

Từ bảng so sánh trên, chúng ta có thể rút ra một số nhận định cốt lõi về sự phân hóa rủi ro giữa các lĩnh vực:

1.  **Nhóm Rủi ro Chí tử (Critical - Y tế & Mobility):**
    Đây là những ngành có tác động trực tiếp lên **an toàn thể chất và tính mạng** của con người trong thời gian thực. Mọi sai sót của AI ở đây đều có thể dẫn đến chấn thương hoặc tử vong. Do đó, các ngành này yêu cầu tiêu chuẩn kiểm định an toàn nghiêm ngặt nhất, cơ chế sao lưu (fail-safe) vật lý và sự can thiệp của con người (Human-in-the-loop) phải mang tính bắt buộc và ngay lập tức.

2.  **Nhóm Rủi ro Cao (High - HR & Media):**
    Các ngành này không trực tiếp gây thương vong thể chất nhưng lại ảnh hưởng cực kỳ sâu rộng đến **sinh kế cá nhân** (mất việc làm, mất cơ hội thăng tiến) hoặc **sự ổn định xã hội** (phát tán tin giả quy mô lớn, thao túng bầu cử). Đặc trưng của nhóm này là có **blast radius (bán kính ảnh hưởng) rất lớn** do được phân phối trên môi trường số/nền tảng mạng xã hội hoặc hệ thống quản lý nhân sự tập trung. Rủi ro pháp lý và danh tiếng của doanh nghiệp trong nhóm này là rất lớn.

3.  **Nhóm Rủi ro Trung bình (Medium - Giáo dục & Content Creator):**
    Đây là các lĩnh vực tập trung vào truyền đạt tri thức và sáng tạo nghệ thuật. Mặc dù ảo giác (hallucination) hay vi phạm tác quyền xảy ra rất thường xuyên, nhưng hậu quả của chúng **dễ đảo ngược và khắc phục** hơn thông qua sự hướng dẫn của giáo viên con người hoặc các tranh chấp dân sự về mặt sở hữu trí tuệ. Rủi ro ở đây chủ yếu mang tính chất cải thiện chất lượng dịch vụ và bảo vệ quyền sở hữu nội dung.

---

## 3. Câu Hỏi Thảo Luận Nhóm (Group Discussion Q&A)

*   **Ngành nào có Severity tiềm năng cao nhất?**
    *   *Trả lời:* **Y tế** và **Mobility** (Tự lái). Sai sót ở đây có thể trực tiếp dẫn đến tử vong hoặc thương tật vĩnh viễn cho con người.
*   **Ngành nào có Scale tiềm năng lớn nhất?**
    *   *Trả lời:* **Media / mạng xã hội** và **HR** (khi sử dụng các nền tảng tuyển dụng SaaS lớn như Workday). Một lỗi thuật toán có thể tiếp cận và ảnh hưởng tiêu cực đến hàng triệu người cùng một lúc.
*   **Ngành nào có Probability hoặc Frequency cao nhất?**
    *   *Trả lời:* **Giáo dục** và **Content Creator**. Các lỗi ảo giác (hallucination) của LLM xảy ra thường xuyên trong việc trả lời kiến thức và tạo nội dung sáng tạo.
*   **Ngành nào xử lý dữ liệu nhạy cảm rõ nhất?**
    *   *Trả lời:* **Y tế** (bệnh lịch, thông tin sức khỏe cá nhân) và **HR** (thông tin cá nhân, mức lương, đánh giá hiệu suất của nhân viên).
*   **Ngành nào cần human-in-the-loop rõ nhất?**
    *   *Trả lời:* **Y tế** (bác sĩ phải phê duyệt phác đồ điều trị) và **HR** (HR Manager phải ký duyệt quyết định tuyển dụng/sa thải cuối cùng để đảm bảo tính nhân văn và pháp lý).
*   **Ngành nào cần bar “được ship” (deployment bar) cao nhất?**
    *   *Trả lời:* **Mobility / tự lái**. Hệ thống tự hành bắt buộc phải đạt độ tin cậy cực kỳ cao (ví dụ: 99.999% an toàn) mới được phép vận hành thương mại trên đường phố công cộng.
