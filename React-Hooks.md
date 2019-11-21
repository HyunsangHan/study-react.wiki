> 공식문서 : https://ko.reactjs.org/docs/hooks-intro.html

## Hook을 도입하게 된 이유들
- 컴포넌트 사이에서 상태와 관련된 로직을 재사용하기 어려웠다.
- 컴포넌트들이 복잡해졌다.
- Class가 진입장벽이 될 수 있다.

## useState
```js
const [count, setCount] = useState(0);
```
여기서 `useState`가 바로 Hook이다.
useState는 현재의 state 값과 이 값을 업데이트하는 함수를 쌍으로 제공합니다. 이 함수는 이벤트 핸들러나 다른 곳에서 호출할 수 있다. 이것은 class의 this.setState와 거의 유사하지만, 이전 state와 새로운 state를 합치지 않는다는 차이점이 있다.