<Scope>

ES2015 == ES6

let과 const - block level scope

closure

const의 특성과 immutable array -
const list = [“apple”, “orange”, “watermelon”];
list.push(“banana”);
하면 바나나가 들어감.(영구적으로. const임에도 불구)
반면에 list2 = [].concat(list. “banana”)라고 하면 아예 새로 복사를 떠서 넣으니까 원본 훼손 없음

ES2015의 새로운 메서드들
str.startsWith(“Hello”)
str.endsWith(“Hyunsang”)
str.includes(“H”)
*모두 boolean을 반환

for, forEach, for in(권장하지 않음), for of(forEach와 비슷함 사실) - for of는 str도 뜯어줌

spread operator(그냥 펼쳐주는 거임)
let pre = [“apple”, “orange”, 100];
let newData = […pre];
콘솔찍어보면 같게 찍힘
하지만 === 관계는 아님. 이뮤터블어레이라는 뜻(concat과 마찬가지)
얘는 배열 중간에 낑겨넣을수도 있음 심지어
함수 매개변수에 여러개 할당할 때도 많이 쓴다.
function sum(a,b,c) {
   return a+b+c;
}
let pre = [100, 200, 300];
console.log(sum(…pre));
결과: 600

from메서드 -
진짜배열로 만들어주는 것
myNewArray = Array.from(myArray) //가짜배열

map -
배열요소 하나하나 꺼내서 뭔가 하기
let newData = prevData.map(value => {value + “!”});

Destructuring Array
let data = [“a”, “b”, “c”, “d”]
let [wow,,now] = data;
콘솔 찍어보면? wow는 a, now는 c로 찍힘

Destructuring Object
우리가 이미 자주 쓰는 일반적인 비구조화할당

Destructuring 활용 - 파싱
이미 알던 내용
+)
function getNewsList([,{newslist}]) {
console.log(newslist);
}

Destructuring 활용 - 이벤트객체 전달
이벤트객체 그대로 받아오지 않아도 이벤트객체 내의 target만 받아올 수도 있게 된다.
document.querySelector(“div”).addEventListner(“click”, function({target}) {
console.log(target.innerText)
});

set
우리가 아는 그 셋. 중복불허하는 것
let mySet = new Set();
이런 식으로, 인스턴스 만들듯이 선언해야함.
mySet.has(“hi”); 이렇게 쓰면 hi가 있는지 boolean을 반환
.delete(“hi”)를 쓰면 그걸 지워줌
.add는 넣어주는 애고

WeakSet
set이랑 비슷한데, 다만, 레퍼런스가 있는 객체만 저장 가능하다
(가비지컬렉션 대상이 아닌 경우만)

Map, WeakMap
어레이용이 set
오브젝트(key-value형태)용이 map이라고 볼 수 있다

Template처리
JSON으로 받아온 데이터를 이용해서 DOM의 텍스트를 조작(추가)하고 싶을 때 손쉽게 가능
const template = `<div>환영합니다 ${data[0].name}님</div>`

