### 2021-11-03

### Status

Accepted

### Context

- 프로젝트마다 사용하는 cfg 파일 이름이 다 다름.
- 설정 파일 template의 이름은 `default.cfg`는 동일해 어떻게 바꾸어야할지 README를 반드시 봐야함

### Decision

- 설정 파일 template의 이름은 실제 설정 파일 이름과 확장자 사이에 default를 붙이기

```
env.cfg -> env.default.cfg
pytest.ini -> pytest.default.ini
```

- flask 설정 파일의 이름은 Repository의 네이밍을 따라가도록
  - dash(-)는 underscore(_)로 변경

```
CLUE-API
  * clue_api.cfg
  * clue_api.default.cfg

SOME-REPO-WITH-LONG-NAME
  * some_repo_with_long_name.cfg
  * some_repo_with_long_name.default.cfg
```



### Consequences

- 배포와 함께 작업되어야하니 차주부터 천천히 적용
