&emsp;&emsp;Nebula的通信通道有SocketChannel（支持SSL）和RedisChannel两种，其中SocketChannel为Nebula的主要通信通道，支持proto、http、websocket等多种编解码器，并且可以通过增加编解码的方式快速支持更多通信协议。
![nebula channel](images/nebula_channel.png)
Nebula作为服务端时SSL只支持TLS1.1、TLS1.2
