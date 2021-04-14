## python parameter가 많은 함수 호출 작성 방법

**2021-04-14**

### Status

Accepted

### Context

pycodestyle에서는 다음과 같은 형태의 함수 호출을 모두 허용

```python
# 전자
some_function(param1,
              param2,
              param3)

# 후자
some_function(
    param1,
    param2,
    param3
)
```

통일하거나 우선 순위 설정 필요

### Decision

* 전자가 가독성이 더 좋다는 의견
* 전자의 경우, 함수 이름이나 할당하는 변수 명이 수정될 경우, indent를 바꿔줘야함
* 함수 이름이나 패러미터 이름이 길어지는 경우, 전자는 행 길이 제한을 넘어서기 쉬움
* 가독성을 고려해도 전자가 후자에 비해 불편한 점이 있음
* 후자를 우선적으로 사용하도록 (특별한 이유가 없다면)



### Consequences

* 기존 코드를 바꾸지는 말고, 수정하게된다면 하나씩 바꾸기