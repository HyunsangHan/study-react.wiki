> 공식문서  
> https://ko.reactjs.org/docs/hooks-intro.html  
> 그 외 참고자료  
> https://dev-momo.tistory.com/entry/React-Hooks

## Hook이 뭐야?
- 함수형 컴포넌트에서 state와 LifeCycle을 사용할 수 있게 해주는 개념이다.
- 렌더만을 담당하며 Functional Component는 기존에 Stateless Component와 거의 비슷한 의미로 받아들여졌였는데, Hook의 등장으로 이 둘은 개념적으로 분리되게 된 셈이다. 

## Hook을 도입하게 된 이유들
- 컴포넌트 사이에서 상태와 관련된 로직을 재사용하기 어려웠다.(중복로직이 많았다)
- 컴포넌트들이 복잡해졌다. state를 재활용하기 위해 Wrapper Hell을 마주하는 경우가 생겼다.
- Class가 진입장벽이 될 수 있었다. 정확히는, this가 불편했다.

## useState
```js
const [count, setCount] = useState(0);
```

useState는 현재의 state 값과 이 값을 업데이트하는 함수를 쌍으로 제공합니다. 이 함수는 이벤트 핸들러나 다른 곳에서 호출할 수 있다. 이것은 class의 this.setState와 거의 유사하지만, 이전 state와 새로운 state를 합치지 않는다는 차이점이 있다. useState는 state를 함수 컴포넌트 안에서 사용할 수 있게 해준다.(함수형 컴포넌트를 사용하다가, 단지 state를 쓰기 위해 클래스형 컴포넌트로 바꾸는 일은 이제 안해도 된다.)

#### 특징
#### 사용법
- state의 수는 제한이 없기때문에 useState를 여러번 사용해도 됩니다.
- 일반적으로 일반 변수는 함수가 끝날 때 사라지지만, state 변수는 React에 의해 사라지지 않는다.

useState의 인자로 무엇을 넘겨주어야 할까요? useState()Hook의 인자로 넘겨주는 값은 state의 초기 값입니다. 함수 컴포넌트의 state는 클래스와 달리 객체일 필요는 없고, 숫자 타입과 문자 타입을 가질 수 있습니다. 위의 예시는 사용자가 버튼을 얼마나 많이 클릭했는지 알기를 원하므로 0을 해당 state의 초기 값으로 선언했습니다. (2개의 다른 변수를 저장하기를 원한다면 useState()를 두 번 호출해야 합니다.)

useState는 무엇을 반환할까요? state 변수, 해당 변수를 갱신할 수 있는 함수 이 두 가지 쌍을 반환합니다. 이것이 바로 const [count, setCount] = useState()라고 쓰는 이유입니다. 클래스 컴포넌트의 this.state.count와 this.setState와 유사합니다. 만약 이러한 문법에 익숙하지 않다면 현재 페이지의 끝에서 살펴볼게요.

컴포넌트가 렌더링할 때 오직 한 번만 생성되기 때문에 “Create”라는 이름은 꽤 정확하지 않을 수 있습니다. 컴포넌트가 다음 렌더링을 하는 동안 useState는 현재 state를 줍니다


useEffect는 컴포넌트가 마운트 되었을 때(componentDidMount), 컴포넌트가 업데이트 되었을 때(componentDidUpdate), 컴포넌트가 마운트 해제될때(componentWillUnmount) 세가지 경우의 라이프 사이클을 사용할 수 있습니다.

  useEffect(() => {
    API.getData()
      .then((response) => { setData(response) });
  }, []);

useEffect(() => func(), [count]); // count state가 변경될 때만 func 실행