<2023.03.24>
   
# _**1. 실습**_ <br>
## Node-LED 설치<br>
<br>

<img src = "https://user-images.githubusercontent.com/69431814/233777878-27e3d2da-3954-44b7-baef-d0a50c4b9ebe.JPG" width="900" height="600"><br>
**1. https://nodejs.org/en 해당 링크에서 "18.16.0 version"을 다운로드** <br><br>

**2. CMD를 실행하고 아래의 명령어를 순서대로 입력하여 Node-Red를 설치** <br>
> npm install -g --unsafe-perm node-red <br>
> npm install --global --production windows-build-tools <br>
> npm install -g --unsafe-perm node-red-admin <br><br>

**3. 설치가 완료 후, node-red 명령어를 입력하여 실행 확인 후 종료** <br><br>

***

## Node-LED 비밀번호 설정 <br>
<br>

<img src = "https://user-images.githubusercontent.com/69431814/233778481-0f59b94f-df83-42dd-8413-5b7e220ffba6.jpg" width="900" height="600"><br>
**1. CMD에서  node-red-admin hash-pw입력 후 password입력** <br>
> password설정 시, CMD화면에 보이지 않으므로 주의! 간단한 password로 설정<br>
> **입력 후 나오는 hash복사하기!!** <br><br>

<img src = "https://user-images.githubusercontent.com/69431814/233778756-9d47330a-b15a-45a5-ab95-6f994c4b424e.png" width="900" height="600"><br>
**2. C:\Users(사용자 이름).node-red\settings.js 파일을 메모장으로 실행**<br><br>

<img src = "https://user-images.githubusercontent.com/69431814/233779144-ae0837ce-4607-480a-a04e-bda340907ac3.JPG" width="900" height="600"><br>
3. adminAuth를 검색 후 아래와 같이 수정<br>
> password에 hash붙여넣기<br>
> 주석지우기<br><br>


***


## 실행모습
![실습모습](https://user-images.githubusercontent.com/69431814/233021896-29421990-9e39-4d01-9da7-beff125fcefa.gif)