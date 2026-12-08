# 5 · Case study 3 — Mobley kiện Workday về sàng lọc hồ sơ tuyển dụng

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Workday, Inc. Vụ kiện xem xét các công cụ hỗ trợ sàng lọc hồ sơ của Workday. Một tính năng được mô tả trong hồ sơ là **Candidate Skills Match (CSM)** của Workday Recruiting [1], [2]. |
| 2. Thời gian, địa điểm / bối cảnh | Theo đơn kiện, từ năm 2017, nguyên đơn nộp hồ sơ vào nhiều doanh nghiệp dùng Workday. Bài phân tích dựa trên hai quyết định tố tụng của Tòa án Liên bang Khu Bắc California, Hoa Kỳ, ban hành ngày 12/07/2024 và 16/05/2025 [1], [2]. |
| 3. AI được dùng để làm gì | Theo mô tả của Workday được tòa ghi lại, nhà tuyển dụng có thể bật CSM để AI trích kỹ năng từ tin tuyển dụng và hồ sơ, đối chiếu hai bên rồi trả về mức độ phù hợp. Đơn kiện cáo buộc hệ thống đề xuất ứng viên của Workday tham gia quyết định sàng lọc. Vai trò cụ thể trong từng lượt ứng tuyển còn tranh chấp [1], [2]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nguyên đơn cho rằng mình nhiều lần bị loại ở vòng sàng lọc dù đáp ứng yêu cầu, và cáo buộc tác động bất lợi theo chủng tộc, tuổi và tình trạng khuyết tật [1]. Quyết định tháng 5/2025 cho phép sơ bộ một nhóm ứng viên theo đuổi chung yêu cầu về phân biệt tuổi tác. Quyết định giải quyết việc tham gia tố tụng ở giai đoạn đó, còn trách nhiệm của Workday chưa được xác định trong hai văn bản sử dụng ở đây [2]. |
| 5. Số liệu có nguồn | **Hơn 100 vị trí** là số vị trí mà một nguyên đơn nói đã ứng tuyển và bị loại ở vòng sàng lọc khi nộp cho các doanh nghiệp dùng Workday, kể từ năm 2017 [1, tr. 2–3, 15].<br>**Dưới 1 giờ** là khoảng từ lúc nộp đến lúc bị từ chối trong một lượt ứng tuyển được nêu trong đơn kiện [1, tr. 3]. Đây là thời gian phản hồi của một lượt, chưa cho biết cách quyết định được tạo ra. |
| 6. Nguồn | [1] *Mobley v. Workday, Inc.*, lệnh về yêu cầu bác đơn, hồ sơ số 80, vụ số 3:23-cv-00770-RFL · Tòa án Liên bang Khu Bắc California · 12/07/2024 · https://blogs.duanemorris.com/classactiondefense/wp-content/uploads/sites/56/2024/07/Mobley-v.-Workday-Order.pdf<br>[2] *Mobley v. Workday, Inc.*, *Order Granting Preliminary Collective Certification*, hồ sơ số 128 · Tòa án Liên bang Khu Bắc California · 16/05/2025 · https://www.dwt.com/-/media/files/blogs/employment-advisor/2025/05/govuscourtscand4086451280.pdf |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** — Hai quyết định của tòa ghi nhận nội dung cáo buộc, mô tả CSM từ phản hồi của Workday và cho phép sơ bộ một nhóm ứng viên tham gia yêu cầu chung về tuổi tác [1], [2].<br>**Nhận định của tôi** — Khi mức phù hợp được dùng để quyết định hồ sơ nào được đọc trước, việc trích thiếu kỹ năng liên quan có thể làm giảm cơ hội được xem xét.<br>**Chưa có bằng chứng** — Hai quyết định chưa xác định công cụ AI có xử lý từng hồ sơ được nêu hay không, yếu tố nào gây ra từng lần từ chối, hoặc tỷ lệ bị loại của các nhóm ứng viên tương đương về năng lực. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Sau khi hồ sơ được gửi và trước khi chọn ai vào vòng tiếp theo, nếu doanh nghiệp đã bật tính năng, mức phù hợp do CSM trả về có thể tác động đến việc chuyên viên ưu tiên xem hồ sơ nào [2]. |
| 2. Stakeholder bị ảnh hưởng | Người nộp hồ sơ, gồm những người có thể không biết doanh nghiệp đã bật tính năng đánh giá. Chuyên viên và doanh nghiệp tuyển dụng dùng kết quả, còn Workday cung cấp công cụ. |
| 3. Failure mode | **Thiên lệch (bias / fairness) bị cáo buộc.** Theo đơn kiện, một số hồ sơ bị loại nhanh và nguyên đơn cho rằng mình đáp ứng yêu cầu. Tòa xem thời điểm và số lần bị từ chối cùng các cáo buộc về dữ liệu huấn luyện là căn cứ để suy luận ở giai đoạn xem xét đơn. Chưa có kết quả kiểm toán độc lập trong hai quyết định xác định chênh lệch giữa các nhóm [1], [2]. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết — Model.** Nếu bước trích và so khớp kỹ năng bỏ sót kỹ năng của ứng viên hoặc dùng dấu hiệu gián tiếp liên quan đến tuổi, mức phù hợp có thể bị kéo xuống. Hồ sơ mô tả chức năng so khớp nhưng chưa xác định sự cố đến từ mô hình, cấu hình doanh nghiệp hay quyết định của người tuyển dụng [2]. |
| 5. Harm xảy ra là gì? | **Ứng viên** — Nguyên đơn báo cáo nhiều lần bị loại ở vòng sàng lọc. Việc mất cơ hội do AI là tác hại bị cáo buộc, vì nguyên nhân từng lần loại còn tranh chấp [1], [2].<br>**Doanh nghiệp và chuyên viên tuyển dụng** — Có nguy cơ bỏ sót ứng viên phù hợp nếu để mức tương hợp quyết định thứ tự đọc hồ sơ mà thiếu bước xem lại.<br>**Workday** — Đã phải tham gia vụ kiện liên quan đến các công cụ sàng lọc [1], [2]. |
| 6. Harm lens | **Mất cơ hội (opportunity loss).** Nếu mức phù hợp thấp làm hồ sơ ít được xem xét hơn, ứng viên có thể mất cơ hội phỏng vấn hoặc việc làm. |
| 7. Severity | **Cao đối với nguy cơ mất cơ hội.** Tòa ghi nhận cáo buộc bị loại ngay vòng sàng lọc dù nguyên đơn nói mình đủ điều kiện. Loại ở bước này có thể chấm dứt cơ hội phỏng vấn cho từng vị trí [1, tr. 15]. |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | **Severity** dựa trên khả năng mất cơ hội ở vòng sàng lọc, trong phạm vi cáo buộc nêu ở [1]. **Scale** thiếu số người bị ảnh hưởng có thể quy cho công cụ. Hơn 100 là số vị trí của một nguyên đơn [1]. **Probability** thiếu số hồ sơ đủ điều kiện, kết quả sàng lọc theo nhóm và dữ liệu đối chiếu giữa các cấu hình. **Frequency** thiếu số quyết định bất lợi do AI theo từng khoảng thời gian. Một phản hồi dưới 1 giờ đo thời gian trả kết quả của một lượt [1]. |
