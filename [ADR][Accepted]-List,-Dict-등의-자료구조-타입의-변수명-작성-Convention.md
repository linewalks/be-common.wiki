### 2022-01-07

### Status

Accepted

### Context

- 변수명 선언시(특히 list 자료형의 변수), 복수형을 사용하는 경우 또는 `_list`의 suffix를 붙여 쓰는 경우가 혼용되고 있음

ex)
```python
# concept id의 list 변수명
concept_ids = [1, 2, 3]
concept_id_list = [1, 2, 3]
```
이를 통일할 필요가 있다고 판단 후 논의

### Decision
- `_list` suffix를 쓰는 경우
  - 다른 자료구조는?
     - dictionary의 경우는 `_dict`을 suffix로 붙이면 됨
     - np.array의 경우는 `_array`을 suffix로 붙이면 됨
  - 위와 같이 쓰면, 어떤 자료구조 형인지 확인하기가 좋음
- 복수형을 쓰는 경우
  - 복수형을 쓰기 헷갈리는 경우가 있음, 이는 `_list`를 씀으로써 해결됨
    - indice -> index_list
    - data -> data_list
- nested 구조의 변수 경우
  - 다음의 경우가 있을 수 있음
    ```python
    person_dict_list = [
        {
           "name": "test_name_1",
           "age": 20
        },
        {
           "name": "test_name_2",
           "age": 30
        }
    ]
    ```
    이 때 `person_dict_list` 대신, 요소를 설명 가능하도록 하는 변수명으로 명시

    따라서, `person_info_list` 등으로 나타낼 수 있음


### Consequences
- `_list`, `_dict` 등의 suffix 활용하여 변수명 선언