# Tài liệu summary

[SQL Architecture.pdf](https://github.com/user-attachments/files/29229842/SQL.Architecture.pdf)

# Khái niệm ACID
<pre>
Atomicity
- hoặc là tất cả các câu lệnh trong transaction đều thành công
- hoặc là không có câu lệnh nào được thực thi cả
Nếu một bước bị lỗi, toàn bộ transaction sẽ bị hủy bỏ (Rollback) về trạng thái ban đầu.
Ví dụ: Bạn chuyển tiền từ ví A sang ví B.
- Bước 1: Trừ tiền ví A.
- Bước 2: Cộng tiền ví B.
Nếu Bước 1 chạy xong nhưng Bước 2 lỗi (ví dụ: mất mạng)
-> SQL Server sẽ hồi phục lại tiền cho ví A như chưa từng có chuyện gì xảy ra.
</pre>

<pre>
Consistency
- đảm bảo rằng một transaction chỉ có thể chuyển cơ sở dữ liệu từ một trạng thái hợp lệ này
sang một trạng thái hợp lệ khác. 
- Tất cả các quy tắc dữ liệu (Constraints như Primary Key, Foreign Key, Unique, Check...)
đều phải được tôn trọng trước và sau khi transaction diễn ra.

Ví dụ: Tài khoản ngân hàng có quy định "Số dư không được âm". 
Nếu một transaction cố tình rút quá số tiền đang có
-> SQL Server sẽ ngăn chặn và báo lỗi để giữ cho dữ liệu luôn đúng quy tắc.
</pre>

<pre>
Isolation
Khi có hàng trăm người cùng truy cập và sửa đổi dữ liệu một lúc
-> các transaction phải hoạt động độc lập và không can thiệp vào nhau

Mức cô lập Read Uncommitted: Là một sự "gian lận" để tăng tốc độ
-> chấp nhận mất một phần tính Isolation để đổi lấy hiệu năng hệ thống
</pre>

<pre>
Durability (Tính bền vững)
Một khi transaction đã được thông báo thành công (Commit)
-> kết quả của nó sẽ được lưu lại vĩnh viễn vào hệ thống. 
Ngay cả khi máy chủ bị mất điện đột ngột, crash hệ điều hành ngay sau đó
-> dữ liệu cũng không bị mất đi.

Khi bạn commit, SQL Server sẽ ghi dữ liệu vào file nhật ký trước (Transaction Log - ghi trên đĩa cứng) 
rồi mới xác nhận thành công.
Nếu máy chủ sập, khi khởi động lại, SQL Server sẽ đọc file log này để khôi phục lại những gì đã commit
-> (quá trình Roll-forward).
</pre>

<img width="2048" height="1117" alt="image" src="https://github.com/user-attachments/assets/af7bc889-5051-408a-a8de-b0fe47e459f4" />

<img width="1024" height="565" alt="image" src="https://github.com/user-attachments/assets/5e08a7fb-615f-4f1d-9609-ca8ef7e1c7b8" />

<img width="800" height="1200" alt="1777818794199" src="https://github.com/user-attachments/assets/df0a7285-198b-475a-99ba-4bcd57f3c6cb" />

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

# **Mối quan hệ giữa Server-Client**

Khi bạn dùng SSMS (SQL Server Management Studio) để chạy câu lệnh thì
- SQL Server (server side)
- SSMS (client side).

SELECT * FROM SourceTable;
- Client SSMS sẽ gửi câu lệnh tới SQL server
- SQL server tìm , xử lý truy vấn và trả về kết quả
- SQL gửi tệp kết quả tới SSMS Client
- SSMS Client nhận và hiển thị dữ liệu trên lưới (grid) — tốn RAM, tốn thời gian render.
- Trường hợp này Kết quả truyền ra khỏi server, bị giới hạn bởi network bandwidth và client processing speed.

SQL gửi kết quả tới SSMS Client, đối với bước xử lý này, tốc độ sẽ phụ thuộc vào:
- băng thông giữa Server và Client
- data size của tệp kết quả ( đây chính là lý do vì sao select cột cụ thể tốt hơn select *)

SELECT * INTO NewTable FROM SourceTable
- Client SSMS sẽ gửi câu lệnh tới SQL server
- SQL server tìm , xử lý truy vấn và trả về kết quả
- SQL server ghi tệp kết quả vào NewTable — ngay trên tại server (disk I/O nội bộ)
- Không gửi dữ liệu qua mạng, không cần SSMS hiển thị gì.
- Trường hợp này Toàn bộ xử lý nằm trong engine → rất nhanh, vì không tốn chi phí network, serialization, hay UI rendering.

## **Kiểm tra xem “SELECT bị giới hạn bởi network và client”**

Dùng Client Statistics trong SSMS
- Trong SSMS, nhấn Ctrl + Shift + Alt + S (hoặc menu:Query → Include Client Statistics).
- Chạy lại câu lệnh:SELECT * FROM SourceTable;

Sau khi chạy xong, xem tab Client Statistics:
- Bytes received from server → lượng dữ liệu truyền qua network
- Network server time vs Total execution time → tỉ lệ thời gian truyền nhận
- Client processing time → thời gian SSMS hiển thị dữ liệu (render grid)

Nếu:
- “Bytes received” cao (vài trăm MB → vài GB)
- “Client processing time” chiếm lớn
- “Total execution time” >> “Network server time”

→ Nghĩa là bạn đang bị nghẽn bởi network hoặc client UI (SSMS), không phải do SQL Server xử lý chậm.