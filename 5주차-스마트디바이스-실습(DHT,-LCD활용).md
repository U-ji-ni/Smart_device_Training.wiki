<2023.03.31>
   
# _**1. 실습**_ <br>
## DHT센서를 활용한 온/습도 측정실습
### 회로연결
 
![회로도1](https://user-images.githubusercontent.com/69431814/233588478-e5f10076-c05a-4dc5-a9c0-81551938d98e.JPG)<br>
>  **사진과 같이 회로연결** <br><br>
<img src = "https://user-images.githubusercontent.com/69431814/233595334-006f1604-7c4b-4081-8b9b-553588099f98.jpg" width="480" height="360"><br>
실제 회로연결 사진 <br><br>

***

### 실습코드와 실행
![1](https://user-images.githubusercontent.com/69431814/233596719-8d530b12-c9d5-4395-b5db-66e27169c433.JPG)<br><br>
DHT센서 사용을 위해 DHT라이브러리 설치
>  **Arduino IDE 라이브러리 매니저 >> DHT 검색 >> "DHT sensor library by Adafruit"설치**

 
![실습코드1](https://user-images.githubusercontent.com/69431814/233597951-78223b12-cf74-4768-b498-db4f9e3f21db.JPG)<br><br>

>  **좌상단의 "Upload"(→) 클릭 후, "connecting..." 이 뜰 때 보드의 BOOT버튼 누르기** <br>
<br>

***

### 실행모습
![실습모습1](https://user-images.githubusercontent.com/69431814/233602029-61c4301a-7abe-4b87-867e-4ae2a7e093dd.gif)<br><br><br>

***

## LCD 출력 실습
### 회로연결
![회로도2](https://user-images.githubusercontent.com/69431814/233602869-a84b6720-1acb-4fdc-94c7-32549d6ae733.JPG)
<br>
>  **사진과 같이 회로연결** <br><br>
<img src = "https://user-images.githubusercontent.com/69431814/233603148-8f287cb7-51e7-40cf-833c-3ca9aa36b909.jpg" width="480" height="360"><br>
실제 회로연결 사진 <br><br>

***

### 실습코드와 실행
![2](https://user-images.githubusercontent.com/69431814/233603921-0c74fd73-5430-4b43-bc03-58520d4b21b7.JPG)<br><br>
LCD 사용을 위해 LCD라이브러리 설치

>  ** Arduino IDE 라이브러리 매니저 >> LiquidCrystal_I2C 검색 >> "LiquidCrystal I2C by Frank de Brabander"설치
 
![실습코드2](https://user-images.githubusercontent.com/69431814/233603797-ed8e6bd3-d07b-4b73-9a0c-8b3595476035.JPG)<br><br>

>  **좌상단의 "Upload"(→) 클릭 후, "connecting..." 이 뜰 때 보드의 BOOT버튼 누르기** <br>
<br>

***

### 실행모습
![실습모습2](https://user-images.githubusercontent.com/69431814/233604159-9e2a6931-b189-40ed-b6c1-ca02b962cf89.gif)<br><br><br>


***

## 온/습도 LCD 출력 실습
### 회로연결
![회로도3](https://user-images.githubusercontent.com/69431814/233616530-23d2c70b-ddcb-4f38-958b-535022f9c42c.JPG)<br>
>  **사진과 같이 회로연결** <br><br>
<img src = "https://user-images.githubusercontent.com/69431814/233616749-51274560-fa0b-4d1b-b921-954ebaa4c328.jpg" width="480" height="360"><br>
실제 회로연결 사진 <br><br>

***

### 실습코드와 실행
![실습코드3-1](https://user-images.githubusercontent.com/69431814/233616916-d4c75897-9a75-4379-9c54-149a05ea63e9.JPG)<br>
![실습코드3-2](https://user-images.githubusercontent.com/69431814/233616941-3cfb4049-0c0f-4361-9ef5-0d6e6a06c9ac.JPG)<br><br>

>  **좌상단의 "Upload"(→) 클릭 후, "connecting..." 이 뜰 때 보드의 BOOT버튼 누르기** <br>
<br>

***

### 실행모습
![실습모습3](https://user-images.githubusercontent.com/69431814/233617086-25a77878-f14a-4410-8dbc-4aae28c06320.gif)<br><br><br>


***

# _**2. 실습 후 느낀점**_ <br>
DHT센서를 연결하면서, GND와 VCC를 반대로 연결하여 센서의 온도가 올라가는 것을 보고 당황했었다. 다시 회로를 제대로 연결하기 위해 알아보면서 GND의 정확한 개념을 알게 되었다. +극 같은 개념으로 잘못 이해하고 있었는데, 잘못 이해하고있던 부분을 정정 할 수 있게되어 좋았다.
