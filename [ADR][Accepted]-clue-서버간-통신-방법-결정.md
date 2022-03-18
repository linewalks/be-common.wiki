## clue 서버간 통신 방법

**2022-03-18**

### Status

Accepted

### Context

clue를 MSA 구조로 수정함에 따라서 서버간의 data 통신이 필요

RestAPI,  Grpc, SocketiO각각의 통신 속도를 측정하고 비교하여서 최종 결정



### Decision

#### 통신 속도 측정 결과

| 전송 데이터               | RestAPI  | Grpc     | SocketiO |
| ------------------------- | -------- | -------- | -------- |
| cohort_info               | 2.117ms  | 0.164ms  | 0.674ms  |
| cohor_list (length=10)    | 2.179ms  | 0.1997ms | 0.981ms  |
| cohor_list (length=100)   | 2.853ms  | 0.514ms  | 3.676ms  |
| cohor_list (length=1000)  | 8.438ms  | 2.781ms  | 31.2ms   |
| cohor_list (length=10000) | 60.102ms | 25.26ms  | 281.52ms |

```python
# 전송 데이터 형식
cohort_info = {
   "cohort_id": 0,
   "cohort_name": "string",
   "done": "string",
   "generated_time": "string",
   "person_count": 0,
   "state": 0,
   "total_state": 0
}

cohort_list = {
   "list": [
       cohort_info
       for _ in range(100)
   ],
   "page": 0,
   "total_length": 0
}
```



성능 

- Grpc 가장 성능이 좋음
- SocketiO RestAPI 빠르지만, 전송 데이터가 커질수록 효율이 떨어짐
  - 느려지는 원인을 확인 필요
  - 서버간 통신에는 큰 데이터를 송수신 하는 경우는 거의 없음
- RestAPI 데이터가 작은 구간에서 제일 속도가 떨어짐

코딩 효율

- Grpc 개발 코스트가 가장 많이 소요됨
- Comparison에서 SocketiO 도입해 놓았기에 중간 정도의 코스트 소요
- RestAPI 개발 코스트가 가장 적음

### Consequences

- clue 프로젝트 서버간 통신으로 SocketiO 결정