# ViEdit AI · Backend

Backend tiếp nhận yêu cầu của frontend, quản lý tài liệu và điều phối các tác vụ AI. Mã được tổ chức theo chức năng.

- `api/` định nghĩa các thao tác của frontend.
- `io/` đọc TXT, PDF, DOCX và xuất bản đã duyệt.
- `service/` kiểm tra quyền xử lý, gọi AI service và ghép kết quả theo mã đoạn.
- `jobs/` quản lý hàng đợi, giới hạn, tiến độ và thử lại.
- `db/` lưu dự án, phiên bản biên tập và phiếu chấm bằng SQLite.

Dùng Python 3.13 và `python -m pip install -r requirements.txt` trong kho này. Các thư mục hiện là khung cho bước triển khai API. Giữ thông tin nhận dạng người chấm và dữ liệu dự án ngoài Git.
