<2023.03.10>
# _**1. 실습소개**_

## esp32란?
![다운로드](https://user-images.githubusercontent.com/69431814/230707018-c5e30206-7b4e-4b15-9a19-1830b79348f9.jpg) ![160009839_3936223663109185_7553417845031703161_n](https://user-images.githubusercontent.com/69431814/230707021-6f4978a4-bbbc-4fe7-8632-f1c899e3e37f.jpg)

ESP32는 중국 ESPressif Systems라는 회사에서 ESP8266이 인기를 얻고나서 후속작으로 내놓은 상위 기종으로 WIFI뿐만 아니라 Bluetooth 4.2도 기본으로 지원하고 처리속도도 빨라 졌다. 무엇 보다도 ESP8266에서 부족했던 범용 입출력 핀이 대폭 늘어 나서 활용범위가 커진 것이 장점이다. 또 전력소비가 적고 내구도도 높다.

## esp32 개발환경
**아두이노 통합개발환경, Arduino IDE를 사용한다.**

(https://www.arduino.cc/) 사이트 방문

상단의 software 들어가기







# _**2. 실습코드**_
![화면 캡처 2023-03-10 160221](https://user-images.githubusercontent.com/69431814/224246358-8b679910-27ab-4217-a32b-fb5ccb526564.png)


File >> Exemples >> 01.Basics >> Blink 선택.

# _**3. 발생한 에러**_

**1) ESP32보드와 컴퓨터가 연결되지 않음**
 >>해결방법 1 : CP2102 포트 드라이브 설치 후 재연결.
 >>해결방법 2 : 보드가 ESP32S2 Dev Module로 잘못 지정됨 -> ESP32 Dev Module로 재설정.

**2) exit status 1 오류발생**
![화면 캡처 2023-03-10 161543](https://user-images.githubusercontent.com/69431814/224248911-4379a751-7257-45ac-8652-a6b9e8666589.png)
 
 >>해결방법 : int LED_BUILTIN = 2; 코드 추가

# _**4. 실행모습**_
https://user-images.githubusercontent.com/69431814/224248376-9c0cd4d4-92e9-4bb7-bb5b-7c7c484f35e7.mp4

