# Trạm 4 · Luật xử lý

Các mức lấy nguyên từ [ngưỡng đã commit trước Khối 2](3-thresholds.md), commit 3eb39d3. Đây là chính sách vận hành cho tình huống giả lập, không phải lệnh thực thi lên khách hàng thật. Owner ghi trong CSV; người trực xác nhận đủ mẫu và cửa sổ trước khi chạy. Không kích hoạt chỉ vì một phép tính kịch bản vượt trần.

Các mức mẫu 200 paid và 20 heavy là điều kiện vận hành tự chọn để tránh một tài khoản làm lệch bình quân, không phải kiểm định thống kê hay benchmark. Giữ cả outlier có chi phí thật. L1/L2 chưa có mốc nên chưa có luật đỏ; ngày 30 bắt buộc kiểm chứng khả năng đo.

## Luật 1 · O1 ⏹

- NẾU: O1 > 29.000đ/người/tháng.
- TRONG: 1 cửa sổ 7 ngày đã đối soát, tính run-rate từ toàn bộ chi phí AI paid thực tế và paid-account-days.
- VÀ: Có ít nhất 200 tài khoản paid và ledger đã ghép đủ chi phí retry/lỗi; không dùng riêng số paid cuối tháng làm exposure.
- THÌ: Dừng tăng ngân sách quảng cáo; Engineering thay tác vụ AI tốn tiền nhất bằng tuyến có cache/giới hạn token trong tuần kế tiếp, FinOps đối soát lại sau 7 ngày.
- KHÔNG THÌ: Không đổ thêm quảng cáo để pha loãng tỷ trọng người dùng nặng và không bỏ chi phí lỗi khỏi O1.

## Luật 2 · O2 ⏹

- NẾU: O2 > 29.000đ/người/tháng.
- TRONG: 1 cửa sổ 7 ngày đã đối soát, lấy đúng nhóm top 10% chi phí theo thẻ đo.
- VÀ: Nhóm có ít nhất 20 tài khoản; cost và paid-account-days khớp cùng cửa sổ.
- THÌ: Dừng thử nghiệm dùng không giới hạn; PM áp trần thử nghiệm cho tài khoản tự nguyện tham gia và soạn gói dùng nặng có giá bù AI trong 7 ngày, giữ quyền lợi đã cam kết của thuê bao hiện tại.
- KHÔNG THÌ: Không mua thêm người dùng để che lỗ của nhóm nặng, không hạ chất lượng biên bản âm thầm và không loại tài khoản tốn nhất khỏi mẫu.

## Luật 3 · O3 ⏹

- NẾU: O3 > 1.000đ/người paid/tháng.
- TRONG: 1 cửa sổ 7 ngày đã đối soát, phân bổ toàn bộ AI free lên paid-account-days rồi nhân 30.
- VÀ: Có ít nhất 200 tài khoản paid cùng cửa sổ và usage ledger tách được trạng thái free/paid tại thời điểm phát sinh.
- THÌ: Dừng ưu đãi tặng thêm lượt free; PM giữ hạn mức 3 cuộc họp miễn phí/tháng của đề, tắt chạy lại tự động không cần thiết trong 7 ngày và đo L1/L2 trên cohort mới.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo kéo thêm tài khoản miễn phí và không nâng hạn mức free để giữ số đăng ký đẹp.

## Luật 4 · G1

- NẾU: G1 > 71/1.260 (≈ 5,6349%) trong tháng.
- TRONG: 1 tháng lịch đã đóng và đối soát quyền thuê bao đầu/cuối tháng.
- VÀ: Có ít nhất 200 tài khoản paid đầu tháng; bao gồm cả rời bỏ do thanh toán lỗi.
- THÌ: Gọi 10 khách vừa mất quyền paid trong tuần kế tiếp; PM ghi nguyên nhân theo bằng chứng và sửa một lỗi lặp lại ảnh hưởng nhiều khách nhất, tách luồng phục hồi thanh toán khỏi vấn đề giá trị sản phẩm.
- KHÔNG THÌ: Không tăng quảng cáo bù churn và không tự loại khách ít dùng hay hủy vì lỗi thanh toán để làm đẹp tỷ lệ.

## Luật 5 · G2 ⏹

- NẾU: G2 > 6 tháng hoặc đóng góp sau toàn bộ AI ≤ 0đ/người/tháng.
- TRONG: 1 tháng đã chốt đầy đủ AI paid, AI free và paid-account-days.
- VÀ: Có ít nhất 200 tài khoản paid trong kỳ, CAC dùng đúng 420.000đ của đề; công bố rõ đây là hoàn vốn mô hình, chưa phải thời gian hoàn vốn cohort đã quan sát.
- THÌ: Đóng băng ngân sách mua khách; Founder giao PM và Engineering chạy một thử nghiệm giảm tổng AI trong 7 ngày rồi cập nhật bảng đóng góp, chỉ mở lại chi khi kỳ đối soát tiếp theo đạt ≤ 6 tháng và qua guardrail.
- KHÔNG THÌ: Không giảm giá gói 99.000đ để đẩy chuyển đổi và không tăng ngân sách mua khách dựa trên doanh thu chưa trừ AI free.

## Guardrail

- Khi đẩy L2 bằng ưu đãi hoặc giới thiệu thêm người dùng, O1 + O3 không được vượt 29.000đ/người paid/tháng ở cửa sổ 7 ngày có đủ mẫu; vượt thì dừng biến thể, không tính tăng kích hoạt là thắng.
- Khi giảm O1/O2/O3 bằng hạn mức hay đổi tuyến AI, L1 của nhóm thử nghiệm không được thấp hơn nhóm đối chứng cùng kỳ quá 3 điểm phần trăm, trên 2 cohort tuần đã trưởng thành và mỗi nhóm ít nhất 100 người có việc thật tuần đầu; thiếu dữ liệu thì chưa được công bố thắng hoặc triển khai rộng.
- Mức 3 điểm phần trăm là ngân sách tổn hại tự chọn, chưa phải ngưỡng có ý nghĩa thống kê. Với 100 người/nhóm sai số còn lớn; quyết định triển khai rộng cần khoảng tin cậy/thiết kế mẫu phù hợp, không coi 100 người là bảo đảm phát hiện được chênh lệch 3 điểm.
- Chỉ số XÁM không kích hoạt luật số. Mất khả năng đo phải được đưa vào cổng học; không thay XÁM bằng XANH. Nếu nhiều luật đủ điều kiện cùng lúc, ưu tiên đóng băng chi ở Luật 5 rồi xử lý nguồn chi O3/O2/O1; không nhân đôi việc dừng ngân sách.
