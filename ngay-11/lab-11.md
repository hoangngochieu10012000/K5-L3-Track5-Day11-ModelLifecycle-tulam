# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: Ở tháng T3, PSI lớn nhất chỉ là 0.17 (số năm kinh nghiệm) ở mức cảnh báo do chiến dịch tuyển tài xế mới TD-02, trong khi tỷ lệ khớp (0.69), DI giới tính (0.99) và lệch tỷ lệ duyệt (0.07) đều bình thường nên nhóm chỉ điều tra và theo dõi tiếp. Ngược lại, tháng T4 có PSI điểm bài kiểm tra nhảy lên 1.29 (vượt xa ngưỡng dừng 0.25) do TD-03 đổi sang bộ đề B không báo trước, làm tỷ lệ khớp rơi xuống 0.57 và lệch tỷ lệ duyệt lên 0.32, nên bắt buộc phải tạm dừng mô hình để quy đổi thang điểm thay vì để chạy tiếp.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: Ở T6, PSI lớn nhất chỉ là 0.17 (thậm chí thấp hơn T5 là 0.18), nhưng lệch tỷ lệ duyệt nhảy lên 0.14 và DI giảm xuống 0.62; đối chiếu vết kiểm toán bằng `tai_hien.py --thang T6` phát hiện cả 800 quyết định đều dùng ngưỡng 0.58 thay vì ngưỡng 0.50 đã duyệt ở TD-01, làm 84 hồ sơ đổi đề xuất. Nếu không có sổ đăng ký mô hình và nhật ký quyết định ghi nhận ngưỡng và mã băm (2d8267ed), nhóm sẽ không thể chứng minh ngưỡng đã bị đổi trái phép và rất dễ kết luận nhầm là trôi khái niệm rồi huấn luyện lại vô ích.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Sau Lab, nhóm muốn bổ sung điều kiện cỡ mẫu/khoảng tin cậy cho ngưỡng `DI_GIOI_TINH` (đang đặt cứng cảnh báo 0.85 và dừng 0.80) và giữ chặt ngưỡng `LECH_TY_LE_DUYET` (0.08/0.12) vì ở T1–T4 số ứng viên nữ chỉ khoảng 95–112 người/tháng nên DI dao động mạnh do nhiễu lấy mẫu, trong khi ở T6 chính `LECH_TY_LE_DUYET` (0.14) kết hợp `DI_GIOI_TINH` (0.62) mới bắt được việc đổi ngưỡng trái phép 0.58 mà PSI (0.17) bỏ sót.

## Nguồn đã kiểm lại

- SEC, Administrative Proceeding File No. 3-15570, *In the Matter of Knight Capital Americas LLC* (16/10/2013): xác nhận 97 email cảnh báo "Power Peg disabled" gửi từ 8:01 sáng trước giờ mở cửa, thiệt hại hơn 460 triệu USD trong 45 phút và mức phạt 12 triệu USD.
- NYDFS, *Report on Apple Card Investigation* (tháng 3/2021): xác nhận phân tích khoảng 400.000 hồ sơ ứng viên New York và kết luận không vi phạm luật cho vay công bằng.
- Board of Governors of the Federal Reserve System, *SR 11-7: Guidance on Model Risk Management* (4/4/2011): xác nhận ba thành phần thẩm định mô hình (Evaluation of Conceptual Soundness, Ongoing Monitoring, Outcomes Analysis).
- `du-lieu/tom-tat-vong-doi-mo-hinh.md`, `du-lieu/nhat-ky-thay-doi.csv` và các file kết quả trong `ket-qua/` (`so-mo-hinh.json`, `theo-doi.md`, `canh-bao.md`).
