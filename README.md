# BookNest — Hệ thống Thương mại Điện tử Bán sách Trực tuyến (`bookstore-api`)

> Tài liệu tổng quan nghiệp vụ và kỹ thuật cho hệ thống bán sách trực tuyến **BookNest** (Backend RESTful API + Frontend Web).

---

## 1. Tổng quan dự án

**BookNest** là hệ thống thương mại điện tử phục vụ hoạt động mua bán sách trực tuyến, giải quyết hai bài toán chính:
* **Phía Khách hàng:** Tìm kiếm, lọc, xem chi tiết sách, nhận gợi ý sách phù hợp, quản lý giỏ hàng, áp dụng mã giảm giá, đặt hàng, thanh toán (COD / Chuyển khoản QR) và theo dõi trạng thái đơn hàng.
* **Phía Quản trị viên (Admin):** Quản lý danh mục sách, tác giả, nhà xuất bản, mã giảm giá, kiểm duyệt đánh giá, quản lý tài khoản người dùng, xử lý đơn hàng và theo dõi báo cáo doanh thu trên Dashboard.

---

## 2. Phân quyền & Nhóm người dùng (Actors)

| Vai trò | Mô tả quyền hạn chính |
| :--- | :--- |
| **Khách vãng lai (Guest)** | Xem danh sách sách, tìm kiếm/lọc theo danh mục/tác giả/NXB, xem chi tiết sách và đánh giá, đăng ký / đăng nhập tài khoản. |
| **Khách hàng (Customer)** | Tất cả quyền của Guest + quản lý hồ sơ & sổ địa chỉ, danh sách yêu thích (Wishlist), giỏ hàng, áp dụng Coupon, đặt hàng, thanh toán, hủy/theo dõi đơn hàng, viết đánh giá sách. |
| **Quản trị viên (Admin)** | Toàn quyền quản trị hệ thống: CRUD sách/danh mục/tác giả/NXB/mã giảm giá, quản lý người dùng, cập nhật trạng thái đơn hàng, kiểm duyệt đánh giá và xem báo cáo/thống kê. |

---

## 3. Các phân hệ & Chức năng chính

### 3.1. Xác thực & Bảo mật (`Auth`, `User`, `Address`)
* Đăng ký, đăng nhập bằng **JWT** (Access Token + Refresh Token).
* Quên mật khẩu & đặt lại mật khẩu qua mã xác nhận 6 chữ số gửi về email.
* Quản lý thông tin cá nhân và nhiều địa chỉ giao hàng.

### 3.2. Khám phá & Gợi ý sách (`Book`, `Category`, `Author`, `Publisher`, `Recommendation`)
* Tìm kiếm, phân trang, sắp xếp và lọc sách theo nhiều tiêu chí.
* Lưu lịch sử tìm kiếm (`SearchHistory`) và danh mục yêu thích (`UserFavoriteCategory`) để đề xuất sách phù hợp.
* Quản lý danh sách sách yêu thích (`Wishlist`).

### 3.3. Giỏ hàng, Khuyến mãi & Đặt hàng (`Cart`, `Coupon`, `Order`)
* Thêm/cập nhật số lượng/xóa sản phẩm trong giỏ hàng; kiểm tra tồn kho trước khi đặt hàng.
* Áp dụng mã giảm giá (`Coupon`) theo điều kiện đơn hàng.
* Tạo đơn hàng, tính phí vận chuyển, theo dõi lịch sử và trạng thái đơn hàng.

### 3.4. Thanh toán & Đánh giá (`Payment`, `PaymentSession`, `MockBank`, `Review`)
* Hỗ trợ thanh toán và phiên thanh toán chuyển khoản QR (kèm mô phỏng đối soát giao dịch ngân hàng `MockBank` / `BankTransaction`).
* Đánh giá và bình luận sách sau khi mua hàng.

### 3.5. Quản trị & Báo cáo (`Admin*`)
* Dashboard thống kê tổng quan (doanh thu, đơn hàng, người dùng, sách bán chạy).
* Quản lý sách, mã giảm giá, người dùng, đơn hàng và kiểm duyệt đánh giá.

---

## 4. Luồng nghiệp vụ đặt hàng & thanh toán

```mermaid
flowchart LR
    A[Khách tìm & chọn sách] --> B[Thêm vào giỏ hàng]
    B --> C[Chọn địa chỉ & áp dụng Coupon]
    C --> D{Kiểm tra tồn kho & dữ liệu}
    D -- Không hợp lệ --> B
    D -- Hợp lệ --> E[Tạo đơn hàng]
    E --> F{Phương thức thanh toán}
    F -- COD --> G[Chờ xác nhận & giao hàng]
    F -- Chuyển khoản QR --> H[Tạo phiên thanh toán]
    H --> I[Đối soát giao dịch thành công]
    I --> G
    G --> J[Hoàn thành & Đánh giá sách]
```

---

## 5. Mô hình dữ liệu cốt lõi (Core Entities)

* **Người dùng & Bảo mật:** `User`, `Address`, `RefreshToken`, `PasswordResetToken`
* **Sản phẩm & Danh mục:** `Book`, `Category`, `BookCategory`, `Author`, `BookAuthor`, `Publisher`
* **Tương tác & Cá nhân hóa:** `Wishlist`, `Review`, `SearchHistory`, `UserFavoriteCategory`
* **Bán hàng & Thanh toán:** `Cart`, `Coupon`, `Order`, `OrderItem`, `Payment`, `PaymentSession`, `BankTransaction`
* **Cấu hình hệ thống:** `AppSetting`

---

## 6. Công nghệ sử dụng

* **Backend:** Java 21, Spring Boot 4, Spring Web (REST API), Spring Data JPA (Hibernate), Spring Security (JWT), Spring Validation, Spring Mail
* **Database:** MySQL
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (`frontend/`)
* **DevOps / Triển khai:** Docker, Docker Compose, Jenkins (`Jenkinsfile`)

---

## 7. Hướng dẫn chạy nhanh (Quick Start)

1. **Cấu hình môi trường:** Sao chép file `.env.example` thành `.env` và cập nhật thông tin kết nối MySQL, Mail, JWT.
2. **Chạy với Docker Compose:**
   ```bash
   docker compose up --build
   ```
3. **Hoặc chạy trực tiếp bằng Maven (Windows):**
   ```bash
   ./mvnw.cmd spring-boot:run
   ```
   *(Có thể dùng sẵn script `start-backend-mysql.bat` và `start-web.bat` trong thư mục gốc).*
