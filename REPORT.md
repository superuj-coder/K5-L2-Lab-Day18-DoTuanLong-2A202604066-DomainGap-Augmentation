# Báo cáo Day 18

Mã số: 2A202604066
Link fork GitHub: https://github.com/superuj-coder/K5-L2-Lab-Day18-DoTuanLong-2A202604066-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, CPU AMD Ryzen 5 PRO 3500U, PyTorch CPU

## 1. Dữ liệu và rà nhãn

Tôi rà lại 24 ảnh `test_real` và 30 ảnh `real_train` từ nhãn sơ bộ. Trên tập test, tôi giữ nguyên 116 box, chỉnh 1, thêm 1 và xóa 26; kết quả còn 90 car và 28 person. Trên tập train, tôi giữ nguyên 142 box, chỉnh 11, thêm 3 và xóa 24; kết quả còn 145 car và 11 person. Các lỗi thường gặp là box thừa ở vật rất nhỏ, box chưa sát phần nhìn thấy hoặc người ở xa khó phân biệt. `r020.jpg` có nhiều xe và người nhỏ ở giao lộ, còn `r028.jpg` có nhiều vật bị che và tối nên là hai trường hợp khó quyết định. Tôi dùng quy tắc bỏ vật nhỏ hơn khoảng 12×12 pixel và chỉ giữ người đi bộ hoặc đứng.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 56.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 59.4 | 68.4 | 50.4 | 81.8 |
| synth_only | 42.9 | 54.5 | 31.2 | 99.8 |

Model `synth_only` gần như hoàn hảo trên ảnh mô phỏng nhưng giảm còn 42,9 AP50 trên ảnh thật, tạo domain gap 99,8 − 42,9 = 56,9 điểm. Trong `results/synth_only_misses.jpg`, ảnh `r028.jpg` cho thấy model bỏ sót nhiều xe và người nhỏ ở vùng tối, trong khi chỉ tìm được một số xe lớn ở gần camera. Ảnh thật có bóng cây, độ tương phản thấp, che khuất và vật thể rất nhỏ; ảnh CARLA sạch hơn, biên vật thể rõ và nhãn nhất quán hơn. Khác biệt đó giải thích vì sao khả năng tổng quát hóa từ synthetic sang ảnh thật còn yếu.

## 3. Quá trình thử nghiệm

Tôi giữ cố định seed 0, 400 iterations, `imgsz=480` và `freeze=10` để mỗi lượt chỉ thay đổi một yếu tố chính. `mix200` thêm 200 ảnh synthetic vào 30 ảnh thật với giả thuyết dữ liệu mô phỏng sẽ bổ sung bố cục; AP50 thật tăng từ 59,4 lên 64,8 nên giả thuyết được ủng hộ. `mix100` giảm còn 100 ảnh synthetic để tránh lấn át miền thật, nhưng AP50 chỉ đạt 60,2, vì vậy 200 ảnh có ích hơn trong so sánh này.

Từ `mix100`, tôi thêm augmentation đơn giản `fliplr=0.5` trong `simple_flip`. AP50 tăng từ 60,2 lên 65,0, trong đó person tăng từ 48,1 lên 56,8. `results/simple_flip_batch.jpg` cho thấy xe và người vẫn nhận ra được, box bám đúng vật thể sau lật và ảnh không bị biến dạng mạnh. Lượt nâng cao `advanced_mosaic` giữ lật ngang và thêm `mosaic=0.5`; AP50 đạt 62,7, thấp hơn `simple_flip`. Trong `results/advanced_mosaic_batch.jpg`, nhiều cảnh bị ghép hoặc cắt thành mảnh hẹp, làm ngữ cảnh kém tự nhiên. Vì vậy tôi không giữ mosaic trong cấu hình cuối.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 59.4 | 68.4 | 50.4 | 56.8 | 77.0 | 81.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 42.9 | 54.5 | 31.2 | 33.9 | 95.2 | 99.8 |
| simple_flip | 30+100+0 | 400 | 480 | 10 | 65.0 | 73.3 | 56.8 | 58.5 | 75.8 | 99.8 |
| mix200 | 30+200+0 | 400 | 480 | 10 | 64.8 | 76.2 | 53.5 | 62.7 | 75.5 | 99.8 |
| advanced_mosaic | 30+100+0 | 400 | 480 | 10 | 62.7 | 73.6 | 51.8 | 60.2 | 74.7 | 99.7 |
| mix100 | 30+100+0 | 400 | 480 | 10 | 60.2 | 72.2 | 48.1 | 58.5 | 73.4 | 99.8 |

Tôi chọn `simple_flip` vì đạt AP50 thật cao nhất là 65,0, tăng 5,6 điểm so với `real_only` 59,4. `mix200` chỉ thấp hơn 0,2 điểm và có recall cao hơn, nên chênh lệch này chưa đủ để khẳng định lật ngang luôn tốt hơn mọi cách trộn. Mosaic không cải thiện thêm trên tập này. Giới hạn chính là tôi đã thử và chọn cấu hình trên cùng 24 ảnh thật; việc so nhiều lượt trên một tập nhỏ có thể làm lựa chọn bị khớp với chính tập đánh giá. Cần kiểm tra cấu hình đã chọn trên một tập ảnh thật độc lập trước khi kết luận khả năng tổng quát hóa.
