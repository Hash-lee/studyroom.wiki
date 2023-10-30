> 처음부터 제대로 배우는 스프링 부트 책을 읽으며 작성된 글입니다.

### 환경기준
- `AdoptOpenJDK(11)` with `Gradle`, `lombok`, `spring 2.7.17`<br/>
<br/>
### @
- `@Controller`는 `@Component`의 스테레오타입/별칭
  애플리케이션 실행 시, 스프링 Bean `@Controller`어노테이션이 붙은 클래스로부터 생성
- `@Controller`가 붙은 클래스는 Model 객체를 받음
  Model 객체로 표현 계층에 모델 기반 데이터를 제공하고 `ViewResolver`와 함께 작동해 특정 뷰를 표시
- `@ResponseBody`를 클래스나 메서드에 추가해 형식화된 응답 반환 가능
  `@Controller`와 `@ResponseBody`를 하나의 어노테이션으로 합친 것
- `@RequestMapping`
  대신 `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping` 사용가능

GET은 특정 상태 코드를 지정하지 않고, POST와 DELETE메서드는 상태 코드 사용을 권장한다.<br/>
그러나 PUT메서드는 응답 시 상태 코드가 필수이다.
<br/>
<br/>
<br/>
## DB연결하기
### 세팅
```java
# build.gradle
dependencies {
	//JPA
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	//mysql
	implementation 'mysql:mysql-connector-java:8.0.26'
}
```
<br/>


```python
# DB설정
spring.datasource.url=jdbc:mysql://localhost:3306/{DB_NAME}
spring.datasource.username={USERNAME}
spring.datasource.password={PASSWORD}

# JPA 설정
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
여기서 jdbc는 Java Database Connectivity의 약자로, 자바에서 데이터베이스에 접속할 수 있도록 해주는 프로그래밍 API<br/>
<br/>
클래스를 선언할 때 `@Entity`어노테이션을 붙여주면, 연결된 db의 해당 이름을 가지는 Table로 연결된다.<br/>
<br/>
<br/>
## annotation(@)
- `@PostConstruct`: 빈이 생성된 후 자동으로 실행되어야 함을 의미
- `@Component`: Spring의 빈으로 등록되어야 함을 의미
> `Bean`이란 Spring 프레임워크에서 IoC(Inversion of Control)컨테이너에 의해 관리되는 객체를 의미한다.
> `@Service`, `@Repository`, `@Controller`, `@RestController` 모두 `@Component`와 같은 역할을 하지만
> 특정 레이어나 목적에 맞게 표기할 수 있다. 빈은 다른 빈을 주입받을 수 있다.

- `@Value`: configuration을 코드에서 가져오는 간단한 접근방식<br/>
  기본 값을 설정한다 해도 주의 깊게 설정 값을 지정할 필요가 있음<br/>
  문자열로 참조돼서 코드에 직접 연결되지 않으므로 IDE에서 사용을 인식하기 어려움<br/>
- `@ConfigurationProperties`: Spring을 위한 속성 정의 및 그룹화를 통해 검증 가능하고 안전한 참조 방식<br/>

