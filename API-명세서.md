
## URL 설계
### 요청 데이터

| 메서드  | 엔드포인트                    | 설명                     |
|---------|-------------------------------|--------------------------|
| **POST**    | `/api/cafe/table-occupied-status`       | 센서 데이터 전송          |

### 응답 데이터

| 메서드  | 엔드포인트                    | 설명                     |
|---------|-------------------------------|--------------------------|
| **GET**     | `/api/cafes`                   | 카페 리스트 요청          |
| **GET**     | `/api/cafes/{cafe_id}`         | 특정 카페 정보 요청       |
| **GET**     | `/api/cafes/{cafe_id}/tables`  | 특정 카페의 테이블 상태 조회 |
---
### 데이터 예시
#### `/api/cafe/table-occupied-status` 
```json
{
  "cafe_id": 1,
  "tables_occupied_status": {
    "table_1": 0,
    "table_10": 0,
    "table_2": 0,
    "table_3": 0,
    "table_4": 0,
    "table_5": 0,
    "table_6": 0,
    "table_7": 0,
    "table_8": 0,
    "table_9": 0
  }
}
```

#### `/api/cafes`

```json
[
  {
    "cafe_id": 1,
    "cafe_name": "Inha University Cafe",
    "cafe_address": "인천광역시 미추홀구 인하로 100 인하공업전문대학 4호관 1층",
    "lat": 37.4504,
    "lng": 126.654
  },
  {
    "cafe_id": 2,
    "cafe_name": "Inha Technical College Cafe",
    "cafe_address": "인천광역시 미추홀구 인하로 100 인하공업전문대학 4호관 1층",
    "lat": 37.4563,
    "lng": 126.6523
  }
]
```

#### `/api/cafes/{cafe_id}`

```json
{
  "cafe_id": 2,
  "cafe_name": "Inha Technical College Cafe",
  "cafe_address": "인천광역시 미추홀구 인하로 100 인하공업전문대학 4호관 1층",
  "lat": 37.4563,
  "lng": 126.6523,
  "tables_occupied_status": {
    "table_1": 0,
    "table_2": 0,
    "table_3": 0,
    "table_4": 0,
    "table_5": 0,
    "table_6": 0,
    "table_7": 0,
    "table_8": 0,
    "table_9": 0,
    "table_10": 0
  }
}
```

#### `/api/cafes/{cafe_id}/tables`

```json
{
  "table_1": 0,
  "table_2": 0,
  "table_3": 0,
  "table_4": 0,
  "table_5": 0,
  "table_6": 0,
  "table_7": 0,
  "table_8": 0,
  "table_9": 0,
  "table_10": 0
}
```

### 참고사항
- 요청 데이터 형식이 `{ "cafe_id": 1, "tables_occupied_status": { ... } }`로 변경되었습니다.
- `tables_occupied_status` 객체 내에는 각 테이블의 상태가 포함되며, 테이블 번호와 해당 상태는 `0` (비점유 상태) 또는 `1` (점유 상태)로 표시됩니다

## DB 설계
### `Cafe` 테이블

| 컬럼 이름    | 데이터 타입   | 제약 조건                        |
|--------------|---------------|----------------------------------|
| cafe_id      | Integer       | Primary Key                      |
| cafe_name    | String(100)   | NOT NULL                         |
| location_id  | Integer       | Foreign Key (locations.id), NOT NULL |

## `Locations` 테이블

| 컬럼 이름    | 데이터 타입   | 제약 조건                        |
|--------------|---------------|----------------------------------|
| id           | Integer       | Primary Key                      |
| lat          | Float         | NOT NULL                         |
| lng          | Float         | NOT NULL                         |
