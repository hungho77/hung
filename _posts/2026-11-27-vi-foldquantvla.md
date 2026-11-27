---
title: "FoldQuantVLA: chạy policy robot bằng INT4 native"
subtitle: "Từ calibration đến TensorRT, và kết quả khi giữ hai loại projection ở INT8 trên robot thật."
date: 2026-11-27
permalink: /vi/blog/foldquantvla/
lang: vi
translation_url: /blog/foldquantvla/
tags: [VLA, Quantization, TensorRT, Jetson]
learning_order: 12
paper_year: 2026
learning_stage: Triển khai trên thiết bị biên
foldquant_media: true
visual_image: /assets/figures/foldquantvla-method.svg
visual_image_mobile: /assets/figures/foldquantvla-method-mobile.svg
visual_alt: "FoldQuantVLA xác định phép biến đổi chung lúc calibration, gộp nghịch đảo vào weight và áp dụng phép biến đổi trong prologue trước phép nhân ma trận số nguyên."
visual_caption: "Luồng xử lý của FoldQuantVLA. Các projection được chọn trong language backbone và action expert chạy GEMM số nguyên. Vision encoder và action decoder giữ dấu phẩy động. Nguồn: dự án FoldQuantVLA."
---

Trên Jetson AGX Orin, engine TensorRT của GR00T N1.7 mất **146 ms** từ quan sát đến hành động. Khi chuyển các projection được chọn sang W4A4, thời gian giảm còn **119 ms**. Giữ attention-output và feed-forward down projection của language backbone ở W8A8 đưa latency lên **120 ms**, còn số lượt thành công trên robot tăng từ **64/80 lên 74/80** so với W4A4 đồng nhất. Trong thử nghiệm này, thêm một mili giây đổi lấy mười lượt thành công. [FoldQuantVLA, mục VI và VIII](https://arxiv.org/html/2609.24433)

{% include foldquant-video.html clip="overview" %}

## Phần nào của VLA chạy ở 4 bit?

Policy vision-language-action (VLA) nhận hình ảnh và chỉ dẫn rồi sinh lệnh điều khiển robot. Trong các mô hình nhóm mình đánh giá, language backbone xử lý ngữ cảnh và action expert tinh chỉnh một chuỗi hành động qua nhiều bước. Cả hai đều góp vào latency. Một lệnh điều khiển bị lệch cũng có thể làm thay đổi khung hình mà policy nhận ở lần sau.

Với W4A4, cả weight và activation đi vào phép nhân ma trận dưới dạng số nguyên 4 bit. FoldQuantVLA dùng cách này cho các projection trong language backbone và action expert. Đầu ra của phép nhân được đổi về dấu phẩy động. Attention, residual addition và các hàm phi tuyến vẫn chạy trong biểu diễn ban đầu. Số đo latency tính cả các phần nằm ngoài projection đã quantize. [Phạm vi triển khai, mục III](https://arxiv.org/html/2609.24433#S3)

## Một phép biến đổi cho mỗi điểm activation

Xét một projection nhận đầu vào `x` với weight `W`. Với phép biến đổi khả nghịch `T`, ta có thể viết lại phép nhân trước khi làm tròn:

```text
z = T x
W_fold = W T^-1
W_fold z = W x
```

Scale theo channel chuyển một phần độ lớn từ activation sang weight. Phép xoay Hadamard theo block trộn các channel đã scale. Hai thao tác này chọn hệ tọa độ thuận lợi hơn cho quantization. Đẳng thức vẫn đúng trong số học chính xác trước khi làm tròn.

Điểm quan trọng nằm ở **activation dùng chung**. Nếu Q, K và V cùng đọc một tensor, cả ba projection phải gộp nghịch đảo của đúng phép biến đổi đã áp dụng cho tensor đó. Nếu runtime đổi sang phép biến đổi khác, hai phép biến đổi sẽ không triệt tiêu nhau ngay cả trước khi làm tròn. Mẫu calibration cho GPTQ cũng cần ở cùng hệ tọa độ với activation mà kernel sẽ nhận. [Consistent folding, mục III](https://arxiv.org/html/2609.24433#S3)

{% include foldquant-fold.html %}

## Việc nào làm offline, việc nào chạy trên GPU?

Khi calibration, nhóm mình thu mẫu activation từ đầu vào của policy và cố định phép biến đổi tại mỗi điểm. GPTQ dùng các mẫu đã biến đổi để hướng dẫn làm tròn weight. Weight được gộp với phép biến đổi nghịch đảo trước khi làm tròn và đóng gói W4A4. Toàn bộ quy trình diễn ra sau huấn luyện, không cần train lại policy.

Khi inference, prologue của TensorRT áp dụng phần biến đổi activation còn lại rồi tính scale mới cho từng token. Plugin nhân hai toán hạng số nguyên, tích lũy bằng INT32 và rescale kết quả bằng scale của token cùng scale weight theo từng output channel. Weight đã được fold từ lúc build. Phép biến đổi trên activation mới vẫn là một phần chi phí runtime. [Mã nguồn và quy trình triển khai](https://github.com/cair-vinuni/FoldQuantVLA)

## Đọc speedup từ baseline nào?

Ở batch 1, W4A4 native nhanh hơn **1,20–1,33×** trên Jetson AGX Orin và **1,25–1,52×** trên RTX 4070 Ti SUPER so với engine TensorRT dấu phẩy động tương ứng của ba checkpoint GR00T và π₀.₅. Trên Orin, riêng bước build TensorRT dấu phẩy động đã mang lại phần lớn cải thiện so với eager PyTorch. So sánh với engine đã compile cho thấy phần tăng tốc có thêm từ triển khai low-bit. [Hình 4 và mục VI](https://arxiv.org/html/2609.24433#S6)

## Vì sao giữ hai loại projection ở INT8?

`o_proj` và `down_proj` đưa đầu ra của attention và MLP về residual stream của language backbone. Giữ hai vị trí này ở W8A8 cải thiện cosine thấp nhất của hành động dự đoán trên tập held-out ở cả bốn checkpoint. Với GR00T N1.6, giá trị này tăng từ **0,461 lên 0,850**. Cấu hình triển khai của N1.6 và N1.7 cũng đổi preset calibration, nên các kết quả đó phản ánh cả cấu hình. Khi giữ nguyên preset để so sánh, thử nghiệm chưa xác lập mức cải thiện trên LIBERO. [Mục VII](https://arxiv.org/html/2609.24433#S7)

| Cấu hình GR00T N1.7 | Latency Orin | Thành công trên robot |
| :--- | ---: | ---: |
| BF16 TensorRT | 146 ms | 72/80 (90,0%) |
| W8A8 | 127 ms | 70/80 (87,5%) |
| W4A4 | 119 ms | 64/80 (80,0%) |
| W4A4, giữ `o_proj` và `down_proj` ở W8A8 | 120 ms | 74/80 (92,5%) |

Thử nghiệm thực tế gồm ba tác vụ trên SO-101 và một tác vụ trên ALOHA một tay, với 20 lượt cho mỗi tác vụ và cấu hình. Chi phí của selective INT8 tùy checkpoint. Trên Orin, π₀.₅ tăng **31 ms**, còn N1.7 tăng **1 ms**. [Hình 4 và Bảng V–VI](https://arxiv.org/html/2609.24433)

{% include foldquant-results.html %}

## Video chạy trên robot thật

Hai clip SO-101 ghi lại cảnh 5 của tác vụ đặt khối xanh lên khối đỏ với hai cấu hình GR00T N1.7 trên Jetson AGX Orin. Mỗi clip minh họa một lượt đã chọn và phát nhanh 4×. Bảng phía trên tổng hợp kết quả của cả bốn tác vụ.

<div class="fq-video-pair">
  {% include foldquant-video.html clip="uniform" %}
  {% include foldquant-video.html clip="selective" %}
</div>

Clip ALOHA cho thấy robot một tay đặt chuối vào nồi rồi đậy nắp với cấu hình giữ hai loại projection ở INT8.

{% include foldquant-video.html clip="aloha" %}

[Xem các clip và cấu hình còn lại trên project page](https://review-artifact-27f4.github.io/foldquantvla/#robot-demos)

## Nếu triển khai thêm một checkpoint

Cùng công thức có thể cho kết quả rất khác tùy checkpoint. Với cấu hình SmolVLA thử nghiệm trong paper, W4A4 đạt 27,1% trên LIBERO, so với 71,1% của BF16. [Giới hạn, mục IX](https://arxiv.org/html/2609.24433#S9)

Mình sẽ bắt đầu bằng engine dấu phẩy động trên thiết bị đích rồi đo toàn bộ lượt gọi policy ở batch size dùng trên robot. Sau đó mình so sánh action với cùng nhiễu khởi tạo, xem sai số từng tọa độ và những quan sát có độ lệch lớn bên cạnh cosine trung bình. Cuối cùng là chạy closed-loop để xem sai lệch trong chuỗi hành động có thực sự làm đổi kết quả của tác vụ hay không.

[Paper](https://arxiv.org/abs/2609.24433) · [Mã nguồn và hướng dẫn tái lập](https://github.com/cair-vinuni/FoldQuantVLA)
