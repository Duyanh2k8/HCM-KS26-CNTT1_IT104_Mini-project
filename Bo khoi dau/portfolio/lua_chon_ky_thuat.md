# Lựa chọn kỹ thuật và lý do

Mức AI: AI-0 (tự viết, không nhờ AI viết hộ). Viết ít nhất 3 mục, mỗi mục một tiêu đề cấp hai `##`, từ 25 từ trở lên, có phần "Lý do".
Mỗi mục trả lời: bạn chọn cách nào, có cách nào khác, vì sao chọn cách này, kiểm bằng gì (số đo ở một bề rộng cụ thể).
Xóa các dòng hướng dẫn trong dấu chú thích khi viết xong.

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: dùng Flexbox với `flex-grow: 1`, `flex-shrink: 1` và `flex-basis` theo phần trăm; điện thoại 100%, máy tính bảng `calc(50% - 12px)`, máy tính `calc(25% - 18px)`. Khoảng cách giữa thẻ đặt bằng `gap: 24px` ở `.project-list`. Lý do: phần trăm giúp thẻ chia đều theo vùng nội dung, còn `calc` trừ khoảng cách để cùng dòng vừa kín. Cách khác là dùng cơ sở theo px, nhưng ở 390, 768, 1024, 1280 px thì phải tính lại nhiều số và dễ sai. Kiểm bằng script ở 390, 768, 1024, 1280 px: dự án ước được 1, 2, 4, 4 thẻ mỗi dòng.

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: viết quy tắc gốc cho điện thoại trước, rồi thêm đúng hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)`. Quy tắc 768 px đổi container, header, hero, kỹ năng, dự án và footer; quy tắc 1024 px đổi ảnh hero, kỹ năng, dự án, hành trình và liên hệ. Lý do: ưu tiên điện thoại giúp bố cục cơ bản luôn chạy trên màn hình hẹp, sau đó chỉ thêm thay đổi khi đủ chỗ. 768 px và 1024 px theo quy ước của bài, không đặt theo tên máy vì máy tính bảng hoặc máy tính có thể có nhiều bề rộng khác nhau. Kiểm bằng script: có đúng hai media query, thứ tự từ nhỏ đến lớn.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: dùng `.container` với `width: 100%`, `max-width: 1152px`, `margin: 0 auto` và đệm ngang 16px; từ 768 px đổi đệm ngang thành 32px. Ảnh dùng `max-width: 100%` và `height: auto` để co theo hộp nhưng giữ tỷ lệ. Lý do: bề rộng tối đa giữ nội dung không quá rộng trên màn hình lớn, còn lề tự động căn giữa. Đệm ngang tạo khoảng trống ở mép và tránh phần tử chạm sát màn hình. Cách khác là dùng width cố định 1152px, nhưng ở 320px trang sẽ tràn ngang. Kiểm bằng script và kéo bề rộng 320 đến 1400px: container đổi đệm đúng, ảnh co giãn, không có width cố định quá vùng điện thoại hẹp.
