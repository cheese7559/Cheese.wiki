# Server

## 서버종류 : Select Server

## 기능 : 소켓 라이브러리, 파일 삭제 큐와 쓰레드, 파일 저장, URL 전송
### 소켓 라이브러리

* creat_server_socket
   * 서버 정보를 초기화하고 소켓을 할당한다.
   `socket_t servfd = creat_server_socket("192.168.3.212", 40001);`

* creat_client_socket
   * 클라이언트 정보를 초기화하고 소켓을 할당한다.
   `socket_t clntfd = creat_client_socket("192.168.3.212", 40001);`

* close_server_socket
   * 서버 소켓을 종료시킨다.
   `close_server_socket(clntfd);`

* close_client_socket
   * 클라이언트 소켓을 종료시킨다.
   `close_client_socket(clntfd);`


# 목록

* [Home](https://github.com/cheese7559/Cheese/wiki/Home)

* [Client](https://github.com/cheese7559/Cheese/wiki/Client)

* [MIT License](https://github.com/cheese7559/Cheese/wiki/MITLicense)

* [Apache 2.0 License](https://github.com/cheese7559/Cheese/wiki/Apache2.0License)