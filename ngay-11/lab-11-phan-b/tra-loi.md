# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối các đặc trưng đầu vào tháng t giống tập tham chiếu lúc kiểm định (không trôi, PSI = 0) | Có ít nhất một đặc trưng đầu vào tháng t trôi khỏi tập tham chiếu (PSI > 0) | 0.01 | Một phía (phía phải) |
| Đặc trưng × tháng | Phân phối của từng đặc trưng ở tháng t giống phân phối tham chiếu (không có trôi tại ô đó) | Phân phối của đặc trưng ở tháng t khác phân phối tham chiếu (có trôi tại ô đó) | 0.05 (hiệu chỉnh Bonferroni/BH cho 24 phép) | Một phía (phía phải χ²) |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ mô hình đề xuất duyệt theo chuỗi quyết định ổn định bằng mức nền p0 | Tỷ lệ mô hình đề xuất duyệt dịch chuyển tăng hoặc giảm so với mức nền p0 | k = 0.5, h = 5 (ARL0 ≈ 465/phía) | Hai phía |
| DI giới tính tháng t | Tỷ lệ tác động giới tính DI ở tháng t đạt chuẩn (DI >= 0.80) | Tỷ lệ tác động giới tính DI ở tháng t thấp hơn chuẩn (DI < 0.80) | 0.05 (KTC 95% bootstrap) | Một phía (phía trái; đối chiếu KTC 95% với 0.80) |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6 (đều có p bootstrap = 0.0005 < 0.01; T1 có p = 0.1059 và T2 có p = 0.3018 không bác bỏ H0).
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Rất lỏng, vì phân vị 99 của PSI lớn nhất dưới H0 chỉ là 0.019 (giá trị lớn nhất trong 2.000 mẫu bootstrap cũng chỉ là 0.029); ngưỡng 0.10 cao hơn gấp hơn 5 lần phân vị 99 nên bỏ qua các trôi có ý nghĩa thống kê nhỏ nhưng ngược lại giúp lọc bớt thay đổi quá nhỏ về mặt thực tiễn.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp hoàn toàn đến 3 chữ số thập phân ở cả 4 đặc trưng (0.017, 0.014, 0.017, 0.012). Hệ số là 1/N vì trong quy trình bootstrap tập gốc tham chiếu (M = 977) được giữ cố định, chỉ rút mẫu lại cho tháng vận hành (N = 800); hệ số (1/M + 1/N) chỉ dùng khi cả hai tập đều là mẫu ngẫu nhiên độc lập rút từ tổng thể.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không nghiêm trọng như nhau về trôi đầu vào: p = 0.0005 chỉ phản ánh rằng cả hai tháng đều khó có thể là nhiễu lấy mẫu (bị chặn dưới bởi 1/(2000+1)), chứ không đo độ lớn hiệu ứng; thực tế PSI lớn nhất của T4 là 1.286 (điểm bài kiểm tra — trôi cực lớn do đổi bộ đề) lớn hơn gấp hơn 7 lần so với T6 là 0.173 (số năm kinh nghiệm — chỉ trôi vừa).

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6/24 / 5/24 / 5/24
- Ô bị loại sau hiệu chỉnh: T5 · Loại xe (χ² = 7.0, bậc tự do = 2, p = 3.06e-02)
- Vì sao ô đó nhiều khả năng là báo động sai: Khi thực hiện m = 24 phép kiểm ở α = 0.05, ngay cả khi tất cả H0 đều đúng thì kỳ vọng đã có α·m = 1.2 báo động sai và xác suất có ít nhất một báo sai lên tới ~0.71; ô T5 · Loại xe có p = 0.0306 lớn hơn nhiều so với ngưỡng Bonferroni (0.00208) và cũng bị BH loại, đồng thời PSI loại xe ở T5 chỉ là 0.02 và không có thay đổi nào về loại xe trong `nhat-ky-thay-doi.csv`.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (lần báo ở Q02421, phía tăng)
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (lần báo ở Q04116, phía giảm)
- Báo động không nối được với thay đổi nào trong nhật ký: Lần báo 1 ở T2 (phía giảm, mã báo Q01503, điểm bắt đầu ước lượng Q01494) không nối được với bất kỳ thay đổi nào trong `nhat-ky-thay-doi.csv` hay cột ngưỡng (tháng T2 vận hành hoàn toàn ổn định).
- Giải thích bằng ARL0: Với thiết kế CUSUM k = 0.5, h = 5.0, độ dài chạy trung bình khi quá trình ổn định là ARL0 ≈ 465 quan sát cho mỗi phía (khoảng 232–250 quan sát cho hai phía); do đó trên chuỗi 1.600 quyết định của hai tháng ổn định T1–T2 (và 4.800 quyết định cả 6 tháng), việc xuất hiện vài báo động sai ngẫu nhiên là hoàn toàn bình thường theo lý thuyết.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 ([0.91, 1.00], nằm hẳn trên 0.80) và T6 ([0.50, 0.75], nằm hẳn dưới 0.80).
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 ứng viên nữ (tương đương gộp khoảng 4 tháng nếu mỗi tháng chỉ có ~100 ứng viên nữ, với α = 0.05, lực 0.80, một phía).
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Luôn báo cáo DI kèm số ứng viên nữ (n) và KTC 95% bootstrap, không kết luận "đạt" chỉ vì KTC chứa 0.80 khi n nhỏ; đồng thời dùng cửa sổ trượt gộp 3–4 tháng (hoặc tích lũy đủ tối thiểu 362 hồ sơ nữ) cho kiểm định chính thức để đủ lực phát hiện DI = 0.80, kết hợp theo dõi từng tháng như bộ lọc sớm để bắt kịp các cú sụt mạnh (như DI = 0.62 ở T6).

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp cả 4.800 quyết định 6 tháng làm pha loãng và che giấu trôi nặng theo từng tháng (như PSI = 1.29 ở T4); [3] Chạy 40 phép kiểm/tháng (240 phép) ở α = 0.05 mà không hiệu chỉnh đa kiểm định khiến 2 kết quả p < 0.05 ở T2 đúng bằng số báo động sai kỳ vọng dưới H0, không thể dựa vào đó để huấn luyện lại ngay; [5] Với ~100 ứng viên nữ/tháng, mức tăng DI từ 0.91 lên 0.99 nằm hoàn toàn trong nhiễu lấy mẫu (KTC 95% chồng lấn mạnh), không chứng minh được bản cập nhật cải thiện công bằng; [6] Đặt ngưỡng PSI ở 0.25 sau khi đã xem dữ liệu 6 tháng để chỉ một tháng vượt là HARKing (chọn ngưỡng ngược để che báo động); [8] Không có trôi đầu vào ở T6 không đồng nghĩa độ chính xác giữ nguyên, vì bỏ sót trôi khái niệm và thay đổi cấu hình trái phép (đổi ngưỡng sang 0.58); [10] Coi p = 0.03 chưa hiệu chỉnh của Loại xe ở T5 là bằng chứng mạnh để dừng mô hình là sai vì vừa bị loại sau hiệu chỉnh đa kiểm định vừa nhầm lẫn p-value với độ lớn hiệu ứng (PSI chỉ 0.02).

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP = 843, FP = 6.128, FN = 1.709, TN = 29.775 (tổng 38.455 lượt nhập viện, 2.552 ca sepsis, 6.971 cảnh báo).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: Độ nhạy = 33.03% (0.3303) / PPV = 12.09% (0.1209) / Độ đặc hiệu = 82.93% (0.8293) / Số cảnh báo cần xem để bắt một ca thật (NNA) = 8.27 cảnh báo.
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Vì thời điểm khởi phát được định nghĩa gắn với hành động can thiệp của bác sĩ (như chỉ định cấy máu, kháng sinh), nên các biến lâm sàng/y lệnh phát sinh do bác sĩ đã nghi ngờ sepsis sẽ rò rỉ thông tin nhãn vào đầu vào, khiến mô hình học cách dự đoán phản ứng của bác sĩ và đẩy AUC phát triển lên cao giả tạo.
- Một lý do AUC theo khung giờ bị lệch: Bệnh nhân nằm viện lâu có rất nhiều khung giờ âm tính nên làm phồng mạnh số âm tính thật (TN) và kéo tỷ lệ dương tính giả (FPR) xuống rất thấp, khiến AUC theo khung giờ cao giả tạo dù khả năng phát hiện đúng từng lượt bệnh nhân nhập viện thực tế lại kém.
- Giai đoạn COVID hiện ra ở kiểm định nào: Hiện ra rõ nhất ở biểu đồ kiểm soát CUSUM theo dõi tỷ lệ cảnh báo theo thời gian (tương tự bài 3) và kiểm định chênh lệch tỷ lệ/phân phối đầu vào (bài 1–2) vì tỷ lệ cảnh báo tăng vọt trong khi tổng số bệnh nhân giảm mạnh.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Tỷ lệ cảnh báo tăng từ 0.0938 (953/10.159) lên 0.2055 (1.363/6.634), hiệu = +0.1116 (+11.16 điểm phần trăm), KTC 95% = [0.1004, 0.1229]; khoảng này không chứa 0 và cách 0 rất xa.
- Tuần CUSUM báo động: Với mức nền 6 tuần đầu p0 = 0.0899, CUSUM một phía (k = 0.5, h = 5) vượt ngưỡng báo động ngay tại tuần +7 (z = 5.23, S = 8.32 > 5) và tiếp tục tăng vọt lên 25.77 ở tuần +14, 58.19 ở tuần +21 — sớm hơn hoặc khớp ngay giai đoạn đầu dịch trước khi Michigan Medicine phải tạm dừng cảnh báo vào tháng 4/2020.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Làm p-value thật lớn hơn con số tính theo giả định độc lập, vì các ngày nằm viện của cùng một bệnh nhân có tương quan dương làm cỡ mẫu hiệu dụng nhỏ hơn tổng số bệnh-nhân-ngày và sai số chuẩn thật lớn hơn.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Có cả hai: trôi dữ liệu đầu vào (bệnh nhân phẫu thuật chọn lọc hủy bỏ, bệnh nhân nặng nhập viện tăng mạnh làm cơ cấu dân số đổi đột ngột) và khả năng trôi khái niệm (bệnh nhân COVID-19 có dấu hiệu sinh tồn giống sepsis nhưng nguyên nhân khác). Khi chưa có nhãn sepsis, chưa thể kết luận mô hình "hỏng" hoàn toàn, nhưng có đủ bằng chứng về cú sốc tỷ lệ cảnh báo và nguy cơ mệt mỏi cảnh báo (alert fatigue) để tạm dừng và kiểm định lại.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Quy tắc 4/5 vốn chỉ là phép sàng lọc (rule of thumb), không phải kiểm định thống kê; chính §1607.4(D) đã nêu chênh lệch từ cỡ mẫu nhỏ không có ý nghĩa thống kê có thể không coi là tác động bất lợi, và kết quả bài 4 cho thấy với ~100 nữ/tháng KTC 95% của DI rất rộng (như T1 [0.75, 0.99]) nên chỉ nhìn điểm ước lượng 0.80 rất dễ báo động sai hoặc bỏ sót.
- Rủi ro còn lại nếu bỏ báo cáo DI: Trách nhiệm pháp lý về tác động bất lợi (disparate impact) theo Title VII và án lệ vẫn còn nguyên hiệu lực dù EEOC hủy hướng dẫn diễn giải; ngoài ra các nghĩa vụ theo luật bang/địa phương như NYC Local Law 144 (công khai impact ratio) và EU AI Act (giám sát sau triển khai hệ thống tuyển dụng rủi ro cao) cùng rủi ro uy tín vẫn bắt buộc phải theo dõi công bằng.
- Câu gửi Ủy ban: Dù quy tắc 4/5 không còn là hướng dẫn liên bang, nhóm đề xuất duy trì mốc sàng lọc nội bộ DI = 0.80 kết hợp bắt buộc với khoảng tin cậy 95% bootstrap và cỡ mẫu tối thiểu (gộp cửa sổ trượt đủ lực kiểm định) để làm bằng chứng phòng vệ rủi ro pháp lý theo Title VII, NYC Local Law 144 và EU AI Act.
