### PHÂN TÍCH LOGIC ĐƠN THUỐC & CASCADE

### 1. Tại sao thiếu CascadeType.ALL lại gây lỗi "TransientObjectException"?
* **Trạng thái Transient:** Đây là trạng thái của một đối tượng mới được khởi tạo bằng từ khóa `new` và chưa có ID trong Database.
* **Nguyên nhân lỗi:** Khi bạn lưu `Prescription` (Cha), nhưng trong danh sách `details` của nó chứa các đối tượng `PrescriptionDetail` (Con) cũng đang ở trạng thái Transient.
* **Cơ chế Hibernate:** Mặc định, Hibernate sẽ không tự động lưu các đối tượng liên quan. Khi thấy đối tượng Cha tham chiếu đến một đối tượng Con "lạ" (chưa có trong DB), nó sẽ tung lỗi để đảm bảo tính toàn vẹn dữ liệu.
* **Vai trò của Cascade:** `CascadeType.ALL` (bao gồm PERSIST) cho phép hành động lưu lan truyền từ Cha xuống Con. Hibernate sẽ tự động lưu mọi Chi tiết đơn thuốc khi ta lưu Đơn thuốc.

### 2. Tại sao nên dùng FetchType.LAZY cho danh sách chi tiết thuốc?
* **Tối ưu hiệu năng:** Một đơn thuốc có thể có hàng chục loại thuốc. Nếu dùng `EAGER`, mỗi khi bạn lấy thông tin cơ bản của Đơn thuốc (như Mã đơn, Ngày kê), Hibernate sẽ tự động `JOIN` để lấy toàn bộ Chi tiết, gây chậm hệ thống.
* **Tiết kiệm tài nguyên:** `LAZY` (Tải chậm) giúp danh sách chi tiết chỉ được truy vấn từ Database khi bạn thực sự gọi đến hàm `getDetails()`. Điều này cực kỳ quan trọng trong các hệ thống lớn như quản lý bệnh viện.

---
### SƠ ĐỒ LUỒNG DỮ LIỆU KHI LƯU (session.save)

1. Client gọi: `session.save(prescription)`
2. Hibernate kiểm tra Entity `Prescription`:
    - Thấy cấu hình `CascadeType.ALL` cho danh sách `details`.
3. Hibernate thực hiện Persistence Context:
    - Bước 1: Thực hiện câu lệnh INSERT vào bảng `prescriptions` để lấy ID.
    - Bước 2: Duyệt danh sách `details`, gán ID vừa lấy cho cột `prescription_id` của từng Con.
    - Bước 3: Lặp và thực hiện các câu lệnh INSERT vào bảng `prescription_details`.
4. Kết thúc Transaction: Tất cả dữ liệu được commit xuống Database đồng bộ.