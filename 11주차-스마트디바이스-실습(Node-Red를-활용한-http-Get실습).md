<2023.05.19>
   
# _**1. 실습소개**_ <br><br>
## Node-Red http 통신 프로토콜<br>
![1_GwB-MdlAdURidqOOs4hi-g](https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/080fa404-8fae-4844-890a-1f521f13e8b1)<br>
GET : 클라이언트가 서버에게 리소스를 요청하기 위해 사용됨. URL에 데이터를 첨부하지 않고 서버로부터 정보를 받아오는 역할<br>
POST : 클라이언트가 서버로 데이터를 전송하기 위해 사용됨. POST 요청은 데이터를 요청 본문에 첨부하여 서버에게 전송함. 주로 폼 데이터나 파일 업로드 등에 사용<br>
PUT : 클라이언트가 서버에게 리소스를 생성 또는 갱신하기 위해 사용됨. PUT 요청은 요청 본문에 데이터를 첨부하여 서버에게 전송, 지정된 리소스를 대체함<br>
DELETE : 클라이언트가 서버에게 특정 리소스를 삭제하도록 요청함.<br><br>

## Node-Red의 "msg.payload"
Node-RED에서 msg.payload는 메시지 객체 중 하나이다. 주로 데이터를 담는 역할을 한다.<br>
Node-RED의 다양한 노드들은 msg.payload를 입력이나 출력으로 사용하여 데이터를 주고받을 수 있습니다.<br><br>


***


# _**2. 실습**_ <br>
## Node-Red 실행<br><br>
<img src = "https://github.com/U-ji-ni/Smart_device_Training/assets/69431814/02a4958f-6671-44fc-9588-7ad910d883a8.jpg" width="600" height="450"><br>
1. cmd를 실행하여 "Node-Red" 입력 후 주소를 복사하여 Node-Red에 진입<br><br>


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