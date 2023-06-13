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

<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/af9f7f97-4ac4-4915-9500-0820c095d63d.jpg" width="600" height="450">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/926ab132-7268-4732-add4-8b468feeb5f8.jpg" width="600" height="450"><br>
3. 실습코드 작성<br>
<br>

<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/fe11c785-4f7a-4896-9ef8-15d80d222510.jpg" width="480" height="360">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/adfe6b41-23d1-4c1e-a5a2-90913e38621b.jpg" width="480" height="360"><br>
4. 업로딩 후, 시리얼 모니터로 결과 확인<br>

> 115200baud로 설정되어있는지 확인.<br>
<br>
<br>

## MQTT 웹페이지에서 확인하기<br><br>
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/11d75d40-5e41-48e1-a2c2-87220e792fff.jpg" width="480" height="360">
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/f8cbb87f-0016-48cf-9a48-a1c3e713a792.jpg" width="480" height="360"><br>
1. Subscription에서 Add new Topic Subscription 선택<br>

> client.publish("변수이름", temp);/client.publish("변수이름", humid); Topic을 변수이름으로 변경<br>
> QoS는 2로 설정 후 Subscribe 선택<br>


***


## 실행모습 <br><br>
![dfghj](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/05bf07b8-f0e5-4668-90d3-46debe2feb5e)<br>
정상적으로 연결되어 값이 출력되는 모습을 확인


***


# _**3. 실습 후 느낀점**_ <br>
가장 오래 붙들고 있었던 실습이였다. MQTT페이지로 값이 전송이 안되는 문제부터 자꾸 연결이 끊기는 등의 문제가 다수 있었지만, 열심히 찾아봐서 모두 해결하고 실행모습을 출력해서 뿌듯하다..