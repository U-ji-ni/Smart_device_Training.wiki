<2023.03.10>

# _**1. 실습소개**_


## esp32란?
![다운로드](https://user-images.githubusercontent.com/69431814/230707018-c5e30206-7b4e-4b15-9a19-1830b79348f9.jpg) ![160009839_3936223663109185_7553417845031703161_n](https://user-images.githubusercontent.com/69431814/230707021-6f4978a4-bbbc-4fe7-8632-f1c899e3e37f.jpg)

ESP32는 중국 ESPressif Systems라는 회사에서 ESP8266이 인기를 얻고나서 후속작으로 내놓은 상위 기종으로 WIFI뿐만 아니라 Bluetooth 4.2도 기본으로 지원하고 처리속도도 빨라 졌다. 무엇 보다도 ESP8266에서 부족했던 범용 입출력 핀이 대폭 늘어 나서 활용범위가 커진 것이 장점이다. 또 전력소비가 적고 내구도도 높다.

***

## ESP32 개발환경
_**아두이노 통합개발환경, Arduino IDE를 사용한다.**_

> **1. (https://www.arduino.cc/) 사이트 방문**

![캡처](https://user-images.githubusercontent.com/69431814/230707126-9bf1a9d4-d7d6-46d5-afc2-174fc505a2c5.JPG)
> **2. 상단의 software 들어가기**

![캡처2](https://user-images.githubusercontent.com/69431814/230707136-439548b3-ed31-4656-acd4-1bec7d39e66c.JPG)
> **3. 옵션에 맞는 버전 Arduino IDE설치**

*  _**설치된 Arduino IDE 열기**_

> **1. 메뉴바의 File >> Preferences 선택**

![3](https://user-images.githubusercontent.com/69431814/230708166-37dbb7b8-09d1-4ed0-9d49-6e89a3bd9a50.JPG)
> **2. Additional boards manager URL에 아래 URL을 붙여넣기**
> > https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json

<img width="590" alt="제목 없음" src="https://user-images.githubusercontent.com/69431814/230708829-cb1bd4c9-167c-41d4-8d36-09aca8f0e478.png">
> **3. 메뉴바의 Tools >> Board >> Boards Manager 선택**

![lkjh](https://user-images.githubusercontent.com/69431814/230709019-7376d91a-cf7d-4e48-9a9f-1896a3d853a2.JPG)
> **4. Boards Manager에 esp32검색 후 설치**

# _**2. 실습**_
## 실습코드와 실행

<img width="436" alt="tree" src="https://user-images.githubusercontent.com/69431814/230709537-bfb7ce9b-f253-4bb6-9d0f-d0bf495a4876.png">
> ** File >> Examples >> 01.Basics >> Blink 선택**

![fdsfds](https://user-images.githubusercontent.com/69431814/230709752-fdae2066-d8e7-4213-8a5b-678d40682530.JPG)


## 문제해결
**1) ESP32보드와 컴퓨터가 연결되지 않음**
* 해결방법 1 : CP2102 포트 드라이브 설치 후 재연결.
* 해결방법 2 : 보드가 ESP32S2 Dev Module로 잘못 지정됨 -> ESP32 Dev Module로 재설정.

**2) exit status 1 오류발생**
![화면 캡처 2023-03-10 161543](https://user-images.githubusercontent.com/69431814/224248911-4379a751-7257-45ac-8652-a6b9e8666589.png)
 
* 해결방법 : int LED_BUILTIN = 2; 코드 추가

## 실행모습
https://user-images.githubusercontent.com/69431814/224248376-9c0cd4d4-92e9-4bb7-bb5b-7c7c484f35e7.mp4

