### 2022-04-12

### Status

Accepted

### Context

- 서버간 통신과 FE - BE간 실시간 통신을 위해 Websocket 서버가 도입됨(이하 ws 서버)
- 서버간 통신의 ws 서버 Path와 FE - BE간 실시간 통신을 위한 ws 서버 Path의 구별 및 정의가 필요함

### Decision

- FE - BE간 실시간 통신 ws 서버의 Path는 /ws-{repo명}으로 한다.
- 서버간 통신용 ws 서버의 Path는 /s2s-{repo명}으로 한다.
- 이때 repo명은 ws 서버를 실행하는 api repo의 이름을 말한다.


### Consequences

- 현재 존재하는 ws 서버들의 Path를 ADR에 따라 변경한다.
- 이후 개발하는 ws 서버들의 Path를 ADR에 따라 결정한다.

