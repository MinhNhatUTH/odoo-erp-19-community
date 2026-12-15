# Odoo 19 Community ERP Lab

Dự án thực hành triển khai Odoo 19.0 Community và PostgreSQL 15 bằng Docker Compose, làm theo phương pháp Agile/Scrum.

## Thành viên
| Họ tên | MSSV | Vai trò | GitHub cá nhân |
|---|---|---|---|
| Nguyễn Minh Nhật | 070206006644 | Nhóm trưởng, Scrum Master | [MinhNhatUTH](https://github.com/MinhNhatUTH) |
| ĐIỀN_HỌ_TÊN_KIÊN | ĐIỀN_MSSV | Phát triển addon | [ĐIỀN_USERNAME](https://github.com/ĐIỀN_USERNAME) |
| Hồ Khải Minh | 080207011508 | Nghiệp vụ ERP và kiểm thử | [minhphethuoc0507-cyber](https://github.com/minhphethuoc0507-cyber) |

## Liên kết dự án
- GitHub nhóm (repo này): https://github.com/MinhNhatUTH/odoo-erp-19-community
- Jira board: [https://nhomg-odoo-erp.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog](https://nhomg-odoo-erp.atlassian.net/jira/software/projects/SCRUM/summary)
- Sprint 0: 10/12/2026 – 15/12/2026 (thiết lập Jira/GitHub, dựng môi trường Docker, nộp bài tuần 1)

## Yêu cầu
Docker Desktop, Git, VS Code, trình duyệt. Đã chạy thử trên Windows với Docker Desktop.

## Cách chạy
1. Clone repo về máy.
2. Copy `.env.example` thành `.env`, đổi `ODOO_DB_PASSWORD`.
3. Copy `config/odoo.conf.example` thành `config/odoo.conf`, đổi `admin_passwd` (khác mật khẩu DB). Hai file này không được commit.
4. Chạy `docker compose up -d`, kiểm tra bằng `docker compose ps` (db healthy, web Up).
5. Mở http://localhost:8069, tạo database `odoo_lab`, bỏ chọn Demo Data.
6. Chờ khoảng 1 phút sau mỗi lần khởi động lại để Odoo sẵn sàng. Không dùng `docker compose down -v` vì sẽ xóa dữ liệu.

## Cấu trúc thư mục
- `compose.yaml`, `.env.example`, `config/odoo.conf.example`: cấu hình triển khai
- `addons/`: module tùy chỉnh (các lab sau)
- `docs/`: tài liệu; `docs/images/`: ảnh minh chứng; `docs/retro/`: bản ghi retrospective

## Quy ước làm việc
- Mỗi task Jira làm trên một branch riêng: `SCRUM-n-mo-ta`.
- Commit viết dạng `SCRUM-n: noi dung`.
- Mọi thay đổi vào `main` đều qua Pull Request có người review.

## Definition of Done
- Chạy được trên Docker sạch, không lỗi.
- Có test đạt theo yêu cầu của task.
- Đã qua Pull Request và review.
