# 3 · Case study 1 — iTutorGroup và việc tự động loại ứng viên theo tuổi

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup, nhóm công ty cung cấp dịch vụ gia sư tiếng Anh. Hệ thống trong case là phần mềm nhận và sàng lọc hồ sơ gia sư trực tuyến của nhóm công ty [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Đợt sàng lọc được đề cập diễn ra trong tháng 3 và tháng 4/2020. Ứng viên ở Hoa Kỳ nộp hồ sơ để dạy tiếng Anh từ xa cho học viên tại Trung Quốc [1], [3]. EEOC khởi kiện tại tòa liên bang ở khu Đông New York ngày 05/05/2022 và công bố kết quả dàn xếp ngày 11/09/2023 [1], [2]. |
| 3. AI được dùng để làm gì | Phần mềm tham gia quyết định tuyển dụng bằng cách tự động loại hồ sơ dựa trên ngưỡng tuổi áp dụng theo giới tính, theo cáo buộc của EEOC [1]. Quy tắc này quyết định hồ sơ nào bị loại ở bước sàng lọc. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | EEOC cáo buộc phần mềm đã loại cả những ứng viên đủ điều kiện vì tuổi của họ [1]. Vụ kiện được giải quyết bằng thỏa thuận có khoản chi trả cho người bị tự động loại vì tuổi và các biện pháp ngăn phân biệt đối xử trong tuyển dụng [2]. |
| 5. Số liệu có nguồn | **Từ 55 tuổi đối với nữ và từ 60 tuổi đối với nam** là các ngưỡng tự động loại hồ sơ theo cáo buộc [1].<br>**Hơn 200 ứng viên đủ điều kiện** tại Hoa Kỳ bị loại vì tuổi theo EEOC trong đợt tuyển năm 2020 [1], [3].<br>**365.000 USD** là tổng số tiền thỏa thuận dành để phân bổ cho ứng viên bị tự động loại vì tuổi [2]. |
| 6. Nguồn | [1] *EEOC Sues iTutorGroup for Age Discrimination* · U.S. Equal Employment Opportunity Commission (EEOC) · 05/05/2022 · https://www.eeoc.gov/newsroom/eeoc-sues-itutorgroup-age-discrimination<br>[2] *iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Suit* · EEOC · 11/09/2023 · https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit<br>[3] *Fiscal Year 2023 Agency Performance Report*, tr. 20 · EEOC · truy cập 08/12/2026 · https://www.eeoc.gov/sites/default/files/2024-03/24-021%20EEOC-2023%20APR_030824_508.pdf#page=20 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** — EEOC đã khởi kiện và công bố thỏa thuận. Các ngưỡng tuổi và số người bị loại là nội dung EEOC nêu trong vụ kiện [1], [2].<br>**Nhận định của tôi** — Khi phần mềm dùng tuổi làm điều kiện loại, ứng viên có thể mất cơ hội được đánh giá theo năng lực phù hợp với công việc.<br>**Chưa có bằng chứng** — Các nguồn này không xác định phần mềm có dùng machine learning hay chỉ chạy quy tắc lập trình sẵn, có bao nhiêu hồ sơ được xử lý, hoặc từng ứng viên sẽ nhận được công việc và thu nhập bao nhiêu nếu hồ sơ được xét tiếp. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Ở bước sàng lọc hồ sơ gia sư, phần mềm áp ngưỡng tuổi theo giới tính và tự động trả kết quả loại hồ sơ, theo mô tả của EEOC [1]. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên gia sư tại Hoa Kỳ thuộc nhóm tuổi bị lọc, iTutorGroup và học viên tại Trung Quốc. Học viên chịu ảnh hưởng gián tiếp dù không dùng phần mềm tuyển dụng [1], [2]. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Theo EEOC, tuổi là điều kiện loại tự động, với ngưỡng khác nhau giữa nữ và nam. Cách lọc này khiến cả ứng viên đủ điều kiện cũng bị loại [1]. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết — Safety system.** Theo EEOC, quy tắc sàng lọc có thể dẫn thẳng đến quyết định loại dựa trên tuổi và giới tính [1]. Ở lớp bảo vệ, cần xem liệu có cơ chế ngăn quyết định loại dựa trên hai thuộc tính này hay không. Các nguồn không mô tả kiến trúc hay vị trí triển khai quy tắc. |
| 5. Harm xảy ra là gì? | **Ứng viên** — Theo EEOC, những ứng viên đủ điều kiện bị loại và mất cơ hội được xét tuyển cho vị trí gia sư [1], [3]. Mức thu nhập thực tế bị mất của từng người chưa rõ.<br>**iTutorGroup** — Vụ kiện dẫn đến nghĩa vụ chi trả theo thỏa thuận và các biện pháp khắc phục liên quan đến tuyển dụng [2].<br>**Học viên** — Có nguy cơ bỏ lỡ cơ hội học với gia sư đủ năng lực bị loại. EEOC nêu hệ quả này, nhưng nguồn không định lượng được ảnh hưởng đến việc học [2]. |
| 6. Harm lens | **Mất cơ hội (opportunity loss)** là tác hại chính đối với ứng viên. **Thiệt hại tài chính (financial loss)** thể hiện ở nghĩa vụ chi trả theo thỏa thuận của iTutorGroup [2]. |
| 7. Severity | **Cao.** EEOC mô tả những ứng viên đủ điều kiện bị từ chối cơ hội việc làm vì tuổi. Đây là đánh giá về hậu quả đối với cơ hội việc làm, dựa trên mô tả của EEOC [1]. |
| 8. Scale | **Hơn 200 ứng viên đủ điều kiện** ở Hoa Kỳ bị loại vì tuổi theo EEOC. Phạm vi này thuộc đợt tuyển dụng gia sư được nêu trong hồ sơ [1], [3]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | **Severity** dựa trên việc ứng viên mất cơ hội được tuyển vào công việc họ đủ điều kiện [1]. **Scale** dựa trên số ứng viên EEOC nêu [1], [3]. **Probability** thiếu tổng số hồ sơ trong từng nhóm tuổi và giới tính để tính tỷ lệ bị loại. **Frequency** có khoảng thời gian được báo cáo là tháng 3–4/2020 [3], nhưng thiếu số lượt loại theo ngày hoặc tuần và dữ liệu về các đợt tuyển khác để biết việc này lặp lại thường xuyên đến đâu. |
