# Little Rose Foundation 🌹

Chào mừng đến với mã nguồn chính thức của dự án **Little Rose Foundation**. Đây là nền tảng web được xây dựng để quản lý các dự án từ thiện, kết nối cộng đồng và minh bạch hóa các hoạt động quyên góp.

## 🌐 Public Live Demo

Bạn có thể truy cập trang web đang hoạt động công khai tại địa chỉ sau:

👉 **[https://petal-three-lrf.infinityfreeapp.com/]**
---

## 📖 Giới thiệu

Little Rose Foundation là một tổ chức phi lợi nhuận (giả định/hoặc thực tế) hướng tới việc hỗ trợ cộng đồng. Website này đóng vai trò là cổng thông tin chính thức với các chức năng:

*   **Minh bạch:** Công khai báo cáo tài chính và tiến độ dự án.
*   **Kết nối:** Giới thiệu đội ngũ, tầm nhìn và sứ mệnh.
*   **Hành động:** Tích hợp cổng quyên góp (Donation) và đăng ký tình nguyện viên.

## ✨ Tính năng nổi bật

1.  **Hệ thống Quản lý Dự án:**
    *   Theo dõi dự án đang thực hiện (`Active`).
    *   Lưu trữ hồ sơ dự án đã hoàn thành (`Completed`).
    *   Xem chi tiết từng chiến dịch (`Project Details`).
2.  **Quyên góp trực tuyến (Donation):**
    *   Giao diện quyên góp thân thiện.
    *   Tích hợp xử lý mã QR động.
3.  **Trung tâm thông tin:**
    *   Tin tức hoạt động mới nhất.
    *   Báo cáo thường niên.

## 🛠 Công nghệ sử dụng

Dự án được xây dựng trên nền tảng web truyền thống, tối ưu hóa cho tốc độ và khả năng tương thích:

*   **Backend:** PHP (Native) - Không sử dụng Framework, giúp code nhẹ và dễ tùy biến.
*   **Database:** MySQL.
*   **Frontend:** HTML5, CSS3, JavaScript (xử lý logic quyên góp).
*   **Hosting:** InfinityFree (Hiện tại).

## 📂 Cấu trúc Source Code

```text
/
├── css/ & style.css        # Giao diện và định kiểu
├── img/ & fonts/           # Tài nguyên hình ảnh và font chữ
├── functions.php           # Core logic và kết nối Database
├── little_rose_db.sql      # Database Dump (Cấu trúc & Dữ liệu mẫu)
├── donate.php & donation.js # Module quyên góp
├── template-*.php          # Các trang mẫu (About, Team, Project, News...)
└── index.php               # Trang chủ