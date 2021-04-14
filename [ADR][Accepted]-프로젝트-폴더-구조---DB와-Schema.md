## 프로젝트 폴더 구조 - DB와 Schema

**2021-04-14**

### Status

Accepted

### Context

현재 프로젝트는 대부분 moedls 폴더에 
  * DB 테이블에 대한 정의
  * 요청/응답 Schema에 대한 정의
를 모두 포함

### Decision

* 새로운 폴더 `schema` 생성
* models : DB 테이블에 대한 정의
* schema : 요청/응답 Schema에 대한 정의

### Consequences

* 기존 프로젝트들 schema 폴더 생성 후, 천천히 하나씩 옮기기