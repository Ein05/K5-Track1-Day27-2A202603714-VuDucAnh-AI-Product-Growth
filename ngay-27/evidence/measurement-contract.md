# Keeply · Hợp đồng đo và kế hoạch lấy số

Đây là thiết kế cho tình huống bài A, không phải xác nhận một hệ thống đã triển khai. Không đưa ID thật hoặc nội dung cuộc họp vào repo public.

## Dữ liệu tối thiểu

| Nguồn | Trường cần | Cách đối soát |
|---|---|---|
| Accounts | account_id đã ẩn danh, signup_at, is_test, is_internal | Một account_id duy nhất; signup_at lưu UTC, phân cohort tuần theo UTC+7 |
| Meeting events | event_id, account_id, meeting_id, event_at, event_type, is_demo, status | event_type gồm meeting_completed và summary_opened; completed phải thành công, opened phải cùng meeting_id; khử trùng event_id |
| Paid entitlement | account_id, paid_from, paid_until, state | Khoảng quyền paid [paid_from; paid_until); tính phần ngày paid thực tế, không chỉ đếm khách cuối kỳ; ghép lịch sử thay đổi trạng thái |
| AI usage ledger | request_id, event_at, account_id, meeting_id, provider, cost_vnd, retry_of | Mỗi request một lần; gồm retry/lỗi có chi phí; tổng tiền khớp hóa đơn, trạng thái free/paid lấy tại event_at |
| Billing | invoice_id, account_id, period, amount, refund, paid_state | Chốt paid đầu/cuối tháng và revenue thuần; phí/hoàn tiền chưa có phải báo thiếu, không điền 0 |

“Việc thật” trong thẻ L1/L2 = cuộc họp không phải demo của tài khoản không phải test/nội bộ, đã hoàn tất thành công và người đó đã mở biên bản. Ghi xong biên bản chưa đủ chứng minh đã thấy giá trị. Sự kiện xảy ra ở biên cửa sổ tính theo khoảng đóng bên trái, mở bên phải; không tính hai kỳ.

## Truy vấn và cửa sổ

- L1: tạo cohort đăng ký trong tuần lịch thứ Hai–Chủ nhật; tìm tập có việc thật trong tuần đăng ký, giao với tập có việc thật trong tuần tiếp theo; lấy số ID trong giao chia số ID tuần đầu. Mỗi ID một lần/tuần, cohort phải đủ tuổi. Đối chiếu cả ngày đăng ký trong tuần vì người đăng ký Chủ nhật có ít thời gian kích hoạt tuần đầu hơn thứ Hai.
- L2: với toàn bộ ID đăng ký của cohort đã đủ 7 ngày, kiểm việc thật trong [signup_at; signup_at + 7 ngày); người không làm việc thật vẫn ở mẫu số.
- O1/O3: tổng AI paid/free thực trong cửa sổ chia paid-account-days cùng cửa sổ rồi nhân 30. account-days là tổng thời lượng có quyền paid tính theo đơn vị 24 giờ, không đếm trùng khi đổi gói. Thiếu exposure thì XÁM.
- O2: xếp paid IDs theo tổng AI paid; lấy ceil(10% × N), hòa theo ID tăng dần; tổng AI nhóm chia account-days nhóm rồi nhân 30. Công bố cả N và cỡ nhóm để không đổi mẫu làm đẹp số.
- G1: snapshot tập paid ở đầu tháng lịch, kiểm số trong tập đó không còn quyền cuối tháng. Người mới trong tháng không vào mẫu số; hủy nhưng còn quyền cuối kỳ chưa là churn. Không chuyển tỷ lệ dùng app thành churn thanh toán.
- G2: đối soát tháng trước rồi tính 420.000/(99.000 − O1 − O3); đóng góp không dương thì không có hoàn vốn. Mô hình chưa gồm thuế, phí khác, churn và chiết khấu; không gọi là thời gian hoàn vốn cohort đã đo.

Không dùng số thiếu làm 0, không loại outlier có chi phí thật, không thay giá trị một tháng bằng số kế hoạch mà không ghi nhãn. Ghi riêng missingness, lần chốt dữ liệu và phiên bản truy vấn. Chỉ xuất báo cáo tổng hợp đã ẩn danh để nộp bài.

## Lịch dự kiến

| Hạn | Owner trong tình huống giả lập | Đầu ra cần có |
|---|---|---|
| 21/12/2026 | Engineering + FinOps | Ledger và exposure cho 7 ngày đầu; xác nhận mẫu O1/O2/O3, chưa đủ thì tiếp tục XÁM |
| 28/12/2026 | PM + Engineering | Truy vấn cohort và kiểm dữ liệu hai tuần đăng ký 14–20/12, 21–27/12; chờ hết tuần theo dõi trước khi kết luận |
| 04/01/2027 | PM / Growth | Hai cohort trưởng thành để lập mốc L1/L2, báo rõ mẫu số; dưới 100 người/cohort thì chưa chốt mốc |
| 13/01/2027 | PM / người phản biện | Cổng học ngày 30; cần ≥ 2 cohort kiểm chứng được, không đặt doanh thu |
| 01/02/2027 | Finance | Đối soát tháng lịch 01/2027 cho G1/G2; tháng 12 không đủ tháng kể từ D0 |
| 01/03/2027 | Finance | Đối soát tháng 02/2027 sau PIVOT để dùng ở cổng ngày 90 |

Hai chu kỳ đo mới chỉ tạo mốc ban đầu; chưa chứng minh L1/L2 dự báo được kết quả. Ghép nhiều cohort theo thời gian để kiểm L1 → G1 sau 2–4 tuần và L2 → G2 sau 4–8 tuần, kiểm riêng kênh/nguồn acquisition. Mọi ngưỡng mới được lập phiên bản có ngày hiệu lực cho kỳ sau, không đổi màu hồi tố của bài nộp này.
