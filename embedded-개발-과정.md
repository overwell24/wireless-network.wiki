## 담당 개발자
- 민찬기

## 역할 
- 압력센서의 값을 아두이노로 받아 WIFI모듈을 통해 서버에 전송

## 연결사진
- 아두이노 Uno, WIFI모듈(ESP8266), 압력센서(FSR센서), USB케이블, 저항
<img src="https://github.com/user-attachments/assets/6f954aee-bbeb-4513-b974-ba13cd13f784" width=700 height=400>
<img src="https://github.com/user-attachments/assets/d77788ce-8023-422c-b7a1-787e0791f82d" width=700 height=400>



## 진행
1. 압력센서의 값을 아두이노로 받기

<img src="https://github.com/user-attachments/assets/5e331901-1706-4904-a0ae-974d07f7d0b8" width=300 height=300>

2.AT명령어로 모듈 동작 확인

<img src="https://github.com/user-attachments/assets/a05cea46-d2f5-471f-b3ae-5461c4b6021b" width=700 height=300>

3. HTTP 요청 확인

<img src="https://github.com/user-attachments/assets/ae2d90e1-a327-45b8-932b-270794e250bb" width=700 height=300>

4. 압력센의 값을 측정해서 서버에 전송
<img src="https://github.com/user-attachments/assets/7e3ab146-7073-4f1d-bb55-6a9e16b77483" width=700 height=300><br>


## 에러사항 해결 시도한 점
#### 1. 압력센서의 값을 아두이노로 받기
- 아두이노가 IDE에서 작성한 코드를 받지 못하는 에러 

<img src="https://github.com/user-attachments/assets/150d1aeb-3cab-4137-957d-d6e56f232953" width=300 height=300>

1-1. FTDI USB드라이버 설치 -> 최적의 소프트웨어 이미 설치됨<br>
1-2. 장치관리자 포트 업데이트 -> 이미 최신 포트<br>
1-3. 아두이노 IDE 재설치(다른 버전) > 실패<br>
1-3. 보드 매니저 설치(최신버전 > 2.6.0 > 2.6.3) -> 실패<br>
1-4. 내장된 아두이노에서 WIFI모듈을 별도로 구입해서 사용하기로 결정<br>



#### 2. 모듈을 이용한 통신이 불안정 
- 모듈 테스트할 때 통신이 됐다가 안됐다가 하는 통신 불안정성<br>
- 통신이 돼도 느림<br>
- 아두이노와 ESP센서의 연결을 바꿔서 진행<br>
- 다양한 회로도를 참고해서 AT명령어를 통해서 테스트해봐도 안정적인 통신이 잘 안된다.
- 펌웨어 업데이트 진행하기로 결정

참고해서 시도해본 회로도 사진들<br>
<img src="https://github.com/user-attachments/assets/e8df76e6-84e3-44a8-a5fb-9d98b90bcf32" width=300 height=300>
<img src="https://github.com/user-attachments/assets/2bb1cbe8-2308-4716-9c65-4640563b7725" width=300 height=300>
<img src="https://github.com/user-attachments/assets/52b0c977-8c26-4d60-a1a6-ca0eabed780f" width=300 height=300>
<img src="https://github.com/user-attachments/assets/cec6d584-3490-4bf8-9cc1-e602f1dcd7db" width=300 height=300>




### 3. 펌웨어 업데이트 (*참고 사이트* - https://rasino.tistory.com/297) <br>
- 구글링, YOUTUBE을 참고해서 펌웨어 업데이트 진행
- 업데이트 진행 후 더 이상해진 모듈..

참고한 펌웨어 업데이트 회로도<br>
<img src="https://github.com/user-attachments/assets/939da6f8-0a4e-4dce-be18-15c5b56ea61b" width=300 height=300>

펌웨어 업데이트 연결 사진<br>
<img src="https://github.com/user-attachments/assets/3e76c0b5-fb9f-4a3f-ad12-daa967c65ee0" width=700 height=300>

펌웨어 업데이트 사진<br>
<img src="https://github.com/user-attachments/assets/0f8bf6bb-30e7-42ec-855a-a99e6e2f8e6b" width=300 height=300>

펌웨어 업데이트 후 통신먹통<br>
<img src="https://github.com/user-attachments/assets/7801a734-1ed8-4dc1-9dc4-83dbe56d015f" width=700 height=300>




### 4. CH_PD핀과 아두이노 3.3V 연결 부분에 저항 추가 (*참고 사이트* - https://rasino.tistory.com/297)
- 회로도에 저항을 참고해서 저항을 이용해서 안정적으로 통신 성공
- 펌웨어 업데이트한 모듈이 아닌 여분의 esp8266모듈로 진행
- ESP8266의 CH_PD핀에 저항 10K 저항을 연결
- ESP8266의 전원상태를 제어하는 CH_PD에 저항을 연결해서 안정적으로 전원이 연결되므로 안정적인 통신이 가능한것 같다.

참고한 회로도 사진<br>
<img src="https://github.com/user-attachments/assets/18369f8f-d873-4047-bc3a-ad340e70bf22" width=300 height=300>
<img src="https://github.com/user-attachments/assets/ddebffb8-6920-4f29-bdd0-53343a6c0d68" width=300 height=300>


## AT 명령어 정리
```bash
AT //WIFI 모듈 통신 확인
AT+CWMODE=1 //ESP82* 66 모듈 모드 설정 
AT+CWJAP="SSID","PASSWORD" // WIFI연결
AT+CIPSTART="[PROTOCOL]","[SERVER]",[PORT] // 서버연결
AT+CIPSEND=[LENGTH] //데이터 전송 전 전송할 데이터 길이 선언
```