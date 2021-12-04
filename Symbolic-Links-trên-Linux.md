# Symbolic Links là gì?
+ là sự liên kết tượng trưng **(tham chiếu) từ file hoặc thư mục này đến file hoặc thư mục khác** dưới dạng đường dẫn tương đối hoặc tuyệt đối. Nó cũng hay được gọi tắt là Symlink hay softlink. Hoặc có thể hiểu đơn giản là đường dẫn trỏ đến vị trí của file nào đó trong hệ thống máy tính.
### Có 2 loại:
+ Hard links: Bạn có thể hiểu hard link là một cái tên mới bổ sung cho một file nào đó. Bạn có thể tạo một hoặc nhiều hard link cho một file, và **không thể tạo cho các file nằm trên các phân vùng khác nhau**.
+ Soft links: Nó giống như là shortcut trên Windows. Với cách này thì bạn có thể liên kết đến các file nằm **nhiều phân vùng khác nhau**.
### Tạo Symbolic Links
+ `ln -s [Specific file/directory] [symlink name]` 
  + nếu không có `-s` thì mặc định sẽ là Hard links
+ ví dụ: `ln -s /user/local/downloads/logo ~/devisers`

+ **Tham số:**
```
Command Switch	               Mô tả
–backup[=CONTROL]	backup từng file gốc
-d, -F, –directory	superuser được cho phép hard link
-f, –force	        file đích bị xóa
-I, –interactive	thông báo trước khi xóa file đích
-L, –logical	        chọn file gốc là symbolic links
-n, –non-dereference	symbolic links tới thư mục được xem như là files
-P, –physical	        tạo hard links trực tiếp tới symbolic links
-r, –relative	        tạo symbolic links tương đối tới link location
-s, –symbol	        tạo symbolic links thay vì hard links
-S, –suffix=SUFFIX	ghi đè lên backup suffix thông thường
-v, –verbose	        in ra tên của từng linked file
```
### đổi hoặc xóa Symbolic Link
+ Lệnh  `unlink [symlink to remove]`  or  `rm [symlink name]`
+ ví dụ: `rm simpleText` or `unlink etc/nginx/html/`