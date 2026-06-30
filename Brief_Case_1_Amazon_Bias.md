# Case Study 1: Amazon Biased AI Recruiting Tool

## 1. Brief Case Study

| Field | Bạn điền gì |
| :--- | :--- |
| **Tên case** | Amazon AI Recruiting Bias (Hệ thống tuyển dụng thiên vị giới tính của Amazon) |
| **Ngành** | HR / tuyển dụng |
| **Tổ chức / sản phẩm** | Amazon.com, Inc. (Dự án nội bộ phát triển bởi nhóm kỹ sư Edinburgh) |
| **Use case AI** | Tự động hóa việc chấm điểm và sàng lọc hồ sơ ứng viên (đánh giá từ 1 đến 5 sao) nhằm chọn ra 5 ứng viên xuất sắc nhất trong mỗi 100 hồ sơ cho các vị trí kỹ thuật. |
| **Thời điểm** | Dự án bắt đầu năm 2014, phát hiện thiên vị giới tính năm 2015, chính thức hủy dự án và công bố rộng rãi vào năm 2017-2018. |
| **Case xảy ra chuyện gì?** | Hệ thống AI được huấn luyện trên kho dữ liệu CV nộp về Amazon trong suốt 10 năm trước đó. Do ngành công nghệ có tỷ lệ nhân sự nam áp đảo, tập dữ liệu huấn luyện phản ánh sự thống trị của nam giới. Hệ thống tự động học được rằng ứng viên nam là nhóm ưu tú hơn và bắt đầu hạ điểm những CV chứa các cụm từ liên quan đến phụ nữ (ví dụ: "women's chess club captain") hoặc CV của ứng viên tốt nghiệp từ các trường cao đẳng nữ sinh. |
| **Stakeholder bị ảnh hưởng** | Ứng viên nữ nộp hồ sơ vào các vị trí kỹ thuật tại Amazon (bị mất cơ hội phỏng vấn một cách bất công); Tập đoàn Amazon (tổn hại danh tiếng, lãng phí tài nguyên phát triển); Ngành công nghệ nói chung (tạo tiền lệ xấu về việc tự động hóa định kiến). |
| **Số liệu chính** | Huấn luyện trên dữ liệu lịch sử **10 năm** của Amazon; Xếp hạng ứng viên từ **1 đến 5 sao**; Amazon hoàn toàn hủy bỏ dự án vào **năm 2017** sau khi các nỗ lực chỉnh sửa thuật toán không đem lại sự đảm bảo công bằng tuyệt đối. |
| **Trích nguồn ngắn** | *"Amazon's computer models were trained to vet candidates by observing patterns in resumes submitted to the company over a 10-year period. Most came from men, a reflection of male dominance across the tech industry."* (Reuters, 2018) |
| **Nguồn 1** | Reuters (Jeffrey Dastin, "Amazon scraps secret AI recruiting tool that showed bias against women", 10/10/2018). [Link bài viết](https://www.reuters.com/article/us-amazon-jobs-automation-exclusive-idUSKCN1MK08G) |
| **Nguồn 2** | The Guardian ("Amazon ditched AI recruiting tool that favored men for technical jobs", 11/10/2018). [Link bài viết](https://www.theguardian.com/technology/2018/oct/11/amazon-ditched-ai-recruiting-tool-that-favored-men-for-technical-jobs) |
| **Ghi chú độ tin cậy** | **High-quality secondary source**. Hãng tin Reuters điều tra và phỏng vấn trực tiếp các kỹ sư ẩn danh tham gia dự án của Amazon. Thông tin thống nhất, không có xung đột giữa các nguồn tin chính thống khác. |

---

## 2. Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Sàng lọc hồ sơ ứng viên tự động bằng mô hình AI chấm điểm CV từ 1-5 sao. | Ứng viên nữ ứng tuyển vào vị trí kỹ thuật tại Amazon. | **Bias / fairness** (Thiên vị giới tính, phân biệt đối xử với nữ giới). | **Grounding** (Dữ liệu huấn luyện lịch sử 10 năm bị lệch giới tính nghiêm trọng). | Ứng viên nữ có năng lực bị hạ điểm chấm tự động và loại bỏ ngay từ vòng duyệt hồ sơ ban đầu. | **Opportunity loss** (Mất cơ hội việc làm, phỏng vấn và thăng tiến nghề nghiệp) và **Dignity loss** (Bị hạ thấp giá trị năng lực dựa trên thuộc tính giới tính). | **High** | **High** | **High** | **High** | Dữ liệu đầu vào phản ánh bất bình đẳng cấu trúc của ngành công nghệ trong quá khứ. Khi mô hình học máy cố gắng tối ưu hóa dựa trên dữ liệu này mà không có cơ chế ràng buộc công bằng (fairness constraints) ở tầng mô hình hoặc bộ lọc an toàn dữ liệu, mô hình sẽ tự động suy diễn các đặc trưng liên quan đến phụ nữ là yếu tố tiêu cực. Sự chấm điểm tự động diễn ra liên tục trên hàng ngàn hồ sơ mà không có sự kiểm tra kịp thời của con người đối với từng hồ sơ bị loại. |
