## 담당 개발자
- 민찬기

## 역할 
- 압력센서의 값을 아두이노로 받아 WIFI모듈을 통해 서버에 전송

## 사용한 센서 및 모듈
- 아두이노, WIFI모듈(ESP8266), 압력센서(FSR센서), USB케이블
<img src="https://github.com/user-attachments/assets/b06b9eb6-7cf9-4ff5-93a3-2977f1ebb915" width=300 height=300>


## 진행
1. 압력센서의 값을 아두이노로 받기

<img src="https://github.com/user-attachments/assets/5e331901-1706-4904-a0ae-974d07f7d0b8" width=300 height=300>

2.AT명령어로 모듈 동작 확인

<img src="https://github.com/user-attachments/assets/a05cea46-d2f5-471f-b3ae-5461c4b6021b" width=500 height=300>

3. HTTP 요청 확인

<img src="https://github.com/user-attachments/assets/ae2d90e1-a327-45b8-932b-270794e250bb" width=500 height=300>

4. 압력센의 값을 측정해서 서버에 전송 확인


## 에러사항 해결 시도한 점
#### 1. 압력센서의 값을 아두이노로 받기
- 아두이노가 IDE에서 작성한 코드를 받지 못하는 에러 

<img src="https://github.com/user-attachments/assets/150d1aeb-3cab-4137-957d-d6e56f232953" width=300 height=300>

1-1. FTDI USB드라이버 설치 -> 최적의 소프트웨어 이미 설치됨<br>
1-2. 장치관리자 포트 업데이트 -> 이미 최신 포트<br>
1-3. 아두이노 IDE 재설치(다른 버전) > 실패<br>
1-3. 보드 매니저 설치(최신버전 > 2.6.0 > 2.6.3) -> 실패<br>
1-4. 내장된 아두이노에서 WIFI모듈을 별도로 구입해서 사용하기로 결정<br>

#### 2. ESP8266라이브러리 포트 인식 에러
2-1. ESP8266라이브러리를 사용하면 코드가 간소화되고 가독성이 좋아지지만 포트를 인식하지 못하는 오류 <br>
2-2. AT명령어를 이용해서 WIFI모듈 사용<br>

#### 3. 모듈을 이용해서 HTTPP 통신이 불안정
- 모듈 테스트할 때 통신이 됐다가 안됐다가 하는 오류 
- 통신이 돼도 느림

3-1. 아두이노와 ESP센서의 연결을 바꿔서 진행
<img src="https://github.com/user-attachments/assets/e8df76e6-84e3-44a8-a5fb-9d98b90bcf32" width=300 height=300>
->
<img src="https://github.com/user-attachments/assets/990a22b5-7e7d-4dc9-a2ea-4df1fd489d09" width=300 height=300>

