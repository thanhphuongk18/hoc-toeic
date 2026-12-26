# Nhật ký tự học HTML & CSS (Thuần HTML/CSS)

## Cấu trúc tệp hiện tại
- `index.html`: Khung nội dung trang giới thiệu cá nhân (tiêu đề, đoạn văn, danh sách mục tiêu, liên kết GitHub và hình ảnh).
- `main.css`: Tệp trang trí giao diện (màu sắc, phông chữ, đóng khung thẻ `.content`, căn giữa màn hình).
- `README.md`: Tổng hợp kiến thức đã học qua từng bài để tiện ôn tập.

---

## Nội dung đã học (Bài 1 → Bài 5)

### Bài 1: Khung sườn HTML & Thẻ văn bản cơ bản
- **Đã học:** Cấu trúc bắt buộc của một trang HTML và cách hiển thị tiêu đề, đoạn văn.
- **Các thẻ chính:**
  - `<!DOCTYPE html>`, `<html>`: Khai báo tài liệu HTML.
  - `<head>`, `<meta charset="UTF-8">`, `<title>`: Phần cấu hình ngầm (hỗ trợ tiếng Việt, đặt tên tab trình duyệt).
  - `<body>`: Phần thân chứa toàn bộ nội dung hiển thị lên màn hình.
  - `<h1>` – `<h6>`: Các cấp tiêu đề từ lớn nhất đến nhỏ nhất.
  - `<p>`: Đoạn văn bản.
- **Lưu ý quan trọng:** HTML bỏ qua phím `Enter` và khoảng trắng thừa trong code; muốn tách thành 2 đoạn riêng phải dùng 2 cặp thẻ `<p>...</p>` riêng biệt.

### Bài 2: Danh sách & Nhấn mạnh văn bản
- **Đã học:** Cách tạo danh sách tự động và làm nổi bật từ ngữ quan trọng.
- **Các thẻ chính:**
  - `<ul>` + `<li>`: Danh sách không thứ tự (dấu chấm tròn).
  - `<ol>` + `<li>`: Danh sách có thứ tự (tự động đánh số 1, 2, 3...).
  - `<strong>`: In đậm nội dung quan trọng.
  - `<em>`: In nghiêng để nhấn mạnh.

### Bài 3: Liên kết & Hình ảnh
- **Đã học:** Cách dùng thuộc tính (attribute) bên trong thẻ mở để dẫn link và chèn ảnh.
- **Các thẻ & thuộc tính chính:**
  - `<a href="..." target="_blank">`: Tạo liên kết chuyển trang (`target="_blank"` giúp mở ở tab mới).
  - `<img src="..." alt="...">`: Thẻ đơn (không có thẻ đóng) dùng để hiển thị ảnh; `src` là đường dẫn ảnh, `alt` là văn bản mô tả khi ảnh lỗi.

### Bài 4: Nhập môn CSS & Liên kết tệp CSS riêng
- **Đã học:** Tách riêng phần trang trí sang tệp `main.css` và gắn vào HTML.
- **Cách nối CSS vào `<head>`:** `<link rel="stylesheet" href="main.css">` (tên tệp trong `href` phải khớp 100% với tên tệp thực tế).
- **Cú pháp & thuộc tính đã học:**
  - Cú pháp: `tên_thẻ { thuộc_tính: giá_trị; }` (luôn kết thúc mỗi dòng bằng dấu `;`, ghi chú bằng `/* ... */`).
  - Màu sắc: `color` (màu chữ), `background-color` (màu nền).
  - Chữ viết: `font-family` (phông chữ), `font-size` (cỡ chữ), `line-height` (khoảng cách dòng).
  - Hiển thị ảnh: `display: block` (ép ảnh nằm riêng một dòng), `border-radius` (bo tròn góc).

### Bài 5: Gom nhóm với `<div>`, `class` & Mô hình hộp (Box Model)
- **Đã học:** Gom toàn bộ nội dung vào một khung thẻ trắng nổi bật giữa trang và hiểu 3 lớp khoảng cách của mọi phần tử.
- **Thẻ & cách gọi trong CSS:**
  - HTML: `<div class="content">...</div>`
  - CSS: `.content { ... }` (dùng dấu chấm `.` trước tên `class`).
- **Box Model (tính từ đường viền của phần tử):**
  - `padding`: Đệm **bên trong** viền (tạo khoảng thở giữa nội dung và mép khung, mang màu nền của hộp).
  - `border`: Đường **viền** bao quanh hộp.
  - `margin`: Lề **bên ngoài** viền (đẩy các phần tử xung quanh ra xa, trong suốt).
  - Căn giữa khung kinh điển: Kết hợp `max-width: 600px;` và `margin: 40px auto;`.

---

## Nhắc nhanh lệnh Git đẩy bài lên GitHub
```powershell
git add .
git commit -m "Mo ta noi dung vua hoc"
git push
```
