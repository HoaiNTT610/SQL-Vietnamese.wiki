# **Tại sao nên dùng Stored Procedure thay vì SQL text query**

## **1. Tối ưu hiệu suất**
- Khi một Stored Procedure được thực thi lần đầu, database server sẽ biên dịch (compile) và tạo ra một "execution plan" tối ưu nhất cho nó. 
- Kế hoạch này sau đó được lưu vào bộ nhớ cache (memory). Những lần gọi sau, database sẽ tái sử dụng lại kế hoạch đã có sẵn, giúp loại bỏ hoàn toàn chi phí biên dịch. 
- Ngược lại, mỗi khi bạn gửi một đoạn SQL text từ ứng dụng, database phải thực hiện lại toàn bộ quá trình biên dịch và tối ưu

## **2. Nâng cao bảo mật**
- Stored Procedures mặc định đã giúp bảo vệ ứng dụng của bạn khỏi tấn công SQL Injection. 
- Thay vì ghép chuỗi truy vấn SQL bằng cách nối các tham số trực tiếp từ người dùng, bạn có thể truyền các tham số vào Stored Procedure một cách an toàn. - Database server sẽ coi các tham số này là dữ liệu, không phải là một phần của câu lệnh SQL, do đó vô hiệu hóa mọi mã độc hại. 

Ví dụ: EXEC dbo.GetUserInfo @UserId = 123 an toàn hơn rất nhiều so với SELECT * FROM Users WHERE UserId = 123.

Tất nhiên, ở ứng dụng bạn vẫn có thể đưa params vào thay vì cộng chuỗi, nhưng lợi thế Stored Procedures là mặc định như vậy.

## **3. Khả năng tái sử dụng và quản lý dễ dàng**
- Stored Procedure có thể được gọi từ nhiều ứng dụng, nhiều dịch vụ khác nhau mà không cần phải viết lại code. 
- Khi có thay đổi về logic nghiệp vụ, bạn chỉ cần sửa đổi một Stored Procedure duy nhất trên database mà không cần phải deploy lại toàn bộ ứng dụng.

## **4. Giảm thiểu lưu lượng mạng**
- Khi bạn gửi một câu lệnh SQL text, toàn bộ chuỗi truy vấn (đôi khi rất dài) sẽ phải được truyền qua mạng. 
- Với Stored Procedure, bạn chỉ cần gửi tên procedure và các tham số cần thiết, giúp giảm đáng kể lượng dữ liệu truyền tải giữa ứng dụng và database server. 
- Việc này không quá quan trọng trong ứng dụng, query thông thường nhưng lại đặc biệt quan trọng trong các ứng dụng có hiệu suất cao hoặc các hệ thống phân tán.



# **Trình tự thực thi các mệnh đề trong một câu truy vấn như sau.**

- (7) SELECT (8) DISTINCT (10) <TOP> <danh sách các cột>
- (1) FROM <tên bảng 1>
- (3) <kiểu join> JOIN <tên bảng 2>
- (2) ON <các điều kiện join>
- (4) WHERE <các điều kiện where>
- (5) GROUP BY <danh sách các cột group by>
- (6) HAVING <các điều kiện having>
- (9) ORDER BY <danh sách các cột order by>

