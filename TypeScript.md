##
`js`파일로 자동 변환
```bash
tsc -w
```
특정 파일 변환
```bash
tsc 파일명.ts
```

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
인자의 상태가 `optional`하거나 여러 종류의 인자가 들어올 수 있는 경우 narrowing을 해야 한다.<br>
<br>
## narrowing과 assertion
narrowing은 `in`, `typeof` 등 여러 방법을 통해 상황을 확정 지어주면 가능하다.
assrtion을 사용할 수도 있다.
```ts
let array :number[] = [];
array[0] = x as number; // <number>array[0];
```
위의 "as number" 부분이 assertion 문법으로, narrowing할 때 사용하며<br>
무슨 타입이 들어올 지 확신이 있을 때 사용한다.<br>
때문에 assertion은 주로 디버깅이나 특정한 상황에 유용하고 일반적으로는 `if`문을 사용한다.<br>
변수가 `array` 자료인지 확인하려면 `typeof`가 아닌 `Array.isArray()` 등의 방법을 써야한다.<br>
<br>
## type alias
type명이 너무 길면 변수에 해당 타입을 할당해서 사용할 수 있다.<br>
```ts
type MyType = string | number | undefined;
let myVar :MyType = "new type!";
```
특히 `object`를 다룰 때 다양한 항목에 따라 코드가 길어지는 것을 방지할 수 있다.<br>
<br>
TypeScript에서는 JavaScript에서 `const`에 할당된 `object`의 내부 항목이 바뀌는 것에 대해 에러를 발생시킬 수 있다.<br>
```ts
type StrictType = {
  readonly name: string
}
const myObect :StrictType = {name: "myName"};
myObject.name = "otherName";
```
단, TypeScript에서는 에러가 발생하고 있지만 실제 JavaScript에서의 변환이 막히지는 않는다.<br>
<br>
`type`으로 선언한 형식 또한 다시 `type`을 사용하거나 union type으로 설정할 수 있다.<br>
```ts
type PositionX = {x: number};
type PositionY = {y: number};

type Position = PositionX & PositionY;
```
위와 같이 속성 `x`와 `y`를 가지는 새로운 type을 만들 수도 있다.<br>
`type`으로 만들어낸 type 변수는 재정의가 불가능하다.<br>

## Literal types
변수에 들어올 데이터 타입 뿐만 아니라 들어올 데이터 자체를 엄격하게 관리할 수 있다.
```ts
let sel: "A" | "B";
```
위 경우 변수 `sel`에는 `"A"`와 `"B"`만 들어올 수 있다.<br>
사용할 변수에 몇 개 안되는 항목 내에서만 입력이 들어올 경우 literal type을 통해 변수를 제한할 수 있다.<br>
함수의 인자에도 특정 타입의 자료만 들어오도록 사용할 수 있다.<br>
위의 예시에서 `sel`은 `"A"`와 `"B"`라는 `type`을 허용한 것이지 문자형 자료를 허용한 것이 아님에 주의한다.<br>
특정 자료 뒤에 `as const`나 `object` 인자 앞에 `readonly`를 붙이는 등을 통해서도<br>
literal type과 동일하게 동작하도록 설정할 수 있다.<br>
## type alias
type alias에 함수 `type`을 저장해서 사용할 수 있다.
아래와 같이 화살표 함수를 사용하면 깔끔하게 만들 수 있다.
```ts
type FuncType = (arg1 :string) => number;

let myFunc: FuncType = function(arg) {
    return res;
}
```
이렇게 만든 함수는 함수 표현식을 사용해서 만들어야 한다.<br><br>
## HTML 조작
TypeScript에서의 HTML조작은 조금의 주의사항이 존재한다.<br>
우선 `.ts`파일을 HTML파일 `script src`에 넣을 수 없다.<br>
또한 `querySelector`를 사용해서 요소를 선택하면 타입이 `Element | null`인 union type을 가진다.<br>
때문에 narrowing을 통해 변수에 대한 확인이 필요하다.<br>
### narrowing 방법
- `if`, `instanceof`, `as`, `?`<br>
<br>
찾는 항목에 따라서 `Element`, `HTMLAnchorElement`, `HTMLButtonElement`, `HTMLHeadingElement` 등 경우에 따라 확인한다.
