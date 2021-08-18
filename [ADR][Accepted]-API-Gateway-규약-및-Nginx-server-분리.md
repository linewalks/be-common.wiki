**2021-08-18**

### Status

Accepted

### Context
- MSA(Microservices Architecture) 전환을 위해 Api Gateway의 설정 필요
- 현재 Nginx가 Clue-API 배포에 종속되어 있음 (배포시 같이 배포됨)
- 각각의 서비스 재배포가 다른 서비스에 영향을 끼치지 않도록 하기 위해 Nginx server 분리가 필요


### Decision
- 현재 CLUE와 Nginx와 같이 배포가 되면서 필요하지 않은 배포 코스트 소요
- client에서 각각의 어플리케이션에 분할된 엔드포인트가 아닌 통일된 엔드포인트로 접근
- rounting key를 설정 시 각각의 기능을 표현 할수 있고 겹치지 않도록 명확한 엔드포인트 설정 필요
- Client 부분도 Nginx에서 관리 할 수 있도록 함


### Consequences

- CLUE-API에서 분리하여 독립적인 Nginx repo를 생성해서 관리