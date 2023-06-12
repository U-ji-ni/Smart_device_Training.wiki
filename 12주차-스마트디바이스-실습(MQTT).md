<2023.05.26>
   
# _**1. 실습소개**_ <br><br>
## TCP와 UDP<br>
![image](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/4db41218-1200-4889-a023-901f452a10ab)<br>
* _**TCP (Transmission Control Protocol) : 연결 지향적 프로토콜**_ <br>
패킷 손실, 순서 변경, 중복 등의 문제를 감지하고 복구하기 위해 확인 응답, 재전송, 흐름 제어, 혼잡 제어 등의 메커니즘을 제공.<br>
데이터의 순서를 보존하여 수신측에 동일한 순서로 전달<br>
네트워크의 혼잡 상태를 감지하고 전송 속도를 조절하여 네트워크 혼잡 방지<br>
암호화와 데이터 무결성을 보장하는 기능을 제공하지 않으므로, 별도의 보안 계층을 구성해야함<br>
**웹 브라우징, 파일 전송, 이메일 등과 같은 신뢰성과 순차성이 중요한 응용 프로그램에 주로 사용** <br><br>

* _**UDP (User Datagram Protocol) : 비연결 지향적 프로토콜**_ <br>
데이터 전송의 신뢰성을 보장하지 않고, 패킷 손실이나 순서 변경 등의 문제를 해결하지 않음<br>
각각의 UDP 패킷은 독립적으로 처리되며, 순서가 보장되지 않음<br>
TCP에 비해 오버헤드가 적으므로 빠른 데이터 전송이 요구되는 실시간 스트리밍, DNS 조회 등에 주로 사용됨<br>
**혼잡 제어 및 흐름 제어 기능이 없으며 추가 오버헤드가 없기 때문에 작은 크기의 패킷 전송에 적합** <br>
![다운로드](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/2658f29e-9ed2-44ce-98fb-0c8c25a695b7)<br>
<br>


***


## MQTT<br>
![gj](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/c03f1519-018d-409f-b285-d6c49e264778)<br>
MQTT는 머신 대 머신 통신에 사용되는 표준 기반 메시징 프로토콜 또는 규칙 세트로 TCP/IP 프로토콜 위에서 동작하는 통신 방식이다. 발행-구독 기반의 메시지 송수신 프로토콜로 최소한의 전력과 패킷으로 통신하는 특징을 가지고 있으며 스마트 센서, 웨어러블 및 기타 사물 인터넷(IoT) 디바이스와 같이 일반적으로 리소스 제약이 있는 네트워크를 통해 제한된 대역폭으로 데이터를 전송하고 수신하는 디바이스에게 유용하게 사용된다. MQTT는 이밖에도 디바이스에서 클라우드로, 클라우드에서 디바이스로의 메시징을 지원하고 IoT 에서 구현이 쉽고 데이터를 효율적으로 전달할 수 있는 장점이 있다.<br>
<br>
MQTT 통신방식의 장점은 아래와 같다.<br>
<br>
> 가볍고 효율적임 : MQTT 를 IoT 디바이스에 구현할 때는 최소한의 리소스를 사용하며, MQTT 메시지 헤더도 작기 때문에 네트워크 대역폭을 최적화할 수 있다.<br>

> 확장성 : MQTT 는 많은 수의 IoT 디바이스와의 통신을 지원하기 위한 기본적인 기능을 갖추고 있다.<br>

> 신뢰성 : MQTT에는 IoT 디바이스에서 클라우드에 다시 연결하는 데 소요되는 시간을 줄여주는 기능이 기본적으로 탑재되어 있습니다. 또한 최대 1회(0), 최소 1회(1) 및 정확히 1회(2)라는 3가지 서비스 품질 수준을 정의하여 IoT 사용 사례에 필요한 신뢰성을 보장한다.<br>

> 보안 : 개발자는 MQTT를 사용하면 메시지를 손쉽게 암호화하고 OAuth, TLS1.3, 고객 관리형 인증서 및 기타 최신 인증 프로토콜을 사용하여 디바이스와 사용자를 인증할 수 있다.<br>

***


# _**2. 실습**_ <br>
## 실습코드<br><br>
![캡처](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/f2695d52-5712-481d-8ac3-96abc6e6b545)<br>
1. 아래 링크에 접속하여 체크박스 확인<br>
> https://www.hivemq.com/demos/websocket-client/  <br>
<br>

![g](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/ab1ac9f9-f997-4b14-b961-15d957c394cf)<br>
2. Arduino IDE에서 ESPMQTT 라이브러리 설치<br>
<br>

<img src = "(https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/bb783a76-0beb-499b-9118-7ec3ca8e9ccc.jpg" width="600" height="450">
<img src = "(https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/5dc1fd49-574f-4e03-aba8-aa1bb0eb6ae8.jpg" width="600" height="450"><br>
3. 실습코드 작성<br>
<br>

![ff](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/fe11c785-4f7a-4896-9ef8-15d80d222510)<br>
4. 업로딩 후, 시리얼 모니터로 결과 확인<br>
> 115200baud로 설정되어있는지 확인.<br>
<Br>


***


## 노드연결과 설정<br>


<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/0c2f3d30-a61a-4475-aa3b-514b244bf7da.jpg" width="600" height="450"><br>
1. 사진과 같이 노드 연결<br>
> network에서 http in, funtion에서 funtion, dashborad에서 text, common에서 debug<br>
<br>

<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/683c8255-8640-49ed-8e21-3911746d5633.jpg" width="320" height="240">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/83ce7cfd-6ad9-40f8-b46b-8b0aac5b2791.jpg" width="320" height="240">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/fccf43c7-ce12-4339-9b72-007024a51738.jpg" width="320" height="240"><br>
2. 노드 설정 변경<br>

> http in의 통신방식을 GET으로 설정, 접속할 주소에 update-sensor를 입력 <br>
> Funtion은 입력하는 온도의 text값을 가져올 수 있도록 "msg.payload = msg.payload.temperature;" 입력 <br>
> text는 Label로 출력할 형식 선택, value가 "msg.payload" 설정되어 있는지 확인 <br>
<br>

3. 내보내기를 눌러 완료<br><br>


***


## 실행모습<br>
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/396a6d8d-beba-495c-b43a-888ce27d011c.jpg" width="480" height="360">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/29a32134-e166-4c53-b774-38dc5239d755.jpg" width="480" height="360"><br>
1. cmd로 ipconfig를 통해 자신의 네트워크 ip를 확인.<br>

> {자신의ip}:1880/{http in}?{text}={text에 들어갈 임의의 temperature 실수 값} 형식으로 작성하여 새탭에서 Node-Red에 연결<br>
> 내가 작성한 링크 : _**192.168.0.109:1880/update-sensor?temperature=12.34**_ <br>
<br>

<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/cbea21e9-34c8-4336-82cc-cf865ebb2c1c.jpg" width="480" height="360">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/d64716e6-4039-4d34-8e3a-d30f2895c2c6.jpg" width="480" height="360"><br>
2. 디버그 창과 대시보드에서 실습결과를 확인<br>
<br>


***


# _**3. 실습 후 느낀점**_ <br>
새탭에서 링크를 넣어도 디버그에 unfined라고 떠서 어떻게 해결해야할지 고민이였는데, 링크형식을 바꿔서 연결하니 해결되었다. 이번 실습을 통해 서버 통신에 대한 경험을 쌓은거 같아 좋다.