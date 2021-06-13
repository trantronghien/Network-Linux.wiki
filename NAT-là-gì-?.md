# NAT ip address (Network Address Translation)
+ là một kỹ thuật cho phép chuyển đổi từ một địa chỉ IP này thành một địa chỉ IP khác
![](https://github.com/trantronghien/linux-learn/blob/master/network/nat.png?raw=true)

## Tại sao dùng nat 
 + Tiết kiệm địa chỉ IPv4: Lượng người dùng truy cập internet ngày càng tăng cao
 + Giúp che giấu IP bên trong mạng LAN.
 + NAT có thể chia sẻ kết nối internet cho nhiều máy tính, thiết bị di động khác nhau trong mạng LAN chỉ với một địa chỉ IP public duy nhất.
 + NAT giúp nhà quản trị mạng lọc được các gói tin đến và xét duyệt quyền truy cập của IP public đến 1 port bất kỳ.

## Các loại NAT hiện nay
### Static NAT
+ Phương thức này cho phép **một** địa chỉ IP Private được kết nối với **một** địa chỉ IP Public. Thông thường Static NAT được sử dụng trong trường hợp thiết bị mạng có nhu cầu truy cập bên ngoài mạng.
![](https://github.com/trantronghien/linux-learn/blob/master/network/static_nat.png?raw=true)

### Dynamic NAT
+ NAT động cho phép **các** địa chỉ IP Private được map với địa chỉ IP Public nằm trong nhóm. Khi này Dynamic NAT cũng có địa chỉ IP máy tính riêng cho mình. Đó là ip private được router biên dịch và dịch chuyển đến địa chỉ public.
![](https://github.com/trantronghien/linux-learn/blob/master/network/dynamic_nat.png)

### NAT Overload
+ là **một dạng của Dynamic NAT**, nó thực hiện ánh xạ nhiều địa chỉ IP thành một địa chỉ (many - to - one) và **sử dụng các địa chỉ số cổng khác nhau để phân biệt**. NAT Overload còn có tên gọi là PAT (Port Address Translation).
![](https://github.com/trantronghien/linux-learn/blob/master/network/overload_nat.png)

## Các thuật ngữ liên quan đến NAT
+ Địa chỉ inside local: Đây là địa chỉ IP được đặt cho 1 thiết bị ở mạng nội bộ bên trong. Nó không được cung cấp bởi NIC (Network Information Center).
+ Địa chỉ inside global: Đây là địa chỉ IP đã được đăng ký tại NIC. Địa chỉ inside global thường được dùng để thay thế cho địa chỉ IP inside local.
+ Địa chỉ outside local: Đây là địa chỉ IP của một thiết bị nằm ở mạng bên ngoài. Các thiết bị thuộc mạng bên trong sẽ tìm thấy thiết bị thuộc mạng bên ngoài thông qua địa chỉ IP này. Địa chỉ outside local không nhất thiết phải được đăng ký với NIC. Nó hoàn toàn có thể là một địa chỉ Private.
+ Địa chỉ outside global: Đây là địa chỉ IP được đặt cho một thiết bị nằm ở mạng bên ngoài. Địa chỉ này là một IP hợp lệ trên mạng internet.
