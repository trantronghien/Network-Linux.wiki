# SSH
+ là Secure Shell, là một giao thức điều khiển từ xa cho phép người dùng kiểm soát và chỉnh sửa server từ xa qua Internet.

### Cài đặt ssh ubuntu
1. Cài đặt openssh-server
   + `sudo apt-get install openssh-server`
2. Chỉnh sửa file config etc/ssh/sshd_config  `sudo gedit etc/ssh/sshd_config`
   + example chỉnh 1 số thông số cơ bản
```
- Port 22
- LoginGraceTime 2m
- MaxAuthTries 6
- MaxSessions 10
```
3. enable ssh  `sudo systemctl enable ssh`
4. Restart ssh `sudo service ssh restart`
5. connect ssh `ssh username:ip_addresss`
# SCP (secure copy )
+ là tập lệnh copy file hoặc thư mục từ máy local -> server(remote) hoặc từ máy remote -> máy remote
+ phần mềm có UI cho windows [winscp](https://winscp.net/eng/download.php)
### Cú pháp cơ bản như sau:
* `scp [OPTION] [user_src@]src_host:]src_file [user@]desk_host:]des_file`
+ Trong đó:
  * `[user_src@]src_host:]src_file ` là file, thư mục nguồn, ví dụ abcuser@192.168.1.55:/home/file1.txt là file /home/file1.txt tại máy abcuser@192.168.1.55, như dấu :, nếu là tại máy local thì không cần chỉ ra user, host tức bỏ đoạn abcuser@192.168.1.55:
  * `[user@]desk_host:]des_file` đường dẫn file, thư mục đích muốn copy - ý nghĩa tương tự như trên
  * `[OPTIONS]` các thiết lập cho thêm vào nếu muốn, như cho thêm tham số -r để đệ quy copy cả thư mục, các file, thư mục con theo đường dẫn

+ example copy từ một máy linux -> win: ở windows powershell có cài sẵn `scp` 
  + `scp root@192.168.1.99:/home/data/1.txt "C:\data\1.txt"`

# SSHFS là gì? 
+ là một công cụ dùng để mount thư mục của máy remote vào máy local, kể cả khác hệ điều hành nhé
### ví dụ đối với windown:
+ phần mềm cần cài: `WinFsp` và `SSHFS-Win` tại [đây](https://github.com/billziss-gh/sshfs-win)
+ sau đó vào This PC > Map Network Drive nhập `\\sshfs\USER@HOST[\PATH]`

# RDP (Remote Desktop Protocol)
+ Truy cập và điều kiển máy tính khác từ xa qua giao diện đồ họa. Kể cả linux
### cái cài đặt RDP vào ubuntu:
```
1. cài đặt  xrdp
     sudo apt update sudo apt install xrdp
2.  enable xrdp
     sudo systemctl enable --now xrdp
3. allow với port mặc định  3389
     sudo ufw allow from any to any port 3389 proto tcp
4. tìm địa chỉ của máy
     ifconfig
5. log out ra khỏi máy ubuntu nếu remote trên cùng 1 user nếu không sẽ bị màn hình đen khi connect vào
6. ở máy windown mở Remote Desktop
    - computer: nhập ip máy cần remote
    - user/passwr
```


