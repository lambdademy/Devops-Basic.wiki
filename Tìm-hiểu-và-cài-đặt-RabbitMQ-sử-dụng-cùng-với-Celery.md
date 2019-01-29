Xin chào tất cả mọi người. Hôm nay mình sẽ tìm hiểu về Rabbitmq là gì và cách cài đặt để sử dụng chung với celery

**Khái niệm cơ bản**# 

Để cho dể hình dung về thằng RabbitMQ và Celery là gì. Chúng ta hãy đi sơ qua về khái niệm của nó
Sau một hồi lượm lặc trên mạng, mình tìm được một sơ đồ khá dể hiểu về 2 bọn này.

![cơ chế hoạt động của rabbitmq và celery](https://i.imgur.com/1LQi50j.png)

Từ hình ảnh ta dể dàng phân chia ra 2 block: Comsumer(Celery worker) và Broker(RabbitMQ). 
1. Broker (RabbitMQ)
   - Broker ở đây là viết tắc của cụm từ **"message broker"**, và RabbitMQ là một **"message broker"** như vậy. Nó là một phần mềm trung gian quản lý hàng đợi của **message**, có nơi còn gọi là "trình quản lý **message**". 
   - **Message**: ở đây có thể chứa nhiều kiểu thông tin. Ví dụ như thông tin về một process/task để khởi động một ứng dụng nào đó (nằm trên một server khác), hoặc có thể là một message chứa text đơn giản.
