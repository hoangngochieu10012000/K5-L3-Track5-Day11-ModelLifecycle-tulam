# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4 (chênh +0.214).
- Độ chính xác ước lượng và thật của tháng đó: Ước lượng (CBPE) = 0.780, độ chính xác thật = 0.566 (chênh +0.214).
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Giả định "không có trôi khái niệm" (quan hệ giữa điểm số đã hiệu chỉnh và nhãn thật không đổi) và "dữ liệu mới không rơi ngoài vùng phân phối tham chiếu" bị vi phạm; nguyên nhân là TD-03 (Phòng Đào tạo đổi sang bộ đề B không báo chủ mô hình làm thang điểm kiểm tra lệch mạnh, khiến mô hình tự tin cao giả tạo nên CBPE báo yên ở 0.780 trong khi thực tế tụt xuống 0.566).
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không bắt được; ở T6, CBPE ước lượng 0.698 so với thật 0.664 (chênh chỉ +0.034), vì CBPE chỉ cộng xác suất hiệu chỉnh theo ngưỡng đang chạy chứ không kiểm chứng xem ngưỡng 0.58 có phải ngưỡng đã được Ủy ban phê duyệt hay không.

## 2 · Conformal

- q̂: 0.677 (giá trị chính xác 0.6767).
- Tháng độ phủ thấp nhất và độ phủ: T4, độ phủ = 0.741 (rơi sâu dưới mức bảo đảm 0.900).
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ (độ phủ T1 = 0.848 so với Nam = 0.911; và thấp hơn ở mọi tháng, xuống thấp nhất 0.657 ở T4 so với Nam 0.754).
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Vì giả định dữ liệu mới hoán đổi được (exchangeable) với dữ liệu hiệu chuẩn T1 bị phá vỡ bởi TD-03 (đổi bộ đề B gây trôi phân phối và trôi khái niệm mạnh).
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Số ca có tập dự đoán hai nhãn `{DUYET, TU_CHOI}` (số ca phải chuyển người xét) và số ca tập rỗng có ngay lúc chấm điểm — ở T4 số ca tập hai nhãn sụt mạnh xuống 257 ca so với mức 352–382 ca ở các tháng khác, báo hiệu mô hình đang tự tin bất thường.

## 3 · Ký số

- Tháng bị từ chối chạy: T6 (ngưỡng trong nhật ký 0.58 khác ngưỡng đã ký 0.50).
- Số quyết định bị lật: 84 quyết định.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Xác minh chữ ký HMAC-SHA256 trên tuyên bố lập tức thất bại (báo chữ ký KHÔNG HỢP LỆ) và hệ thống từ chối nạp cấu hình, vì nội dung tuyên bố bị sửa không còn khớp với chữ ký gốc tạo bởi khóa bí mật.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: OMS/Sigstore dùng mật mã bất đối xứng (chứng thư ngắn hạn Fulcio gắn danh tính người ký) và ghi vào nhật ký minh bạch chỉ-thêm Rekor, nên không cần chia sẻ chung một khóa bí mật (ngăn người xác minh tự ký giả) và mọi lần ký đều có vết kiểm toán công khai không thể xóa sửa.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: (1) Đặt ký số OMS/Sigstore ngay tại cổng nạp mô hình và cấu hình vận hành để chặn đứng thay đổi trái phép như T6 trước khi phát sinh quyết định sai (giới hạn: không phát hiện được trôi dữ liệu hay trôi khái niệm khi cấu hình vẫn hợp lệ); (2) Dùng split conformal — nâng cấp sang Mondrian conformal hiệu chuẩn riêng cho Nam và Nữ — ngay lúc chấm điểm để chuyển ca không chắc chắn cho nhân viên và theo dõi số ca chuyển người theo thời gian thực (giới hạn: mất bảo đảm độ phủ khi vi phạm tính hoán đổi như T4 và split thường chỉ bảo đảm trung bình chung chứ không bảo đảm cho từng nhóm); (3) Dùng CBPE ước lượng nhanh hiệu năng trong giai đoạn chờ nhãn thật (giới hạn: bị mù và báo yên giả tạo khi có trôi khái niệm như T4 nên luôn phải chạy kèm PSI, CUSUM và phân tích kết quả thật khi nhãn về).
