## 담당 개발자
- 이태규 
- 나예원 

React 와 Swift를 이용해서 
웹페이지와 모바일 앱 동시 개발 진행
웹페이지 제작 및 기능구현 완료 후 앱 개발 진행

지도 api에 혼잡도를 알려주는 기능 연동 
각 카페별로 좌석배치도 UI 와 현재 잔여좌석 남아있는 좌석 보여주기
카메라 모듈 연동
서버 통신 Restful api


## 1회차 개발 진행 
- 카카오맵 지도 API 연동
- 지도 API 마커 생성 (실제 로컬 카페 정보와 테스트 진행할 위치 구분해서 생성)
- 지도 API 마커와 혼잡도 수치 띄우기
- 지도 API 마커 클릭 이벤트 
- 지도 API 마커 클릭 이벤트 후 카페 정보 띄우기
- 지도 API 마커 클릭 이벤트 후 좌석 배치도 정보 띄우기

(카카오 맵 지도 API 연동 후 마커 생성 완료)
<img width="1056" alt="스크린샷 2024-11-19 오후 3 44 32" src="https://github.com/user-attachments/assets/a1007f34-c858-4603-8795-ae3680d87730">

(메인 웹페이지 UI 제작)
<img width="1726" alt="스크린샷 2024-11-19 오후 3 47 23" src="https://github.com/user-attachments/assets/43c54df6-5491-4204-af46-e584671cfd76">

(더미 데이터를 이용해서 혼잡도 계산 및 좌석 배치도 테스트 진행)
<img width="384" alt="스크린샷 2024-11-19 오후 3 49 10" src="https://github.com/user-attachments/assets/732e1c4c-c485-400b-85bc-ccd69625730b">

## 1회차 개발 진행 문제사항
**문제 1. Node.js 버전 불일치**
> 로컬 환경에서 npm start 실행 시 오류 발생 
- Node.js 삭제 후 팀원과 동일한 버전 v18.20.4 으로 재설치
<br>

**문제 2. ENOENT 오류**  
> 손상된 npm 캐시 또는 패키지 설치 문제로 인해 npm install 실행 시 경로 관련 오류 발생  
* 캐시 삭제 후  패키지 재설치
```
npm cache clean --force
npm install
```
<br>

**문제 3. npm start 스크립트 오류** 
> package.json 내 "start" 스크립트 정의 누락 또는 손상된 파일로 인해 실행 불가  
* 패키지 재설치
```
npm uninstall react-scripts  
npm install react-scripts  
 
npm uninstall prompts
npm install prompts

npm uninstall cross-spawn
npm install cross-spawn
```


**문제 4. 스크립트 및 의존성 관련 오류**  
> Windows와 macOS 환경 차이로 인해 node_modules이 호환되지 않아 npm start 실행 불가 
 
* node_modules폴더와 package_lock.json파일(의존성 정보 캐시) 초기화
```
 Remove-Item -Recurse -Force node_modules
 Remove-Item -Force package-lock.json
 npm install
```

**문제 5. .DS_Store 파일 관련 오류**
  > macOS 환경에서 자동 생성되는 .DS_Store 파일 -> 충돌 발생  
  * .DS_Store 파일 삭제

## 2회차 개발 진행
- 서버에서 실제 데이터 연동 Restful API
- 실제 데이터 혼잡도 및 좌석 정보 표시
- 전체 좌석 보기, 상제 정보 보기
- 테스트 위치 카페 목록 업데이트
- 상세정보페이지 UI 개선  

(서버에서 받아온 실제 데이터 반영)
![image](https://github.com/user-attachments/assets/a7de69ac-707a-4d0b-bfe3-c7dd121d2889)  

(주변 실제 카페들에 더미데이터를 입력)
![image](https://github.com/user-attachments/assets/bdb3f049-32a9-4005-8ddf-2cae5c88c500)  

(카페 목록으로 보기)
![image](https://github.com/user-attachments/assets/c1c954f8-6dba-491c-9245-0d20c59f3a47)

(상세 정보 페이지)
![image](https://github.com/user-attachments/assets/5d4df1e6-a9b5-43f2-974f-3d0354b3c7c8)

(메인 페이지 아래)
![image](https://github.com/user-attachments/assets/2fe74c3f-32ce-4423-8c8f-b7a7906773a3)

- 요구사항 명세서 작성 및 백엔드 담당자에게 전달.


## 2회차 개발 진행 문제사항
### Restful API 연결 중 오류
![스크린샷 2024-11-30 001202](https://github.com/user-attachments/assets/7ecce5de-8c2b-4a70-90c8-29a4d58065a3)![스크린샷 2024-11-30 001219](https://github.com/user-attachments/assets/87d37537-fa05-490e-9539-17bd5a2997b4)


**1. Axios 설정**
* baseURL을 /api로만 설정하고, 실제 엔드포인트(/api/cafes)를 추가하지 않음
* 설계 엔드포인트에 맞춰 세부 경로 수정 api.get('/cafes')  

**2. CORS 정책 문제** 
* 다른 출처의 리소스에 대한 접근을 제한하는 보안 기능
* 요청 우회를 위한 package.json에 Proxy 설정

**3. HTTP/HTTPS 통일**
* 사이트 주소, 서버 주소, 프록시 설정 주소를 모두 일치하도록 확인  

(연결 성공 후 테스트 데이터 받아와서 넣은 모습)
![스크린샷 2024-11-30 001308](https://github.com/user-attachments/assets/ca023c97-b5c7-4741-a8ff-dff807ec5fa4)
### 이후 오류
* **주변 실제 카페들의 마커가 사라지는 문제 발생**  
Kakao API 데이터와 서버 데이터의 매번 병합 로직으로 인한 누락 가능성  
fetchCafes에서 데이터와 카카오 데이터를 혼동

* 데이터를 각각 관리하는 것은 동일하나, 병합시 초기에 한 번 병합하여 단일 상태로 관리
* *kakao.maps.d.ts에서 category_group_code가 배열로도 받을 수 있도록 타입을 확장  
 *kakao.maps.d.ts: 카카오 맵 API의 타입 선언 파일





## 백엔드 요구사항 명세서

## 1. 데이터 모델 제안

### Cafe (카페 기본 정보)
```sql
CREATE TABLE cafes (
    cafe_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    cafe_name VARCHAR(100) NOT NULL,
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    address VARCHAR(200) NOT NULL,
    road_address VARCHAR(200),
    contact VARCHAR(20),
    operating_hours VARCHAR(100),
    total_tables INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Table (테이블/좌석 정보)
```sql
CREATE TABLE tables (
    table_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    cafe_id BIGINT NOT NULL,
    table_number VARCHAR(20) NOT NULL,
    is_occupied BOOLEAN DEFAULT FALSE,
    last_status_change TIMESTAMP,
    FOREIGN KEY (cafe_id) REFERENCES cafes(cafe_id),
    UNIQUE KEY unique_table_in_cafe (cafe_id, table_number)
);
```

### StatusHistory (좌석 상태 이력)
```sql
CREATE TABLE status_history (
    history_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    table_id BIGINT NOT NULL,
    status BOOLEAN NOT NULL,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (table_id) REFERENCES tables(table_id)
);
```

## 2. 필요한 API 엔드포인트

### 카페 정보 관련 API

#### 1. 카페 목록 조회
- **GET** `/api/cafes`
- **Query Parameters**
  - `latitude`: 위도 (필수)
  - `longitude`: 경도 (필수)
  - `radius`: 검색반경 (미터 단위, 기본값 1000)
  - `page`: 페이지 번호 (기본값 1)
  - `size`: 페이지 크기 (기본값 20)
- **Response Example**
```json
{
    "content": [
        {
            "cafe_id": 1,
            "cafe_name": "스타벅스 강남점",
            "latitude": 37.498095,
            "longitude": 127.027610,
            "address": "서울 강남구 강남대로 390",
            "total_tables": 10,
            "occupied_tables": 3,
            "crowdedness": 30
        }
    ],
    "pageable": {
        "page": 1,
        "size": 20,
        "total_elements": 100,
        "total_pages": 5
    }
}
```

#### 2. 카페 상세 정보 조회
- **GET** `/api/cafes/{cafeId}`
- **Response Example**
```json
{
    "cafe_id": 1,
    "cafe_name": "스타벅스 강남점",
    "latitude": 37.498095,
    "longitude": 127.027610,
    "address": "서울 강남구 강남대로 390",
    "road_address": "서울 강남구 강남대로 390",
    "contact": "02-1234-5678",
    "operating_hours": "매일 07:00 - 23:00",
    "tables": [
        {
            "table_id": 1,
            "table_number": "1",
            "is_occupied": false,
            "last_status_change": "2024-11-25T14:30:00Z"
        }
    ],
    "crowdedness": 30
}
```

### 테이블 상태 관련 API

#### 1. 테이블 상태 업데이트 (센서 데이터 수신용)
- **POST** `/api/tables/status`
- **Request Body**
```json
{
    "cafe_id": 1,
    "table_updates": [
        {
            "table_number": "1",
            "is_occupied": true
        }
    ]
}
```

#### 2. 실시간 테이블 상태 조회
- **GET** `/api/cafes/{cafeId}/tables`
- **Response Example**
```json
{
    "cafe_id": 1,
    "timestamp": "2024-11-25T14:30:00Z",
    "tables": [
        {
            "table_number": "1",
            "is_occupied": true,
            "last_status_change": "2024-11-25T14:30:00Z"
        }
    ],
    "crowdedness": 30
}
```

## 3. 추가 요구사항

### 실시간 데이터 처리
1. WebSocket 연결 필요
   - 엔드포인트: `/ws/cafes/{cafeId}/tables`
   - 실시간 테이블 상태 변경 시 클라이언트에 푸시 알림

### 성능 요구사항
1. API 응답 시간
   - 목록 조회: 1초 이내
   - 상세 정보 조회: 500ms 이내
   - 실시간 상태 업데이트: 100ms 이내

2. 동시 접속자 처리
   - 최소 1000명 이상의 동시 접속 처리
   - WebSocket 연결 최소 500개 이상 처리

### 보안 요구사항
1. API 인증
   - 센서 데이터 전송 시 인증 필요
   - API 요청 제한 (Rate Limiting) 구현 필요

2. 데이터 검증
   - 좌표값 유효성 검증
   - 테이블 상태 변경 시 이전 상태 확인

### 모니터링 요구사항
1. 로깅
   - 테이블 상태 변경 이력 저장
   - API 호출 로그 저장
   - 에러 로그 상세 저장

2. 통계
   - 시간대별 혼잡도 통계
   - 카페별 이용 통계


## 3회차 개발 진행

고려사항
- 지도와 목록 뷰를 통한 카페 탐색
- 실시간 좌석 현황 및 혼잡도 표시
- 카페 상세 정보 보기 및 좌석 배치도 확인
- 사용자 친화적인 UI/UX 제공

진행사항
- 카카오맵 API 대신 MapKit 프레임워크를 이용해서 마커 생성 (실제 로컬 카페 정보와 테스트 진행할 위치 구분하여 생성)
- 마커와 혼잡도 수치 띄우기
- 마커 클릭 이벤트 구현
- 마커 클릭 시 카페 정보 띄우기
- 마커 클릭 시 좌석 배치도 정보 띄우기
- 서버에서 실제 데이터 연동 Restful API


(고정된 좌표(인하공업전문대학)에서 지도가 로드되도록 설정,주변 로컬 카페 검색)
<img width="846" alt="스크린샷 2024-12-03 오후 4 59 02" src="https://github.com/user-attachments/assets/fd9da7f9-f9d6-452a-ab87-e613bc863dc6">

(기본 UI 및 테마 색상은 웹과 통일)
<img width="500" alt="스크린샷 2024-12-03 오후 4 52 41" src="https://github.com/user-attachments/assets/45c413be-2fa6-4781-a193-39a807460167">
<img width="500" alt="스크린샷 2024-12-03 오후 4 53 02" src="https://github.com/user-attachments/assets/b8e067e9-9244-40f1-be62-4426aa8072db">

(백엔드 API에서 실시간 좌석 점유율 데이터를 받아옴)
<img width="694" alt="스크린샷 2024-12-03 오후 5 04 08" src="https://github.com/user-attachments/assets/6d172611-5496-4b2f-9e17-2d422962c08d">

(검색 기능을 통해 가져온 카페 데이터와 API로 받아온 카페 데이터 개별 구조체 선언 및 디코딩)
<img width="392" alt="스크린샷 2024-12-03 오후 5 06 33" src="https://github.com/user-attachments/assets/5d6411b5-9fd7-48e9-af78-9b2de92a8622">
<img width="302" alt="스크린샷 2024-12-03 오후 5 07 13" src="https://github.com/user-attachments/assets/62e1a86d-d4ba-4e81-8304-784dd15e484e">

(실시간 데이터 처리 (폴링 방식 적용,5초마다 데이터 불러오기)
<img width="520" alt="스크린샷 2024-12-03 오후 6 05 54" src="https://github.com/user-attachments/assets/bd78c6da-91aa-4e4b-ae3f-d46e869f4bde">

(상세페이지를 구현하여 직관적으로 혼잡도와 좌석배치 안내)
<img width="500" alt="스크린샷 2024-12-03 오후 4 53 15" src="https://github.com/user-attachments/assets/727e5bf9-7d63-44a0-ab57-9e590b54bb38">
<img width="500" alt="스크린샷 2024-12-03 오후 4 53 31" src="https://github.com/user-attachments/assets/7ed55b75-3a0d-4c25-8f58-e4c232702c03">


