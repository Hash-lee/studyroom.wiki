## {}
변수는 중괄호 `{}`를 이용해서 사용할 수 있다.<br>
단, style은 `{ {이름: "값"} }`와 같이 사용할 수 있다.<br>
`-`기호는 빼기 기호로 인식하므로 `camelCase`로 사용할 것.<br>
이벤트 리스너를 할당할 때도 `onClick` 등에 `{ 함수 }`를 할당하는 형태로 동작을 설정할 수 있다.<br>
<br>
## HTML
React에서의 HTML 구조는 `return` 뒤(괄호)에 나열된다.<br>
Vue와 마찬가지로 하나의 App 또는 Component는 하나의 태그 안에 구조를 갖는다.<br>
`return` 뒤의 HTML 값은 2개 이상의 최상위 태그를 병렬적으로 가질 수 없다.<br>
구조상 병렬이 필요하다면 react에서는 `<></>`로 묶어서 사용할 수 있다.<br>
## state
자료를 잠시 저장하고 호출해서 사용할 때는 자바스크립트와 같이 변수를 사용하면 된다.<br>
React에서 자료를 보관하려면 `useState`를 이용해 state를 이용할 수 있다.<br>
state를 사용하기 위해서는 우선 `useState`를 import하고, `useState(자료)`로 변수에 이를 할당하여 사용한다.<br>
할당할 때는 `let [a, b]`와 같은 모양으로 할당을 하는데, 여기서 `a`는 `useState`안에 적은 자료이고<br>
`b`는 state를 변경할 때 사용하는 함수이다.<br>
`b`라는 함수는 react가 상태 업데이트 등을 위해 내부적으로 만들어지는 함수는 직접 사용할 일은 별로 없다.<br>
state는 변경 사항을 반영하여 리렌더링을 하기 위함이므로 자주 변경될 것 같은 데이터를 state로 관리하는 것이 좋다.<br>
state를 변경할 때는 state 변경 함수`b`를 사용하고, 함수 인자로 변경될 정보를 입력하면 된다.<br>
<br>
## component
1. 대문자로 시작하는 `function`을 만든다.<br>
2. `return`에 html 담기<br>
3. `<함수명></함수명>` 또는 `<함수명/>` 기입한다.
<br>
컴포넌트를 이용하면 state를 가져다쓰는 데 문제가 발생한다.<br>


## map 반복문
중괄호(`{}`) 안에 `list`등에 `.map()` 함수를 통해 원하는 html 데이터를 `return`값으로 받으면 반복된다.<br>
이 때 `map`함수에는 두 인자를 쓸 수 있는데, 첫 번째 인자는 `list`요소이고 두 번째 인자는 인덱스 값이다.<br>
<br>
## props
부모 component에서 자식 component로 자료를 전송하는 방법이다.<br>
방법은 컴포넌트를 불러오는 단계에서 아래와 같이 사용하는 것이다.<br>
```js
<Child propsData = { parentData }/>

function Child(props){
  return (
    <div>{ props.propsData }</div>
  )
}
```
reaact에서 state 공유는 부모에서 자식으로 단방향 전송만 가능하다.<br>
## class component
예전 react에서 사용하던 `class` component 문법을 만날 수도 있다.<br>
```js
class myComponent extends React.Component {
  constructor(props){
    super(props)
    this.state = {
      //object 형태로 state 저장
    }
  }
  render(){
    return (
      <div>내용내용</div>
      <div>{ this.state.원하는 자료 }</div>
    )
  }
}
```
위와 같은 방식으로 사용하였으며 `state`를 변경하기 위해선 아래와 같은 문법을 사용한다.
```js
()=>{this.setState({변경할state: 변경할 값})}
```
예전의 코드로 작성된 환경에서 통일성을 위해 작성하는 것이 아니라면 현재의 `function` 코드가 훨씬 직관적이다.<br>
<br>
## router
`react`에서 `router`는 `react-`
```ts
<Routes>
  <Route path="/" element={component}> <Route/>
  <Route path="/detail" element={ <Detail/> }>
    <Route path="member" element={ <Detail/> }>
  <Route/>


  <Route path="*" element={ 404 }> <Route/>

<Routes/>
```
와 같이 사용할 수 있다.<br/>
`Link`나 `navigation` 등은 상황에 알맞게 사용하면 된다.<br/>
nested router의 경우 `Outlet`과 함께 사용해서 페이지 일부에 특정 요소를 넣을 수 있다.<br/>
<br/>
parameter는 `useParams`를 이용해서 경로에 `:param`으로 설정한 `param`을 가져와서 사용하면 된다.