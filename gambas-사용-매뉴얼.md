## 개요

- gambas는 configuration을 정의한 cfg, json 등의 key가 올바르게 포함이 되었는지 확인을 하기 위한 package입니다.

### 예시

- default.cfg와

  ```python
  MY_BREAKFAST=""
  MY_LUNCH=""
  MY_DINNER=""
  ```

  target.cfg가 있을 때,

  ```python
  MY_BREAKFAST="salad"
  MY_LUNCH="gambas"
  ```

  target.cfg에서 누락된 `MY_DINNER` key로 인해, gambas를 이용하면 다음의 에러를 확인하실 수 있습니다.

  ```
  KeyError: 'MY_DINNER not in target.cfg'
  ```

## local

```
> pip install gambas==0.0.3
```

```
> gambas -d {default config file path} -t {target config file path} 
```



## deploy

### Docker

- Dockerfile에서 gambas를 이용하여 key validation을 합니다.
  - build test하는 과정에서 key가 누락되면 KeyError가 납니다. 
- ex) Dockerfile_api
  - Dockerfile에는 layer의 개념이 있으며, 이에 따라 재build시 caching data를 쓰기 때문에 예시의 순서를 권장합니다.
```dockerfile
FROM brunneis/python:3.8.6-ubuntu

# .. download and set environment of linux os ..

RUN python3 -m pip install --upgrade pip && python3 -m pip install gambas==0.0.3

# .. download clue repository and packages / set config / run the project / etc.

RUN gambas -d main/clue_api.default.cfg -t main/clue_api.cfg
```



## Reference

- http://github.com/linewalks/gambas

