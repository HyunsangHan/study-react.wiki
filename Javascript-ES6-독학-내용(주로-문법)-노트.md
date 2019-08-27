## 참고사항
- 이 노트는 나의 편의에 맞게 필요 부분만 적은 것이므로 자세한 내용보다는 핵심 위주임
- Inflearn에 있는 윤지수님의 무료강좌 `<모던 자바스크립트(javascript) 개발을 위한 ES6 강좌>`를 보고 필기한 내용임
https://www.inflearn.com/course/es6-%EA%B0%95%EC%A2%8C-%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8#
- 최소한, ES5를 아주 약간은 알고 있다는 가정 하에 참고하는 게 좋으

---

## ES6란?
ES6 === ES2015

## let과 const(var와 다른 점)
둘 다 var와 다르게 block level scope. let은 가변적, const는 불변적. (하지만 const도 아예 불변이라고 볼 수는 없음!)  
이제는 var를 쓰지 않음

## Closure
내부함수가 외부함수의 맥락(context)에 접근할 수 있는 것을 가리킴.  
초보개발자들은 종종 클로저 상황 때문에, 의도하지 않았던 실수를 하기도 하는데 let을 쓰면 이런 상황을 겪지 않을 수 있음

## Immutable array
```ES6
const list = ["apple", "orange", "watermelon"];
list.push("banana");
```
하면 기존 list에 banana가 아예 들어가버림.(const임에도 불구하고!)
반면에 concat을 이용하여 아래와 같이 작성하면 아예 새로 복사를 떠서 넣으니까 원본 훼손 없음
```ES6
const list = ["apple", "orange", "watermelon"];
const listNew = [].concat(list, "banana")
```

## ES6의 새로운 메서드들
> (가정: str이라는 문자열을 예를 들어 "Hello, Hyunsang"이라고 선언 및 초기화해뒀다고 치자)  

Hello로 시작하는 문자열인지 확인
```ES6
str.startsWith("Hello")
```
Hyunsang으로 끝나는 문자열인지 확인
```ES6
str.endsWith("Hyunsang")
```
H를 포함한 문자열인지 확인
```ES6
str.includes("H")
```
* 참고로, 모두 boolean을 반환함

## for 반복문
- for
- forEach
- for in (권장하지 않음)
- for of (forEach와 비슷함 사실)
  * for of는 str에 사용할 경우, 한글자씩 뜯어줌

## Spread operator
스프레드 연산자 혹은 펼침 연산자. 별 게 아니라, 말 그대로 그냥 펼쳐주는 것.
```ES6
let pre = ["apple", "orange", 100];
let newData = […pre];
```
위 두 가지를 각각을 콘솔찍어보면 같게 찍힘  

하지만 === 관계는 아님!! 즉, immutable array라는 뜻(concat과 마찬가지)  

spread operator는 심지어 배열 중간에 낑겨넣을수도 있음

함수 매개변수에 여러개 할당할 때도 많이 쓴다. 아래의 예시를 보자.

```ES6
function sum(a,b,c) {
   return a+b+c;
}
let pre = [100, 200, 300];
console.log(sum(…pre));
```
결과: 600

## from
가짜배열도 진짜배열로 만들어주는 것
```ES6
myNewArray = Array.from(myArray) //여기서 myArray는 가짜배열
```

## map
배열요소 하나하나 꺼내서 뭔가를 하려할 때 씀
```ES6
let newData = prevData.map(value => {value + "!"});
```
위와 같이 하면 모든 요소의 값에 !가 붙어서 나옴

## Destructuring Array
```ES6
let data = ["a", "b", "c", "d"]
let [wow,,now] = data;
```
콘솔 찍어보면? wow는 a, now는 c로 찍힘

## Destructuring Object
내가 이미 React에서 자주 써왔던 비구조화할당임

## Destructuring 활용 - 파싱
이미 사용해왔던 내용들은 필기 생략..  
그 외 아래와 같은 활용도 가능함
```ES6
function getNewsList([,{newslist}]) {
  console.log(newslist);
}
```

## Destructuring 활용 - 이벤트객체 전달
이벤트객체 그대로 받아오지 않아도, Destructuring을 활용하면 이벤트객체 내의 target만 받아올 수도 있게 됨
```ES6
document.querySelector("div").addEventListner("click", function({target}) {
  console.log(target.innerText)
});
```

## Set
이미 우리가 아는 그 set과 같음. 중복을 불허하는 것.
```ES6
let mySet = new Set();
```
위와 같이 인스턴스 만드는 형태로 선언해야함.

```ES6
mySet.has("hi");
```
위와 같이 쓰면, hi가 있는지 boolean을 반환

```ES6
mySet.delete("hi");
```
위와 같이 쓰면, hi를 삭제

```ES6
mySet.add("hi");
```
위와 같이 쓰면, hi를 추가

## WeakSet
set이랑 비슷한데, 다만, 레퍼런스가 있는 객체만 저장 가능하다.
(가비지컬렉션 대상이 아닌 경우만)

## Map, WeakMap
Array용이 set이라고 한다면, object(key-value형태)용이 map이라고 볼 수 있음

## Template처리
JSON으로 받아온 데이터를 이용해서 DOM의 텍스트를 조작(추가)하고 싶을 때 아래와 같은 문법으로 손쉽게 처리 가능
```ES6
const template = `<div>환영합니다 ${data[0].name}님</div>`
```
* [참고] \`은 `backtick`이라고 부른다

## 이후 더 업데이트 예정!!