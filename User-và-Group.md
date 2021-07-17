## User
### Thêm user
 + `useradd <tên_user>` ví dụ: `useradd dev_user`
### Đổi password user
 + `passwd <pass_new>` ví dụ: `passwd @@123456`
### Xóa user
 + `userdel <tên_user_can_xóa>` ví dụ: `userdel dev_user`
### Hiện thị danh sách user trong `/etc/passwd`
+ `less /etc/passwd`
 > 1. Tên tài khoản.
 > 2. Mật khẩu đã được mã hóa (x có nghĩa là mật khẩu được lưu trong file /etc/shadow).
 > 3. Số ID người dùng (UID).
 > 4. Số ID nhóm của người dùng (GID).
 > 5. Tên đầy đủ của người dùng (GECOS).
 > 6. Thư mục chính của người dùng.
 > 7. Shell đăng nhập (mặc định là /bin/bash).

### Hiện thị group user trong `/etc/group`
+ `cat /etc/group | cut -d: -f1`
### Có 2 loại tài khoản
 + Tài khoản hệ thống:  tài khoản được tạo ra khi bạn cài đặt Linux.
 + Tài khoản Thường: Được tạo ra từ tài khoản hệ thống hoặc tài khoản khác có quyền sudo.
### Một số lỗi có trong quá trình login:
 + khi mới tạo user thông qua ssh vì user chưa tạo được private key và public key ta có thể `Enable SSH Password Authentication`(login bằng password), để làm được như vậy ta cần chỉnh giá trị `PasswordAuthentication yes` trong file config `/etc/ssh/sshd_config` và sau đó restart `sudo service ssh restart`

