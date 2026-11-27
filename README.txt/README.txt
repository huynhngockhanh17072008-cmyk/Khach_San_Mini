
# DT11 - QUẢN LÝ ĐẶT PHÒNG KHÁCH SẠN MINI

## 1. Giới thiệu
Dự án xây dựng chương trình quản lý đặt phòng khách sạn mini bằng Python.

Chương trình hỗ trợ:
- Quản lý phòng đơn, phòng đôi và phòng VIP.
- Kiểm tra phòng trống.
- Đặt phòng và kiểm tra trùng lịch.
- Hủy đặt phòng.
- Tính hóa đơn.
- Thống kê công suất phòng theo tháng.
- Lưu trữ dữ liệu bằng JSON.

## 2. Công nghệ sử dụng
- Ngôn ngữ lập trình: Python 
- Lưu trữ: JSON
- Phần mềm: Visual Studio Code

## 3. Cấu trúc thư mục

DT11_Dat_phong_khach_san_mini/
│
├── src/
│   └── main.py
│
├── data/
│   ├── rooms.json       #JavaScript Object Notation
│   └── bookings.json
│
├── bao_cao/
│   ├── BaoCao_DT11.docx
│   ├── BaoCao_DT11.pdf
│   └── BANGKIEMTHU_NHOM01_DT11.xlsx
│
└── README.md

## 4. Yêu cầu hệ thống
- Python phiên bản 3.14 trở lên.
- Visual Studio Code hoặc phần mềm chạy Python.
- Không cần cài đặt thư viện bên ngoài.

## 5. Cách chạy chương trình

Bước 1: Mở thư mục dự án bằng VS Code.

Bước 2: Mở Terminal. # terminal dùng để đưa lệnh vào máy tính

Bước 3: Chạy lệnh: python src/main.py

Bước 4: Chọn chức năng trong menu chương trình.

## 6. Các chức năng chính

1. Xem danh sách phòng.
2. Tìm phòng trống theo ngày.
3. Đặt phòng.
4. Xem danh sách phiếu đặt.
5. Hủy đặt phòng.
6. Lập hóa đơn.
7. Thống kê công suất phòng theo tháng.
8. Sắp xếp phòng theo giá.
9. Thống kê số lượng theo loại phòng.
0. Lưu và thoát.

## 7. Dữ liệu
- rooms.json: Lưu thông tin các phòng.
- bookings.json: Lưu thông tin đặt phòng.

Dữ liệu được tự động cập nhật khi thực hiện đặt hoặc hủy phòng.

## 8. Kiểm thử
Dự án có bảng kiểm thử gồm 15 trường hợp, trong đó có 5 tình huống kiểm tra trùng lịch đặt phòng.

## 9. Tác giả
Tên sinh viên: Huỳnh Ngọc Khánh
Mã sinh viên: 3110526013
Lớp: 26CKD
Khoa: Toán - Tin

Tên sinh viên: Lê Hoàng Tâm Thanh
Mã sinh viên: 3110526026
Lớp: 26CKD
Khoa: Toán - Tin

Tên sinh viên: Nguyễn Phạm Bảo Ngọc
Mã sinh viên: 3110526019
Lớp: 26CKD
Khoa: Toán - Tin

Tên sinh viên: Ngô Trần Thùy Dương
Mã sinh viên: 3110526004
Lớp: 26CKD
Khoa:Toán - Tin

Tên sinh viên: Bùi Hà Quang Vinh
Mã sinh viên: 3110526038
Lớp: 26CKD
Khoa: Toán - Tin

Tên sinh viên: Đỗ Hữu Triều
Mã sinh viên: 3110526031
Lớp: 26CKD
Khoa: Toán - Tin
