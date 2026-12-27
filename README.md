# Nhật ký tự học Web (Thuần HTML/CSS) & Git/GitHub

- **Tệp giao diện chính:** `index.html` (khung nội dung) và `main.css` (trang trí giao diện, có ghi chú công dụng từng thuộc tính).
- **Bộ Slide ôn tập tương tác (Thuần HTML/CSS):** `slides/slides.html` & `slides/slides.css` — giao diện 2 cột (Split-View) hiển thị nguyên văn code Bài 1 → Bài 6 kèm sơ đồ giải phẫu cú pháp khi bấm vào từng cụm.
- **Mẹo xem đẹp tệp này trong VS Code:** Bấm `Ctrl + Shift + V` để mở bản hiển thị (Markdown Preview).

---

## Phần 1: Git & GitHub (Những gì đã học và tự tay thực hành)

### 1. Khởi tạo và nối thư mục máy tính với GitHub (chỉ làm 1 lần đầu)
- `git init`: Biến thư mục học trên máy tính thành một kho chứa được Git theo dõi.
- `git branch -M main`: Đổi tên nhánh chính thành `main` cho đồng bộ chuẩn GitHub hiện nay.
- `git remote add origin https://github.com/thanhphuongk18/hoc-toeic`: Gắn địa chỉ kho GitHub từ xa (đặt tên tắt là `origin`) vào máy.

### 2. Quy trình đẩy bài mới / cập nhật file lên GitHub hằng ngày
> **Lưu ý trước khi chạy lệnh:** Luôn bấm `Ctrl + S` trong VS Code để lưu các tệp vừa sửa, nếu quên lưu thì Git chỉ nhìn thấy bản cũ.

- `git status`: Kiểm tra trạng thái xem có tệp nào mới tạo hoặc vừa chỉnh sửa chưa được gom lại.
- `git add .`: Gom toàn bộ các tệp mới và tệp vừa sửa vào khu vực chờ đóng gói (dấu `.` nghĩa là chọn tất cả).
- `git commit -m "Noi dung cap nhat"`: Đóng gói thành một mốc lịch sử kèm dòng ghi chú ngắn gọn để sau này nhìn lại biết mình đã làm gì.
- `git push -u origin main`: Đẩy code lên nhánh `main` trên GitHub và ghi nhớ liên kết nhánh (chỉ cần `-u origin main` ở lần đẩy đầu tiên).
- `git push`: Từ lần thứ 2 trở đi, chỉ cần gõ ngắn gọn lệnh này để đẩy bản cập nhật mới lên GitHub.

### 3. Đọc lỗi và tự tay sửa lỗi đẩy code bị từ chối
- **Lỗi từng gặp:** `! [rejected] main -> main (fetch first)` (kèm gợi ý `Updates were rejected because the remote contains work that you do not have locally`).
- **Nguyên nhân:** Trên GitHub đã có sẵn tệp (ví dụ `README.md` tạo lúc lập repo) mà trên máy tính chưa có, nên Git chặn lại không cho ghi đè làm mất dữ liệu.
- **Cách tự xử lý:**
  1. `git pull origin main --rebase`: Kéo phần có sẵn trên GitHub về máy trước và xếp các bản lưu mới của mình nối tiếp lên trên.
  2. `git push -u origin main`: Đẩy lại toàn bộ lên GitHub thành công.

---

## Phần 2: Kiến thức HTML & CSS (Bài 1 → Bài 6)

### Bài 1: Khung sườn trang HTML & Thẻ văn bản cơ bản
- **Học về gì:** Bộ khung bắt buộc của mọi trang web HTML và cách viết tiêu đề, tách đoạn văn bản.
- **Có những gì & Công dụng:**
  - `<!DOCTYPE html>`: Báo cho trình duyệt biết đây là tài liệu chuẩn HTML5 mới nhất.
  - `<html>...</html>`: Thẻ gốc bao bọc toàn bộ trang web.
  - `<head>...</head>`: Khu vực khai báo thông tin cài đặt ngầm cho trang (không hiện trực tiếp vào phần nội dung trang).
  - `<meta charset="UTF-8">`: Bảng mã giúp hiển thị tiếng Việt có dấu không bị lỗi chữ.
  - `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Giúp trang hiển thị đúng tỷ lệ kích thước màn hình thiết bị.
  - `<title>...</title>`: Đặt tên hiển thị trên thanh tab của trình duyệt.
  - `<body>...</body>`: Khu vực chứa toàn bộ nội dung mà người xem nhìn thấy trên màn hình.
  - `<h1>` đến `<h6>`: Các thẻ tiêu đề từ cấp quan trọng/to nhất (`<h1>`) đến nhỏ nhất (`<h6>`).
  - `<p>...</p>`: Thẻ đoạn văn bản (tự động tách dòng và tạo khoảng cách giữa các đoạn; vì HTML bỏ qua phím `Enter` thừa trong code nên muốn có 2 đoạn riêng phải dùng 2 cặp thẻ `<p>`).

### Bài 2: Danh sách & Nhấn mạnh từ ngữ
- **Học về gì:** Cách trình bày các ý liệt kê gọn gàng và làm nổi bật từ quan trọng trong câu.
- **Có những gì & Công dụng:**
  - `<ul>...</ul>` (Unordered List): Khung danh sách **không thứ tự** (hiển thị bằng dấu chấm tròn đầu dòng).
  - `<ol>...</ol>` (Ordered List): Khung danh sách **có thứ tự** (tự động đánh số `1.`, `2.`, `3.`...).
  - `<li>...</li>` (List Item): Từng mục con nằm bên trong `<ul>` hoặc `<ol>`.
  - `<strong>...</strong>`: In đậm chữ và nhấn mạnh đây là nội dung quan trọng.
  - `<em>...</em>`: In nghiêng chữ để tạo ngữ điệu nhấn nhá.

### Bài 3: Liên kết chuyển trang & Hình ảnh
- **Học về gì:** Cách sử dụng **thuộc tính (attribute)** đặt bên trong thẻ mở để gắn đường dẫn sang trang khác và hiển thị ảnh lên web.
- **Có những gì & Công dụng:**
  - `<a href="...">...</a>`: Tạo đường link bấm vào được; thuộc tính `href` chứa địa chỉ trang đích.
  - `target="_blank"` (đặt trong thẻ `<a>`): Mở đường link sang một tab trình duyệt mới để không làm mất trang hiện tại.
  - `<img src="..." alt="...">`: Thẻ đơn (không có thẻ đóng) dùng để chèn hình ảnh.
    - `src`: Đường dẫn tới tệp ảnh hoặc link ảnh trên mạng.
    - `alt`: Dòng chữ mô tả thay thế (sẽ hiện ra khi ảnh bị lỗi mạng không tải được và hỗ trợ công cụ đọc màn hình).

### Bài 4: Nhập môn CSS & Kết nối tệp CSS riêng
- **Học về gì:** Tách riêng phần trang trí màu sắc, chữ viết, hình dáng sang tệp `main.css` độc lập để code sạch đẹp, dễ quản lý.
- **Có những gì & Công dụng:**
  - `<link rel="stylesheet" href="main.css">` (đặt trong `<head>`): Cầu nối gắn tệp `main.css` vào trang HTML (tên tệp trong `href` phải trùng khớp hoàn toàn với tên tệp thật).
  - `/* ghi chú */`: Cú pháp viết chú thích trong CSS (trình duyệt bỏ qua, chỉ dành cho người đọc code).
  - `background-color`: Đổi màu nền của phần tử (ví dụ màu nền toàn trang `body`).
  - `color`: Đổi màu chữ.
  - `font-family`: Chọn phông chữ hiển thị (ví dụ `Arial, sans-serif`).
  - `font-size`: Chỉnh kích thước chữ to/nhỏ (đơn vị `px`).
  - `line-height`: Chỉnh độ thoáng khoảng cách giữa các dòng chữ trong đoạn văn.
  - `display: block`: Biến phần tử (như thẻ `<img>`) thành một khối độc lập chiếm riêng 1 dòng, không bị dính chung hàng với chữ hay link bên cạnh.
  - `border-radius`: Bo tròn 4 góc của ảnh hoặc khung hộp.

### Bài 5: Gom nhóm bằng `<div>`, `class` & Mô hình hộp (Box Model)
- **Học về gì:** Cách đóng gói toàn bộ nội dung vào một khung thẻ trắng căn giữa trang và hiểu bản chất khoảng cách trong/ngoài của mọi phần tử.
- **Có những gì & Công dụng:**
  - `<div class="content">...</div>`: Thẻ `<div>` là chiếc hộp rỗng dùng để gom nhóm nhiều thẻ con lại với nhau; `class="content"` là "nhãn tên riêng" gắn cho chiếc hộp đó.
  - `.content { ... }`: Dấu chấm `.` trong CSS dùng để gọi đúng phần tử có `class` tương ứng ra trang trí.
  - `max-width`: Giới hạn chiều rộng tối đa của khung để dòng chữ không bị trải quá dài trên màn hình lớn (nhưng vẫn tự co nhỏ gọn trên màn hình hẹp).
  - `padding`: **Đệm bên trong đường viền** — tạo khoảng thở giữa nội dung bên trong và mép khung, làm khung dày rộng ra và mang theo màu nền của hộp.
  - `border`: **Đường viền** bao quanh hộp (ranh giới phân tách giữa `padding` bên trong và `margin` bên ngoài).
  - `margin`: **Lề bên ngoài đường viền** — tạo khoảng trống trong suốt đẩy các phần tử khác (hoặc mép trang web) ra xa; viết `margin: 40px auto;` sẽ cách trên/dưới `40px` và tự chia đều trái/phải (`auto`) để đẩy khung vào chính giữa màn hình.

### Bài 6: Biến link thành nút bấm, Hiệu ứng rê chuột `:hover` & Đổ bóng `box-shadow`
- **Học về gì:** Cách biến một đường link chữ đơn điệu thành nút bấm có tương tác đổi màu khi đưa chuột vào và tạo chiều sâu nổi khối cho giao diện.
- **Có những gì & Công dụng:**
  - `box-shadow`: Đổ bóng mờ bên dưới khung hộp (ví dụ `0 8px 24px rgba(0, 0, 0, 0.12)` lần lượt là: độ lệch ngang `0`, độ đổ bóng xuống dưới `8px`, độ nhòe mềm `24px`, màu đen độ mờ `12%`).
  - `display: inline-block`: Chế độ hiển thị "lai" cực hữu ích cho nút bấm — giúp thẻ `<a>` nhận đầy đủ `padding` và `margin` trên/dưới giống một chiếc hộp, nhưng chiều ngang chỉ ôm vừa khít chữ chứ không chiếm hết cả dòng.
  - `text-decoration: none`: Xóa bỏ đường gạch chân mặc định của thẻ liên kết `<a>`.
  - `margin-bottom`: Chỉ đẩy khoảng cách ở cạnh dưới của nút để bức ảnh phía dưới không dính sát vào nút.
  - `:hover` (ví dụ `.btn:hover`): Trạng thái giả (pseudo-class) kích hoạt tự động khi người dùng rê con trỏ chuột lên phần tử, giúp đổi màu nền/màu chữ tạo cảm giác nút bấm sống động mà không cần dùng đến JavaScript.

### Công cụ ôn tập kèm theo: Bộ Slide Giải Phẫu Code (`slides/slides.html`)
- **Mục đích:** Trình bày toàn bộ code thực tế từ Bài 1 → Bài 6 theo dạng slide 2 cột (Split-View) giúp dễ ôn lại cấu trúc thẻ và thuộc tính kể cả khi tệp code dài hàng trăm dòng.
- **Cách hoạt động (100% thuần HTML/CSS, không dùng JavaScript):**
  - **Chuyển slide:** Cuộn dọc mượt tự khớp từng trang (`scroll-snap-type: y mandatory`) kết hợp thanh chấm số trang `01 / 02 / 03` cố định bên phải.
  - **Giải phẫu từng cụm code:** Bấm chuột vào cụm code đóng khung ở cột trái (dùng cơ chế `:checked` ẩn thanh cuộn trắng) để mở sơ đồ khoanh ô cú pháp, giải thích bản chất và cảnh báo lỗi ở cột phải.
