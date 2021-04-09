
## PEP8 (pycodestyle)

일부 예외를 제외하고 PEP8(pycodestyle)을 따릅니다.

[PEP8](https://www.python.org/dev/peps/pep-0008/) <br>
[pycodestyle pypi](https://pypi.org/project/pycodestyle/)


#### 예외 사항
* 들여쓰기(indentation): space 2
* 1행 최대 문자 수: 120
* 예외 처리 규칙
  * E111 indentation is not a multiple of four
  * E114 indentation is not a multiple of four (comment)
  * E402 module level import not at top of file
  * W503 line break before binary operator

* IDE 설정
```
--max-line-length=120
--ignore=E111,E114,E402,W503
```

## 추가 규칙

* 문자열 quote: "(double quote)
  * 불가피한 경우가 아니라면 항상 " 사용
* 변수를 string으로 변환할 때: f-string
  * f-string이 .format보다 빠름