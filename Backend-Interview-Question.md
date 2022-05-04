#### python 으로 파일관리용 apiserver 를 만든다 가정하고, 어떻게 만들건지 최대한 많이 서술해 보시오.

서버  
웹서버(nginx) -> wsgi -> framework -> DB  구조가 나와야 함.

인증  
세션&쿠키 방식  vs  token 방식(jwt)  -> stateless 관련 이야기가 나와야 함.  

배포 자동화는 어떻게?

### 개발환경 관련
- python 가상환경 어떻게 사용중인지. 왜쓰는지? 버전관리등.. 다양한 이유로.


### 일반
#### ORM 과 query mapper 의 장단점을 논해보시오.

#### unicode 와 utf-8 이 무엇인지 설명해보시오.

#### dict 구조의 입력, 검색의 time complexity 질문.
- O(1)
#### O(1) 이 아닌경우를 설명.
- collison 유도
#### collision 해소하기 위한 방법은?
- linked-list, 다음위치 다시 찾아가는 방법


### python
#### python 의 특별 메소드 중에 써본것을 설명해보시오.

#### python tuple, list 의 차이, 용도를 설명해 보시오. python dict 의 키값으로 사용할 수 있는 데이터 타입을 나열해보시오.
- immutable, mutable
- hashable, unhashable 

#### python dict, set 의 차이, 용도를 설명해 보시오.
- key - value, key only
- 값 검색, membership test

#### python yield 키워드의 하는일을 설명해 보시오.
- generator : 주로 대용량 데이터를 한줄씩 처리할 때 사용.
- coroutine : 주로 async 한 일을 처리하기 위해 사용.

#### python decorator 와 closure 에 대해서 설명.


### celery + rabbitmq
#### 워커가 한개인 상황에 아래코드를 실행하면 실제 실행 순서는?
```
apply_async(countdown=100) # A
delay() # B
```
- B, A
  워커가 한개뿐이라 해도 메인프로세스가 알아서 A 는 100초후에 워커에게 일을 시킴.  
#### countdown=100 초로 task 실행후 워커가 죽었다가 10분후에 살아나면 해당 task 는 어떻게 될까?  
- 즉시(가능한 빠른 시간에) 실행됨. 기본적으로 과거에 실행되었어야 할 task 들은 워커가 다 처리함.

## Django

#### Django query cache 에 대해서 설명해보시오. exists() 활용에 대해서.
```
def get_qs():
  qs = Mod.objects.filter(**kwargs)
  if qs:
    print('exists!')
    # print(qs)

```
이 코드의 문제점을 설명해보시오. -> exists() 유도  
주석을 푼 케이스에서는 코드를 어떻게 수정할 것인가? -> lazy evaluation 유도  
쿼리는 몇번 실행 되는가? (query cache)

#### Migration 이란?

#### 피보나치 문제
##### fib(n) 을 재귀를 이용해서 구현해 보시오.
##### (메모이즈를 안썼다면) `해당코드는 fib(40) 정도도 제대로 실행이 안되는데` 이유를 설명하고 고쳐보시오.
- fib(3), fib(4) 등이 여러번 실행됨을 설명하고, 메모이즈(캐쉬)를 통해서 해결함을 설명해야함.

##### (메모이즈를 썼다면) `해당코드는 fib(10000) 쯤 되면 에러가 납니다.` 이유를 설명하고 고쳐보시오.
- tail recursion 및 스택관련 답이 나와야 함.
- recursion 을 안쓰고 해결.
```
def fib2(n):
  p, c = 1, 1
  for i in range(2, n + 1):
      c, p = p + c, c
  return c
```
- tail recursion 을 사용하여 해결. (Cpython 은 tail call optimization 을 지원하지 않아서 안됨)
```
def fib3(n, prev, pprev):
    if n < 2:
        return n + prev
    return fib3(n - 1, prev + pprev, prev)  # 마지막 재귀호출 이후 아무것도 안하는 형태로 수정
```

</p></details>

#### 테스트 코드 작성 시, 외부모듈을 호출하는 경우 어떻게 할건지 이야기 해보시오.
- mocking 답변이 나와야 함.

#### 테스트 코드 작성 시, 현재시간 관련한 모듈은 어떻게 테스트 하는지 설명하시오.
- mocking, freeze_time 등 현재시간을 모킹하는 내용이 나와야 함.

#### python GIL 에 대해서 설명해 보시오.
- 여러 쓰레드가 하나의 python object 에 동시에 접근 못하게 하는 것.

#### python GIL 의 장단점은?
- 장점: 개발이 쉽다.
- 단점: 대답에 따라 자연스럽게 대화 유도.

#### GIL 의 단점에도 불구하고, django, flask 등 api 기반 개발이 활발한 이유는?
- 대부분의 api 들은 DB, FILE, requests등 I/O 요청이 많고 이는 GIL 과 관계가 없기 때문.
- cpu bound job 은 다른 방법을 통해서 해결. (멀티 프로세스, asyncio, 셀러리 등)

#### 코루틴 및 asnyc 주제