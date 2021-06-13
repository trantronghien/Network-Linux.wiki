# Port Forwarding? 
+ là quá trình chuyển tiếp (chuyển đổi) một port cụ thể từ mạng này đến mạng khác, cho phép người dùng bên ngoài có thể truy cập vào mạng bên trong bằng cách sử dụng port đó từ bên ngoài thông qua bộ định tuyến (đã mở NAT -Network Address Translation).
ví dụ: request của address 192.168.1.5 truy cập đến 225.213.7.32 với cổng là 80 nhưng khi đến route của 225.213.7.32 thì cổng 80 được chuyển qua cổng khác là 8080 chẳng hạn.

### Port
![](https://github.com/trantronghien/linux-learn/blob/master/network/port.png)

### Trường hợp 1  các thiết bị bên ngoài (outside) hệ thống yêu cầu kết nối
![](https://github.com/trantronghien/linux-learn/blob/master/network/port-forwarding-inside-network.png)
![](https://github.com/trantronghien/linux-learn/blob/master/network/port-forwarding-inside-network.png?raw=true)
+ Trong trường hợp này bạn có thể cấu hình Router để chuyển tiếp cổng. Điều này đồng nghĩa với việc phụ thuộc vào số cổng (Port) yêu cầu được gửi qua, Router có thể chuyển qua các địa chỉ IP khác.

![](https://github.com/trantronghien/linux-learn/blob/master/network/port-forwarding-outside-network-1.png)

### Trường hợp 2  các thiết bị bên ngoài (outside) kết nối với các cổng khác nhau ứng với mỗi ip và cùng chung một cổng bên trong (inside)
![](https://github.com/trantronghien/linux-learn/blob/master/network/port-forwarding-outside-network-one-port.png)
+ Khi bạn truy cập Home Network thông qua chuẩn giao tiếp cổng 80, bạn có thể nói với Router để gửi qua địa chỉ 192.168.1.150. Server Web sẽ nghe tạo cổng 80 và hồi đáp lại bạn. Tuy nhiên bạn có thể nói với Router khi bạn truy cập thông qua cổng 10.000 rằng nó phải truy cập một máy tính khác, địa chỉ 192.168.1.250 và cổng 80.
