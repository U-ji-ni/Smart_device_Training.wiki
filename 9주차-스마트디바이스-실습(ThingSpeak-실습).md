<2023.04.28>
   
# _**1. 실습소개**_ <br>
## ThingSpeak
> https://thingspeak.com/<br>
ThingSpeak는 IoT 클라우드 서비스로 MathWorks에서 MATLAB을 기반으로 구축되었다. <br>
IoT 애플리케이션 개발 플랫폼으로, 빠르고 쉽게 IoT 기기에서 수집한 데이터를 수집, 저장, 분석, 시각화할 수 있는 기능을 제공한다. <br>
무료로 사용가능 <br>


# _**2. 실습**_ <br>
## ThingSpeak 셋팅<br>

<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/47670404-5eaf-4045-8f63-d2208cb6640b.jpg" width="480" height="360">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/6fe8047e-86c0-4ffb-bc8c-181c2e84007c.jpg" width="480" height="360"><br>
1. 사이트 링크로 접속 후 가입하기<br>
2. 가입 후 Channels >> New Channel<br><br>

![9주차2](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/1d85fe19-ce77-43ca-b6c4-e535897ee5a2)<br>
3. 실습 환경 입력(Name과 Field1,2 작성)<br><br>

![캡처](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/697705d3-e6e1-4235-ba53-6dc30401520e)<br>
4. 저장 후 생성 된 필드 확인<br><br>


***
## 실습코드와 실행<br>
![9주차5](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/947d1bc2-4975-4c5e-9ebb-17041143dbcd)<br>
1. 아두이노 IDE에서 ThingSpeak.h 라이브러리 설치<br><br>

<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/dbe15be1-7661-476c-a165-a0f3060ba5e3.jpg" width="480" height="360">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/f9a3788d-f00c-458f-b705-d152fe1a72d0.jpg" width="480" height="360"><br>
2. 실습코드 작성<br><br>

> const char* ssid = "[WIFI 이름]";           현재 연결중인 WIFI 이름 <br>
> const char* password = "[WIFI password]";   현재 연결중인 WIFI 비밀번호 <br>
>  <br>
> WiFiClient client;                          ThingSpeak에 접속할 WIFI객체 생성<br>
>  <br>
> unsigned long ch1_ID = 채널ID;              채널ID 입력<br>
> const char* ch1_WriteKey = " ";             Write API Key입력<br><br>

![9주차4](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/d2809ee0-3da2-4eeb-9bd5-d088ce541ad8)<br>
>> 채널ID API Key 확인하는 방법<br><br>

3. upload 후 ThingSpeak에서 결과확인<br>


***


## 실행모습
![dg](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/ea343f9c-b8a6-4a16-a478-cc1d3853b0e4)<br>


# _**3. 실습 후 느낀점**_ <br>
ThingSpeak는 무료로 이용이 가능하여 접근성이 좋았고, 결과값을 시각적으로 깔끔하게 확인할 수 있다는 점이 좋았다. 