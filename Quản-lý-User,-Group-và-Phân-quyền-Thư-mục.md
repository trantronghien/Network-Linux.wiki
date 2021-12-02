# User
### Thêm user
 + `useradd [option] <tên_user>` ví dụ: `useradd dev_user`
 + **Option**:
   + -c: Thông tin user
   + -d: Thư mục cá nhân
   + -m: Tạo thư mục cá nhân nếu chưa tồn tại
   + -g: nhóm người dùng
+ ex: `useradd -c "Hien Tran - admin" –g group_quan_tri hientran`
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
### Khóa và mở khóa người dùng
+ Khóa: `passwd -l <username>`
+ Mở khóa:  passwd -u <username>
### Sửa thông tin User
+ `usermod [option] <username>` options: tương tự với useradd

### lệnh `su` chuyển đổi user
+ `su <username>` Nếu bạn không chỉ định tên user, thì root được coi là tùy chọn mặc định. Lệnh chuyển sang rool  `su -root hoặc su-, su root hoặc su.`
### Có 2 loại tài khoản
 + Tài khoản hệ thống:  tài khoản được tạo ra khi bạn cài đặt Linux.
 + Tài khoản Thường: Được tạo ra từ tài khoản hệ thống hoặc tài khoản khác có quyền sudo.
# Group
### Thêm group
+ `groupadd <ten_group>`
### Thêm user vào group
+ `usermod a -G <ten_group> <ten_user>`
### Hiện thị group user trong `/etc/group`
+ `cat /etc/group | cut -d: -f1`

### Một số lỗi có trong quá trình login:
 + khi mới tạo user thông qua ssh vì user chưa tạo được private key và public key ta có thể `Enable SSH Password Authentication`(login bằng password), để làm được như vậy ta cần chỉnh giá trị `PasswordAuthentication yes` trong file config `/etc/ssh/sshd_config` và sau đó restart `sudo service ssh restart`

# Phân Quyền user or group
### Liệt kê danh sách thư mục và file theo user và group
+ `ls -la`
```
-rw-r--r-- 12 linuxize users 12.0K Apr  8 20:51 filename.txt
|[-][-][-]-   [------] [---]
| |  |  | |      |       |
| |  |  | |      |       +-----------> 7. Group
| |  |  | |      +-------------------> 6. Owner
| |  |  | +--------------------------> 5. Alternate Access Method
| |  |  +----------------------------> 4. Others Permissions
| |  +-------------------------------> 3. Group Permissions
| +----------------------------------> 2. Owner Permissions
+------------------------------------> 1. File Type
```
> + **Ví dụ và Giải thích**
```
drwxrwxrwx 1 trantronghien group_dev     4096 Mar 10 22:51  iCloudPhotos
d         |         rwx      |         rwx       |       rwx
d: là dir |  quyền của user  |  quyền của group  | quyền của other user
-rwxrwxrwx 1 trantronghien trantronghien      200 Jan 22 20:11  _netrc
-          |         rwx      |         rwx       |       rwx
-: là file |  quyền của user  |  quyền của group  | quyền của other user
* Với quyền hạn 
r – Read
w – Write
x – Execute
- -  No permission
```
## Lệnh phân quyền (Chmod là viết tắt của _change mode_)
+ Mỗi file hay thư mục trên Linux đều được gán bởi 3 loại chủ sở hữu là user, group, other.
![](https://github.com/trantronghien/linux-learn/blob/master/user_group/permissions_linux.png)
### Danh sách các option: 
+ -R: Recursive, áp dụng cho tất cả các file và folder bên trong
+ -f: force, set quyền trong cả trường hợp xảy ra lỗi
+ -v: verbose, hiển thị đối tượng đã xử lý
### Phân quyền file và folder theo mode(Octal mode)

+ **Phân quyền từng _user_ hoặc _group_**
> + `chmod <option> <quyền_cần_set> <tên_thư_muc_hoặc_file>`
> + **ví dụ** `chmod -Rf 755 dir_ketoan` thêm tham số `-Rf` khi muốn apply quyền cho tất cả **thư mục con và file**
> + **ví dụ** `chown -Rf user1:ketoan_group ketoan_dir` cho user1 và group ketoan_group.   `chown -Rf :ketoan_group ketoan_dir`  :ketoan_group để cấp quyền cho toàn group.
+ **Bảng số phân quyền:**
```
No.   Permission Type                    Symbol
0       No Permission                      ---
1       Execute                            --x
2       Write                              -w-
3       Execute + Write                    -wx
4       Read                               r--
5       Read + Execute                     r-x
6       Read + Write                       rw-
7       Read + Write +Execute              rwx
```
### Phân quyền file và folder theo mode(Symbolic mode)
+ Cú pháp: `chmod [OPTIONS] [ugoa…][-+=]perms…[,…] FILE...`
 + **ugoa…**
  > + u: user hoặc owner.
  > + g: tất cả user có trong group.
  > + o: tất cả other users.
  > + a: All users
  > + -: Thu hồi quyền.
  > + +: Cấp quyền.
  > + =: Changes the current permissions to the specified permissions. If no permissions are specified after the = symbol, all permissions from the specified user class are removed.
+ Một số ví dụ sử dụng:
```
Cấp cho các thành viên của nhóm quyền đọc tệp, nhưng không được ghi và thực thi tệp đó
 chmod g=r filename
Xóa quyền thực thi cho tất cả người dùng
 chmod a-x filename
Loại bỏ hoàn toàn quyền ghi cho những user other:
 chmod -R o-w dirname
User(owner) được cấp quyền đọc, ghi, thực thi và cấp quyền đọc cho group user và loại bỏ tất cả quyền của tất cả những user other :
chmod u=rwx,g=r,o= filename
```

### Thay đổi owner, group cho file hoặc folder
+ Để thay đổi user: `sudo chown <username> <filename or foldername>`
+ Để thay đổi group:  `sudo chgrp <groupname> <filename or foldername>`
+ Để thay đổi cả user và group:  `sudo chown <username>:<groupname> <filename or foldername>`
