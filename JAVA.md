java도 기본 배열의 경우 push, pop 기능이 없다.<br/>
일반적으로 `import java.util.Arrays`, `import java.util.ArrayList`등을 이용하여 아래와 같이 쓰는듯 함
```java
import java.util.ArrayList;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> x = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));

        // Push 연산
        x.add(6);

        // Pop 연산
        int popped = x.remove(x.size() - 1);
    }
}

```
거의 C언어와 유사하다는 느낌을 받았다.<br/>
<br/>
참고로 `int[] my_list = new int[5];`과 같이 초기화된 배열을 선언하면<br/>
5칸의 `int`의 초기값을 가진 배열을 얻을 수 있다.<br/>
각 값마다의 초기값은 아래와 같다.<br/>
```java
// 기본 데이터 타입
byte: 0
short: 0
int: 0
long: 0L
float: 0.0f
double: 0.0d
char: '\u0000' (null 문자)
boolean: false
// 참조 타입 (객체)
Object: null
Array: null
String: null
Custom Class: null
Interface: null
```
`String` 또한 string 객체를 참조하는 값이므로 참조 타입과 같이 초기값은 `null`이다.<br/>
<br/>
배열 복사는 반복문을 이용하거나 `arraycopy`를 이용한다.<br/>
<br/>
`Class`는 속성값인 `field`, 초기화를 담당하는 `constructor`, 동작인 `method`로 구성된다.<br/>
`new Class()`로 선언된 인스턴스를 클래스의 객체라고 부른다.<br/>
<br/>
`this`는 현재 `Class`와 같아서 클래스 오버로딩 등에서 `this(args)`는 `className(args)`와 같이 쓸 수 있다.<br/>
메소드 오버로딩은 메소드의 이름은 같아야하며 리턴 형식은 상관없지만 입력되는 매개 변수의 타입, 개수, 순서 등이 달라야한다.<br/>
<br/>
클래스던 메소드던 오버로딩인지 아닌지 구별할 줄 알아야할 것.<br/>
