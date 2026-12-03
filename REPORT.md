# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt`, giữ nguyên giữa các vòng. Cấu hình: 50 epoch, imgsz=640, freeze=23.
- **Số ảnh test và số box theo từng lớp**: 30 ảnh; `car`: 67, `truck`: 2, `pedestrian`: 5. Test được chốt tại commit `f6e3354` trước khi train.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: dùng `py tools/al.py init --seed 42`, tạo danh sách trải đều các đoạn ghi. Lý do cá nhân chọn cách này: …
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có) …

## 2. Kết quả từng phase

Bảng do `py tools/al.py summary` tạo từ kết quả thực tế:

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.455 | 0.643 | 0.851 | 0.733 | 0.846 | 0.118 | 0.401 |
| round0 | 20 | 0.394 | 0.805 | 0.838 | 0.821 | 0.917 | 0.000 | 0.267 |
| round1 | 35 | 0.478 | 0.756 | 0.878 | 0.812 | 0.935 | 0.000 | 0.500 |
| round2 | 50 | 0.609 | 0.761 | 0.905 | 0.827 | 0.927 | 0.341 | 0.560 |

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

…

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 47 / 7 / 0 / 11 / 6 | … |
| round2 | 15 / 15 | 38 / 2 / 3 / 1 / 2 | … |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có) …
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? …
- **Lỗi theo ID ảnh** (một ví dụ bỏ sót và một ví dụ nhận nhầm nếu có, kèm giả thuyết cho từng lỗi) …
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? …

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? …
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? …
