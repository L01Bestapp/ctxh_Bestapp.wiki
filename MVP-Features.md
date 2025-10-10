<div align="center">

# ❤️ MVP Features

</div>

## Identify and justify the Minimum Viable Product (MVP) features.

MVP (Sản phẩm Khả dụng Tối thiểu) sẽ tập trung vào việc giải quyết bài toán cốt lõi: kết nối sinh viên với hoạt động và giúp BTC quản lý các lượt đăng ký cơ bản.

**Các tính năng MVP:**

### Authentication (Đăng ký/Đăng nhập) ( Student and Organizer) : 

Cho phép cả sinh viên và BTC tạo tài khoản. Ưu tiên đăng nhập bằng email sinh viên (@edu.vn).

* **Đăng nhập**: User tiến hành đăng nhập bằng email và password (Phải đăng nhập mới được thực hiện các action khác trên app).

* **Đăng ký**: User đăng ký tài khoản với các thông tin cơ bản như (phoneNumber, fullname, password, email,...) cho Student và (organizationName, phone, password, type,...) cho Organizer. 

### Activity Management (Tạo & Xem Hoạt động) (Organizer)
 
* Tạo Acivity mới với các thông tin như name, description, startDate, endDate, address, number_of_participant,...

* Xem danh sách các Acitvity đã tạo.

* Xem thông tin chi tiết cho từng hoạt động.

* Sửa thông tin cho từng hoạt động.

* Xem danh sách các sinh viên đã đăng ký cho hoạt động.

* Duyệt sinh viên đăng ký tham gia hoạt động.

* Từ chối sinh viên đăng ký tham gia hoạt động.

* Đóng hoạt động (Ngừng tuyển tình nguyện viên, Student không thể đăng ký được hoạt động này nữa).

### Register Activity (Đăng ký tham gia) (Student)

* Xem danh sách các hoạt động đang tuyển tình nguyện viên.

* Đăng ký tham gia các hoạt động và request này sẽ được gửi đến Organizer quản lý hoạt động đó. Nếu Organizer accept thì Student sẽ thuộc hoạt động đó.

* Xem các yêu cầu tham gia được gửi.

### QR Code check-in and check-out (Điểm danh bằng mã QR) (Student and Organizer)

* (Sinh viên) Mỗi sinh viên có một mã QR cá nhân trong hồ sơ.

* (BTC) Dùng app để quét mã QR của sinh viên để xác nhận tham gia.

### Participation History (Lịch sử tham gia) (Student)

* Xem danh sách các hoạt động đã tham gia và số ngày CTXH đã tích lũy.

## Lý do các tính năng này được chọn:

* Bởi vì chúng là những tính năng cơ bản nhất và là nền tảng cốt lõi để vận hành một ứng dụng và giải quyết vấn đề của người dùng. Như việc đăng nhập hay đăng ký tài khoản để dùng ứng dụng và nó tạo ra một vòng lặp giá trị khi người dùng có thể đăng ký tài khoản/ đăng nhập để vào app và tiến hành đăng ký hoạt động, mặt khác đối với ban tổ chức, họ có thể tạo ra hoạt động và tuyển tình nguyện viên cho sự kiện, điểm danh thành viên. Việc tập trung vào các chức năng thiết yếu này đảm bảo người dùng có thể trải nghiệm lợi ích cốt lõi của sản phẩm một cách nhanh chóng nhất. Chính những tính năng này trực tiếp giải quyết paint point lớn nhất cho người dùng, giúp người dùng cảm nhận được giá trị của ứng dụng ngay từ phiên bản đầu tiên.

### Use the Impact-Effort Matrix to prioritize and explain why these features are critical for the first release.

Ma trận này giúp chúng ta tập trung vào những gì mang lại giá trị cao nhất với chi phí hợp lý nhất.

<p align="center">

<img width="1000" height="600" alt="Impact Effort Matrix (Copy)" src="https://github.com/user-attachments/assets/34bc6511-7638-4b81-89ed-9689dd96ff60" />

</p>