# Server

## 서버종류
* Select Server

## 기능 
   * [소켓 라이브러리](#chapter-1)
   * [파일 삭제 큐와 쓰레드](#chapter-2)
   * [파일 저장, URL 전송](#chapter-3)
## 
### 소켓 라이브러리 <a id="chapter-1"></a>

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

 
### 파일 삭제 큐와 쓰레드 <a id="chapter-2"></a>
* ThreadQueue
   * 큐에 삭제 할 파일이 들어오면 삭제가 될 때 까지 무한 루프를 돈다.
   * 큐에 더 이상 데이터가 없으면 SuspendThread를 이용해 쓰레드를 정지시킨다.
   
   ( _단, 파일 전송이 중단되거나 일정 기간이 지나는 경우에 사용한다._ )

 
### 파일 저장, URL 전송 <a id="chapter-3"></a>
   * 서버와 클라이언트간에 연결이 되면 바로 파일을 저장한다.
   * 파일 저장이 완료되면 URL 주소를 클라이언트로 전송한다.
## 
# 목록

* [Home](https://github.com/cheese7559/Cheese/wiki/Home)

* [Client](https://github.com/cheese7559/Cheese/wiki/Client)

* [MIT License](https://github.com/cheese7559/Cheese/wiki/MITLicense)

* [Apache 2.0 License](https://github.com/cheese7559/Cheese/wiki/Apache2.0License)