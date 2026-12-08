# 4 · Case study 2 — Công cụ xếp hạng CV của Amazon hạ điểm hồ sơ có dấu hiệu liên quan đến giới

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Amazon. Một nhóm kỹ thuật tại Edinburgh phát triển công cụ học máy nội bộ để đọc và xếp hạng hồ sơ tuyển dụng. Reuters không nêu tên sản phẩm [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Amazon bắt đầu phát triển công cụ năm 2014. Đến năm 2015, công ty phát hiện điểm số thiếu trung lập về giới ở các vị trí lập trình và kỹ thuật. Nhóm dự án giải tán vào khoảng đầu năm 2017, theo Reuters [1]. |
| 3. AI được dùng để làm gì | Công cụ chấm ứng viên từ 1 đến 5 sao để gợi ý hồ sơ cần xem. Nguồn tin của Reuters cho biết chuyên viên tuyển dụng từng xem các đề xuất cùng với thông tin khác khi tìm ứng viên [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Trong thử nghiệm, công cụ hạ điểm hồ sơ có từ `women’s` và hạ xếp hạng người tốt nghiệp một số trường dành cho nữ. Amazon sửa chương trình để các dấu hiệu cụ thể đó không còn ảnh hưởng đến điểm. Dự án sau đó bị dừng [1]. |
| 5. Số liệu có nguồn | **2 trường dành cho nữ** có người tốt nghiệp bị hạ xếp hạng, theo nguồn tin của Reuters. Đây là số trường được nhắc đến. Reuters không công bố số người bị hạ điểm [1].<br>**10 năm** là khoảng thời gian mà tập CV dùng để huấn luyện bao phủ. Phần lớn CV trong tập này đến từ nam giới, theo Reuters [1]. |
| 6. Nguồn | [1] Jeffrey Dastin, *Amazon scraps secret AI recruiting tool that showed bias against women* · Reuters, đăng lại trên Investing.com · 10/10/2018 · https://www.investing.com/news/stock-market-news/amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women-1637988 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** — Bài điều tra của Reuters ghi nhận hành vi hạ điểm theo dấu hiệu liên quan đến giới. Phần mô tả hệ thống và cách chuyên viên dùng đề xuất dựa trên những người biết dự án [1].<br>**Nhận định của tôi** — Nếu chuyên viên ưu tiên đọc hồ sơ ở đầu danh sách, hồ sơ bị hạ điểm có thể nhận ít sự chú ý hơn dù chuyên viên vẫn giữ quyền quyết định.<br>**Chưa có bằng chứng** — Bài báo không cho biết bao nhiêu hồ sơ từng bị chấm thấp vì các dấu hiệu này, mức chênh điểm là bao nhiêu, hoặc ứng viên cụ thể nào đã mất cơ hội phỏng vấn hay việc làm vì điểm của công cụ. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi mô hình dựa vào từ ngữ và thông tin trong CV để gán điểm sao, rồi đưa hồ sơ đã xếp hạng vào danh sách đề xuất cho chuyên viên tuyển dụng [1]. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên có CV chứa dấu hiệu liên quan đến giới, kể cả người chưa từng tương tác với công cụ. Chuyên viên tuyển dụng xem đề xuất và nhóm tuyển dụng của Amazon cũng chịu ảnh hưởng. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Theo Reuters, từ `women’s` hoặc việc tốt nghiệp một trường dành cho nữ có thể kéo điểm hồ sơ xuống. Đó là các dấu hiệu gián tiếp về giới có thể chi phối thứ tự xem hồ sơ [1]. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết — Model.** Reuters mô tả mô hình học từ tập hồ sơ phần lớn đến từ nam giới và sau đó hạ điểm một số dấu hiệu liên quan đến nữ giới. Đây là căn cứ để xem xét dữ liệu huấn luyện và cách mô hình học trọng số. Nguồn không công bố kiến trúc hoặc thử nghiệm đối chứng để xác định nguyên nhân cụ thể [1]. |
| 5. Harm xảy ra là gì? | **Ứng viên** — Reuters ghi nhận hiện tượng bị hạ điểm hoặc hạ hạng. Mất cơ hội được đọc CV hoặc được mời phỏng vấn là nguy cơ, vì nguồn không truy được tác động đến quyết định của từng ứng viên [1].<br>**Chuyên viên tuyển dụng** — Có nguy cơ dành thời gian cho nhóm hồ sơ được xếp cao và bỏ sót người đủ năng lực. Reuters ghi nhận họ từng xem đề xuất của công cụ [1].<br>**Amazon** — Có nguy cơ thu hẹp nhóm ứng viên phù hợp. Reuters xác nhận nhóm dự án bị giải tán và nêu thêm các vấn đề về chất lượng đề xuất [1]. |
| 6. Harm lens | **Mất cơ hội (opportunity loss).** Điểm thấp hơn có thể làm giảm cơ hội hồ sơ được xem xét hoặc ứng viên được mời phỏng vấn. |
| 7. Severity | **Cao đối với nguy cơ mất cơ hội.** Reuters mô tả việc hạ điểm ở bước mà chuyên viên từng dùng đề xuất để tìm ứng viên. Nếu thứ hạng ảnh hưởng đến thứ tự đọc CV, việc hạ điểm có thể ảnh hưởng trực tiếp đến cơ hội phỏng vấn [1]. |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | **Severity** dựa trên vai trò của điểm CV trong sàng lọc hồ sơ và là đánh giá về nguy cơ [1]. **Scale** thiếu số người hoặc hồ sơ thực tế bị hạ hạng. Con số 2 trường chỉ cho biết một số dấu hiệu được báo cáo [1]. **Probability** thiếu tổng số hồ sơ đủ điều kiện theo từng nhóm và số hồ sơ bị hạ điểm trong mỗi nhóm. **Frequency** thiếu nhật ký theo thời gian hoặc số đợt tuyển có lỗi. Khoảng 10 năm trong mục 5 nói về dữ liệu huấn luyện [1]. |
