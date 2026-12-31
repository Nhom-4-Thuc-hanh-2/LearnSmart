# LearnSmart - Hệ thống đề xuất khóa học thông minh thời gian gần thực

## 1. Thông tin dự án

- Nhóm: Nhóm 4
- Môn học: INF303 - Thực hành 2
- Chủ đề 5: Hệ thống đề xuất sản phẩm/khóa học thời gian gần thực
- Tên dự án: LearnSmart

## 2. Thành viên và vai trò

| Thành viên | GitHub | Vai trò |
|---|---|---|
| Nguyễn Nhật Linh | @LinhNguyen126 | Product Owner, Tech Lead |
| Vũ Thị Diệu Mai | @Maii71 | Scrum Master, QA |
| Phạm Bảo Ngọc | @BaoNgoc3126 | QA |
| Nguyễn Thùy Trang | @Trang-247480201048 | DevOps |

## 3. Giới thiệu dự án

LearnSmart là hệ thống đề xuất khóa học thông minh dựa trên sở thích và lịch sử tương tác của người dùng.

Hệ thống ứng dụng các thuật toán đề xuất để cá nhân hóa danh sách khóa học trong thời gian gần thực, giúp người học lựa chọn khóa học phù hợp với nhu cầu.

## 4. Chức năng dự kiến

- Quản lý người dùng và danh mục khóa học.
- Thu thập sự kiện và hành vi người dùng.
- Xử lý luồng dữ liệu thời gian gần thực.
- Huấn luyện và quản lý phiên bản mô hình AI.
- Đề xuất khóa học cá nhân hóa.
- Thử nghiệm A/B.
- Dashboard thống kê và đánh giá hiệu năng.

## 5. Công nghệ dự kiến

| Thành phần | Công nghệ |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Cache và Event Streaming | Redis, Redis Streams |
| AI/ML | Scikit-learn, Collaborative Filtering, TF-IDF |
| Triển khai | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Quản lý dự án | GitHub Projects, Kanban |

## 6. Quy trình quản lý mã nguồn

Nhóm áp dụng Git Flow:

- main: Nhánh chứa phiên bản ổn định.
- develop: Nhánh tích hợp và phát triển.
- feature/*: Nhánh phát triển chức năng.
- hotfix/*: Nhánh sửa lỗi khẩn cấp.

Các thay đổi trên main và develop phải thông qua Pull Request, có ít nhất một thành viên phê duyệt và vượt qua kiểm tra CI khi CI được thiết lập.

## 7. Quản lý tiến độ

Nhóm sử dụng GitHub Projects với bảng Kanban gồm 5 trạng thái:

- Backlog
- To Do
- In Progress
- Review
- Done

Các công việc được phân công và theo dõi theo WBS trong kế hoạch tổng thể 15 tuần.

### 8. Trạng thái dự án

Đang trong giai đoạn khảo sát, lập kế hoạch và khởi tạo môi trường phát triển.

