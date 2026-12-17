# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Hỏi ban tổ chức"

Họ tên: Nguyễn Duy Minh Hà
Lớp: CNTT1

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở ngăn Accessibility.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Hỏi ban tổ chức" | Giữ | Cùng cấp với mục "Đăng ký" | Script: mục "Dàn ý của trang khớp với đề" đạt |
| Thẻ section id="hoi-ban-to-chuc" đặt sau mục Đăng ký và biểu mẫu action="/hoi-dap" method="post" | Giữ | Đúng vị trí, phương thức gửi và địa chỉ nhận của phần mở rộng | Script: mục "Dàn ý của trang khớp với đề" đạt; biểu mẫu nằm sau mục Đăng ký |
| Hai ô email và câu hỏi dùng label for trùng id; cả hai có thuộc tính required | Giữ | Mỗi ô bắt buộc và tên nhãn hợp với ngăn Accessibility | Script kiểm ô trong biểu mẫu thứ hai; ngăn Accessibility đọc tên ô trùng nhãn |
| Ô Câu hỏi dùng textarea và maxlength="300" | Giữ | Cho phép nhập nhiều dòng và giới hạn đúng tối đa 300 ký tự | Script và trình kiểm chấm thuộc tính textarea, maxlength |
| Nút Gửi câu hỏi dùng button type="submit" | Giữ | Gửi biểu mẫu bằng nút đúng loại | Script kiểm nút gửi của biểu mẫu |

## Câu lệnh đã gửi cho AI

Hãy hoàn thành phần mở rộng "Hỏi ban tổ chức" ngay sau mục "Đăng ký" trong index.html: thêm biểu mẫu gửi tới /hoi-dap bằng post, có ô thư điện tử bắt buộc và ô câu hỏi viết được nhiều dòng, tối đa 300 ký tự, bắt buộc, cùng nút "Gửi câu hỏi"; dùng thẻ, thuộc tính và quy ước mã đã học, không dùng div, fieldset, legend, ARIA hoặc JavaScript; sau đó điền nhật ký giữ - sửa - loại bỏ trong nhat_ky.md.
