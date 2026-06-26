Phần 1: Khái niệm cơ bản
Backend là gì?
là phần xử lý phía máy chủ của 1 ứng dụng, chịu trách nhiệm xử lý các nghiệp vụ quản lý cơ sở dữ liệu, xác thực người dùng và trả dữ liệu cho frontend

Client – Server là gì?
Client: Thiết bị/người dùng gửi yêu cầu (trình duyệt, app).
Server: Máy chủ nhận yêu cầu, xử lý rồi trả kết quả.

API là gì?
API (Application Programming Interface) là giao diện giúp các phần mềm giao tiếp với nhau.

Client gửi yêu cầu đến API.
API xử lý và trả dữ liệu.

JSON là gì?
JSON (JavaScript Object Notation) là định dạng dữ liệu dùng để trao đổi dữ liệu giữa Client và Server.

Đặc điểm:

Nhẹ
Dễ đọc
Dễ xử lý

Phần 2: Kiến thức Web cơ bản
HTTP là gì?
HTTP (HyperText Transfer Protocol) là giao thức truyền dữ liệu giữa Client và Server.

Hoạt động:

Client gửi Request.
Server xử lý.
Server trả Response.

GET / POST / PUT / DELETE dùng để làm gì?
GET → Lấy
POST → Thêm
PUT → Sửa
DELETE → Xóa

Phần 3: Tìm hiểu FastAPI
FastAPI là gì?
FastAPI là framework Python dùng để xây dựng API và Backend.
Được thiết kế để:   
Nhanh
Đơn giản
Hiệu năng cao

FastAPI dùng để làm gì?
Xây dựng REST API
Phát triển Backend cho Website/App
Kết nối cơ sở dữ liệu
Xử lý đăng nhập, đăng ký
Cung cấp dữ liệu cho Frontend hoặc Mobile App

Theo các em FastAPI khác gì so với web framework truyền thống?
Mục đích: FastAPI chủ yếu dùng để xây dựng API và Backend, còn các Web Framework truyền thống thường dùng để xây dựng toàn bộ website (giao diện + backend).
Hiệu năng: FastAPI có tốc độ xử lý nhanh hơn, phù hợp với các ứng dụng cần hiệu suất cao.
Hỗ trợ bất đồng bộ (Async): FastAPI hỗ trợ async/await rất tốt, giúp xử lý nhiều yêu cầu cùng lúc hiệu quả hơn.
Tự tạo tài liệu API: FastAPI tự động sinh tài liệu API (Swagger/OpenAPI), giúp dễ kiểm tra và sử dụng API mà không cần cài thêm công cụ.
Dễ phát triển: Cú pháp ngắn gọn, dễ đọc, tận dụng type hint của Python nên viết code nhanh và ít lỗi hơn.