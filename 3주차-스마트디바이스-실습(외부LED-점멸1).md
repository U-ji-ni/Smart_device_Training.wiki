<2023.03.17>
   
# _**1. 실습소개**_ <br>

## LED란?
![Led1](https://user-images.githubusercontent.com/69431814/231728923-5e561810-5330-4cb7-9ed5-9d5ef923744f.jpg)
<img src = "https://user-images.githubusercontent.com/69431814/231739281-f672cf96-1c25-499e-961f-6026bc1941ef.jpg" width="560" height="420"> <br><br>


LED(Light Emitting Diode)는 우리 말로는 ‘발광다이오드’라고 표기하며, 전류를 가하면 빛을 발하는 반도체 소자이다. 기본적으로 LED는 양(+)의 전기적 성질을 가진 p형 반도체와 음(-)의 전기적 성질을 지닌 n형 반도체의 이종접합 구조를 가진다. 전자(electron)가 많아 음의 성격을 띤 n형 반도체와 전자의 반대 개념인 정공(hole)이 많아 양의 성격을 띤 p형 반도체가 얇은 층 형태로 붙어 있는데, 순방향으로 전압을 가하면, 수 볼트의 전압으로 전류가 흘러 발광하게 된다. 즉, n층의 전자가 p층으로 이동해 정공과 결합하면서 에너지를 발산하는 것인데, 이 때 에너지는 주로 열이나 빛의 형태로 방출되며, 빛의 형태로 발산하는 것이 바로 LED이다. LED의 가장 큰 특징은 바로 ‘고효율, 저전력, 장수명’이다. <br><br>


# _**2. 실습**_ <br>
## 회로연결
![캡처](https://user-images.githubusercontent.com/69431814/231729137-94aa8f8c-e6dd-4e7b-b5c4-833e614ff51e.JPG) <br>
>  **사진과 같이 회로연결** <br><br>
<img src = "https://user-images.githubusercontent.com/69431814/231729926-d9554534-a353-4a66-bf5b-2f2a58cf8665.jpg" width="480" height="360">
<img src = "https://user-images.githubusercontent.com/69431814/231738480-dd0e259a-455a-418a-93a3-f09bd9a1e873.jpg" width="480" height="360"> <br>
실제 회로연결 사진 <br><br>


***

## 실습코드와 실행

![tree](https://user-images.githubusercontent.com/69431814/230709537-bfb7ce9b-f253-4bb6-9d0f-d0bf495a4876.png) <br>
>  **"File" >> "Examples" >> "01.Basics" >> "Blink" 선택** <br><br>

 
![s](https://user-images.githubusercontent.com/69431814/231731334-89573d6d-3e22-4ec8-930c-443acc746dde.JPG) <br>
>  **코드 젤 윗 상단에 int LED_BUILTIN = 22; 추가하기**
> >  외부LED를 22번 핀에 연결했기 때문! <br>

>  **좌상단의 "Upload"(→) 클릭 후, "connecting..." 이 뜰 때 보드의 BOOT버튼 누르기** <br><br>

***

## 문제해결
>  **코드 오류가 없는데 LED에 빛이 들어오지 않음**
* 해결방법 : LED는 극이 존재하여, 순방향으로 전류를 받아야 빛이 발산된다. LED의 +,-극을 잘못연결하여, 둘을 바꿔 다시 연결한다.  <br><br>

***

## 실행모습
![실습모습](https://user-images.githubusercontent.com/69431814/231732247-b2b0f6a7-0931-422c-ad5c-8a7fe607ea5f.gif)
