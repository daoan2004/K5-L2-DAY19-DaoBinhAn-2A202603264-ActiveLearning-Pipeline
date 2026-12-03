# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

Tôi sử dụng weight khởi tạo `yolo26n.pt` cho tất cả các vòng. Cấu hình được giữ nguyên gồm 50 epoch, kích thước ảnh 640 và `freeze=23`. Bộ test có 30 ảnh với 67 box `car`, 2 box `truck` và 5 box `pedestrian`. Nhãn test và mã SHA-256 được chốt tại commit `f6e3354` trước khi chạy baseline và train. Tôi giữ nguyên bộ test này trong suốt quá trình so sánh.

Ở vòng 0, tôi dùng `py tools/al.py init --seed 42` để lấy 20 ảnh trải đều các đoạn ghi và giữ nguyên danh sách được tạo. Cách chọn này giúp tập train ban đầu có nhiều bối cảnh hơn và có thể tạo lại danh sách với cùng seed. Tuy nhiên, sau khi gán nhãn, 20 ảnh chỉ có 33 box car, không có box truck hay pedestrian. Như vậy, trải đều các đoạn ghi chưa đảm bảo có đủ ví dụ cho từng lớp.

Tôi áp dụng hướng dẫn chung: mỗi vật một box, box ôm phần nhìn thấy và chỉ gán vật cao từ 16 px trên ảnh gốc. Với xe bị người hoặc cột che ở giữa nhưng vẫn xác định được là cùng một xe, dùng một box bao cả hai phần nhìn thấy. Đây là cách áp dụng GUIDELINE.md, không phải quy ước mới. Tôi không bổ sung quy ước riêng ngoài hướng dẫn.

## 2. Kết quả từng phase

Bảng được tạo bằng `py tools/al.py summary`, giữ nguyên số liệu từ các lần chạy:

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.455 | 0.643 | 0.851 | 0.733 | 0.846 | 0.118 | 0.401 |
| round0 | 20 | 0.394 | 0.805 | 0.838 | 0.821 | 0.917 | 0.000 | 0.267 |
| round1 | 35 | 0.478 | 0.756 | 0.878 | 0.812 | 0.935 | 0.000 | 0.500 |
| round2 | 50 | 0.609 | 0.761 | 0.905 | 0.827 | 0.927 | 0.341 | 0.560 |

AP50 đánh giá khả năng phát hiện của từng lớp tại IoU 0,50. mAP50 là trung bình AP50 của các lớp có nhãn trong bộ test. Precision, Recall và F1 được tính ở ngưỡng confidence 0,25; AP50 còn xét các dự đoán có confidence thấp hơn.

Sau round0, mAP50 giảm từ 45,50% xuống 39,44%. Kết quả tăng lên 47,82% ở round1 và đạt 60,93% ở round2. So với baseline, round2 tăng khoảng 15,43 điểm phần trăm. Thêm dữ liệu đã giúp model cải thiện sau hai vòng, nhưng mức cải thiện không diễn ra đều ngay từ vòng đầu.

## 3. Từng vòng active learning

Tôi đã duyệt đủ danh sách 15 ảnh do model chọn ở mỗi vòng, không thay ảnh khác vào danh sách. Thống kê chỉnh sửa được lấy từ `labels/round1.edits.json` và `labels/round2.edits.json`.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 47 / 7 / 0 / 11 / 6 | `d19_097.jpg`, điểm bất định 0,9442 theo model round0. Ảnh có xe ở nhiều khoảng cách, ánh sáng cuối ngày và bóng đổ đậm. Đây có thể là các yếu tố khiến một số dự đoán thiếu chắc chắn. |
| round2 | 15 / 15 | 38 / 2 / 3 / 1 / 2 | `d19_172.jpg`, điểm bất định 0,7160 theo model round1. Ảnh có nhiều xe tại giao lộ, gồm xe ở xa và các xe chồng lên nhau trong nền. Kích thước nhỏ và việc phân biệt loại xe có thể khiến model phân vân. |

Round1 cần thêm 11 box và xóa 6 box, cho thấy nhãn gợi ý vẫn còn cả lỗi sót vật lẫn box thừa. Sang round2 chỉ cần thêm 1 box và xóa 2 box, nhưng có 3 box phải đổi lớp. Điều này gợi ý chất lượng pre-label tốt hơn trên nhóm ảnh được chọn, dù vẫn cần kiểm tra lớp và vị trí box. Do hai vòng dùng ảnh khác nhau, tôi không xem việc ít sửa hơn là bằng chứng duy nhất để kết luận model tốt hơn.

## 4. Phân tích

So với baseline COCO, AP50 car tăng từ 84,63% lên 92,70%, truck từ 11,76% lên 34,09%, còn pedestrian từ 40,10% lên 56,00%. Tính theo mức tăng tuyệt đối, truck cải thiện nhiều nhất, khoảng 22,33 điểm phần trăm, nhưng vẫn là lớp có AP50 thấp nhất ở vòng cuối. Bộ test chỉ có 2 box truck nên chỉ một vài dự đoán cũng có thể làm chỉ số thay đổi mạnh.

Car có kết quả tốt nhất và cũng là lớp có nhiều nhãn train nhất. Riêng AP50 car giảm nhẹ từ 93,45% ở round1 xuống 92,70% ở round2. Như vậy, mAP chung tăng không có nghĩa là mọi lớp đều tăng ở mỗi vòng.

Việc round0 chỉ có nhãn car là một nguyên nhân có thể giải thích vì sao AP50 car tăng nhưng hai lớp còn lại giảm so với baseline. Sau round1, tập nhãn mới có thêm 1 pedestrian. Round2 bổ sung 3 truck và 2 pedestrian, đồng thời có các box được sửa lớp. Kết quả hai lớp ít mẫu sau đó tốt hơn, phù hợp với giả thuyết rằng các ví dụ bổ sung đã giúp model học thêm. Tuy nhiên, số mẫu còn ít nên chưa thể khẳng định tác động của từng ảnh riêng lẻ.

Ở round2, tại confidence từ 0,25, model còn bỏ sót 2 car, 2 truck và 3 pedestrian; có 21 dự đoán car bị tính là nhận nhầm. Khi đối chiếu XML test, ảnh gốc và `results/round2/test_predictions.csv`, tôi ghi nhận hai ví dụ:

- **Bỏ sót ở `d19_042.jpg`:** nhãn test có một pedestrian tại box `(369, 133, 380, 165)`, nhưng không có dự đoán cùng lớp đạt điều kiện ghép ở ngưỡng 0,25. Người này nhỏ, đứng phía phải đường trong vùng tối dưới tán cây. Tôi cho rằng kích thước nhỏ, độ tương phản thấp và việc tập train có ít người là những nguyên nhân có thể dẫn đến bỏ sót.
- **Nhận nhầm theo bộ chấm ở `d19_096.jpg`:** model dự đoán car với confidence 0,8991 tại box có góc trái trên `(375.0, 143.7)` và góc phải dưới `(480.0, 274.6)`, nhưng không có nhãn car tương ứng để ghép. Quan sát ảnh cho thấy đây là chiếc xe trắng bị cắt ở mép phải. Trường hợp này có dấu hiệu là thiếu box trong nhãn test hơn là model nhận một vật khác thành xe. Nó vẫn bị tính là FP theo bộ test đã chốt. Tôi giữ nguyên test và ghi nhận hạn chế này thay vì sửa nhãn sau khi đã thấy kết quả.

Các ví dụ trên cho thấy cần xem ảnh cùng với số liệu. Một dự đoán bị tính là FP có thể đến từ model, nhưng cũng có thể liên quan đến nhãn test chưa đầy đủ hoặc cách đặt box. CSV và preview chỉ hiển thị dự đoán từ confidence 0,25, nên việc không thấy một box ở đây không có nghĩa model hoàn toàn không đưa ra dự đoán ở ngưỡng thấp hơn.

So với danh sách vòng 0 được tạo theo seed và trải đều các đoạn ghi, các vòng sau ưu tiên ảnh mà model chưa chắc chắn. Chẳng hạn, `d19_097.jpg` và `d19_172.jpg` có xe nhỏ, nhiều khoảng cách hoặc ánh sáng khó. Active learning giúp tập trung công sức duyệt vào những ảnh này. Tuy vậy, bài chưa có nhánh chọn ngẫu nhiên với cùng số ảnh bổ sung, nên tôi chỉ kết luận quy trình đã cải thiện kết quả trong thí nghiệm này; chưa đủ cơ sở nói nó tốt hơn chọn ngẫu nhiên.

## 5. Giới hạn

Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên kết quả chủ yếu phản ánh các bối cảnh trong những đoạn này. Những ảnh cùng đoạn có thể khá giống nhau, vì vậy 30 ảnh không tương đương 30 tình huống hoàn toàn độc lập. Tôi chưa thể suy rộng kết quả sang trời mưa, ban đêm, góc máy hoặc tuyến đường khác.

Phân bố nhãn test lệch nhiều về car: 67 box car nhưng chỉ có 2 truck và 5 pedestrian. Chỉ số của các lớp ít mẫu vì thế dễ dao động. Ví dụ thiếu nhãn ở `d19_096.jpg` còn cho thấy chất lượng gán nhãn thủ công là một giới hạn của phép đo. Ngoài ra, mAP50 và Precision/Recall dùng thông tin confidence khác nhau, nên cần đọc chúng cùng nhau thay vì chỉ nhìn một chỉ số.

Tôi dừng ở round2 sau khi hoàn thành hai vòng active learning bắt buộc. Model nộp là `models/final.pt`, sao chép từ `results/round2/model.pt`, đúng với vòng cuối đã train và nhập kết quả. Quy tắc lấy model cuối được giữ nguyên, thay vì chọn vòng theo điểm test cao nhất.

Nếu có thêm hai giờ, tôi sẽ rà kỹ nhãn train, nhất là truck, pedestrian và các vật bị che; sau đó làm vòng 3 nếu model còn chọn được ảnh. Tôi cũng muốn có thêm một nhánh chọn ngẫu nhiên với cùng ngân sách gán nhãn để so sánh công bằng hơn. Với vấn đề nhãn test, tôi giữ nguyên bản hiện tại cho bài đã đo; nếu làm thí nghiệm tiếp, cần tạo một phiên bản test được rà soát và chốt trước đợt đánh giá mới.
