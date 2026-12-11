# Odoo 19 Community ERP Lab

Dự án thực hành triển khai Odoo 19.0 Community và PostgreSQL 15 bằng Docker Compose, làm theo phương pháp Agile/Scrum.

## Thành viên
- [Nguyễn Minh Nhật] - [070206006644] - Nhóm trưởng, Scrum Master
- [ Kiên] - [MSSV] - Phát triển addon
- [ Minh] - [MSSV] - Nghiệp vụ ERP và kiểm thử

## Cách chạy
1. Clone repo về máy.
2. Copy `.env.example` thành `.env`, đổi `ODOO_DB_PASSWORD`.
3. Copy `config/odoo.conf.example` thành `config/odoo.conf`, đổi `admin_passwd`.
4. Chạy `docker compose up -d`.
5. Mở http://localhost:8069, tạo database `odoo_lab`, bỏ chọn Demo Data.

## Quy ước làm việc
- Mỗi task Jira làm trên một branch riêng: `SCRUM-n-mo-ta`.
- Commit viết dạng `SCRUM-n: noi dung`.
- Mọi thay đổi vào `main` đều qua Pull Request có người review.

## Definition of Done
- Chạy được trên Docker sạch, không lỗi.
- Có test hoặc UAT đạt theo yêu cầu của task.
- Đã qua Pull Request và được review.
- Không commit `.env`, `config/odoo.conf` hay dữ liệu thật.