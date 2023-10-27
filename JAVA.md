# JAVA
<br/>
java는 일반적으로 변수나 메서드에 camelCase, 클래스에 PascalCase를 사용한다.<br/>
<br/>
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
<br/>
`class`를 구성할 때 내부에 `public`이 아닌 `private` 접근 제한자를 붙일 수 있다.<br/>
`public`이 붙은 내부 클래스나 필드, 메서드는 선언된 클래스 내부에서만 접근이 가능하다.<br/>
<br/>
`final`이 붙은 필드는 최초 선언되거나 생성자를 통해서 단 한 번만 초기값을 저장할 수 있다.<br/>
저장된 값은 최종 값이 되어서 프로그램 실행 도중에 수정할 수 없다.<br/>
<br/>
### package
java는 패키지명을 모두 소문자로 쓰는 것이 관례이다.<br/>
`package 상위패키지.하위패키지;`와 같이 선언한다.<br/>
`package`내의 클래스는 import를 통해 가져와 사용한다.<br/>
<br/>
### access modifier
java는 한 파일에서 하나의 `public class`만 선언할 수 있다.<br/>
`public`이 아닌 클래스는 `default(package-private)`으로,<br/>
해당 클래스는 같은 패키지 내의 클래스만 사용할 수 있는 클래스가 된다.<br/>
즉, 하나의 `.java` 파일에는 외부 클래스가 자유롭게 접근할 수 있는 클래스는 하나만 작성될 수 있다.<br/>
`protected`는 같은 패키지 도는 자식 클래스에서 사용할 수 있도록 제한한다.<br/>
<br/>
`constructor`또한 접근 제한자를 설정할 수 있다.<br/>
기본적으로 선언하지 않을 경우 클래스의 접근 제한과 같은 접근 제한을 가진다.<br/>
이러한 클래스, 필드, 메서드에 대한 접근 제한을 통해 용도를 명확하게 만들고 안정성을 높일 수 있다.<br/>
<br/>
<br/>
### getter와 setter
클래스를 선언할 때 가능하다면 필드를 `private`로 선언해 외부에서 직접 읽고 쓰지 못하게 보호하고,<br/>
getter와 setter메서드를 이용하여 조작하도록 만드는 것이 좋다.<br/>
<br/>
### class의 상속
`class Child extends Parent{}` 형태로 상속을 할 수 있다.<br/>
상속의 특징은 여러 개의 부모 클래스를 상속할 수 없다는 것과 `private`필드와 메서드는 상속 대상에서 제외되는 것이다.<br/>
자식 클래스로 인스턴스를 만들면 내부적으로 constructor의 첫 줄에 `super()` 코드가 실행되며,<br/>
이 때 부모 클래스 생성자가 실행된다. 물론 매개 인자의 형식이 일치하지 않으면 컴파일 에러가 발생한다.<br/>
<br/>
#### overriding
부모 클래스가 자식 클래스에 알맞게 설계된 것은 이상적인 상속이나 실제 상속받아 사용하기에 적합하지 않을 수도 있다.<br/>
이런 경우 메서드 재정의(overriding)를 통해 자식 클래스에서 기능을 수정해서 사용할 수 있다.<br/>
단, 오버라이딩은 규칙에 주의해서 작성해야한다.
- 부모의 메서드와 동일한 리턴타입, 메서드 이름, 매개변수목록을 가져야한다.
- 접근 제한을 더 강하게 재정의할 수 없다.<br/>
  public을 가지는 부모 메서드를 default나 private으로 수정할 수 없다.<br/>
  단, 더 약하게(default를 public으로)는 재정의할 수 있다. (private는 애초에 접근 불가!)
- 새로운 예외를 `throws`할 수 없다.