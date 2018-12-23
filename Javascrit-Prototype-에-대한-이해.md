### 모든 객체는 함수로 생성된다.
```javascript
var a = {};
var a = new Object();
```

### Object 도 함수다.
```javascript
typeof Object
"function"
```

### 객체는 constructor를 가지고, 자신을 생성한 함수.
```javascript
var aa = new a();
aa.constructor == a
true
aa.prototype
undefined
```

### 함수를 선언하면, prototype 이라는 객체도 만든다.
##### 이 prototype 또한 a로 부터 만들어졌지만(constructor), Object.prototype 체인을 따라간다.
```javascript
function a() {
  this.x = 'a 함수에 선언됨.';
}
undefined
a.prototype
{constructor: ƒ}
a.prototype.constructor == a
true
a.prototype.__proto__ == Object.prototype
```

### 객체는 __proto__ 를 가지고, 이는 자신을 생성한 함수의 prototype 이다.
```javascript
aa.__proto__ == a.prototype
true
```

> 여기까지를 말로 풀면 다음과 같다.  
함수를 선언하면, 즉시 새로운 객체 new Object() 를 만들고,  
constructor 를 자신으로 지정한 후 prototype 이라는 이름으로 가진다.  
이후 사용자가 객체를 추가로 만들면,그 객체에 __proto__ 라는 이름을 붙이고 prototype 을 가지게 한다.  
이것이 프로토타입 체인의 기본동작.  

#### isinstanceof?
<details><summary>넘어가도 무방</summary>
<p>

```javascript
function a() {};
var aa = new a();
a.prototype.constructor == a
true
aa.constructor == a
true
aa instanceof a
true
a.prototype instanceof a
false  // ???
```
이것은 isnistanceof 연산자는 prototype 체인을 비교하기 때문임.
```javascript
aa.__proto__ == a.prototype
a.prototype.__proto__ == Object.prototype
```
즉 이런 그림이 됨.
```javascript
a.prototype.constructor == aa.constructor
a.prototype.__proto__ != aa.__proto__
```

</p></details>

### 함수와 객체 정리
```javascript
function a() {
  this.x = 'a 함수에 선언됨.'
}
a.prototype.x = 'a prototype 에 선언됨.'

var aa = new a();
aa.__proto__.x
'a prototype 에 선언됨.'
aa.x
'a 함수에 선언됨.'
```

#### 함수를 선언하면 constructor 라는 함수도 가지고 이는 Function 이다.
```
a.constructor == Function
true
```