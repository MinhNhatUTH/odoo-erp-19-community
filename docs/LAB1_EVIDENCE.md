# Minh chứng Lab 1 (SCRUM-10)

- Người thực hiện: Nguyễn Minh Nhật
- Ngày: 15/12/2026
- Image: odoo:19.0, postgres:15
- Database: odoo_lab (không có demo data)

| # | Nội dung | Ảnh |
|---|---|---|
| 1 | Container db, web đang chạy | ![](images/lab1-01-compose-ps.png) |
| 2 | Log Odoo khởi động | ![](images/lab1-02-web-log.png) |
| 3 | Form tạo database odoo_lab (đã che mật khẩu) | ![](images/lab1-03-create-db-form.png) |
| 4 | Đăng nhập thành công | ![](images/lab1-04-odoo-home.png) |
| 5 | Trang Apps | ![](images/lab1-05-apps.png) |
| 6 | Dữ liệu còn sau down/up (không dùng -v) | ![](images/lab1-06-persistence.png) |

## Lỗi gặp phải và cách xử lý
- Lần tạo database đầu bị lỗi 500 (database odoo_lab tạo dở, thiếu bảng ir_module_module). Xử lý: xóa DB bằng `DROP DATABASE odoo_lab WITH (FORCE)`, restart web, tạo lại.
- Sau `docker compose down` rồi `up`, Chrome báo ERR_EMPTY_RESPONSE khoảng 1 phút vì Odoo chưa khởi động xong. Đợi rồi tải lại thì vào được, dữ liệu vẫn còn.
- Ảnh`lab1-01 lộ password, lab3 masterpass word` 
