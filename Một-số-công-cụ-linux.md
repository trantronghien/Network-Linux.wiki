# SCP (secure copy )
+ là tập lệnh copy file hoặc thư mục từ máy local -> server(remote) hoặc từ máy remote -> máy remote
### Cú pháp cơ bản như sau:
* `scp [OPTION] [user_src@]src_host:]src_file [user@]desk_host:]des_file`
+ Trong đó:
  * `[user_src@]src_host:]src_file ` là file, thư mục nguồn, ví dụ abcuser@192.168.1.55:/home/file1.txt là file /home/file1.txt tại máy abcuser@192.168.1.55, như dấu :, nếu là tại máy local thì không cần chỉ ra user, host tức bỏ đoạn abcuser@192.168.1.55:
  * `[user@]desk_host:]des_file` đường dẫn file, thư mục đích muốn copy - ý nghĩa tương tự như trên
  * `[OPTIONS]` các thiết lập cho thêm vào nếu muốn, như cho thêm tham số -r để đệ quy copy cả thư mục, các file, thư mục con theo đường dẫn

+ example copy từ một máy linux -> win:
  + `scp root@192.168.1.99:/home/data/1.txt "C:\data\1.txt"`

# SSHFS là gì? 
+ là một công cụ dùng để mount thư mục của máy remote vào máy local, kể cả khác hệ điều hành nhé
### ví dụ đối với windown:
+ phần mềm cần cài: `WinFsp` và `SSHFS-Win` tại [đây](https://github.com/billziss-gh/sshfs-win)
+ sau đó vào This PC > Map Network Drive nhập `\\sshfs\USER@HOST[\PATH]`


