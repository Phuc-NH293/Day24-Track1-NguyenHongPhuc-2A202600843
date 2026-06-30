# Case Study 3: Xsolla Algorithmic Layoffs

## 1. Brief Case Study

| Field | Bạn điền gì |
| :--- | :--- |
| **Tên case** | Xsolla Big Data Activity Layoffs (Vụ sa thải bằng thuật toán đếm hoạt động của Xsolla) |
| **Ngành** | HR / tuyển dụng |
| **Tổ chức / sản phẩm** | Xsolla Inc. (Công ty cung cấp dịch vụ thanh toán trò chơi điện tử toàn cầu, trụ sở tại Los Angeles, Mỹ) |
| **Use case AI** | Phân tích dữ liệu lớn (Big Data) để tự động đánh giá hiệu suất và mức độ gắn kết (engagement) của nhân viên làm việc từ xa thông qua hoạt động kỹ thuật số của họ. |
| **Thời điểm** | Tháng 8 năm 2021. |
| **Case xảy ra chuyện gì?** | CEO Aleksandr Agapitov đã gửi một email thông báo sa thải hàng loạt cho 150 nhân viên của công ty. Quyết định sa thải này dựa trên phân tích từ một thuật toán theo dõi hoạt động kỹ thuật số. Thuật toán này đã quét các hoạt động của nhân viên trên các công cụ như Jira, Confluence, Gmail, Slack và các tài liệu nội bộ, sau đó dán nhãn 150 người này là "không gắn kết và không hiệu quả" (unengaged and unproductive). Quyết định sa thải được đưa ra hoàn toàn dựa trên dữ liệu hệ thống, bỏ qua đánh giá trực tiếp từ các quản lý bộ phận của nhân viên. |
| **Stakeholder bị ảnh hưởng** | 150 nhân viên bị sa thải tại văn phòng Nga của Xsolla; Các quản lý trực tiếp (không được tham vấn ý kiến); Toàn bộ nhân viên còn lại của Xsolla (bị ảnh hưởng tâm lý và chịu sự giám sát ngặt nghèo); Ban lãnh đạo Xsolla (bị dư luận chỉ trích dữ dội về mặt đạo đức quản lý). |
| **Số liệu chính** | **150 nhân viên** bị sa thải đồng loạt; Thuật toán phân tích hoạt động trên **5+ nền tảng công việc trực tuyến** (Slack, Jira, Confluence, Gmail, Google Docs). |
| **Trích nguồn ngắn** | *"The company's CEO Aleksandr Agapitov sent an email notifying 150 employees that they were being terminated because a big data analytics system flagged them as 'unengaged and unproductive' based on their activity in Jira, Slack, and other tools."* (Game Developer, 2021) |
| **Nguồn 1** | Game Developer ("Xsolla fires 150 employees using 'big data' algorithms", 04/08/2021). [Link bài viết](https://www.gamedeveloper.com/business/xsolla-fires-150-employees-using-big-data-algorithms) |
| **Nguồn 2** | GamesIndustry.biz ("Xsolla CEO defends laying off 150 employees using big data", 06/08/2021). [Link bài viết](https://www.gamesindustry.biz/xsolla-ceo-defends-laying-off-150-employees-using-big-data) |
| **Ghi chú độ tin cậy** | **High-quality secondary source**. Các tờ báo công nghệ và ngành game uy tín xác thực email rò rỉ nội bộ và thực hiện phỏng vấn phản hồi trực tiếp từ CEO Xsolla. Không có mâu thuẫn về mặt thông tin cốt lõi. |

---

## 2. Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Đánh giá hiệu suất và ra quyết định sa thải nhân sự. | Nhân viên làm việc từ xa tại Xsolla. | **Over-reliance** (Quá tin tưởng vào các chỉ số định lượng tự động làm đại diện cho hiệu suất thực tế) và **Bias / fairness** (Thiên vị chống lại cách làm việc offline/phi truyền thống). | **Grounding** (Dữ liệu log hoạt động trực tuyến - Slack, Jira - là một proxy rất kém để phản ánh kết quả công việc thực chất, đặc biệt là trong các vai trò sáng tạo hoặc lập trình). | Nhân viên bị mất việc làm và thu nhập đột ngột dựa trên sự đánh giá phiến diện của thuật toán theo dõi hoạt động kỹ thuật số. | **Opportunity loss** (Mất việc làm và cơ hội thăng tiến) và **Dignity loss** (Bị sa thải hàng loạt thông qua một email lạnh lùng dán nhãn họ "thiếu gắn kết" bởi một thuật toán vô hồn). | **High** | **Medium** | **High** | **Medium** | Việc giám sát thô sơ thông qua đếm số lượt nhấn phím, chat Slack hoặc log Jira không phản ánh được chất lượng công việc, tư duy offline hay sự giúp đỡ đồng nghiệp trực tiếp. Ban lãnh đạo đã quá tin tưởng vào kết quả phân tích tự động mà không sử dụng quy trình đánh giá chéo định tính của quản lý trực tiếp. Việc thiếu cơ chế phản biện hoặc thẩm định thủ công (Human-in-the-loop) đã biến lỗi đo lường kỹ thuật số thành quyết định sa thải hàng loạt đầy bất công. |
