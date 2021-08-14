# WebRTC:
+ là Web Real-Time Communication là một web API được phát triển hỗ trợ trình duyệt (browser) giao tiếp với nhau thông qua **VideoCall, VoiceCall** hay transfer data "Peer-to-Peer" (P2P) mà không cần browser phải cài thêm plugins hay phần mềm hỗ trợ.
### Các kỹ thuật liên quan cần nắm:
+ NAT
+ STUN (Simple Traversal Of UDP Through NAT)
+ TURN (Traversal Using NAT Relay)
+ ICE (Interactive Communication Establishment)
# WebSocket (WS)
+ là một kỹ thuật Reverse Ajax. WebSockets cho phép các kênh giao tiếp song song hai chiều và hiện đã được hỗ trợ trong nhiều trình duyệt (Firefox, Google Chrome và Safari).
+ **ý tưởng hoạt động:** gửi handshake request đến server bước này giống như http connection bình thường nếu thành công server gửi về response thay vì đóng socket connection đó như http connection thì nó vẫn giữ connection đó để trao đổi thông tin giữa client và server.
+ thích hợp cho việc trao đổi dữ liệu liên tục giữ client và server dạng brinary và text
# MQTT
+ (Message Queuing Telemetry Transport) là giao thức truyền message theo mô hình publish/subscribe dựa trên một Broker
+ thích hợp gửi những gói tin rất nhỏ đơn giản
+ [demo](https://github.com/trantronghien/MQTT-Android-Client)
# HTTP Connection
+ qua giao thức http
# MQTT over Websocket
+ **ý tưởng hoạt động:** dữ liệu được gửi là của giao thức MQTT nhưng handle gửi nhận là websocket 
## HTTP Regular
+ client request và server response
## HTTP polling
+ **ý tưởng hoạt động:** giống HTTP Regular nhưng Client sẽ gửi request sau một **thời gian nhất định** bất kể có bị **từ chối hoặc faield**
+ ![](https://images.viblo.asia/full/19e87b1b-bd13-42cc-9e08-0a30c130a8a0.png)
## HTTP long-polling
+ **ý tưởng hoạt động:**
```
Bước 1: Send request - anh hỏi em cho anh "ấy" cái được không?
Bước 2: Server event - em mở một luồng suy nghĩ (idle event - khoảng chờ), chờ sự hiện phản hồi từ một client khác (ba má). Vấn đề là anh (client) không thể chờ em cả đời -> Next step.
Bước 3: Nếu hết thời gian chờ, ba má chưa có câu trả lời thì em (server) vẫn phản hồi cho anh kết quả là "đéo".
Bước 4: Send request again - sau khi nhận được câu trả lời (dù là yes hay no) thì anh (client) vẫn tiếp tục gửi lại request)
```
## Server-Sent Events (SSE)
+ **ý tưởng hoạt động:** giống HTTP polling nhưng khác ở chỗ Client sẽ gửi request một lần thì connection đã vẫn giữ và sau một khoảng thời gian nhất định server gửi dữ liệu cho client liên tục.