## 담당 개발자
- 박상천

# 개념 정리

## 1. Python 과 Java의  메소드별 메모리 영역 관리 비교
Python의 `@classmethod`와 `@staticmethod` 사용법을 정리하는 과정에서, Java와의 메모리 관리 방식이 다르다는 점을 알게 되었다. <br/>
이에 따라 두 언어의 메서드별 메모리 관리 차이를 정리하고, 이를 통해 각 언어의 설계 철학과 메모리 구조의 차이를 이해하고자 한다.

### 1.1. Python 메서드별 메모리 관리

#### 클래스 메서드
- `@classmethod`는 클래스(참조 주소)를 첫 번째 인자로 받음.
- 클래스 메소드는 힙 영역의 클래스 네임스페이스에 저장함
- cls는 호출 시 스택에 로드되어 힙 영역의 클래스 네임스페이스에 접근함
```python
class MyClass:
    class_variable = "클래스 변수" 
    
    @classmethod
    def class_method(cls):    
        return cls.class_variable    # `cls` 참조 변수를 통해 클래스 네임스페이스 접근 가능
```

#### 정적 메소드
- @staticmethod는 외부에서 전달된 매개변수만 처리함
- 정적 메소드는 힙 영역의 클래스 네임스페이스에 저장함
```python
class MyClass:
    @staticmethod
    def static_method(param):
        return f"Static method called with {param}"    # 참조변수가 없으모로 클래스, 인스턴스 네임스페이스 접근 불가

print(MyClass.static_method("hello"))  
```

#### 인스턴스 메소드
- 호출 시 인스턴스를 첫 번째 인자로 받아, 인스턴스 네임스페이스에 저장된 데이터를 처리함
- 인스턴스 변수는 힙 영역, self는 스택에 로드되어 힙의 인스턴스 데이터를 참조함
```python
class MyClass:
    def __init__(self, value):
        self.instance_variable = value  

    def instance_method(self):
        return f"인스턴스 변수 값: {self.instance_variable}"     # `self` 참조 변수를 통해 인스턴스 네임스페이스 접근 가능

obj = MyClass("Hello")
print(obj.instance_method())  
```


| 메서드 유형         | 첫 번째 매개변수 | 호출 방식                    | 메모리 영역 관리            |
|---------------------|-----------------|-----------------------------|-----------------------------|
| **인스턴스 메서드**     | `self`          | **인스턴스.메서드()**       | 인스턴스 네임스페이스 (힙 영역)       |
| **클래스 메서드**   | `cls`           | **클래스.메서드()**         | 클래스 네임스페이스  (힙 영역)       |
| **정적 메서드**     | 없음            | **클래스.메서드()**         | 클래스 네임스페이스 (힙 영역)        |


### 1.2. Java 메서드별 메모리 관리
#### 클래스 메서드 (static methods)
  - Java의 static 메서드는 Python의 @staticmethod와 유사함
  - Method Area에 저장되며, 클래스 로딩 시 한 번만 로드함
  - JVM이 메서드의 위치를 고정적으로 관리하며, 모든 스레드에서 공유함

#### 인스턴스 메서드
  - 인스턴스 메서드는 특정 객체에서 호출되며, 객체 상태를 처리함
  - 메서드 코드는 Method Area에 저장함
  - 호출 시, 인스턴스 데이터는 힙에 저장되고, 스택에서 참조함

#### 클래스 변수와 인스턴스 변수
  - 클래스 변수(static): Method Area에 저장함
  - 인스턴스 변수: Heap에 저장, 각 객체마다 별도로 관리함


# 객체 지향 설계 적용
개발 도중 "이런 방식으로 코드를 구현하는 것이 과연 적절한 방법일까?"라는 의문이 들었다. <br/>
코드가 동작은 했지만, 유지보수와 확장성 측면에서 한계를 느꼈기 때문이다. <br/>
이를 해결하기 위해 객체지향 설계 원칙을 적용하여 코드를 개선하기로 해보자 한다. <br/>


## 1. 추상화를 통한 세부 구현 감추기
첫 번째로, 추상화를 적용하여 세부 구현을 숨기고, 필요한 기능만 외부에 노출하도록 설계했다. <br/>
`create_with_location` 메서드를 사용해 `Cafe`와 `Location` 객체 생성 및 관계 설정 로직을 캡슐화했다.

### 수정코드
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

### 기존 코드
```python
# routers.py
location = Location(lat=37.4563, lng=126.6523)
db.session.add(location)
db.session.commit()
new_cafe = Cafe(cafe_name="Inha Technical College Cafe", location_id=location.id, num_tables=10)
db.session.add(new_cafe)
db.session.commit()
```

## 2. 단일 책임 원칙을 적용한 계층 분리
추상화를 통해 객체 생성 로직을 단순화했지만, 비즈니스 로직과 데이터 접근 로직이 뒤섞여 가독성과 유지보수성에 여전히 문제가 있었다. <br/>
이를 해결하기 위해 단일 책임 원칙을 적용하여 레이어 패턴으로 계층을 분리했다.

### 레이어 구성
- Service Layer: 비즈니스 로직 처리
- Repository Layer: 데이터 접근 및 ORM 처리
- Model Layer: 데이터베이스 모델 정의
