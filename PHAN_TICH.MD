Phân tích và thiết kế: tiết kiệm tích lũy Techcombank
1. Input / Output
  Chức năng                       Dữ liệu nhập (kiểu)              Kết quả in ra khi hợp lệ              Thông báo trong các bẫy
  1. Nhập tiền gửi và lãi suất   Tiền gửi và lãi suất (str)     Đã lưu tiền gửi và lãi suất           Báo lỗi nếu tiền gửi hoặc lãi suất không hợp lệ

  2. Số dư sau n tháng           Số tháng (int), từ 1 đến 600   Sau n tháng: số dư                    Chưa nhập thông tin hoặc số tháng không hợp lệ

  3. Số tháng để đạt mục tiêu    Số tiền mục tiêu (int)         Cần k tháng để đạt số tiền mục tiêu   Chưa nhập thông tin, mục tiêu không hợp lệ, số dư không tăng hoặc cần hơn 600 tháng. Nếu đã đạt mục tiêu thì trả về 0 tháng

  4. Bảng số dư cuối mỗi năm     Số năm (int), từ 1 đến 50      Năm i: số dư cuối năm                 Chưa nhập thông tin hoặc số năm không hợp lệ

  5. Thoát                       Lựa chọn "5" (str)           Cảm ơn quý khách. Hẹn gặp lại!        Không có
Nhập sai menu                   Lựa chọn (str)                 Không có                              Lỗi: Lựa chọn không hợp lệ.
2. Luồng chương trình
- Bước 1: Khởi tạo principal và rate_bp bằng None.
- Bước 2: Hiển thị menu và cho người dùng chọn chức năng.
- Bước 3: Nếu chọn chức năng 2, 3, 4 mà chưa nhập tiền gửi và lãi suất thì thông báo: Chưa nhập tiền gửi và lãi suất (chức năng 1). rồi quay lại menu.
- Bước 4: Thực hiện chức năng đã chọn.
  - Chọn 1: Nhập, kiểm tra và lưu tiền gửi, lãi suất.
  - Chọn 2: Gọi balance_after() để tính số dư sau n tháng.
  - Chọn 3: Gọi months_to_reach() để tính số tháng đạt mục tiêu.
  - Chọn 4: Gọi yearly_table() để lấy danh sách số dư cuối mỗi năm.
  - Chọn 5: Thoát chương trình.
- Bước 5: Nếu dữ liệu không hợp lệ thì dùng try except để bắt lỗi và in thông báo.
- Bước 6: Quay lại menu cho đến khi người dùng chọn thoát.
3. Ba hàm đệ quy
  Hàm                 Trường hợp cơ sở                                                                                             Bước đệ quy                                                                                            Vì sao dừng
  balance_after     months == 0 thì trả về số dư hiện tại                                                                      Tính lãi, cộng vào số dư và gọi lại hàm với months - 1                                               Số tháng giảm dần về 0, kể cả khi lãi suất bằng 0

  months_to_reach   Số dư đạt mục tiêu thì trả về months. Tiền lãi bằng 0 hoặc đủ 600 tháng mà chưa đạt mục tiêu thì báo lỗi   Cộng tiền lãi vào số dư và gọi lại hàm với months + 1                                                Số tháng tăng dần đến giới hạn 600. Nếu tiền lãi bằng 0 thì báo lỗi ngay
yearly_table      years == 0 thì trả về danh sách rỗng []                                                                  Gọi balance_after() để tính số dư sau 12 tháng, sau đó gọi lại hàm với years - 1 và ghép kết quả   Số năm giảm dần về 0, không phụ thuộc vào lãi suất
Công thức tính lãi chung:
interest = principal * rate_bp // 120000
new_balance = principal + interest
4. Độ sâu đệ quy và giới hạn 600 tháng
Hàm months_to_reach bắt đầu với months = 0. Sau mỗi lần gọi đệ quy, số tháng tăng thêm 1.
months = 0     → Tầng 1
months = 1     → Tầng 2
months = 2     → Tầng 3
...
months = 599   → Tầng 600
months = 600   → Tầng 601
Số tầng gọi đệ quy tối đa của hàm là 600 + 1 = 601 tầng.

Python thường có giới hạn đệ quy mặc định là 1000 tầng. Vì vậy, giới hạn 600 tháng giúp chương trình tránh lỗi RecursionError trong điều kiện chạy thông thường.

Nếu không có giới hạn này, khi mục tiêu quá lớn, hàm có thể gọi đệ quy quá nhiều lần dẫn đến lỗi.

Ngoài ra, nếu tiền lãi bằng 0 và chưa đạt mục tiêu thì số dư sẽ không thay đổi. Vì vậy, cần kiểm tra tiền lãi trước khi gọi đệ quy tiếp để tránh việc hàm gọi lại chính nó liên tục mà không đạt được mục tiêu.