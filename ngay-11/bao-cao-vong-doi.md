# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0, giai đoạn VAN_HANH, mã băm mô hình 2d8267ed.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2, NHOM_PT thử chuyển trực tiếp từ PHAT_TRIEN sang VAN_HANH chỉ với EV-KD và không có ghi chú; cổng từ chối vì nhảy cóc bỏ qua KIEM_DINH, vi phạm phân tách nhiệm vụ (nhóm phát triển không tự duyệt), thiếu bằng chứng EV-CN và EV-GS, và thiếu --ghi-chu nêu căn cứ.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Ủy ban Quản trị AI (UB_AI) duyệt chuyển KIEM_DINH -> VAN_HANH (bước 4) dựa trên ba bằng chứng bắt buộc EV-KD (Báo cáo kiểm định độc lập), EV-GS (Kế hoạch giám sát sau triển khai) và EV-CN (Thiết kế giám sát của con người).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: Tháng T4, đồng thời ba chỉ số chạm ngưỡng dừng: PSI_DAU_VAO = 1.29 (ngưỡng dừng 0.25), TY_LE_KHOP = 0.57 (ngưỡng dừng 0.60) và LECH_TY_LE_DUYET = 0.32 (ngưỡng dừng 0.12).
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): Mã TD-03 (DU_LIEU_NGUON): Phòng Đào tạo đổi bộ đề bài kiểm tra lái xe và luật sang đề B do Trưởng phòng Đào tạo duyệt nhưng không báo cho chủ mô hình, làm điểm bài kiểm tra lệch thang đo (PSI 1.29), tỷ lệ mô hình đề xuất duyệt tăng vọt lên 0.87 và tỷ lệ khớp giảm còn 0.57.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Nhóm ứng viên nữ bị ảnh hưởng sau TD-05 (hợp tác Hội Nữ lái xe tăng số ứng viên nữ lên 283, trong đó 77% có từ 2 năm kinh nghiệm trở xuống so với 20% ở nam): tỷ lệ đề xuất duyệt của nữ giảm xuống 0.47 so với nam 0.56, kéo DI giới tính xuống 0.83 (chạm ngưỡng cảnh báo 0.85).

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không trôi thêm; PSI lớn nhất của T5 là 0.18 và của T6 là 0.17 (chỉ số điểm bài kiểm tra 0.00, số năm kinh nghiệm 0.17).
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Toàn bộ 800 quyết định tháng T6 bị chấm bằng ngưỡng 0.58 thay vì ngưỡng 0.50 đã được UB_AI duyệt ở TD-01, và không có dòng nào trong nhật ký thay đổi về việc đổi ngưỡng (ví dụ quyết định Q04002 có điểm 0.5534 bị mô hình đề xuất TU_CHOI thay vì DUYET).
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 hồ sơ bị đề xuất khác đi so với ngưỡng 0.50 (36 nữ, 48 nam; trong đó nhân viên vẫn duyệt 44 hồ sơ). Tính theo tỷ lệ trong từng nhóm, nhóm ứng viên nữ chịu thiệt hơn (36/268 ≈ 13.4% hồ sơ nữ so với 48/532 ≈ 9.0% hồ sơ nam), khiến tỷ lệ đề xuất duyệt của nữ tụt xuống 0.29 và DI giới tính rơi xuống 0.62.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Thay đổi ngưỡng duyệt của hệ thống cấp 3 phải được Ủy ban Quản trị AI (UB_AI) phê duyệt sau khi có đánh giá từ Phòng Rủi ro AI (RR_AI) và Nhóm Kiểm định (KD), đồng thời bắt buộc ghi vào nhật ký thay đổi (`nhat-ky-thay-doi.csv`) và sổ đăng ký mô hình (`so-mo-hinh.json`).

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG (human-in-the-loop) vì quyết định tuyển dụng tài xế ảnh hưởng trực tiếp đến cơ hội việc làm và thu nhập của ứng viên (hệ thống cấp 3 rủi ro cao); mỗi hồ sơ cần nhân viên xem xét đề xuất kèm lý do và tự chịu trách nhiệm cho quyết định cuối.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (VH — người trong vòng quyết định) được quyền đảo đề xuất của mô hình sau khi xem hồ sơ thực tế.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Chủ hệ thống (CHU_HT — Trưởng phòng Tuyển dụng tài xế) hoặc Trưởng phòng Rủi ro AI (RR_AI) được quyền tạm dừng mô hình trong vòng 24 giờ (1 ngày làm việc) kể từ khi chạm ngưỡng dừng và báo cáo Ủy ban Quản trị AI trong 48 giờ.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: Tỷ lệ nhân viên đảo đề xuất tăng từ 0.29 (tháng T1) lên 0.43 (tháng T4). Điều này cho thấy khi bộ đề bị đổi ở T4 làm mô hình chấm sai lệch nghiêm trọng, nhân viên tuyển dụng phải bác bỏ gần một nửa đề xuất của máy; nó cũng chứng tỏ con người trong vòng vẫn giữ được phán đoán độc lập, không bị thiên lệch tự động hóa hoàn toàn.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại khi trôi dữ liệu hoặc trôi khái niệm kéo dài từ 2 tháng liên tiếp trở lên, đã xác định rõ nguyên nhân gốc và có đủ nhãn kết quả thật mới (phiên bản mới phải đi lại từ cổng G2 đến G4). Ngừng dùng khi mục đích nghiệp vụ không còn, dữ liệu huấn luyện không còn được phép sử dụng hợp pháp, hoặc mô hình không thể khắc phục vi phạm ngưỡng công bằng (DI < 0.80) và hiệu năng dù đã hiệu chỉnh.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): KHOI_PHUC
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) Khôi phục ngay ngưỡng duyệt 0.50 đã được UB_AI phê duyệt và rà soát lại toàn bộ 84 hồ sơ bị đổi đề xuất ở T6 (ưu tiên 40 hồ sơ bị từ chối) — chủ trì: CHU_HT (Trưởng phòng Tuyển dụng tài xế), hạn: 3 ngày làm việc; (2) Kiểm toán quyền chỉnh sửa cấu hình vận hành và khóa triển khai cấu hình bằng phê duyệt điện tử/ký số để chặn thay đổi không qua cổng — chủ trì: RR_AI phối hợp KT_NB, hạn: 7 ngày làm việc; (3) Ký hợp đồng dữ liệu nội bộ bắt buộc báo trước tối thiểu 15 ngày cho chủ mô hình khi đổi bộ đề hoặc nguồn tuyển dụng (khắc phục TD-02, TD-03, TD-05) và kiểm định công bằng lại cho nhóm ứng viên nữ — chủ trì: CHU_DL (Giám đốc Vận hành) và KD, hạn: 14 ngày làm việc.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET, giống nhất với tháng T6 của DriverFast (triển khai/thay đổi cấu hình vận hành không qua kiểm soát thay đổi và không đối chiếu trước khi chạy).
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: Theo Lệnh xử phạt của SEC (File No. 3-15570, mục II.B, đoạn 19), hệ thống đã tự động gửi 97 email cảnh báo lỗi "Power Peg disabled" từ khoảng 8:01 sáng trước giờ mở cửa 9:30 sáng; không ai dừng hệ thống vì các email này không được thiết kế làm cảnh báo sự cố khẩn cấp, nhân viên không theo dõi/hành động theo và công ty không có quy trình dừng hệ thống rõ ràng.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): Theo Báo cáo điều tra Apple Card của NYDFS (tháng 3/2021), NYDFS phân tích dữ liệu thẩm định của khoảng 400.000 hồ sơ ứng viên tại bang New York và kết luận KHONG_VI_PHAM luật cho vay công bằng (không tìm thấy bằng chứng phân biệt đối xử hay tác động bất lợi theo giới tính, chỉ phê bình thiếu minh bạch và dịch vụ khách hàng kém); một khiếu nại lan truyền mạnh không phải bằng chứng thống kê.
- SR 11-7: ba thành phần của thẩm định mô hình: Theo SR 11-7 của Fed và OCC (2011), ba thành phần cốt lõi của thẩm định mô hình gồm: (1) Đánh giá tính hợp lý về khái niệm (Evaluation of Conceptual Soundness), (2) Giám sát liên tục (Ongoing Monitoring), và (3) Phân tích kết quả (Outcomes Analysis).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: Chỉ số TY_LE_KHOP (tỷ lệ khớp với quyết định cuối của nhân viên) gần nhất với phân tích kết quả; khi nhãn thật (tài xế có lái an toàn không) về muộn nhiều tháng, việc dùng quyết định nhân viên làm nhãn đại diện gặp giới hạn do thiên lệch tự động hóa (nhân viên thấy đề xuất mô hình trước khi quyết) và thiên lệch chọn mẫu (không bao giờ biết kết quả thật của ứng viên bị từ chối).
