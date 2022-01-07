### 2022-01-07

### Status

Accepted

### Context

- Flask 2.0이 업데이트됨
- 업그레이드하면 현재 코드들에서는 에러가 나며 실행이 안됨.
- [이슈](https://github.com/linewalks/be-common/issues/43)에서 진행
  - 2.0으로 업그레이드 여부, 해결 방법 결정 필요

### Decision

- 2.0으로 업그레이드 한다.
- 이슈의 글 중, `flask_apispec으로 Flask 2.0.x에 대비하기` 부분을 적용하여  해결

### Consequences

- 기존 프로젝트의 패키지를 업데이트하거나, 새로운 프로젝트를 셋팅할 때 Flask 2.0 적용
