## python 으로 파일관리용 apiserver 를 만든다 가정하고, 어떻게 만들건지 최대한 많이 서술해 보시오.

네트웍 대역
스위치 혹은 방화벽등

서버
웹서버(nginx) -> wsgi -> framework -> DB

인증
ID/PW, token

모니터링
로그 수집, dashboard

문서화
swagger

배포자동화

## 일반
### ORM 과 query mapper 의 장단점을 논해보시오.

### unicode 와 utf-8 이 무엇인지 설명해보시오.

## python
### python 의 특별 메소드 중에 써본것을 설명해보시오.

### python tuple, list 의 차이, 용도를 설명해 보시오.
- immutable, mutable
- hashable, unhashable

### python dict, set 의 차이, 용도를 설명해 보시오.
- key - value, key only
- 값 검색, membership test

### python yield 키워드의 하는일을 설명해 보시오.
- generator : 주로 대용량 데이터를 한줄씩 처리할 때 사용.
- coroutine : 주로 async 한 일을 처리하기 위해 사용.

### python decorator 와 closure 에 대해서 설명.

### celery 를 사용할 때 주의할 점.

### 

## Django

### Django query cache 에 대해서 설명해보시오. exists() 활용에 대해서.

### Migration 이란?