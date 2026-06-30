# Case Study 2: iTutorGroup Age Discrimination

## 1. Brief Case Study

| Field | Bạn điền gì |
| :--- | :--- |
| **Tên case** | iTutorGroup Age Discrimination (Phần mềm tự động loại ứng viên lớn tuổi của iTutorGroup) |
| **Ngành** | HR / tuyển dụng |
| **Tổ chức / sản phẩm** | iTutorGroup (Nhóm các công ty cung cấp dịch vụ giáo dục trực tuyến, bao gồm TutorABC) |
| **Use case AI** | Hệ thống phần mềm sàng lọc và tuyển dụng tự động dành cho giáo viên tiếng Anh trực tuyến. |
| **Thời điểm** | Vụ kiện bắt đầu từ tháng 5 năm 2022; Phán quyết hòa giải và công bố phạt hành chính diễn ra vào tháng 8-9 năm 2023. |
| **Case xảy ra chuyện gì?** | iTutorGroup đã lập trình phần mềm tuyển dụng của mình để tự động loại bỏ các ứng viên lớn tuổi dựa trên thông tin ngày sinh họ cung cấp. Cụ thể, phần mềm tự động đánh trượt các ứng viên nữ từ 55 tuổi trở lên và ứng viên nam từ 60 tuổi trở lên. Vụ việc bị phát hiện khi một ứng viên nữ điền tuổi thật và bị từ chối ngay lập tức, nhưng khi cô tạo hồ sơ mới với năm sinh giả (trẻ hơn) thì hệ thống lập tức mời phỏng vấn. |
| **Stakeholder bị ảnh hưởng** | Ứng viên dạy học lớn tuổi tại Mỹ (hơn 200 giáo viên đủ năng lực bị loại bỏ oan uổng); iTutorGroup (bị phạt tiền và buộc cải tổ hệ thống nhân sự); Ủy ban Cơ hội Việc làm Bình đẳng Hoa Kỳ (EEOC) (đứng ra khởi kiện bảo vệ người lao động). |
| **Số liệu chính** | Phạt hành chính **$365,000** bồi thường cho các ứng viên bị ảnh hưởng; Hơn **200 ứng viên** lớn tuổi bị loại tự động; Giới hạn tuổi bị loại tự động là **Nữ >= 55 tuổi** và **Nam >= 60 tuổi**. |
| **Trích nguồn ngắn** | *"iTutorGroup programmed its tutor recruitment software to automatically reject female applicants age 55 or older and male applicants age 60 or older, resulting in the automatic rejection of more than 200 qualified applicants."* (EEOC Press Release, 2023) |
| **Nguồn 1** | U.S. Equal Employment Opportunity Commission (EEOC) Press Release ("iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Lawsuit", 11/09/2023). [Link bài viết](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-lawsuit) |
| **Nguồn 2** | Hồ sơ tòa án liên bang: EEOC v. iTutorGroup, Inc., et al. (Civil Action No. 1:22-cv-02565, U.S. District Court for the Eastern District of New York). [Link tài liệu](https://www.clearinghouse.net/detail.php?id=18645) |
| **Ghi chú độ tin cậy** | **Primary source**. Tài liệu chính thức từ cơ quan quản lý lao động liên bang Hoa Kỳ (EEOC) và hồ sơ lưu trữ tòa án. Thông tin chính xác, khách quan, không thể tranh cãi. |

---

## 2. Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Nhập thông tin cá nhân (ngày sinh) trong đơn ứng tuyển trực tuyến. | Ứng viên dạy học lớn tuổi (Nữ >= 55, Nam >= 60). | **Bias / fairness** (Phân biệt đối xử tuổi tác - Ageism). | **Safety** (Lớp an toàn và kiểm soát tính tuân thủ pháp luật của hệ thống tuyển dụng bị bỏ qua, cho phép tích hợp các quy tắc lọc vi phạm luật lao động). | Ứng viên bị từ chối tự động ngay lập tức mà không qua bất kỳ đánh giá chuyên môn hay giảng thử nào. | **Opportunity loss** (Mất cơ hội có việc làm và thu nhập xứng đáng) và **Dignity loss** (Bị xúc phạm phẩm giá khi bị gạt bỏ hoàn toàn chỉ vì số tuổi). | **High** | **Medium** | **High** | **High** | Quy tắc phân biệt đối xử được lập trình cứng vào logic hệ thống (hardcoded rules) bởi ban quản lý hoặc nhà phát triển. Hệ thống vận hành hoàn toàn tự động, thiếu sự giám sát (human-in-the-loop) để kiểm tra xem các tiêu chí loại bỏ có hợp pháp hay không. Phần mềm hoạt động một cách mù quáng và nhất quán trên toàn bộ các đơn đăng ký gửi tới, biến hành vi vi phạm pháp luật thành quy trình tự động quy mô lớn. |
