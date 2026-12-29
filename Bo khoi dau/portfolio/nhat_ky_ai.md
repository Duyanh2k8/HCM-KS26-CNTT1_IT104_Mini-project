# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao). Mỗi đoạn mã AI viết mà bạn đưa vào trang là một dòng.
Quyết định chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Bằng chứng là thông báo của script, của trình kiểm W3C, hoặc số đo ở một bề rộng cụ thể
(ví dụ "390 px: ô nhập rộng 316 px, cao 47,6 px"). Cần ít nhất 3 dòng, trong đó ít nhất 1 dòng Sửa hoặc Loại bỏ.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| CSS biến `:root` và `var(...)` cho bảng màu | Loại bỏ | Code này dùng tính năng chưa học và khó đọc với người mới học; màu trực tiếp rõ hơn trong bài. | Script kiểm chỉ thuộc tính, đơn vị, bộ chọn đã học; biến CSS không nằm trong phạm vi bài. |
| CSS `background` viết gọn và `:focus` | Sửa | `background` viết gọn chưa học, còn `:focus` là bộ chọn giả chưa học ở buổi này. | Script báo thuộc tính background chưa học và bộ chọn :focus chưa học. |
| Flexbox dùng `flex: 0 0 calc((100% - 12px) / 2)` | Sửa | Phép chia trong `calc` không hợp lệ theo công cụ kiểm của bài, nên trình duyệt bỏ qua khai báo. | Script báo dòng flex/calc không hợp lệ; đổi thành flex-grow, flex-shrink và flex-basis calc phần trăm hợp lệ. |

## Câu lệnh đã gửi AI

