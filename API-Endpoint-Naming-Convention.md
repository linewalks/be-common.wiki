
## URL

* `/api`는 항상 앞에 위치
* `/`로 끝나지 않게
  * `/?param1=value` 형태 금지
* `kebab-case` 사용
  * `-(dash)` 사용
  * `_(under score)` 사용 금지
* 소문자만 사용

## Request Parameter

* `snake_case` 사용
* 소문자만 사용
* array 타입의 경우 복수형 변수명 사용
  * 예: `concept_set_ids`, `parameters`

## Response

* json 형태
* camelCase 사용
  * Front-end가 사용하는 서버의 경우  
  * API 서버 용도에 따라 예외 가능
* 일반적인 경우, response의 최상위 object의 이름은 URL의 하위 2개 조합해서 사용
  * 예외
    * list, dict 등 개발자에게 혼란을 줄 수 있는 변수명이 생길 경우
    * 기타 예외의 경우, 주석 등으로 기록
```
/api/pathway/data
{
  "pathwayData": {}
}
```

### Format

* Pagination이 있는 List
  * 다음 필드를 포함
    * list: 페이징된 데이터가 들어갈 배열
    * totalLength: 전체 데이터의 길이
    * page: 현재 페이지
```
{
  "pathway": {
    "list": [],
    "totalLength": 300,
    "page": 3
  }
}
```
* Pagination이 없는 List
  * 이름 뒤에 List 붙이기
  * `{리스트 이름}List: []`
```
{
  "genderList": []
}
```
* 일반 오브젝트
  * 하나의 오브젝트가 전체 json이 되지 않도록
  * 풀어서 개별로 쓰지 않게
```
오브젝트 하나만 리턴될 경우
{
  "data": {
    "id": 253,
    "count": 123,
    "state": "done"
  }
}

다음과 같이 하지 않는다.
{
  "id": 253,
  "count": 123,
  "state": "done"
}

여러 오브젝트가 리턴될 경우, 다음과 같이 리턴
{
  "condition": {
    "personCount": 253,
    "usageCount": 23546
  },
  "drug": {
    "personCount": 11,
    "usageCount": 246
  }
}
```

