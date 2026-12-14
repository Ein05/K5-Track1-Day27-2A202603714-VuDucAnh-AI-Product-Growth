# Trạm 3 · Ngưỡng

## Nguồn và quy ước chốt trước khi mở Khối 2

Ngày chốt: **14/12/2026**. Nguồn duy nhất của kinh tế đơn vị là [Khối 1 bài A](../docs/02-bon-de.md#bài-a--keeply-b2c): giá 99.000đ/tháng, AI paid trung bình 28.000đ/tháng, AI nhóm dùng nặng 85.000đ/tháng, AI free 2.500đ/người/tháng, CAC 420.000đ, mục tiêu LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng. Chưa đọc số tháng đầu khi lập bảng này.

Chỉ tính đóng góp sau AI; chưa có số cho thuế, hoàn tiền, phí thanh toán hay hạ tầng khác nên các trần chi phí dưới đây là **trần lạc quan**, không phải chứng nhận lợi nhuận. Không dùng NGÀNH vì chưa có deck/benchmark được kiểm tra. TỰ ĐO chưa có mốc thì tô XÁM dù có thể đã có giá trị quan sát.

Mọi tỷ lệ được tính bằng số chưa làm tròn; các phân số ở G1/G2 là ranh giới chính thức. Tháng kế hoạch = 30 ngày, tuần = 7 ngày, múi giờ UTC+7. Mẫu số bằng 0 hoặc thiếu cửa sổ thì XÁM, không thay bằng 0. Tất cả khoản AI gồm cả retry và lỗi thực tế đã phát sinh.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần kế tiếp | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Thiếu cohort sự kiện và deck nên không suy tỷ lệ quay lại từ churn thanh toán hoặc bịa mức ngành. |
| L2 | Kích hoạt trong 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Chưa biết mức hoàn tất việc thật của người mới nên phải đo trước khi đặt đèn. |
| O1 | Chi phí AI/người trả tiền | ≤ 28.000đ/người/tháng | > 28.000 và ≤ 29.000đ/người/tháng | > 29.000đ/người/tháng | TỰ TÍNH: xem phép tính O1 | 28.000đ là mức kế hoạch của đề; vượt 29.000đ thì ngay riêng AI paid đã làm hoàn vốn quá 6 tháng. |
| O2 | Chi phí AI nhóm 10% dùng nặng nhất | ≤ 28.000đ/người/tháng | > 28.000 và ≤ 29.000đ/người/tháng | > 29.000đ/người/tháng | TỰ TÍNH: xem phép tính O2 | Áp mục tiêu hoàn vốn riêng cho nhóm nặng để không che phân khúc kém kinh tế bằng trung bình toàn app. |
| O3 | Gánh chi phí miễn phí/người trả tiền | ≤ 500đ/người paid/tháng | > 500 và ≤ 1.000đ/người paid/tháng | > 1.000đ/người paid/tháng | TỰ TÍNH: xem phép tính O3 | Ngân sách free chỉ còn 1.000đ trên mỗi paid ở O1 kế hoạch; giữ nửa làm dự phòng để đèn bật trước khi hết đệm. |
| G1 | Churn trả tiền theo tháng | ≤ 71/1.386 (≈ 5,1227%) | > 71/1.386 và ≤ 71/1.260 (≈ 5,6349%) | > 71/1.260 (≈ 5,6349%) | TỰ TÍNH: xem phép tính G1 | Xanh giữ LTV/CAC mô hình ≥ 3,3 với đệm 10%; đỏ khi ngay kịch bản chưa phân bổ AI free cũng không đạt 3. |
| G2 | Thời gian hoàn vốn CAC toàn bộ AI | ≤ 420/71 tháng (≈ 5,9155) | > 420/71 và ≤ 6 tháng | > 6 tháng hoặc đóng góp ≤ 0 | TỰ TÍNH: xem phép tính G2 | Xanh giữ tốc độ hoàn vốn của kế hoạch không có free load; đỏ là vi phạm mục tiêu 6 tháng sau khi tính AI free. |

## Phép tính TỰ TÍNH

### O1

- Đóng góp paid kế hoạch = 99.000 − 28.000 = **71.000đ/người/tháng**.
- Đóng góp tối thiểu để hoàn vốn 6 tháng = 420.000 ÷ 6 = **70.000đ/người/tháng**.
- AI tối đa nếu chưa phân bổ AI free = 99.000 − 70.000 = **29.000đ/người/tháng**.
- Khoảng đệm kế hoạch = 29.000 − 28.000 = **1.000đ**; vì vậy xanh đến 28.000, vàng đến 29.000, đỏ trên 29.000. Đây là điều kiện cần; O1 đạt chưa đảm bảo G2 đạt.
- Khi đọc hằng tuần: O1 = AI paid phát sinh trong 7 ngày ÷ paid-account-days cùng 7 ngày × 30. Đây là run-rate cảnh báo, không phải hóa đơn tháng đã chốt.

### O2

- Giả định chính sách công khai: áp CAC 420.000đ và mục tiêu 6 tháng cho riêng phân khúc dùng nặng, dù đề chỉ cho CAC bình quân. Cần thay bằng CAC phân khúc khi có đo lường; không khẳng định đề đã cho CAC của nhóm nặng.
- Ngân sách AI của nhóm = 99.000 − 420.000 ÷ 6 = **29.000đ/người/tháng**; đích xanh giữ 28.000đ như O1.
- Khối 1 cho nhóm này AI 85.000đ: đóng góp = 99.000 − 85.000 = **14.000đ**; hoàn vốn = 420.000 ÷ 14.000 = **30 tháng** trước AI free. Vì vậy phải tách gói/hạn mức thay vì chỉ nhìn trung bình.
- Xếp hạng theo chi phí AI từng tài khoản trong cửa sổ, lấy ceil(10% × N paid), xử lý hòa bằng account_id; chia chi phí nhóm cho paid-account-days nhóm × 30. Chỉ chạy luật sau ít nhất 20 tài khoản trong nhóm.

### O3

- Ngân sách free trên một paid = 99.000 − 28.000 − 420.000 ÷ 6 = **1.000đ/tháng**.
- Với AI free 2.500đ/tháng, tỷ lệ free/paid tối đa theo kế hoạch = 1.000 ÷ 2.500 = **0,4**; đây là tỷ lệ tài khoản tương đương cả tháng, không phải tỷ lệ chuyển đổi cohort.
- Đệm xanh tự chọn = 50% × 1.000 = **500đ**; phần 50% là chính sách giữ một nửa ngân sách cho biến động, không phải số của đề hay chuẩn ngành.
- O3 = toàn bộ AI free trong kỳ ÷ paid-account-days cùng kỳ × 30; nếu O1 thực tế tăng, ngân sách còn lại thực = max(0; 29.000 − O1), nên luôn đọc thêm G2, không xem O3 xanh là đủ.

### G1

- Giả định mô hình LTV: churn tháng ổn định, không có mở rộng gói, không chiết khấu, đóng góp paid 71.000đ cố định; tuổi thọ kỳ vọng = 1 ÷ churn. Đây là mô hình, chưa phải LTV quan sát.
- LTV/CAC = 71.000 ÷ (churn × 420.000).
- Muốn ≥ 3: churn ≤ 71.000 ÷ (3 × 420.000) = **71/1.260 ≈ 5,6349%/tháng**.
- Đích xanh thêm đệm 10% cho tỷ số: 3 × 1,10 = **3,3**; churn ≤ 71.000 ÷ (3,3 × 420.000) = **71/1.386 ≈ 5,1227%**.
- Chưa tính AI free nên ngưỡng này lạc quan; không diễn giải churn nhỏ hơn trần là công ty chắc chắn khỏe. Không chuyển churn thanh toán thành retention sử dụng L1.

### G2

- Đóng góp sau AI toàn app trên một paid = 99.000 − O1 − O3.
- Hoàn vốn đơn giản = 420.000 ÷ (99.000 − O1 − O3); đóng góp ≤ 0 thì không hoàn vốn.
- Mốc kế hoạch không có AI free = 420.000 ÷ (99.000 − 28.000 − 0) = **420/71 ≈ 5,9155 tháng**.
- Trần = **6 tháng** từ Khối 1; tương đương O1 + O3 ≤ 29.000đ. Không dùng doanh thu 99.000đ làm mẫu số hoàn vốn.
- Đây là chỉ báo hoàn vốn tĩnh, giả định khách còn ở lại và chi phí không đổi; churn thực tế và các chi phí chưa có khiến kết quả xấu hơn. G1 và G2 phải đọc cùng nhau.

## Kế hoạch đo mốc và kỷ luật thay đổi

L1 dùng cohort đăng ký 14–20/12 và 21–27/12; mẫu số là người có việc thật tuần đăng ký, tử số là người trong mẫu số quay lại có việc thật ở tuần kế tiếp. L2 theo từng tài khoản của hai cohort đó, chờ đủ 7 ngày từ signup. Chốt dữ liệu 04/01/2027 sau khi tất cả cửa sổ đã đóng. Nếu mỗi cohort có dưới 100 tài khoản hợp lệ thì công bố thiếu mẫu và giữ XÁM; không hứa có mốc bất kể dữ liệu. Mốc sau này phải thành phiên bản ngưỡng mới, không tô lại Khối 2 của bài này.

Độ trễ dự báo L1 → G1 là 2–4 tuần, L2 → G2 là 4–8 tuần: giả thuyết để kiểm, chưa có bằng chứng nhân quả. Tạm thời chưa viết luật đỏ cho L1/L2 vì chưa có ngưỡng. 5 luật số tập trung vào những chỉ số đã có trần kinh tế.
