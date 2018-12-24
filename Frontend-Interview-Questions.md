## Javascript

#### Strict mode 에 대해서 설명.
<details><p>

- var 변수 생략 불가.
- object, function delete 불가.
- 예약어 변수 사용 불가.
- eval 함수 사용 불가.
</p></details>

####  javascript apply, call, bind 함수에 대해서 설명
<details>
<p>

##### apply, call - this 를 변경해서 호출.   
```javascript
var a = {};
function add_x(v) {
  this.x = v;
};
add_x.call(a, 1);
a.x = 1;
```

##### 함수를 빌리는데 사용.
```javascript
Math.max(1, 2, 3);
3
var a = [5, 2, 3, 7, 1, 6];
Math.max(a); // error
Math.max.apply(null, a);
7
```

2. bind - this 를 변경 함.
</p></details>

#### 이벤트 루프, 호출스택
<details><p>

일종의 무한루프.  
자바스크립트 코드는 기본적으로 콜스택에 탑재된 후 실행된다.  
비동기 호출의 경우 호출은 콜스택에 쌓여서 호출되고 일정시간이 지난후 완료되면, 콜백함수가 태스크 큐에 쌓인다.  
이벤트 루프는 콜스택이 비어있는지 확인 후 태스크 큐에서 하나씩 호출스택으로 밀어 올린다.
</p></details>

#### 클로저, 실행 컨텍스트
<details><p>
자바스크립트는 시작할 때 전역 컨텍스트를 가짐.  
새로 함수 호출할때마다 함수 컨텍스트를 만들고, 함수가 종료되면 해당 컨텍스트도 삭제함.  
클로저는 예외적으로 컨텍스트가 삭제되지 않는 경우.  
</p></details>

####  재귀와 tail recursion
<details><p>

##### 피보나치 수열
- fibo(100) 일때 발생할 수 있는 현상. 호출횟수 엄청나게 큼.
- 해결책 - memoization, 재귀 형태 단일 재귀로 변경.

##### n 까지의 합
- sum(10000000) 쯤 되면.. stack error 발생
- 해결책 - tail call recursion
</p>
</details>

## 웹 개발 전반
#### SPA(Single Page Application) 을 위한 기술
<details>
<p>

1. link, form submit Spa 아님
2. Ajax 방식 - History 관리 안됨
3. Hash(#) 방식 - History 관리도 됨
4. Push State 방식 - History 관리도 되고, SEO 도 됨
 ( pushState 메소드는 주소창의 URL을 변경하고 URL을 history entry로 추가하지만 요청하지는 않는다.)
</p></details>

####  자동 검색창 등의 구현 시 서버의 부담을 줄이는 방법 (debouncing)
<details><p>

```javascript
var timer;
function search(keyword) {
  if(timer) clear(timer);
	
	timer = setTimeout(function() {
	  call_search_api(keyword);
	}, 200);
}
```
</p></details>

#### 쿠키와 세션 을 이용한 로그인.
<details><p>
</p></details>

#### Http 상태 코드
<details><p>

200 ok  
301 Moved Permanently  
400 Bad Request  
404 Not Found  
500 Internal server Error  
</p></details>

## 웹 보안
#### cors란?
<details><p>
다른 도메인으로 script 를 이용한 호출을 하는 것을 브라우저가 막도록 되어있고,
이것을 허용하는 규약.
</p></details>

#### csrf 란?
<details><p>

서버 해킹 없이 취약점을 이용한 공격, 희생자의 권한을 도용하는 공격.  
누군가 로그인 되어있는 피시에 피싱사이트로 접속하도록 유도. 
이때 피싱사이트 = csrf, 피싱사이트로 유도케한 방법은 xss 가 될 수 있다.
</p></details>

## ES6
- default parameter
- template literal `(back-ticked)
- destructuring assignment
- classes
- modules
- iterator, for-of
- generator