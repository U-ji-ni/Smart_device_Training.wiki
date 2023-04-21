<2023.04.07>
   
# _**1. 실습소개**_ <br>
## DHT
![DHT](https://user-images.githubusercontent.com/69431814/233623693-4aeb90f5-9e63-4738-b7bf-3519a06182cd.jpg)<br><br>
**DHT11은 두 전극 사이의 전기 저항을 측정하여 수증기를 감지한다.** 

습도 감지 구성 요소는 전극이 표면에 적용된 수분 보유 기판이고, 수증기가 기판에 흡수되면 이온이 기판에 의해 방출되어 전극 사이의 전도성이 증가한다. 두 전극 사이의 저항변화는 상대 습도에 비례한다. 상대 습도가 높을수록 전극 사이의 저항이 감소하고 상대적 습도가 낮으면 전극 사이의 저항이 증가하게 된다. 온도는 표면에 설치된  NTC 온도 센서(써미스터)를 사용하여 온도에 따른 물질의 저항치 변화값으로 온도를 측정한다.<br><br>

![DHT2](https://user-images.githubusercontent.com/69431814/233624809-fd42b58e-b94c-4804-b702-e8de82dfe93a.jpg)<br>

DHT11 센서는 보통 3핀이나 4핀 형태로 판매되며 차이점은 3핀의 경우는 PULL-UP저항이 포함되어 있다. PULL-UP저항은 DHT11의 출력 신호의 잡음을 없애기 위해 연결 한다. 실제 연결에 사용하는 핀은 3개만 사용한다. Signal핀은 MCU의 디지털 핀에 연결하며 Vcc는 3V또는 5V에 연결하고 GND는 MCU의 GND에 연결한다.

_DHT11센서 스펙_<br>
습도 측정 범위 : 20-90% RH<br>
습도 오차 범위 : ±5% RH<br>
측정 온도 범위 : 0-50 °C<br>
온도 오차 범위 : ±2% °C<br>
동작 전압 : 5V<br>
소비 전력 : 저전력<br>

***

## LCD
![LCD](https://user-images.githubusercontent.com/69431814/233625553-1f98d834-f393-430c-a8ac-04f092ab224b.jpg)<br>
LCD(Liquid Crystal Display)는 액정 디스플레이 또는 액정 표시장치를 의미한다.

LCD는 광학적으로 수동형으로, 스스로 발광하지 않기 때문에 전력을 거의 소비하지 않는다. 예를 들어, 백라이트가 없는 LCD를 주로 사용하는 휴대용 계산기의 경우, 작은 태양광 패널이나 저용량 배터리 만으로도 긴 수명을 갖는다. 스스로 빛을 내지 않기 때문에 대부분의 LCD의 경우 후면에 백라이트를 두고, 전면에 액정을 두어 액정이 전기신호에 따라 빛을 차단하거나 통과시키는 방식으로 빛을 낸다.

대부분의 LCD 디스플레이 모듈은 GND, VCC, SDA, SCL 네 개의 핀을 가지고 있다. GND 핀은 디스플레이 모듈과 연결된 시스템의 접지 역할을 한다. MCU의 GND핀과 연결시켜주면 된다. VCC핀은 디스플레이 모듈에 전원을 공급하는 핀으로, 일반적으로 5V 핀을 사용한다. SDA 핀은 시리얼 데이터 신호를 보내는 핀으로, 일반적으로 ESP32에서는 GPIO 21핀을 사용한다. SCL 핀은 데이터 전송의 동기화를 맞추는 시계 신호를 보내는 핀으로, 일반적으로 ESP32에서는 GPIO 22핀을 사용한다.

***

# _**2. 실습코드**_ <br>
## 온/습도 측정 코드 
![실습코드1](https://user-images.githubusercontent.com/69431814/233629008-87469a26-ae3e-479b-b978-1556b3292a23.JPG)<br><br>

>_**코드설명**_
> > 1. #include "DHT.h"  **_DHT센서를 활용하기 위해 라이브러리를 추가_**<br>
> > 2. #define DHTPIN 13  **_DHT센서를 13번 핀에 연결_**<br>
> > 3. #define DHTTYPE DHT11  **_DHT11 모델을 사용_**<br>
> > 4. DHT dht(DHTPIN, DHTTYPE);   **_DHT 객체를 생성하고 DHT 데이터 핀과 모델 타입 전달_**<br><br>

> > ...<br><br>

> > 11. void loop() {   **_측정반복_**<br>
> > 12. Serial.print(F("Hum: "));<br>
> > 13. Serial.print(dht.readHumidity());   **_습도값 가져오기_**<br>
> > 14. Serial.print(F(" % "));<br>
> > 15. Serial.print(F("TEMP: "));<br>
> > 16. Serial.print(dht.readTemperature());  **_온도값 가져오기_**<br>
> > 17. Serial.print(F(" C "));<br>
> > 18. Serial.print("\n");<br>
> > 19. delay(2000);   **_2초 딜레이_**<br>
> > 20. }<br><br><br>

## LCD 출력 코드 
![실습코드2](https://user-images.githubusercontent.com/69431814/233631006-29fc425a-0548-40ee-a668-8e8ae562b499.JPG)
<br><br>

>_**코드설명**_
> > 1. #include <LiquidCrystal_I2C.h>  **_LCD활용을 위해 라이브러리 추가_**<br>
> > 2. <br>
> > 3. int lcdColumns = 21;   **_LCD의 열과 행의 수를 변수로 선언_**<br> 
> > 4. int lcdRows = 22;   :   <br>
> > 5. <br>

> > 6. LiquidCrystal_I2C lcd (0x27, lcdColumns, lcdRows);   **_LCD 객체를 생성(주소 : 0x27)_**<br>

> > 7. <br>
> > 8. void setup() {<br>
> > 9.  lcd.init ();  **_LCD 초기화_**<br>
> > 10. lcd.backlight ();   **_백라이트 켜기_**<br>
> > 11. } <br>
> > 12. <br>

> > 13. void loop () {   **_출력반복_** <br>
> > 14. lcd.setCursor(0,0);   **_LCD커서 좌표를 (0,0)으로 지정_** <br>
> > 15. lcd.print("Hello, world!"); <br>
> > 16. delay(1000);   **_1초 대기_** <br>
> > 17. lcd.clear();   **_LCD 화면 지우기_** <br>
> > 18. lcd.setCursor(0,1)   **_LCD커서 좌표를 (0,1)로 지정_** <br>
> > 19. lcd.print("hellow, world!"); <br>
> > 20. delay(1000); <br>
> > 21. lcd.clear(); <br>
> > 22. } <br><br>