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

오버라이드를 할 때는 `@Override`어노테이션을 붙여 메서드가 재정의된 것인지 명확하게 해주면 실수를 줄일 수 있다. <br/>
오버라이드 이후에는 부모클래스의 메서드는 숨겨지게 되는데, 부모 클래스의 메서드를 호출해야하는 상황이 발생한다면 <br/>
명시적으로 `super.부모메서드()` 형식으로 호출할 수 있다.<br/>
<br/>
String과 같은 클래스는 `public final class String{...}`과 같이 선언되어있다.<br/>
`final`클래스는 최종적인 클래스이므로 상속할 수 없는 클래스가 된다.<br/>
마찬가지로 `final`키워드로 선언된 메서드도 최종 메서드이므로 오버라이딩이 불가능하다.<br/>
<br/>
#### polymorphism
상속 계층에서 상위 타입이라면 자동 타입 변환이 일어날 수 있다.<br/>
다형성이라는 특성으로 인하여 자식 클래스에서 오버라이딩 메서드는 상위 클래스로 형변환 되어도<br/>
오버라이딩한 메서드가 호출된다.<br/>
이는 하나의 부모 클래스 타입으로 다양한 자식 클래스의 인스턴스를 처리하기 위한 유연성을 제공한다.<br/>
<br/>
#### abstract class
추상 클래스를 선언하여 클래스의 타입이나 필드, 메서드의 이름을 통일할 수 있다.<br/>
이를 통해 실체 클래스를 작성할 때 필요한 추가적인 특성만 선언하면 된다.<br/>
특히 설계자와 코더가 다른 경우 추상 클래스를 통해 일종의 설계 규격을 제공할 수 있다.<br/>
<br/>
#### abstract method
`abstract`키워드를 통해 추상 메서드를 선언할 수 있다. 추상 메서드는 메서드의 선언부만 있고 실행 내용인 중괄호`{}`가 없다.<br/>
추상 메서드는 추상 클래스 설계 시 하위 클래스가 반드시 실행 내용을 채우도록 강제할 때 쓰인다.<br/>
<br/>
<br/>
<br/>
## Interface
인터페이스(`interface`)는 코드와 객체가 서로 통신하는 접점 역할을 한다.
### 선언
형태는 `class`와 동일하지만, 키워드를 `interface`를 사용한다.<br/>
인터페이스는 상수 필드와 추상 메서드만을 구성 멤버로 가진다.<br/>
객체로 생성할 수 없기 때문에, 생성자를 가지지 않는다.<br/>
인터페이스는 객체 사용 방법을 정의하는 것으로, 실행 시 데이터를 저장할 수 있는 인스턴스나 정적필드 선언이 불가능하다.<br/>
고정된 값인 상수 필드 선언은 가능한데, 인터페이스에 선언된 필드는 모두 `public static final`의 특성을 갖는다.<br/>
인터페이스를 통해 호출되는 메서드는 최종적으로 객체에서 실행되기 때문에 추상 메서드로 선언한다.<br/>
물론 컴파일 과정에서 자동적으로 `public abstract`키워드가 자동으로 붙는다.<br/>
<br/>
구현 클래스는 특정 인터페이스 타입으로 사용할 수 있음을 알려주기 위해 선언부에 `inplements` 키워드로 인터페이스 이름을 명시한다.<br/>
<br/>
