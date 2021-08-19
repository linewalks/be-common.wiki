### 2021-08-18

### Status

Rejected

### Context

- pycodestyle과 회사 내규에 따라 4-space indent와 2-space indent를 혼용

  - 2-space indent: 기존의 4-space 규칙을 변경

  - 4-space indent: list, dictionary, tuple, function parameter 등에서 예외적 사용

    ```python
    example_dict = {
        "key1": "value1", # 4-space indent
        "key2": "value2",
        "key3": "value3"
    }
    
    def example_func(
        paramter1, # 4-space indent
        paramter2,
        paramter3
    ):
    ```

- 4-space indent와 2-space indent를 나눌 이유가 있는지 논의 필요



### Decision

- 기존 방식 유지 찬성
  - list, dictionary, tuple, function parameter 등을 한 눈에 파악하기 좋음(괄호의 짝을 찾기 쉬움)
  - 이미 위의 자료형에는 4-space를 사용하기 때문에, 실제 코드를 치는 데에 익숙하지 않음
  - 사내 프로젝트의 코드 수정이 필요 없음
- 모든 곳에 2-space indent 적용 찬성
  - 신입 사원의 입장에서 회사 convention에 익숙하지 않을 땐, 통일된 규칙을 안내받는 것이 좋음
  - Nested된 자료형 경우(ex. json), 한 row에 대한 코드의 길이가 짧아짐
- 기존의 방식에 찬성하는 경우가 많으므로 변경 불필요



### Consequences

- 기존의 방식 유지