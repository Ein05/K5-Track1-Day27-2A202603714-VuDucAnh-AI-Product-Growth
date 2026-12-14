# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự mua gói Keeply 99.000đ/tháng bằng tài khoản của mình; gói miễn phí có 3 cuộc họp/tháng.
- Ai dùng: Chính cá nhân đó tải cuộc họp thật lên và đọc biên bản AI, theo nhịp họp hằng tuần.
- Chạm người dùng cuối: Không có trung gian; Keeply tiếp xúc trực tiếp qua app, màn hình biên bản và sự kiện sử dụng gắn với tài khoản.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì người trả tiền là cá nhân, người dùng cũng là cá nhân đó và Keeply chạm trực tiếp họ qua app cùng dữ liệu sử dụng, không qua doanh nghiệp phân phối.

## Bộ chỉ số của mô hình: đo được hay chưa

Phạm vi tại Trạm 1: chỉ dùng [Khối 1 bài A](../docs/02-bon-de.md#bài-a--keeply-b2c), chưa mở Khối 2. Repo không có deck Day 27 và phiên làm việc không truy cập được LMS; bảng sau là danh mục vận hành B2C từ yêu cầu trong repo, **chưa xác nhận trùng đủ từng dòng của slide**. Không gán số benchmark cho deck chưa đọc. Trạng thái là khả năng lấy số, không phải khẳng định đã có hệ thống sản xuất.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| L1 · Giữ chân tuần kế tiếp | Chưa đo được, làm được trong 2 tuần | Gắn meeting_completed và summary_opened với account_id/meeting_id; triển khai đo trong 2 tuần, cần thêm thời gian trưởng thành cohort để chốt mốc. |
| L2 · Kích hoạt trong 7 ngày | Chưa đo được, làm được trong 2 tuần | Gắn signup_at, lần đầu hoàn tất và mở biên bản của cuộc họp thật; giữ cả tài khoản chưa kích hoạt trong mẫu số. |
| O1 · Chi phí AI/người trả tiền | Đo được hôm nay | Khối 1: trung bình 28.000đ/người/tháng; số thực cần usage ledger và danh sách thuê bao trả tiền theo ngày. |
| O2 · Chi phí AI nhóm 10% dùng nặng nhất | Đo được hôm nay | Khối 1: 85.000đ/người/tháng; cần xếp hạng toàn bộ tài khoản trả tiền theo tổng chi phí AI. |
| O3 · Gánh chi phí miễn phí/người trả tiền | Chưa đo được, làm được trong 2 tuần | Khối 1 chỉ có 2.500đ/người miễn phí/tháng; thiếu số tài khoản miễn phí và paid exposure cùng kỳ. |
| G1 · Churn trả tiền theo tháng | Chưa đo được, làm được trong 2 tuần | Xuất tập paid đầu tháng và trạng thái hết quyền trả tiền cuối tháng; tách hủy tự nguyện và lỗi thanh toán. |
| G2 · Thời gian hoàn vốn CAC toàn bộ AI | Chưa đo được, làm được trong 2 tuần | Có CAC 420.000đ ở Khối 1; cần chi phí miễn phí phân bổ O3 để tính phần đóng góp thật. |
| Tỷ lệ chuyển miễn phí sang trả tiền | Chưa đo được, làm được trong 2 tuần | Ghép cohort đăng ký với lần thanh toán thành công đầu tiên, chờ đủ cửa sổ 30 ngày. |
| MRR và số người trả tiền | Chưa đo được, làm được trong 2 tuần | Billing ledger: loại hoàn tiền, thuế, khoản thu một lần; không suy MRR từ lượt mở app. |
| Biên đóng góp sau toàn bộ AI | Chưa đo được, làm được trong 2 tuần | Doanh thu thuần trừ AI paid và AI free trong cùng kỳ; chưa gọi đây là lãi gộp kế toán vì thiếu phí thanh toán và hạ tầng khác. |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Gắn G1 với đóng góp sau AI; trước khi có nhiều cohort chỉ dùng mô hình giả định, không coi là LTV đã quan sát. |
| Tỷ lệ hoàn tiền | Chưa đo được, làm được trong 2 tuần | Payment/refund ledger theo giao dịch gốc và thời gian hoàn; không tính việc bấm hủy thành hoàn tiền. |
| Chi phí AI trên cuộc họp thành công | Chưa đo được, làm được trong 2 tuần | Ghép chi phí mọi lần thử, retry và lỗi với meeting_id; mẫu số chỉ là cuộc họp thật đã hoàn tất và được mở. |
| Retention dài hạn 90 ngày | Chưa đo được, làm được trong 2 tuần | Dựng truy vấn cohort trong 2 tuần; số 90 ngày chỉ có khi cohort đủ tuổi, không ngoại suy thành quan sát thật. |
| LTV nhân quả theo kênh quảng cáo | Chưa biết cách đo | Chưa có phân bổ tăng trưởng tự nhiên và nhóm đối chứng; CAC của đề là đầu vào mô hình, không chứng minh quảng cáo tạo ra toàn bộ khách. |

Dashboard giữ 7 chỉ số: 2 báo sớm, 3 vận hành, 2 kết quả. L1 là đèn bật trước: người dùng ngừng quay lại làm việc thật trước khi kỳ gia hạn G1 phản ánh mất khách; L2 báo khả năng chuyển thành thuê bao và thu hồi CAC ở G2. Hai quan hệ này là giả thuyết phải kiểm bằng cohort, không phải quan hệ nhân quả đã chứng minh.
