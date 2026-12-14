# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply · Bài A, số tình huống của đề
- Loại: B2C
- Cập nhật: 14/12/2026 · ngưỡng đã commit/push tại 3eb39d3 trước khi đọc Khối 2
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần kế tiếp · hiện chưa đo đúng thẻ; proxy W1 đợt 3 = 49% · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần kế tiếp | Chưa đủ event; W1 đề: 58% / 55% / 49%, đợt 3 giảm 9 điểm so đợt 1 | chưa có mốc / chưa có mốc / chưa có mốc | TỰ ĐO · dự kiến 04/01/2027 | G1 · 2–4 tuần | XÁM |
| BÁO SỚM | L2 | Kích hoạt trong 7 ngày | Chưa có cửa sổ 7 ngày + mở biên bản; hoàn tất ngày đầu = 4.080/12.000 = 34% là proxy | chưa có mốc / chưa có mốc / chưa có mốc | TỰ ĐO · dự kiến 04/01/2027 | G2 · 4–8 tuần | XÁM |
| VẬN HÀNH | O1 | AI/người paid | Chưa có ledger tháng; 28.000đ là kế hoạch Khối 1 | ≤ 28.000 / > 28.000 đến 29.000 / > 29.000đ | TỰ TÍNH O1 | G2 · 1–4 tuần | XÁM |
| VẬN HÀNH | O2 | AI top 10% paid | Chưa có nhóm/chi phí thực cùng kỳ; 85.000đ là kế hoạch Khối 1 | ≤ 28.000 / > 28.000 đến 29.000 / > 29.000đ | TỰ TÍNH O2 | G2 · 1–4 tuần | XÁM |
| VẬN HÀNH | O3 | AI free phân bổ/paid | Thiếu paid-account-days và AI free thực; kịch bản snapshot ≈ 36.885,25đ | ≤ 500 / > 500 đến 1.000 / > 1.000đ | TỰ TÍNH O3 | G2 · 1–4 tuần | XÁM |
| KẾT QUẢ | G1 | Churn paid tháng | Chưa có tập paid đầu tháng và số mất quyền cuối tháng; 610 paid cuối tháng không đủ | ≤ 71/1.386 / > 71/1.386 đến 71/1.260 / > 71/1.260 | TỰ TÍNH G1 | LTV/CAC mô hình | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn sau mọi AI | Thiếu O1/O3 thực; kịch bản snapshot = 420.000/(99.000 − 28.000 − 36.885,25) ≈ 12,31 tháng | ≤ 420/71 / > 420/71 đến 6 / > 6 tháng hoặc đóng góp ≤ 0 | TỰ TÍNH G2 | Kết quả kinh tế | XÁM |

XÁM là thiếu dữ liệu đúng định nghĩa hoặc thiếu mốc, không có nghĩa an toàn. Giữ chân sử dụng trong đề không phải churn thanh toán; chi phí/đầu người Khối 1 là đầu vào kế hoạch. [Đối soát số, giả định và điều kiện kích hoạt](evidence/keeply-audit.md) ghi riêng kịch bản, không tô màu dữ liệu giả định thành quan sát thật.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU O1 > 29.000đ TRONG 1 cửa sổ 7 ngày VÀ ≥ 200 paid, ledger đủ THÌ dừng tăng quảng cáo và sửa tác vụ AI tốn nhất KHÔNG THÌ không mua thêm khách để che chi phí.
2. ⏹ NẾU O2 > 29.000đ TRONG 1 cửa sổ 7 ngày VÀ ≥ 20 heavy, ledger đủ THÌ dừng thử nghiệm không giới hạn và soạn gói nặng KHÔNG THÌ không hạ chất lượng âm thầm hay loại outlier.
3. ⏹ NẾU O3 > 1.000đ TRONG 1 cửa sổ 7 ngày VÀ ≥ 200 paid, ledger đủ THÌ dừng tặng thêm lượt free và giữ hạn mức 3 cuộc/tháng KHÔNG THÌ không tăng quảng cáo kéo free hoặc nâng hạn mức.
4. NẾU G1 > 71/1.260 TRONG 1 tháng đã đóng VÀ ≥ 200 paid đầu tháng THÌ gọi 10 khách rời bỏ và sửa một nguyên nhân lặp lại KHÔNG THÌ không tăng quảng cáo bù churn hay bỏ khách khỏi mẫu.
5. ⏹ NẾU G2 > 6 tháng hoặc đóng góp ≤ 0 TRONG 1 tháng đối soát VÀ ≥ 200 paid THÌ đóng băng mua khách và thử giảm tổng AI trong 7 ngày KHÔNG THÌ không giảm giá hoặc bỏ AI free khỏi phép tính.

- GUARDRAIL: Đẩy L2 thì O1 + O3 ≤ 29.000đ; giảm AI thì L1 không thấp hơn đối chứng quá 3 điểm phần trăm trên 2 cohort trưởng thành, ≥ 100 người/nhóm; thiếu số chưa được triển khai rộng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 3 là ưu tiên xác minh, **chưa có luật nào đủ điều kiện chạy**: 9.000 free và 610 paid cuối tháng cho kịch bản O3 ≈ 36.885,25đ > 1.000đ, nhưng không chứng minh ledger, exposure và cửa sổ 7 ngày; nếu xác minh đúng sẽ chạy Luật 3, nếu chưa đủ thì vẫn XÁM.

## Cổng 90 ngày

D0 = 14/12/2026; đây là lịch quyết định cho bài giả lập. Bằng chứng hiện có nằm trong báo cáo đối soát; chưa có log kinh doanh thật để kết luận qua cổng.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 13/01/2027 | Số cohort tính được L1 đúng thẻ | ≥ 2 cohort hoàn chỉnh; mỗi cohort đủ ≥ 100 người có việc thật tuần đầu | [Báo cáo § Cổng và bằng chứng](evidence/keeply-audit.md#cổng-và-bằng-chứng) + [sự kiện yêu cầu](evidence/measurement-contract.md); hiện 0 cohort được kiểm chứng | FIX một lần: sửa tracking trong 7 ngày; không đạt ở lần kiểm lại thì PIVOT cách thu thập trước khi tăng chi |
| Ngày 60 · 12/02/2027 | G2 · Hoàn vốn sau mọi AI | ≤ 6 tháng trên tháng đã đối soát | [Báo cáo § Kịch bản](evidence/keeply-audit.md#kịch-bản-snapshot-không-phải-số-đã-đo); cần thay bằng ledger thực, hiện chưa xét được | PIVOT gói dùng nặng/hạn mức free, giữ đóng băng tăng chi mua khách |
| Ngày 90 · 14/03/2027 | G2 · Hoàn vốn sau mọi AI | ≤ 6 tháng trên tháng đã đối soát | [Báo cáo § Cổng và bằng chứng](evidence/keeply-audit.md#cổng-và-bằng-chứng); cần đối soát tháng sau pivot, hiện chưa xét được | KILL thử nghiệm mua khách trả phí của gói hiện tại; ngừng mở rộng và chốt báo cáo học được |

- KILL CRITERIA: Đến 14/03/2027 (ngày 90), nếu G2 vẫn > 6 tháng hoặc đóng góp ≤ 0 sau lần PIVOT ngày 60 thì dừng thử nghiệm mua khách trả phí của gói Keeply hiện tại; thiếu bằng chứng đối soát cũng không được qua cổng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Giữ chân tuần kế tiếp | meeting_completed + summary_opened theo account/cohort, loại test và đủ 2 cohort; W1 trong đề chưa có mẫu thô hoặc mốc | Dự kiến 04/01/2027; thiếu mẫu tiếp tục XÁM |
| L2 · Kích hoạt 7 ngày | signup_at và lần đầu có việc thật trong 7 ngày, đủ tuổi; không thay bằng D1 = 34% | Dự kiến 04/01/2027; thiếu mẫu tiếp tục XÁM |
| O1 · AI/paid | Ledger AI paid gồm lỗi/retry và paid-account-days cùng kỳ | Dự kiến 21/12/2026 cho cửa sổ 7 ngày |
| O2 · AI heavy | Xếp hạng chi phí thật, top 10%, ≥ 20 người và exposure của nhóm | Dự kiến 21/12/2026; thiếu mẫu tiếp tục XÁM |
| O3 · AI free/paid | Ledger AI free và paid-account-days cùng cửa sổ, không lấy 610 cuối tháng thay thế | Dự kiến 21/12/2026 cho cửa sổ 7 ngày |
| G1 · Churn paid | Tập paid đầu/cuối tháng cùng ID và trạng thái entitlement | Dự kiến 01/02/2027 cho tháng lịch 01/2027 đầy đủ |
| G2 · Hoàn vốn | Đối soát tháng O1/O3, doanh thu và CAC, không dùng kịch bản snapshot làm actual | Dự kiến 01/02/2027 cho tháng lịch 01/2027 đầy đủ |
