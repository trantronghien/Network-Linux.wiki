## User
### Thêm user
 + `useradd <tên_user>` ví dụ: `useradd dev_user`
### Đổi password user
 + `passwd <pass_new>` ví dụ: `passwd @@123456`
### Xóa user
 + `userdel <tên_user_can_xóa>` ví dụ: `userdel dev_user`

### Một số lỗi có trong quá trình login:
 + khi mới tạo user thông qua ssh vì user chưa tạo được private key và public key ta có thể `Enable SSH Password Authentication`(login bằng password), để làm được như vậy ta cần chỉnh giá trị `PasswordAuthentication yes` trong file config `/etc/ssh/sshd_config` và sau đó restart `sudo service ssh restart`