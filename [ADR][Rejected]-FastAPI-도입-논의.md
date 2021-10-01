## FastAPI 도입 논의
**2021-06-09**

### Status

Rejected

### Context

- [FastAPI](https://fastapi.tiangolo.com/ko/) 프레임워크 등장
- 응답 속도, 코딩 속도 측면에서 훨씬 이점이 있다고 함
- `CDM-API`에서 `CDM-Extractors` 분리하는 작업을 하며 한 번 확인해볼 여유와 필요 생김

#### 조사 내용
- `flask-sqlalchemy`와 같은 DB Connection Library 미존재 (존재하나 미약)
- `flask_apispec`과 같은 스웨거 기본 지원
  - `pydantic` 라이브러리를 이용하여 `marshmallow`보다 성능면에서 우월
  - Request Schema의 경우 router함수에서 바로 정의 가능
```python
@router.get("/some-uri")
def some_func(param1: int = 1023):
  pass
```

### Decision

- 아직 사용자가 많지 않아 라이브러리가 부족함
- 필요한 것들을 직접 만들어야할 가능성이 높음
- 현재 일정상 그럴 여유가 없다고 판단
- **기존처럼 `Flask` 계속 이용**

### Consequences

* 없음