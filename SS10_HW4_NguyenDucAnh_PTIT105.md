# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR (Dạng Tối ưu)

## 1. Prompt Thiết Kế
Dưới đây là prompt được thiết kế với vai trò Senior System Architect, yêu cầu AI sinh ra tài liệu NFR dưới dạng bảng và ràng buộc chặt chẽ 3 khía cạnh tối ưu hệ thống:

```text
[Role]
Act as a Senior System Architect. Hệ thống Shop AI (Guai-api backend) đang chuẩn bị cơ sở hạ tầng để đón các đợt bùng nổ lưu lượng truy cập (High Traffic Events / Flash Sale).

[Task]
Nhiệm vụ của bạn là lập tài liệu Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) dưới dạng bảng Markdown để đội ngũ DevOps và Backend có tiêu chuẩn tối ưu hóa hệ thống.

[Constraints]
Bạn bắt buộc phải phân tích và đưa ra các chỉ tiêu kỹ thuật (metrics) cụ thể kèm chiến lược xử lý cho 3 khía cạnh sau:
1. Hiệu suất API Tra cứu: Đặt ra ngưỡng thời gian phản hồi (Response Time) tối đa cho các endpoint tra cứu sản phẩm (VD: `/api/v1/products`).
2. Hiệu suất Cơ sở dữ liệu MySQL: Đưa ra chỉ tiêu hiệu năng truy vấn dưới tải lớn và bắt buộc đề xuất chiến lược Indexing cụ thể cho các bảng dữ liệu sản phẩm.
3. Độ trễ và an toàn JWT: Đặt giới hạn độ trễ (latency) cho luồng cấp phát/xác thực JWT (Login & Security Filter) và các tiêu chuẩn an toàn bảo mật bắt buộc đối với token.

[Format]
Trả về duy nhất một bảng Markdown với 3 cột: [Khía cạnh NFR] | [Chỉ tiêu kỹ thuật / Metric] | [Chiến lược xử lý / Đề xuất tối ưu].
```

---

## 2. Bảng Tài Liệu NFR (Do AI sinh ra)

| Khía cạnh NFR | Chỉ tiêu kỹ thuật (Metric) | Chiến lược xử lý / Đề xuất tối ưu |
| :--- | :--- | :--- |
| **1. Hiệu suất API Tra cứu (Product Lookup)** | - **Response Time (p95):** Dưới `100ms`.<br>- **Max Response Time:** Dưới `200ms`.<br>- **Khả năng chịu tải:** Chịu được > 10,000 Concurrent Requests/second (RPS) trong các dịp Flash Sale. | - **Caching:** Triển khai **Redis Cache** cho các endpoint tra cứu danh sách sản phẩm và chi tiết sản phẩm. Chỉ truy vấn vào DB khi xảy ra Cache Miss.<br>- **Phân trang (Pagination):** Bắt buộc giới hạn số lượng trả về tối đa (Max Page Size = 50) trên mỗi request.<br>- **Cân bằng tải:** Sử dụng Load Balancer (Nginx/HAProxy) để phân tán luồng traffic đến nhiều instance backend độc lập. |
| **2. Hiệu suất Cơ sở dữ liệu (MySQL Performance)** | - **Query Execution Time:** Dưới `30ms` cho các truy vấn đọc.<br>- **CPU/RAM Usage:** Không vượt quá `75%` ở thời điểm tải đỉnh (Peak Load). | - **Chiến lược Indexing:**<br>  + Tạo *B-Tree Index* trên các cột thường xuyên được `WHERE` hoặc `JOIN`: `category_id`, `status`.<br>  + Tạo *Composite Index* (Index đa cột) trên `(category_id, price)` để tăng tốc độ lọc danh mục và sắp xếp theo giá.<br>  + (Tùy chọn) Chuyển hướng tìm kiếm text (`name`, `description`) sang Elasticsearch thay vì dùng toán tử `LIKE` của MySQL.<br>- **Connection Pool:** Cấu hình HikariCP hợp lý để tái sử dụng connection, tránh nghẽn cổ chai (bottleneck) kết nối DB. |
| **3. Độ trễ & An toàn JWT (Authentication & Security)** | - **JWT Filter Latency:** Độ trễ kiểm tra token tại Filter phải dưới `5ms`/request.<br>- **Login API Latency:** Thời gian phản hồi API cấp phát token (Đăng nhập) dưới `300ms`.<br>- **Token TTL:** Access Token (15 - 30 phút), Refresh Token (7 ngày). | - **Tối ưu độ trễ:** Tránh việc gọi DB (truy vấn user) ở mỗi request. Toàn bộ thông tin cần thiết (User ID, Roles) phải được đóng gói gọn trong payload của JWT. Hệ thống chỉ cần verify chữ ký (Signature) bằng CPU.<br>- **Bảo mật An toàn:**<br>  + Sử dụng thuật toán mã hóa chữ ký mạnh (HS256 hoặc RS256).<br>  + Tránh việc lưu trữ các thông tin nhạy cảm (Password, PII) vào bên trong payload (Base64 dễ dàng bị decode).<br>  + Bắt buộc lưu trữ JWT/Refresh Token ở Frontend trong **HttpOnly, Secure Cookies** để phòng chống lỗ hổng tấn công đánh cắp token bằng kịch bản XSS. |
