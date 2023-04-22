<2023.04.14>
   
# _**1. 실습**_ <br>
## 회로연결
![회로도](https://user-images.githubusercontent.com/69431814/233764044-4c860351-e07a-4e4b-a80f-b6ff2e77e085.JPG)<br>
>  **사진과 같이 회로연결** <br><br>
<img src = "https://user-images.githubusercontent.com/69431814/233764053-d6e8056a-dbfc-400e-913a-d47e806035e3.jpg" width="480" height="360"><br>
실제 회로연결 사진 <br><br>


***
## 실습코드와 실행<br>

![실습코드](https://user-images.githubusercontent.com/69431814/233764072-ad22efcc-c346-4f57-a8c3-438f699d388e.JPG)<br><br>
>  **#include "BluetoothSerial.h" : _Bluetooth사용을 위해 라이브러리 추가_**<br>
>  **BluetoothSerial SerialBT; : _클래스 객체 SerialBT 선언_**<br>
>  <br>
>  <br>
>  **SerialBT.begin("ESP32_Yujin"); : _블루투스 디바이스 이름설정_**<br>
>  **Serial.println("The device started, now you can pair it with bluetooth!"); : _연결되면 시리얼 모니터에 출력된다._**<br>

>>  **좌상단의 "Upload"(→) 클릭 후, "connecting..." 이 뜰 때 보드의 BOOT버튼 누르기** <br>
<br>

***

## Bluetooth연결
<img src = "https://user-images.githubusercontent.com/69431814/233764309-c09f4be5-8061-4239-8709-0eb14512ef02.jpg" width="480" height="360"> <br>
>  **휴대폰에 "Bluetooth Terminal" 설치**<br>
>> 안드로이드 휴대폰 사용<br>
<br>

<img src = "https://user-images.githubusercontent.com/69431814/233764401-01955453-9417-40c1-8b1e-5ce4d8fcddcd.jpg" width="480" height="360"><br>
>  **휴대폰 Bluetooth에서 ESP32등록**<br>
<br>
<br>

<img src = "https://user-images.githubusercontent.com/69431814/233764479-daaf0864-041e-41ab-9092-61ac863a9639.jpg" width="480" height="360">
<img src = "https://user-images.githubusercontent.com/69431814/233764529-5af79dc0-1754-48e6-9c0d-56b182669e0e.jpg" width="480" height="360"><br>

> **상단 메뉴 >> **Devices** >> ESP32 연결** <br>
> <br>
> > ESP32를 연결하면 화면에 연결되었다는 문장이 뜬다.<br> 
> > o를 입력하면 LED가 켜지고 x를 입력하면 LED가 꺼지는 모습을 볼 수 있다.<br>


***

## 실행모습
![실습모습](https://user-images.githubusercontent.com/69431814/233765213-98abc4b7-43c8-4697-8103-70d47523dee0.gif)

# _**1. 실습 후 느낀점**_ <br>
ESP32에 블루투스 기능이 내장되어있어, 라이브러리 설치나 다른 기기연결 없이 블루투스 사용이 가능하다는 점이 정말 간편해서 좋았다. 또 Arduion IDE예제에 블루투스 예제가 있어 참고하면서 하니 블루투스 연결 실습을 어렵지 않게 끝낼 수 있었다. 또 다른 기능을 더 추가해보고 싶다
