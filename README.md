# 🍜 Phần mềm quản lý chuỗi cửa hàng phở gia truyền Lý Quốc Sư - Hà Nội
Bài tập lớn: Lập trình hướng đối tượng (Học kì 2 - Năm 2 - Học viện Ngân hàng)

## Mục lục
* [Thông tin cơ bản](#thông-tin-cơ-bản)
* [Techstack](#techstack)
* [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)

## Thông tin cơ bản
Phần mềm quản lý chuỗi cửa hàng phở gia truyền Lý Quốc Sư - Hà Nội với các tính năng chính:
- Đăng ký, đăng nhập tài khoản
- Quản lý thông tin thực đơn nhà hàng
- Quản lý thông tin khách hàng
- Quản lý thông tin nhân viên nhà hàng
- Tạo order và thanh toán
- Thống kê doanh thu theo ngày, tháng bằng số liệu và biểu đồ cột

**Lưu ý**
- Dữ liệu được lưu trữ trên Microsoft SQL Server cục bộ, import từ file `src/main/database/phoLyQuocSu.bak`

**Tác giả**
- [Nguyễn Hoàng Tâm](https://github.com/nghtamm)

## Techstack
- Ngôn ngữ lập trình Java 17, giao diện JavaFX
- Maven
- Microsoft SQL Server, kết nối qua JDBC

## Hướng dẫn sử dụng
Yêu cầu: JDK 17, Microsoft SQL Server

Chuẩn bị database:
- Import file `src/main/database/phoLyQuocSu.bak` vào SQL Server, đặt tên database là `phoLyQuocSu`
- Sửa `DB_USERNAME`, `DB_PASSWORD` trong `src/main/java/controllers/*Controller.java`

Build và chạy:
```bash
./mvnw clean javafx:run
```
