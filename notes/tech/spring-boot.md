# Index

- [Intro](#intro)
- [Spring Core](#spring-core)
  - [Inversion of Control](#inversion-of-control)
  - [Dependency Injection](#dependency-injection)
  - [Bean](#bean)
  - [Autowiring](#autowiring)
  - [Dispatcher Servlet](#dispatcher-servlet)
  - [Build tools](#build-tools)
- [Spring Boot Core](#spring-boot-core)
  - [How Spring Boot Works](#how-spring-boot-works)
  - [Application Startup](#application-startup)
  - [How Dependencies Are Resolved](#how-dependencies-are-resolved)
  - [Common Modules](#common-modules)
  - [Configuration and Profiles](#configuration-and-profiles)
  - [REST API](#rest-api)
  - [Spring Data JPA](#spring-data-jpa)
  - [Spring Security](#spring-security)
  - [Testing](#testing)
  - [Caching, Async and Scheduling](#caching-async-and-scheduling)
  - [WebFlux](#webflux)
  - [Actuator](#actuator)
  - [Aspect-Oriented Programming (AOP)](#aspect-oriented-programming-aop)


# Intro

Version: 4

| | Purpose |
| --- | --- |
| Spring Framework | core: IoC, DI, AOP, transactions; needs a lot of manual configuration |
| Spring MVC | web module of Spring (`DispatcherServlet`, controllers); needs an external server |
| Spring Boot | opinionated layer over Spring: auto-configuration, starters, embedded server, Actuator, no XML |


# Spring Core


## Inversion of Control

It creates and manages objects (beans), injects dependencies and manages their life cycles

```java
@Service
class PaymentService {
    void pay() {
        System.out.println("Payment completed");
    }
}

@Service
class OrderService {

    @Autowired
    PaymentService paymentService;  // Spring INJECTS it

    void placeOrder() {
        paymentService.pay();
    }
}
```


## Dependency Injection

Spring gives (injects) the required objects (dependencies) into your class instead of you creating them manually with new

```java
@Service
class NotificationService {

    private final EmailService emailService;

    // Constructor Injection
    public NotificationService(EmailService emailService) {
        this.emailService = emailService;
    }

    void notifyUser() {
        emailService.sendEmail();
    }
}
```

Types of injection (constructor injection is preferred)

| Type | Notes |
| --- | --- |
| Constructor | dependencies can be `final` (immutable), always set, easy to unit test; `@Autowired` is optional with a single constructor |
| Setter | for optional or changeable dependencies |
| Field | shortest, but hides dependencies and cannot be set without reflection, so avoid |

Circular dependency: bean A needs bean B and B needs A.

- Fix by moving the shared logic into a third bean
- Or use setter injection or `@Lazy` on one dependency


## Bean

A bean is a Java object that is created, wired and managed by the Spring container instead of by your own code.

- object managed by the Spring IoC Container
- Spring creates, initialises, injects dependencies and destroys it when application stops
- An object created with `new` in your own code is a plain object, not a bean

How a bean is created (registered)

1. Annotate your own class with a stereotype annotation (`@Component`, `@Service`, `@Repository`, `@Controller`); `@ComponentScan` finds it
2. Auto-configuration: Spring Boot registers beans for you based on the classpath (e.g. `DataSource`, `ObjectMapper`)

Life Cycle

- Container Started: The Spring IoC container is initialized.
- Bean Instantiated: The container creates an instance of the bean.
- Dependencies Injected: The container injects the dependencies into the bean.
- Custom init() method: If the bean implements InitializingBean or has a custom initialization method specified via @PostConstruct or init-method.
- Bean is Ready: The bean is now fully initialized and ready to be used.
- Custom utility method: This could be any custom method you have defined in your bean.
- Custom destroy() method: If the bean implements DisposableBean or has a custom destruction method specified via @PreDestroy or destroy-method, it is called when the container is shutting down.

Scopes

- Singleton: Only one instance will be created for a single bean definition per Spring IoC container, and the same object will be shared for each request made for that bean.
- Prototype: A new instance will be created for a single bean definition every time a request is made for that bean.
- Request: A new instance will be created for a single bean definition every time an HTTP request is made for that bean.
- Session: Scopes a single bean definition to the lifecycle of an HTTP Session.
- Global-Session: Scopes a single bean definition to the lifecycle of a global HTTP Session.

Common annotations

| Annotation | Description |
| --- | --- |
| `@Component` | generic bean found by component scanning |
| `@Service` | business logic layer bean |
| `@Repository` | data access layer bean; translates persistence exceptions to `DataAccessException` |
| `@Controller` | web controller returning views |
| `@RestController` | `@Controller` + `@ResponseBody`, returns JSON directly |
| `@Configuration` | class that declares beans using `@Bean` methods |
| `@Bean` | method whose return value is registered as a bean |
| `@Scope` | sets the bean scope (singleton, prototype, request, session) |
| `@Lazy` | create the bean only when first needed |
| `@PostConstruct` | runs after the bean is initialised |
| `@PreDestroy` | runs before the bean is destroyed |
| `@Autowired` | inject a dependency by type |
| `@Qualifier` | pick a specific bean when several match |
| `@Primary` | default bean when several match |
| `@Resource` | inject by name (Jakarta) |
| `@Inject` | inject by type (Jakarta) |
| `@Value` | inject a single property or expression value |
| `@Profile` | register the bean only in the given profile |
| `@SpringBootApplication` | `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan` |
| `@EnableAutoConfiguration` | turn on Spring Boot auto-configuration |
| `@ComponentScan` | scan packages for stereotype beans |
| `@ConfigurationProperties` | bind a group of properties to a typed object |
| `@RequestMapping` | map a URL and HTTP method to a handler |
| `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping` | shortcuts of `@RequestMapping` for one HTTP method |
| `@PathVariable` | read a value from the URL path |
| `@RequestParam` | read a query parameter |
| `@RequestBody` | convert the request JSON body into an object |
| `@ResponseBody` | write the return value to the response body |
| `@ResponseStatus` | set the HTTP status of a response or exception |
| `@CrossOrigin` | allow cross-origin (CORS) requests |
| `@ControllerAdvice`, `@RestControllerAdvice` | global handling for all controllers |
| `@ExceptionHandler` | method that handles a given exception |
| `@Valid` | trigger validation of an object |
| `@NotNull`, `@NotBlank`, `@Size`, `@Email`, `@Min`, `@Max` | validation constraints on fields |
| `@Transactional` | run the method inside a transaction |
| `@Query` | custom JPQL or native query on a repository method |
| `@Param` | bind a method parameter to a named query parameter |
| `@EnableCaching`, `@Cacheable`, `@CachePut`, `@CacheEvict` | turn on caching; read, update or remove cache entries |
| `@EnableAsync`, `@Async` | turn on async support; run a method in another thread |
| `@EnableScheduling`, `@Scheduled` | turn on scheduling; run a method periodically |
| `@EnableMethodSecurity`, `@PreAuthorize` | turn on method security; check access before a method runs |
| `@Aspect`, `@Pointcut` | declare an aspect and where it applies |
| `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around` | advice that runs around a matched method |
| `@SpringBootTest` | load the full application context for a test |
| `@WebMvcTest` | test only the web layer |
| `@DataJpaTest` | test only the JPA layer |
| `@MockitoBean` | replace a bean with a Mockito mock in a test |


## Autowiring

process where Spring automatically injects the required dependency into a class

```java
@Service
class OrderService {

    @Autowired
    private PaymentService paymentService;

}
```

| Annotation | From | Resolves by |
| --- | --- | --- |
| `@Autowired` | Spring | type, then name |
| `@Resource` | Jakarta | name, then type |
| `@Inject` | Jakarta | type |

When several beans match a type, use `@Primary` (default choice) or `@Qualifier` (choose a specific one).

```java
@Service
@Primary
class SmsNotifier implements Notifier { }

@Service("emailNotifier")
class EmailNotifier implements Notifier { }

@Service
class AlertService {

    AlertService(@Qualifier("emailNotifier") Notifier notifier) { }
}
```


## Dispatcher Servlet

- Front Controller in a Spring web application
- entry point for all incoming HTTP requests
- handles incoming HTTP requests and delegates them to the appropriate components

Filters vs interceptors

| | Filter | Interceptor |
| --- | --- | --- |
| Belongs to | Servlet spec (`jakarta.servlet.Filter`) | Spring MVC (`HandlerInterceptor`) |
| Runs | before the `DispatcherServlet` | after the `DispatcherServlet`, around the controller |
| Methods | `doFilter()` | `preHandle()`, `postHandle()`, `afterCompletion()` |
| Typical use | security, logging, CORS | authorization checks, request timing |

Request and response flow

1. The client sends an HTTP request; embedded Tomcat accepts it and assigns a worker thread
2. Filters run (e.g. Spring Security, CORS, logging)
3. `DispatcherServlet` receives the request
4. `HandlerMapping` finds the controller method for the URL and HTTP method
5. Interceptor `preHandle()` runs
6. Arguments are prepared: `@PathVariable`, `@RequestParam`, and `@RequestBody` (JSON converted to an object by Jackson), plus `@Valid` validation
7. The controller calls the service, which calls the repository and the database
8. The return value is converted to JSON by an `HttpMessageConverter` (`@ResponseBody` / `@RestController`)
9. Interceptor `postHandle()` and `afterCompletion()` run
10. Filters run on the way out, and Tomcat sends the response to the client

If an exception is thrown, `@ExceptionHandler` / `@RestControllerAdvice` turns it into an error response.

AOP is different from both: it works at the method level of any Spring bean.


## Build tools

Maven

- Uses a pom.xml file to define tasks and dependencies

Docker: package the executable jar into an image, or let Spring build it with `./mvnw spring-boot:build-image`.

```dockerfile
FROM eclipse-temurin:21-jre
COPY target/app.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```


# Spring Boot Core


## How Spring Boot Works

Spring Boot removes manual configuration by configuring beans from the classpath.

- `@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`
- Auto-configuration: beans are configured based on the classpath and existing beans. Candidates are listed in `AutoConfiguration.imports` (older versions: `spring.factories`) and activated with conditions like `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`
- Starters: dependency bundles such as `spring-boot-starter-web`, `-data-jpa`, `-security`, `-test`
- Embedded server: packaged inside the executable jar, so the app runs with `java -jar`. Tomcat is the default; to switch, exclude `spring-boot-starter-tomcat` and add `spring-boot-starter-jetty` or `-undertow`. Port: `server.port`

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```


## Application Startup

What happens when `SpringApplication.run()` is called from `main()`, in order:

1. Load the environment: config (`application.properties`/`yml`, environment variables, command-line args) and active profiles
2. Create the `ApplicationContext` (the IoC container)
3. Scan and auto-configure: `@ComponentScan` finds your beans and `@EnableAutoConfiguration` adds the ones the classpath needs (filtered by `@Conditional`); these are only bean definitions (recipes), not objects yet
4. Create the singleton beans: inject dependencies, run `@PostConstruct`, wrap in proxies where needed (`@Transactional`, `@Async`, AOP)
5. Start the embedded web server (Tomcat) with the `DispatcherServlet`, which begins accepting requests
6. Run `CommandLineRunner` and `ApplicationRunner` beans, then `ApplicationReadyEvent` is published and the app is ready


## How Dependencies Are Resolved

Bean dependencies (by the Spring container)

1. Scan: `@ComponentScan` finds all classes like `@Service` and `@Component`, and Spring records each as a bean definition (a recipe, no object yet)
2. Read the constructors: each bean's constructor parameters show what it depends on
3. Build in order: Spring creates each bean, and if a dependency is not created yet, it creates that first, so the order comes from the dependencies, not from the file order
4. Inject: the ready dependency is passed into the constructor

Example: `OrderController` needs `OrderService`, which needs `PaymentService`. Spring builds `PaymentService`, then `OrderService`, then `OrderController`.

- Lookup is by type; if several match, `@Primary` or `@Qualifier` decides
- No match fails at startup (`NoSuchBeanDefinitionException`)


## Common Modules

| Module | Purpose |
| --- | --- |
| `spring-core` | base utilities used by all other modules |
| `spring-beans` | bean definition and creation (`BeanFactory`) |
| `spring-context` | `ApplicationContext`: IoC container, events, scheduling, caching |
| `spring-expression` | Spring Expression Language (SpEL) |
| `spring-aop` | aspect-oriented programming support |
| `spring-tx` | transaction management (`@Transactional`) |
| `spring-jdbc` | simplified JDBC access (`JdbcTemplate`) |
| `spring-orm` | integration with ORM tools such as Hibernate and JPA |
| `spring-web` | web basics: HTTP clients, multipart, `RestClient` |
| `spring-webmvc` | Spring MVC: `DispatcherServlet`, controllers |
| `spring-webflux` | reactive, non-blocking web stack |
| `spring-test` | testing support: `MockMvc`, test context |


## Configuration and Profiles

Configuration lives in `application.properties` or `application.yml`; profiles give environment-specific values.

- `@Value("${app.name}")` injects a single property
- `@ConfigurationProperties(prefix = "app")` binds a group of properties to a typed object (needs `@ConfigurationPropertiesScan` or `@EnableConfigurationProperties`)
- Profiles: `application-dev.yml`, activated with `spring.profiles.active=dev`; `@Profile("dev")` makes a bean profile-specific
- Priority (high to low): command-line arguments, Java system properties, OS environment variables, `application-{profile}`, `application.properties`

```yaml
app:
  name: demo
  timeout: 30
```

```java
@ConfigurationProperties(prefix = "app")
record AppProperties(String name, int timeout) { }
```


## REST API

Controllers are mapped with these annotations; `DispatcherServlet` routes requests to them.

| Annotation | Purpose |
| --- | --- |
| `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping` | map HTTP method and URL to a handler |
| `@PathVariable` | value from the path, `/users/{id}` |
| `@RequestParam` | query parameter, `/users?page=1` |
| `@RequestBody` | converts the JSON body into an object |
| `ResponseEntity` | full response: status, headers and body |

```java
@RestController
@RequestMapping("/users")
class UserController {

    private final UserService service;

    UserController(UserService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    ResponseEntity<User> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.find(id));
    }

    @PostMapping
    ResponseEntity<User> create(@Valid @RequestBody UserRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(service.save(request));
    }
}
```

Validation

Add `spring-boot-starter-validation`, put constraints on the request object and use `@Valid` on the parameter. A failure throws `MethodArgumentNotValidException` (400). `@NotNull` only rejects null; `@NotBlank` also rejects empty and whitespace-only strings.

```java
record UserRequest(@NotBlank String name, @Email String email, @Min(18) int age) { }
```

Exception handling

`@RestControllerAdvice` (or `@ControllerAdvice`) handles exceptions of all controllers in one place with `@ExceptionHandler` methods.

```java
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    ResponseEntity<String> handleNotFound(UserNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(ex.getMessage());
    }
}
```


## Spring Data JPA

Repository interfaces whose implementation Spring generates.

| Interface | Adds |
| --- | --- |
| `CrudRepository` | basic CRUD |
| `PagingAndSortingRepository` | pagination and sorting |
| `JpaRepository` | JPA specific: `flush()`, batch deletes, `getReferenceById()` |

```java
interface UserRepository extends JpaRepository<User, Long> {

    // derived query from the method name
    List<User> findByEmailAndStatus(String email, String status);

    @Query("select u from User u where u.age > :age")
    Page<User> findOlderThan(@Param("age") int age, Pageable pageable);
}

// repo.findOlderThan(18, PageRequest.of(0, 10, Sort.by("name")));
```

- `@Query(nativeQuery = true)` runs raw SQL
- Projections (interface or DTO) fetch only the needed columns


## Spring Security

Handles authentication (who you are) and authorization (what you are allowed to do).

- Requests pass through a chain of security filters configured with a `SecurityFilterChain` bean
- JWT: stateless; the server issues a signed token at login and the client sends it as `Authorization: Bearer <token>` on every request, validated by a filter
- OAuth2: delegated authorization (for example "Login with Google"); the app gets an access token instead of the user's password
- Method security: `@PreAuthorize("hasRole('ADMIN')")` (needs `@EnableMethodSecurity`)
- CORS: browser rule that blocks cross-origin calls unless the server allows the origin
- CSRF: attack that tricks a logged-in browser into sending requests; usually disabled for stateless JWT APIs
- Passwords are stored hashed, e.g. with `BCryptPasswordEncoder`


## Testing

Test slices load only the part of the context that is needed.

| Annotation | Tests |
| --- | --- |
| `@SpringBootTest` | full application context (integration test) |
| `@WebMvcTest` | only the web layer (controllers) with `MockMvc` |
| `@DataJpaTest` | only the JPA layer with an embedded database, rolled back after each test |
| `@MockitoBean` | replaces a bean in the context with a Mockito mock (replaces `@MockBean`, deprecated since Boot 3.4) |

For plain unit tests without Spring, use Mockito (`@Mock`, `@InjectMocks`).

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    UserService userService;

    @Test
    void getUser() throws Exception {
        mockMvc.perform(get("/users/1")).andExpect(status().isOk());
    }
}
```


## Caching, Async and Scheduling

`@Cacheable` and `@Async` are proxy-based, so self-invocation does not trigger them. Enable them with `@EnableCaching`, `@EnableAsync` and `@EnableScheduling`.

- `@Cacheable`: return the cached value if present, else run and store; `@CachePut`: always run and update; `@CacheEvict`: remove. The default cache is in-memory; use Redis or Caffeine in production
- `@Async`: runs the method in a separate thread; return `void` or `CompletableFuture`
- `@Scheduled`: runs periodically; `fixedRate` (start to start), `fixedDelay` (end to next start) or `cron`

```java
@Cacheable(value = "users", key = "#id")
public User find(Long id) { }

@Scheduled(cron = "0 0 2 * * *")   // seconds minutes hours day month weekday: daily at 02:00
void nightlyJob() { }

@Async
public CompletableFuture<String> sendEmail() { }
```


## WebFlux

Reactive, non-blocking web stack (Netty by default) as an alternative to the thread-per-request Spring MVC.

- `Mono`: 0 or 1 item; `Flux`: 0 to N items
- Useful for high-concurrency, I/O-bound apps; no benefit with blocking calls such as JDBC
- Since Boot 3.2, virtual threads (`spring.threads.virtual.enabled=true`) are a simpler way to scale blocking MVC code


## Actuator

built-in module in Spring Boot that helps you monitor, debug, and manage your application in production

- Application health
- Metrics (memory, CPU, DB connections, etc.)
- Logs
- Environment variables
- Beans
- Thread dumps
- HTTP traces
- Custom business metrics


## Aspect-Oriented Programming (AOP)

helps you write clean, modular code by separating cross-cutting concerns — logic that applies across multiple classes/methods

Example cross-cutting concerns:

- Logging
- Security checks
- Validation
- Transaction management
- Caching
- Performance monitoring
- Exception handling

Types

- @Before- run before method
- @After- run after method
- @AfterReturning- run after success
- @AfterThrowing- run after exception
- @Around- run before & after method

```java
package com.example.demo.aop;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.*;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class FullAopExample {

    // Pointcut: any method in com.example.demo.service package
    @Pointcut("execution(* com.example.demo.service.*.*(..))")
    public void serviceLayer() {}

    // 1️⃣ BEFORE ADVICE (Runs before the method)
    @Before("serviceLayer()")
    public void beforeAdvice(JoinPoint jp) {
        System.out.println("➡️ @Before: Method = " + jp.getSignature().getName());
    }

    // 2️⃣ AFTER ADVICE (Runs always, success or failure)
    @After("serviceLayer()")
    public void afterAdvice(JoinPoint jp) {
        System.out.println("➡️ @After: Method = " + jp.getSignature().getName());
    }

    // 3️⃣ AFTER RETURNING (Only on success)
    @AfterReturning(
            pointcut = "serviceLayer()",
            returning = "result"
    )
    public void afterReturningAdvice(JoinPoint jp, Object result) {
        System.out.println("✔️ @AfterReturning: Method = "
                           + jp.getSignature().getName()
                           + ", Result = " + result);
    }

    // 4️⃣ AFTER THROWING (Runs only when an exception happens)
    @AfterThrowing(
            pointcut = "serviceLayer()",
            throwing = "ex"
    )
    public void afterThrowingAdvice(JoinPoint jp, Exception ex) {
        System.out.println("❌ @AfterThrowing: Method = "
                           + jp.getSignature().getName()
                           + ", Exception = " + ex.getMessage());
    }

    // 5️⃣ AROUND ADVICE (Runs before & after, allows modifying behavior)
    @Around("serviceLayer()")
    public Object aroundAdvice(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("🔄 @Around (Before): Method = " + pjp.getSignature().getName());

        long start = System.currentTimeMillis();

        // Execute actual method
        Object result = pjp.proceed();

        long end = System.currentTimeMillis();
        System.out.println("🔄 @Around (After): Method = " + pjp.getSignature().getName()
                + ", Execution Time = " + (end - start) + " ms");

        return result;
    }
}
```
