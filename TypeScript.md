## 형식
* `string`
* `number`
* `boolean`
* `[]`

  배열인 경우
  ```ts
  let arr: number[] = [1,2,3];
  let arr: Array<number> = [1,2,3];
  ```
  위의 두 경우는 같이 사용된다.

  길이가 고정된 튜플의 경우 각 요소의 타입이 지정된 배열로 정의할 수 있다.
  ```ts
  let arr: [string, number] = ['hi', 10];
  ```
* `{}`
* `null`
* `undefined`
* `any`

  아무 타입이나 지정되는 형식으로, 사용을 지양하는 것이 좋다.
* `unknown`

  어떤 형이 들어올 지 모를 때 사용할 수 있다. `any`와 달리 들어온 값에 따라 형식이 지정된 후

  아무 변수에나 들어갈 수 없기 때문에 어떤 형식이 들어올 지 모를 때는 `any`보다는 `unknown`을 사용하는 것이 좋다.
* `void`
  변수에는 `undefined`와 `null`만 할당하며 함수는 리턴 값이 없음을 지정한다.
* `never`
  끝까지 실행되지 못하는 함수를 의미한다.
* `enum`

### union type
```js
type MyType = string | number
```
이렇게 내가 타입을 만들어서 사용할 수도 있다.<br>
union type 또한 새로운 형식의 type이기 때문에, 연산 등에 제약이 생긴다.<br>
이런 형식을 사용할 때는 narrowing이라는 절차를 통해 경우에 따른 동작 설정을 할 필요가 있다.<br>
## 함수
`function`에는 인자가 들어가는 괄호 뒤에 리턴 형식을 지정해줄 수 있다.<br>
type이 지정된 함수 파라미터는 반드시 들어가야 한다.<br>
optional한 인자를 사용하고 싶다면 `?`를 이용하면 된다.<br>
```ts
function 함수(인자?: number) {}
function 함수(인자: number | undefined) {}
```
여기서 `?`는 아래 `undefined`를 허용하는 것과 같다.<br>
인자의 상태가 `optional`하거나 여러 종류의 인자가 들어올 수 있는 경우 `narrowing`을 해야한다.<br>
<br>
`narrowing`은 `in`, `typeof` 등 여러 방법을 통해 상황을 확정지어주면 가능하다.
`assrtion`을 사용할 수도 있다.
```ts
let array :number[] = [];
array[0] = x as number; // <number>array[0];
```
위의 "as number" 부분이 `assertion` 문법으로, `narrowing`할 때 사용하며<br>
무슨 타입이 들어올 지 확신이 있을 때 사용한다.<br>