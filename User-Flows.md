<div align="center">

# ⚡ User Flows

</div>

Sơ đồ luồng người dùng bên dưới mô tả chi tiết từng bước tương tác của người dùng điển hình với các tính năng cốt lõi trong phiên bản MVP. Các luồng này giúp đảm bảo trải nghiệm người dùng một cách logic, mượt mà và giải quyết đúng mục tiêu của họ.

## User Flow 1: Student Finds and Registers for an Activity (Sinh viên tìm và đăng ký hoạt động)

### **Mục tiêu**: Sinh viên tìm kiếm và đăng ký thành công một hoạt động tình nguyện phù hợp với nhu cầu của mình.

### **Đối tượng**: Sinh viên.

<p align="center">

<img width="931" height="400" alt="Userflow-User flow 2 drawio" src="https://github.com/user-attachments/assets/408931e3-c3e7-4cee-8ff6-1dd06501a6a3" />

</p>

### **Các bước thực hiện**:
1. **Đăng nhập**: Người dùng mở ứng dụng và đăng nhập bằng tài khoản sinh viên.

2. **Xem danh sách**: Tại màn hình chính, hệ thống hiển thị danh sách các hoạt động đang tuyển tình nguyện viên.

3. **Chọn hoạt động**: Sinh viên lướt xem và nhấn vào một hoạt động để xem thông tin chi tiết.

4. **Xem chi tiết**: Màn hình hiển thị đầy đủ thông tin về hoạt động (mô tả, thời gian, địa điểm, yêu cầu...).

5. **Đăng ký**: Sinh viên nhấn vào nút "Đăng ký".

6. **Xác nhận**: Hệ thống hiển thị một hộp thoại yêu cầu xác nhận lần cuối.

> - Nếu sinh viên chọn "No", quy trình kết thúc và quay lại màn hình chi tiết hoạt động.

> - Nếu sinh viên chọn "Yes", hệ thống sẽ xử lý và ghi nhận đăng ký.

7. **Hoàn thành**: Hệ thống hiển thị thông báo "Đăng ký thành công".

## User Flow 2: Organizer Creates an Activity (Ban tổ chức Tạo Hoạt động mới)

### **Mục tiêu**: Ban tổ chức (BTC) đăng tải một hoạt động mới lên hệ thống để bắt đầu tuyển tình nguyện viên.

### **Đối tượng**: Ban tổ chức.

<p align="center">

<img width="931" height="400" alt="Userflow-User flow 1 drawio" src="https://github.com/user-attachments/assets/30ed278b-b69e-4180-b334-ce5db97632de" />

</p>

### **Các bước thực hiện:**

1. **Đăng nhập**: Người dùng đăng nhập bằng tài khoản của Ban tổ chức.

2. **Vào Dashboard**: Hệ thống điều hướng đến màn hình Dashboard quản lý.

3. **Xem danh sách hoạt động**: BTC chọn mục xem danh sách các hoạt động đã và đang quản lý.

4. **Tạo hoạt động mới**: BTC nhấn vào nút "Tạo hoạt động mới".

5. **Nhập thông tin**: Điền đầy đủ thông tin cho hoạt động mới vào biểu mẫu.

6. **Xác nhận**: BTC nhấn nút "Xác nhận tạo hoạt động".

> Nếu có lỗi hoặc BTC chọn "No" ở bước xác nhận cuối, quy trình sẽ quay lại màn hình danh sách hoạt động.

> Nếu chọn "Yes", hệ thống sẽ xử lý và lưu hoạt động.

7. **Hoàn thành**: Hệ thống hiển thị thông báo "Tạo hoạt động mới thành công" và hoạt động mới sẽ xuất hiện trong danh sách.

## User Flow 3: QR Code check-in and check-out (Điểm danh bằng mã QR) 

### Mục tiêu: Ghi nhận sự tham gia của sinh viên tại sự kiện một cách chính xác và nhanh chóng thông qua mã QR.

### Đối tượng: Sinh viên và Ban tổ chức.

### Các bước thực hiện:

* **Phía Sinh viên (Student's Actions):**

<p align="center">

<img width="931" height="400" alt="Userflow-User flow 3 - Student drawio" src="https://github.com/user-attachments/assets/67d6b8b2-786c-4a11-8c0f-f4668a0cc7c5" />

</p>

1. **Đăng nhập**: Sinh viên đăng nhập vào ứng dụng.

2. **Truy cập hoạt động**: Sinh viên vào mục "Hoạt động đang tham gia" và chọn hoạt động đang diễn ra.

3. **Mở mã QR**: Sinh viên nhấn vào nút "Điểm danh" hoặc "Mã QR của tôi" để hiển thị mã QR cá nhân của mình trên màn hình.

* **Phía Ban tổ chức (Organizer's Actions):**

<p align="center">

<img width="931" height="400" alt="Userflow-User flow 3 - Organizer drawio" src="https://github.com/user-attachments/assets/72b28d62-78d0-4d15-b4a6-61371d7be435" />

</p>

1. **Đăng nhập**: BTC đăng nhập vào ứng dụng.

2. **Truy cập hoạt động**: BTC vào Dashboard và chọn hoạt động đang cần điểm danh.

3. **Mở máy quét**: BTC nhấn vào chức năng "Điểm danh" để kích hoạt camera quét mã QR.

4. **Quét mã**: BTC hướng camera của thiết bị về phía mã QR trên điện thoại của sinh viên.

5. **Xác thực**: Hệ thống tự động kiểm tra xem mã QR của sinh viên có hợp lệ và đã đăng ký tham gia hoạt động này hay không.

> Nếu không hợp lệ, hệ thống báo lỗi "Bạn không thuộc hoạt động này".

> Nếu hợp lệ, hệ thống xử lý và ghi nhận điểm danh.

6. **Hoàn thành**: Hệ thống hiển thị thông báo "Điểm danh thành công" trên màn hình của BTC.