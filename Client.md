# Client
## 기능
* 메모리 초기화
* 부분 캡처
* 메모리 해제
* 단축키 기능
* 전체 화면 캡처
* 윈도우 캡처

### 메모리 초기화
* ScreenShot 에서 시작하면 그리기 툴 관련 변수를 초기화한다.
* Device Context의 핸들을 가지고 메모리 할당 후 화면에 대한 정보를 가지고 변수들을 초기화한다.
* (New) ScreenShot 에서 DC관련 메모리를 할당하지 않고 단축키를 실행 시 메로리를 할당하고 초기화하도록 변경.

### 부분 캡처
* DialogBox 함수를 이용해서 CaptureProc를 실행하면 자동으로 실행된다.
* (New) 단축키를 누르면 그리기 툴을 이용하여 수정한 후 캡처하도록 변경

### 메모리 해제
* 그리기 툴 관련 변수를 원래 정보로 돌려놓고 해제한다.
* Device Context의 핸들을 가지고 사용한 변수에 할당했던 메모리를 해제한다.

### 단축기 기능 [New]
* Alt + 2, 3, 4 를 누를 시 각각의 기능 실행

### 전체 화면 캡처 [New]
* 단축키를 누를 시 전체화면을 캡처한다.

### 윈도우 캡처 [New]
* 단축키를 누르면 윈도우에 마우스를 가져갈 시 틀에 빨간 라인이 생기고 스페이스 바를 누르면 캡처한다.

# 목록

* [Home](https://github.com/cheese7559/Cheese/wiki/Home)

* [Server](https://github.com/cheese7559/Cheese/wiki/Server)

* [MIT License](https://github.com/cheese7559/Cheese/wiki/MITLicense)

* [Apache 2.0 License](https://github.com/cheese7559/Cheese/wiki/Apache2.0License)