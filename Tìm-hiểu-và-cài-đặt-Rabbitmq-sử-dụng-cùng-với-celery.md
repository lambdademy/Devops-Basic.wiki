Xin chào tất cả mọi người. Hôm nay mình sẽ tìm hiểu về Rabbitmq là gì và cách cài đặt để sử dụng chung với celery

**# Khái niệm cơ bản **

Để cho dể hình dung về thằng Rabbitmq và celery là gì. Chúng ta hãy đi sơ qua về khái niệm của nó
Sau một hồi lượm lặc trên mạng, mình tìm được một sơ đồ khá dể hiểu về 2 bọn này.

![cơ chế hoạt động của rabbitmq và celery](https://imgur.com/a/pV5dUQv)

![Cơ chế hoạt động]([Imgur](https://i.imgur.com/1LQi50j.png))

Từ hình ảnh ta dể dàng phân chia ra 2 block: Comsumer(celery worker) và Broker(RabbitMQ). 
1. RabbitMQ
