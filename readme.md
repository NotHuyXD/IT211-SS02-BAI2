1. Sự khác biệt cơ bản và tính 'Idempotent' (Tính lũy đẳng):

POST (Tạo mới): Dùng để yêu cầu server tạo ra một tài nguyên hoàn toàn mới. POST không có tính idempotent. Nghĩa là, nếu client gửi cùng một request POST 10 lần, server sẽ tạo ra 10 bản ghi khác nhau với 10 ID khác nhau.

PUT (Cập nhật/Thay thế): Dùng để cập nhật hoặc thay thế toàn bộ một tài nguyên đã tồn tại dựa trên một ID cụ thể. PUT có tính idempotent. Nghĩa là, nếu client gửi request PUT 1 lần hay 100 lần với cùng một dữ liệu vào cùng một ID, kết quả trên server vẫn y hệt như nhau (trạng thái dữ liệu không bị nhân bản hay thay đổi thêm).

2. Tại sao đoạn code cũ lại gây lỗi trùng lặp dữ liệu?

Sai bản chất HTTP Method: Việc dùng POST cho cập nhật khiến các request khi bị gửi lặp (do user bấm đúp nút lưu quá nhanh, hoặc do mạng lag khiến app tự retry) liên tục sinh ra dữ liệu mới thay vì ghi đè lên dữ liệu cũ.

Lỗ hổng logic ở nhánh else: Khi request gửi lên có ID, nhưng ID đó chưa tồn tại trong hệ thống (có thể do lỗi client truyền sai ID), đoạn code hiện tại lại hồn nhiên chạy lệnh customers.add(customer); để lưu nó thành một khách hàng mới. Điều này phá vỡ tính nhất quán của dữ liệu. Cập nhật một thứ không tồn tại thì phải báo lỗi (404), chứ không được phép tự động biến nó thành hành động tạo mới!