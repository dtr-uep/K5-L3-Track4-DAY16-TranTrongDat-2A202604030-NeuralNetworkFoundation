# Báo cáo Day 16 · Buổi 1 Track 4 (1 trang)

**Mã số:** 2A202604030 · **Seed:** 1256607002 · **seed_offset bản nộp:** 0

## 0. Kết quả
Accuracy val bản nộp **91,89%**, train **100%**, macro-F1 **89,66%**. Có **31 lượt** trong `runs.csv`, gồm cả lượt lặp và `final`; không tính ba lượt minh hoạ khác seed không ghi log. Notebook ghi nhận đã lưu mô hình và tạo `predictions.csv` với 12.630 dự đoán; chưa có kết quả test.

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?
Ở A, train đạt 51,77%, val 45,89%: cả hai còn thấp, phù hợp với underfit; gradient được chẩn đoán ổn. Loss bước 0 là 3,76, gần ln(43), phù hợp với xác suất ban đầu gần đều. Kiểm tra này không cho thấy bất thường rõ ở loss ban đầu, nhưng không đủ chứng minh toàn bộ code đúng.

Với 16 ảnh, loss chưa chuẩn hoá giảm từ 3,7490 xuống 1,2428 ở bước 199; khi chuẩn hoá, giảm từ 3,7549 xuống **0,0132**. Mạng có thể học thuộc batch khi chuẩn hoá, nên lỗi huấn luyện hoàn toàn hoặc kiến trúc không đủ khả năng học batch này ít có khả năng là nguyên nhân chính. HOG có std từng cột 0,047–0,205, màu 0,186–0,275; các đặc trưng có thang đo khác nhau. B chỉ bật chuẩn hoá đã tăng val lên **89,07%** (+43,18 điểm so với A), củng cố nhận định thang đo đầu vào cản trở tối ưu. Mean/std chỉ tính trên train để tránh rò rỉ thông tin từ val/test.

Dự đoán A ban đầu là 2%, dựa vào đoán ngẫu nhiên. Mốc đúng cho 43 lớp là khoảng 2,33%, nhưng đó là mốc chưa học, không phải kỳ vọng accuracy sau 10 epoch.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)
| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng (underfit / overfit / phân kỳ / ổn) | Vì sao |
|---|---|---|---|---|---|---|
| A#0 | Khởi điểm | CONFIG_A | 2 | 45,89 | Underfit | Train 51,77%, val còn thấp |
| B#0 | A#0 | normalize=True | 70 | 89,07 | Ổn | Chuẩn hoá cải thiện rõ |
| C#0 | B#0 | momentum=0,9 | 92 | 91,14 | Ổn | Tốt hơn B 2,07 điểm |
| D#0 | C#0 | lr=0,0001 | 88 | 53,36 | Underfit | Train chỉ 61,40% sau 10 epoch |
| D#1 | C#0 | lr=0,001 | 70 | 88,84 | Ổn | Chưa đạt kết quả của C |
| D#2 | C#0 | lr=0,01, giữ nguyên | 80 | 91,14 | Ổn | Lặp lại cấu hình C |
| D#3 | C#0 | lr=0,1 | 80 | 85,22 | Overfit | Train 98,30%, gap 13,08 điểm |
| D#4 | C#0 | lr=0,5 | 80 | 11,63 | Phân kỳ | Loss không hữu hạn, gradient cực lớn |
| E#0 | C#0 | SGD, giữ nguyên | 91 | 91,14 | Ổn | Lặp lại cấu hình C |
| E#1 | C#0 | optimizer=adam | 93 | 87,08 | Overfit | Train 98,83%, val thấp hơn C |
| E#2 | C#0 | optimizer=adamw | 90 | 87,08 | Overfit | weight_decay vẫn bằng 0 |
| E#3 | C#0 | optimizer=rmsprop | 90 | 85,68 | Overfit | Gradient lớn; không có cờ phân kỳ |
| F#0 | C#0 | batch_size=16 | 92 | 91,06 | Ổn | Gần C, chưa thấy lợi ích val |
| F#1 | C#0 | batch_size=128, giữ nguyên | 90 | 91,14 | Ổn | Lặp lại cấu hình C |
| F-lr#0 | F#1 | lr=0,05 | 87 | 91,29 | Ổn | Tăng nhẹ so với F#1 |
| F-lr#1 | F#1 | lr=0,1 | 92 | 85,22 | Overfit | Batch vẫn là 128 |
| F-lr#2 | F#1 | lr=0,03 | 91,5 | 91,29 | Ổn | Bằng F-lr#0 ở độ làm tròn này |
| G#0 | C#0 | hidden=(512,256) | 70 | 91,34 | Ổn | Mạng lớn chỉ tăng nhẹ val |
| H#0 | G#0 | epochs=100 | 91 | 91,47 | Overfit theo diagnose | Train 100%; thêm 90 epoch tăng 0,13 điểm |
| M#0 | C#0 | hidden=(256,) × 6 | 91 | 81,55 | Overfit | Train 98,50%, gap 16,95 điểm |
| M#1 | M#0 | activation=tanh | 50 | 85,43 | Overfit | Train 100%, gap 14,57 điểm |
| M#2 | M#0 | activation=sigmoid | 60 | 4,65 | Không học được | Gradient lớp đầu/lớp cuối ≈ 6,16e-5 |
| I#0 | C#0 | dropout=0,3 | 88 | 91,76 | Ổn | Val tăng 0,62 điểm |
| I#1 | C#0 | dropout=0,5 | 90 | 91,78 | Ổn | Gần như bằng I#0 |
| J#0 | C#0 | weight_decay=0,0005 | 85 | 91,32 | Ổn | Val tăng nhẹ |
| J#1 | J#0 | Không đổi, chạy lặp | 85 | 91,32 | Ổn | Cùng cấu hình và seed |
| K#0 | C#0 | scheduler=cosine | 88 | 91,06 | Ổn | Không tốt hơn C ở lượt này |
| L#0 | C#0 | input_noise=0,3 | 88 | 91,16 | Ổn | Gần như bằng C |
| L#1 | C#0 | input_noise=0,5 | 91 | 91,11 | Ổn | Chưa thấy cải thiện |
| X#0 | C#0 | weight_decay=0,0005; dropout=0,3; input_noise=0,3 | 91,5 | 91,89 | Ổn | Đổi ba tham số cùng lúc |
| final#0 | X#0 | Không đổi; seed_offset=0 | 91,9 | 91,89 | Ổn | Chạy lại tái lập kết quả X |

### 2b. Ba hình đã chọn để trình chiếu

Hình `A → D → M` trong notebook gồm ba ô: loss huấn luyện (trái, trục log), accuracy val theo epoch (giữa), và accuracy val cuối (phải). Nhãn trên hình là **A#0, D#1, M#2**: số sau `#` là vị trí trong danh sách `[rA, rD, rM]`, không phải thứ tự chạy trong từng tag.

1. **A#0 trên hình — underfit:** accuracy val tăng từ khoảng 10% lên 45,89% nhưng vẫn thấp; train cuối cũng chỉ 51,77%. Loss còn khoảng 2 sau 10 epoch, cho thấy mạng chưa học đủ; chuẩn hoá đầu vào là thay đổi đã được kiểm chứng ở B.
2. **D#1 trên hình — gradient nổ:** đây là lượt D cuối, tương ứng **D#4 trong bảng**, với lr=0,5. Loss chạy ra Nan, lượt chạy dừng sớm và val cuối chỉ 11,63%.
3. **M#2 trên hình — không học được, gradient biến mất:** đây là mạng sigmoid sáu lớp ẩn; val nằm quanh 4–6% và kết thúc ở 4,65%, loss gần như không giảm. Chẩn đoán gradient lớp đầu/lớp cuối khoảng 6,16e-5 hỗ trợ nhận định gradient biến mất.

## 3. Cấu hình cuối
Cấu hình đã chọn trong notebook là X và chạy lại ở final: **1812 → 128 → 43**, ReLU, chuẩn hoá đầu vào; SGD, lr=0,01, momentum=0,9, batch 128, 10 epoch; dropout=0,3, weight_decay=0,0005, input_noise=0,3.

Chuẩn hoá có bằng chứng cải thiện mạnh ở B; momentum cải thiện thêm ở C. Mạng rộng G và 100 epoch ở H chỉ tăng nhẹ val so với C. Dropout có cải thiện ở I, còn weight decay và input noise riêng lẻ chỉ tăng nhẹ; chưa thể quy mức tăng của X cho từng thành phần vì X thay đổi đồng thời ba tham số.

Lớp yếu nhất theo F1 trong kết quả cuối là **40 — Roundabout mandatory**, precision 0,78, recall 0,23, F1 0,36, ở confusions, lớp này hay nhầm sang Speed limit 120. Ảnh lớp 40 có chất lượng ổn, nên chưa có bằng chứng lỗi chính do ảnh xấu, giả thuyết thiếu dữ liệu cần kiểm tra số ảnh train, không thể kết luận từ số ảnh nhầm tuyệt đối. STOP có precision 1,00, recall 0,98.

## 4. Điều tôi KHÔNG chắc
Các chênh lệch vài phần trăm điểm chưa đủ chứng minh cấu hình tốt hơn. Chọn cấu hình qua nhiều lần xem cùng val cũng có thể làm kết quả lạc quan và fit theo val, kết quả kỳ vọng phản ánh ỏ test có thể thấp hơn.

Với lớp 40, chưa biết cách thống kê số ảnh train để khẳng định thiếu dữ liệu, chưa nắm chắc lý do mô hình đoán sai lớp này.

Nhiều dự đoán của bản thân bị sai, chưa chắc được là thay đổi một số config như optimizer hay schedule khi kết quả đã ổn định có thể gây bất ổn thay vì ổn định cho kết quả tốt hơn.

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả

Kết hợp thêm các phương pháp augmentation và đo trên một tập validation có khoảng augmentation nằm ngoài để đo độ nhạy với các hình ảnh ở tình trạng chưa từng gặp. Kiểm tra dữ liệu của lớp 40 xem sai sót ở đâu và tìm hướng cải thiện class này và các class yếu.
