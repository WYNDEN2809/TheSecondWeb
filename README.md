# TheSecond — Website Bán Hàng Đồ Điện Tử Cũ

Đồ án môn học **Lập trình Web** — **Nhóm 12**, Trường Đại học Giao thông Vận tải TP. Hồ Chí Minh (UTH).

- **Đề tài:** Lập trình website bán hàng đồ điện tử cũ (*TheSecond*)
- **Giảng viên hướng dẫn:** Trần Anh Quân
- **Lớp học phần:** `012012103104`
- **Thành viên nhóm 12:**
  1. Nguyễn Hoàng Khang
  2. Nguyễn Huỳnh Đăng Khoa
  3. Nguyễn Thị Ngọc Hân
  4. Nguyễn Đặng Hoàng Danh
  5. Võ Tấn Hiếu

---

## Cấu trúc thư mục

```text
TheSecondWeb/
├── .gitignore
├── README.md
├── database/
│   └── thesecond.sql                 # Script khởi tạo 13 bảng & dữ liệu mẫu (MariaDB/MySQL)
├── src/                              # Mã nguồn website (PHP + HTML/CSS/JS thuần)
│   ├── index.php                     # Chuyển hướng nhanh sang trang chủ người dùng
│   ├── admin/                        # Giao diện đăng nhập & CSS/JS dùng chung cho Admin
│   ├── api/
│   │   ├── admin/                    # Phân hệ quản trị (Dashboard, Sản phẩm, Danh mục, Đơn hàng, Khách hàng, Thống kê)
│   │   ├── auth/                     # API đăng ký, đăng nhập, đăng xuất, kiểm tra phiên
│   │   ├── cart/                     # API giỏ hàng (AJAX)
│   │   └── config/                   # Cấu hình kết nối PDO (database.php)
│   ├── assets/                       # CSS, JS dùng chung & ảnh đại diện người dùng
│   └── user/                         # Giao diện phía khách hàng (Trang chủ, Danh sách, Chi tiết, Giỏ hàng, Thanh toán, Hồ sơ)
├── report/                           # Báo cáo đồ án dạng LaTeX
│   ├── main.tex                      # Tệp nguồn chính (biên dịch bằng XeLaTeX)
│   ├── main.pdf                      # Bản báo cáo PDF đã biên dịch
│   ├── chapters/                     # Nội dung tách theo từng phần & 4 chương
│   └── images/                       # Logo UTH, sơ đồ ERD & ảnh chụp giao diện
└── slides/                           # Slide thuyết trình (PDF)
    └── TheSecond_thuyettrinh.pdf
```

---

## Công nghệ sử dụng

- **Frontend:** HTML5, CSS3, JavaScript (ES6+, Fetch API / AJAX), thư viện biểu tượng Lucide
- **Backend:** PHP 8.2 thuần, truy vấn CSDL qua PDO (Prepared Statements, Transaction)
- **Cơ sở dữ liệu:** MariaDB 10.4.32 / MySQL (`thesecond`, 13 bảng)
- **Bảo mật:** `password_hash` / `password_verify`, tách session User & Admin, mã CSRF khi đặt hàng, `htmlspecialchars` chống XSS, kiểm tra quyền sở hữu dữ liệu phía máy chủ
- **Báo cáo:** LaTeX (XeLaTeX)

---

## Hướng dẫn cài đặt & chạy cục bộ (XAMPP)

1. **Sao chép dự án** vào thư mục `htdocs` của XAMPP (ví dụ `C:\xampp\htdocs\TheSecondWeb`).
2. **Khởi động Apache & MySQL** trong XAMPP Control Panel.
3. **Tạo cơ sở dữ liệu:**
   - Mở `http://localhost/phpmyadmin`.
   - Tạo database mới tên `thesecond` (charset `utf8mb4_unicode_ci`).
   - Chọn tab **Import** và nhập tệp `database/thesecond.sql`.
4. **Kiểm tra cấu hình kết nối** trong `src/api/config/database.php` (mặc định: host `localhost`, dbname `thesecond`, user `root`, password rỗng).
5. **Truy cập website:**
   - **Trang khách hàng:** `http://localhost/TheSecondWeb/src/` (hoặc `http://localhost/TheSecondWeb/src/user/index.php`)
   - **Trang quản trị (Admin):** `http://localhost/TheSecondWeb/src/admin/admin_login.html`

---

## Hướng dẫn biên dịch báo cáo LaTeX

Mở terminal tại thư mục `report/` và chạy **XeLaTeX** 2 lần (để cập nhật mục lục và tham chiếu chéo):

```bash
cd report
xelatex main.tex
xelatex main.tex
```

Hoặc tải toàn bộ thư mục `report/` lên **Overleaf**, vào **Menu → Compiler → XeLaTeX** rồi nhấn **Recompile**.
