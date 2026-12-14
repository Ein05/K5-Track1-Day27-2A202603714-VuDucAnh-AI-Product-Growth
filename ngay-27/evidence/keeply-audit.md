# Keeply · Đối soát bài A

Lập ngày 14/12/2026, sau khi commit ngưỡng **3eb39d3** đã được push và trước khi commit dashboard. Đây là hồ sơ phân tích số giả lập của đề, không phải báo cáo từ một công ty đang vận hành. Không đổi ngưỡng đã chốt.

## Số đề và phạm vi sử dụng

Nguồn: [Khối 1 bài A](../../docs/02-bon-de.md#bài-a--keeply-b2c), [Khối 2 bài A](../../docs/08-khoi-2-so-thang-dau.md#bài-a--keeply-b2c). Các số kế hoạch không được coi là hóa đơn tháng đầu.

| Đầu vào | Giá trị của đề | Có thể kết luận |
|---|---|---|
| Giá / CAC | 99.000đ/tháng / 420.000đ | Đầu vào kinh tế đơn vị, không phải số doanh thu/CAC cohort đã đối soát |
| AI paid / heavy / free | 28.000 / 85.000 / 2.500đ/người/tháng | Chi phí bình quân của Khối 1, chưa có ledger của tháng đầu |
| Đăng ký / hoàn tất biên bản ngày đầu | 12.000 / 4.080 | 4.080 ÷ 12.000 = 34%; không biết đã mở biên bản và không phải cửa sổ L2 7 ngày |
| Dùng thử → trả tiền | 5,1% | Giữ nguyên cách gọi của đề; chưa có tập dùng thử, cửa sổ và định danh để tái tính |
| Paid cuối tháng / free | 610 / 9.000 | Snapshot, không biết paid đầu tháng, paid-account-days hoặc thời gian từng free dùng AI |

12.000 × 5,1% = 612, không khớp đúng 610; có thể khác tập/cửa sổ hoặc làm tròn, chưa đủ dữ liệu để khẳng định nguyên nhân. Không tự điều chỉnh một số cho khớp số kia.

| Đợt | W0 | W1 | W2 | W3 | W4 | W5 | W6 | W7 |
|---|---|---|---|---|---|---|---|---|
| 1 | 100% | 58% | 46% | 40% | 37% | 36% | 35% | 35% |
| 2 | 100% | 55% | 43% | 37% | 34% | 33% | 32% | 32% |
| 3 · sau chiến dịch lớn | 100% | 49% | 33% | 25% | 20% | 16% | 13% | chưa có |

W1 đợt 3 thấp hơn đợt 1 **9 điểm phần trăm**, thấp hơn đợt 2 **6 điểm phần trăm**. So cùng tuổi cohort, không so W7 đợt 1 với W6 đợt 3. Không biết cỡ mẫu nên không gộp trung bình có trọng số, không suy ý nghĩa thống kê hoặc kết luận quảng cáo gây giảm retention. Đề chỉ nói còn ghi biên bản, không chứng minh summary_opened, loại test hay giao của hai tập người dùng; đây là proxy cho L1.

## Kịch bản snapshot: không phải số đã đo

**Giả định riêng để kiểm độ nhạy:** 610 paid và 9.000 free đều tương đương người dùng cả tháng; mỗi người tốn đúng chi phí bình quân Khối 1; giá/CAC không đổi; không có hoàn tiền, thuế hay phí khác. Khối 2 không chứng minh các giả định này. Kịch bản không đủ điều kiện kích hoạt luật.

| Phép tính | Kết quả |
|---|---|
| Doanh thu mô hình = 610 × 99.000 | 60.390.000đ/tháng |
| AI paid mô hình = 610 × 28.000 | 17.080.000đ/tháng |
| AI free mô hình = 9.000 × 2.500 | 22.500.000đ/tháng |
| O3 mô hình = 22.500.000 ÷ 610 | ≈ 36.885,25đ/paid/tháng |
| Tổng AI/paid = 28.000 + 22.500.000 ÷ 610 | ≈ 64.885,25đ/tháng |
| Đóng góp sau AI = 60.390.000 − 17.080.000 − 22.500.000 | 20.810.000đ/tháng |
| Đóng góp/paid = 20.810.000 ÷ 610 | ≈ 34.114,75đ/tháng |
| G2 mô hình = 420.000 ÷ (20.810.000 ÷ 610) | ≈ 12,3114 tháng |

Nếu có ledger xác nhận đúng các mức này và đủ cửa sổ/mẫu, O3 vượt trần 1.000đ, G2 vượt 6 tháng; O2 kế hoạch 85.000đ cũng vượt 29.000đ. O1 kế hoạch 28.000đ tự nó vẫn trong đích xanh: lý do cần tách free và heavy khỏi bình quân. Màu dashboard hiện vẫn XÁM vì chưa có số đúng thẻ đo, không vì các trần bị nới.

## Đối soát điều kiện luật

| Luật | Điều kiện số | Cửa sổ và mẫu thực có trong Khối 2? | Kết luận hiện tại |
|---|---|---|---|
| 1 · O1 | > 29.000đ | Không có ledger/paid-account-days 7 ngày | Chưa kích hoạt |
| 2 · O2 | > 29.000đ | Không có ledger nhóm, ≥ 20 heavy và exposure 7 ngày; không suy được từ 610 paid cuối tháng | Chưa kích hoạt |
| 3 · O3 | > 1.000đ | Không có AI free thực, exposure và ≥ 200 paid trong cửa sổ 7 ngày | Chưa kích hoạt; ưu tiên đi lấy bằng chứng |
| 4 · G1 | > 71/1.260 | Không có paid đầu tháng hay tập mất quyền cuối tháng | Chưa kích hoạt |
| 5 · G2 | > 6 tháng hoặc đóng góp ≤ 0 | Không có kỳ tháng đối soát và exposure | Chưa kích hoạt |

Luật 3 là bước ưu tiên xác minh nguồn chi vì kịch bản cho thấy AI free có thể lớn hơn AI paid; không phải tuyên bố nó chạy sớm nhất theo thời gian thực. Khi có ledger, xét tất cả luật độc lập; nếu Luật 5 cũng đủ điều kiện thì đóng băng ngân sách trước, tránh nhân đôi hành động.

## Cổng và bằng chứng

Các cổng là kế hoạch giả lập tính từ D0 = 14/12/2026. Báo cáo này và [hợp đồng đo](measurement-contract.md) là bằng chứng phân tích đang tồn tại; **không thay cho raw events hoặc ledger để chứng minh qua cổng trong tương lai**.

| Cổng | Bằng chứng đang có | Bằng chứng phải bổ sung để ra quyết định | Trạng thái 14/12/2026 |
|---|---|---|---|
| 30 · 13/01/2027 | Bảng giữ chân của đề và định nghĩa L1 | Hai export cohort có account_id đã ẩn danh, việc thật ở tuần đầu/tuần sau, đối soát loại test và mỗi cohort ≥ 100 người hợp lệ | 0 cohort kiểm chứng được theo thẻ; chưa đến cổng, chưa được tuyên bố qua |
| 60 · 12/02/2027 | Kịch bản G2 ở trên và ngưỡng đóng góp 70.000đ/paid/tháng | Ledger tháng 01/2027 gồm AI paid/free và paid-account-days, billing reconciliation, tính G2 không làm tròn trước khi so | Chưa đủ bằng chứng |
| 90 · 14/03/2027 | Cùng định nghĩa G2, kế hoạch PIVOT một lần | Ledger tháng 02/2027 sau pivot, cùng cách phân bổ, biên bản GO/KILL | Chưa đủ bằng chứng |

Lý do chọn 2 cohort ở ngày 30: cần lặp lại phép đo ít nhất một lần, không chỉ chứng minh tracking chạy một tuần. Mức ≥ 100 người/cohort là sàn vận hành tự chọn; sai số 95% của một tỷ lệ gần 50% tại n = 100 còn khoảng ±9,8 điểm phần trăm theo xấp xỉ nhị thức, nên không đủ để khẳng định chênh lệch 3 điểm. Thiếu mẫu không được tạo thêm người giả hoặc bỏ điều kiện cổng.

Chỉ ngày 30 được FIX việc đo. Ngày 60 trượt kinh tế thì PIVOT gói/hạn mức; ngày 90 vẫn không đạt thì KILL thử nghiệm mua khách trả phí của gói hiện tại, không tự động yêu cầu đóng toàn bộ sản phẩm. Không qua cổng khi thiếu bằng chứng. Tất cả kiểm tra trong repo chỉ dùng số tổng hợp của đề, không có dữ liệu người dùng thật.
