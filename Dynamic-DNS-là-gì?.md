##  Dynamic DNS là gì?
+ Dynamic DNS là phương thức ánh xạ tên miền tới địa chỉ IP có tần xuất thay đổi cao (do không phải mọi máy tính đều sử dụng địa chỉ IP tĩnh).

## sử dụng Dynamic DNS làm gì?
* dùng để ánh xạ địa chỉ IP modem mạng đến tên miền mỗi khi có sự thay đổi IP của hệ thống. 1 ví dụ thực tiễn là 1 máy client đang ở mạng lan đang mở port cho bên ngoài truy cập vào dự vào địa chỉ ip của nhà mạng cung cấp, thế nhưng mà sau một khoảng thời gian địa chỉ ip đó sẽ thay đổi ví vậy chúng ta cẩn 1 dịch vụ để ánh xạ ip đó mỗi khi nó thay đổi. flow : public ip --> update lên dịch vụ ddns được đăng ký **thông qua phần mềm trung gian của dịch vụ** sau đó chúng ta truy cập đến domain của dịch dụ ddns mà không cần quan tâm đến public ip của máy cần share mà vẫn truy cập đến tài nguyên của máy cần share.

## Cách thức hoạt động của DDNS
* Theo đó, DDNS tạo ra 1 chương trình đặc biệt chạy trên máy tính của người dùng gọi là Dynamic DNS Client. Chương trình này có nhiệm vụ theo dõi, kiểm tra sự thay đổi của địa chỉ IP tại host. Khi có thay đổi xảy ra, Dynamic DNS Client sẽ thông báo cho hệ thống DNS. Đồng thời cập nhật thông tin mới vào cơ sở dữ liệu trước đó. Dù máy chủ có thường xuyên thay đổi địa chỉ IP thì hệ thống DNS vẫn tìm được và trỏ địa chỉ tên miền về đúng địa chỉ IP mới một cách chính xác.

![](https://github.com/trantronghien/linux-learn/blob/master/network/dyndns.png)
## Một số dịch vụ Dynamic DNS miễn phí 
* Securepoint DynDNS.
* Dynu.
* DynDNS Service.
* Afraid.org.
* DuckDNS.
* No-IP.