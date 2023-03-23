<2023.03.10>

# _**1. 실습코드**_
![화면 캡처 2023-03-10 160221](https://user-images.githubusercontent.com/69431814/224246358-8b679910-27ab-4217-a32b-fb5ccb526564.png)


File >> Exemples >> 01.Basics >> Blink 선택.

# _**2. 발생한 에러**_

**1) ESP32보드와 컴퓨터가 연결되지 않음**
 >>해결방법 1 : CP2102 포트 드라이브 설치 후 재연결.
 >>해결방법 2 : 보드가 ESP32S2 Dev Module로 잘못 지정됨 -> ESP32 Dev Module로 재설정.

**2) exit status 1 오류발생**
![화면 캡처 2023-03-10 161543](https://user-images.githubusercontent.com/69431814/224248911-4379a751-7257-45ac-8652-a6b9e8666589.png)
 
 >>해결방법 : int LED_BUILTIN = 2; 코드 추가

# _**3. 실행모습**_
https://user-images.githubusercontent.com/69431814/224248376-9c0cd4d4-92e9-4bb7-bb5b-7c7c484f35e7.mp4

