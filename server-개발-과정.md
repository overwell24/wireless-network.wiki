## 담당 개발자
- 박상천

## 개발 중 알게 된 사실

### 1. 객체 간 의존성 관리 (Factory Method 사용)

#### 1.1 알게 된 사실
- `Cafe` 객체와 `Location` 객체의 관계를 설정하면서, 객체 간 의존성을 깔끔하게 관리하기 위해 **Factory Method** 패턴을 사용했다.
- Factory Method를 사용하면 객체 간 관계를 외부에서 신경 쓰지 않고, 내부에서 관리할 수 있다.

#### 1.2 캡슐화와 인터페이스 제공
- **캡슐화**를 통해, 외부에서는 객체의 내부 구현을 몰라도 필요한 인터페이스만 사용하여 객체를 생성할 수 있다. 
- `Cafe.create_with_location()` 메서드는 `Cafe` 객체와 `Location` 객체를 생성하는 과정을 **단 하나의 인터페이스로** 제공하여, 내부 구조를 몰라도 사용자가 쉽게 객체를 생성할 수 있게 한다.

#### 1.3 두 방식 비교

##### 1.3.1 `Cafe.create_with_location()` 방식

- **간단한 인터페이스**만으로 `Cafe`와 `Location` 객체를 동시에 생성하고 관계를 설정한다.
- 내부 구현을 몰라도 `Cafe` 객체를 생성할 수 있다.

```python
class Cafe(db.Model):
    @classmethod
    def create_with_location(cls, cafe_name, lat, lng, num_tables=0):
        location = Location.create(lat, lng)
        new_cafe = cls(cafe_name=cafe_name, location=location, num_tables=num_tables)
        db.session.add(new_cafe)
        db.session.commit()
        return new_cafe

new_cafe = Cafe.create_with_location(cafe_name="Inha Technical College Cafe", lat=37.4563, lng=126.6523, num_tables=10)
```

##### 1.3.2 개별 객체 생성 방식

- `Location` 객체를 먼저 생성하고, 그 후 `Cafe` 객체를 생성하여 관계를 외부에서 직접 설정한다.
- 객체 간 관계 설정을 **외부에서 관리**해야 하므로, 코드가 길어지고 복잡해진다.

```python
location = Location(lat=37.4563, lng=126.6523)
db.session.add(location)
db.session.commit()
new_cafe = Cafe(cafe_name="Inha Technical College Cafe", location_id=location.id, num_tables=10)
db.session.add(new_cafe)
db.session.commit()
```



#### 1.4 결론
- **`Cafe.create_with_location()` 방식**은 **간결하고 유지보수가 용이**하다. 외부에서는 `Cafe` 객체만 생성하면 되며, 내부에서 `Location` 객체와의 관계를 자동으로 설정한다.
- **개별 객체 생성 방식**은 객체 간 관계를 외부에서 명시적으로 설정해야 하므로 **코드가 복잡해지고 관리하기 어려워진다**.
- **Factory Method** 패턴을 사용하여, **내부 구현을 몰라도 필요한 인터페이스만 사용**하도록 하면, 코드의 가독성과 유지보수성을 높일 수 있다.
