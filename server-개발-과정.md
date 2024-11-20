## 담당 개발자
- 박상천

## 개념 정리
### Python 메소드
#### 1. 클래스 메서드 (@classmethod)
- 클래스 자체를 첫 번째 인자로 받음 (cls)
- 클래스 변수, 클래스 속성 접근 가능
- 클래스와 관련된 동작을 정의할 때 사용
- 
#### 2. 정적 메서드 (@staticmethod)
#### 3. 인스턴스 메서드



## 객체 지향 설계 적용
개발 도중 "이런 방식으로 코드를 구현하는 것이 과연 적절한 방법일까?"라는 의문이 들었다. <br/>
코드가 동작은 했지만, 유지보수와 확장성 측면에서 한계를 느꼈기 때문이다. <br/>
이를 해결하기 위해 객체지향 설계 원칙을 적용하여 코드를 개선하기로 해보기로 했다. <br/>


### 1. 추상화를 통한 세부 구현 감추기
첫 번째로, 추상화를 적용하여 세부 구현을 숨기고, 필요한 기능만 외부에 노출하도록 설계했다. <br/>
`create_with_location` 메서드를 사용해 `Cafe`와 `Location` 객체 생성 및 관계 설정 로직을 캡슐화했다.

#### 수정코드
```python
# models.py
class Cafe(db.Model):
    @classmethod
    def create_with_location(cls, cafe_name, lat, lng, num_tables=0):
        location = Location.create(lat, lng)
        new_cafe = cls(cafe_name=cafe_name, location=location, num_tables=num_tables)
        db.session.add(new_cafe)
        db.session.commit()
        return new_cafe

# routers.py 
new_cafe = Cafe.create_with_location(cafe_name="Inha Technical College Cafe", lat=37.4563, lng=126.6523, num_tables=10)
```

#### 기존 코드
```python
# routers.py
location = Location(lat=37.4563, lng=126.6523)
db.session.add(location)
db.session.commit()
new_cafe = Cafe(cafe_name="Inha Technical College Cafe", location_id=location.id, num_tables=10)
db.session.add(new_cafe)
db.session.commit()
```

### 2. 단일 책임 원칙을 적용한 계층 분리
추상화를 통해 객체 생성 로직을 단순화했지만, 비즈니스 로직과 데이터 접근 로직이 뒤섞여 가독성과 유지보수성에 여전히 문제가 있었다. <br/>
이를 해결하기 위해 단일 책임 원칙을 적용하여 레이어 패턴으로 계층을 분리했다.

#### 레이어 구성
- Service Layer: 비즈니스 로직 처리
- Repository Layer: 데이터 접근 및 ORM 처리
- Model Layer: 데이터베이스 모델 정의
