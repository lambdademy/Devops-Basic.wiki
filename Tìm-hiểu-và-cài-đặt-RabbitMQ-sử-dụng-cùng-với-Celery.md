Xin chào tất cả mọi người. Hôm nay mình sẽ tìm hiểu về Rabbitmq là gì và cách cài đặt để sử dụng chung với celery

# Khái niệm cơ bản

Để cho dể hình dung về thằng RabbitMQ và Celery là gì. Chúng ta hãy đi sơ qua về khái niệm của nó
Sau một hồi lượm lặc trên mạng, mình tìm được một sơ đồ khá dể hiểu về 2 bọn này.

![cơ chế hoạt động của rabbitmq và celery](https://i.imgur.com/1LQi50j.png)

Từ hình ảnh ta dể dàng phân chia ra 2 block: **Comsumer(Celery worker)** và **Broker(RabbitMQ)**. 
## 1. Broker (RabbitMQ)
   - Broker ở đây là viết tắc của cụm từ **"message broker"**, và RabbitMQ là một **"message broker"** như vậy. Nó là một phần mềm trung gian quản lý hàng đợi của **message**, có nơi còn gọi là "trình quản lý **message**". 
   - **Message**: ở đây có thể chứa nhiều kiểu thông tin. Ví dụ như thông tin về một process/task để khởi động một ứng dụng nào đó (nằm trên một server khác), hoặc có thể là một message chứa text đơn giản.
   - Cấu trúc của message broker chỉ gồm hai phần  **exchange** và **queue**. Như hình ở trên thì các **queue 1, queue 2, queue 3** là các hàng đợi chứa các message mà nó đã xử lý phân bố thông qua **exchange**
  
   ==> Ta có thể xem thằng RabbitMQ gần như là một cái bưu điện, trong đó khi **Producer** gửi thông điệp đến thằng RabbitMQ này thì nó sẽ dựa vào các điều kiện mà phân bố các messages từ **Producer** thành các **queue ** và sẽ gửi đến các nơi nhận cần thiết ( trên hình gửi đến Consumer là các worker của celery ).
## 2. Celery



