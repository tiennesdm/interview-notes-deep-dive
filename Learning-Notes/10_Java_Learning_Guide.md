# The Complete Java Learning Guide: Beginner → Mastery

> **Format:** Step-by-Step Textbook & Hands-On Course (not a Q&A interview dump)  
> **Target Runtime:** Java **21 LTS** / **25 LTS** (modern syntax, Virtual Threads, Records, Pattern Matching)  
> **Goal:** Take you from your first `HelloWorld.java` to designing concurrent, tested, production-ready Spring Boot & microservices backends.

---

## Course Overview

**Java** is one of the world's most enduring programming languages — powering banking cores, enterprise backends, Android apps, big-data systems (Kafka, Spark), and high-throughput cloud microservices. Its strengths are **strong static typing**, a battle-tested **JVM** (Java Virtual Machine), world-class **concurrency**, and a massive ecosystem (Maven, Gradle, Spring Boot, JUnit).

### Prerequisites
- Zero Java experience required.
- Basic computer literacy and willingness to type and run every example yourself.
- Recommended IDE: **IntelliJ IDEA Community Edition** or **VS Code** with the *Extension Pack for Java*.

### Recommended 8-Week Study Timeline

| Week | Module | Daily Focus (45–60 min/day) | Deliverable |
|------|--------|-----------------------------|-------------|
| Week 1 | Module 1: Absolute Beginner | Install JDK 21/25, syntax, packages, Maven/Gradle | Build & run a packaged app |
| Week 2 | Module 2: Core Foundations | Primitives vs Objects, Strings, OOP 4 pillars | Model a small domain hierarchy |
| Week 3 | Module 2 (cont.) | Collections, Exceptions, Generics | Type-safe in-memory store |
| Week 4 | Module 3: Intermediate Builder | Lambdas/Streams, NIO.2, Multithreading/Executors | Data pipeline + concurrent job |
| Week 5 | Module 3 (cont.) | JDBC/JPA, Spring Boot REST API, JUnit 5/Mockito | Tested CRUD Spring Boot API |
| Week 6 | Module 4: Advanced Mastery | JVM Memory/GC, Locks, `CompletableFuture`, Virtual Threads | Tuned concurrent demo |
| Week 7 | Module 4 (cont.) | Java 21–25 features, Spring Security, Kafka/Resilience4j | Production architecture |
| Week 8 | Modules 5–7 | 3 Mini-Projects + 10 Exercises + Checklist | Portfolio-ready Java repo |

### Learning Objectives
By the end of this guide, you will be able to:
1. Compile, run, and structure modern Java 21/25 projects using Maven or Gradle.
2. Apply OOP principles, Collections, Exceptions, and Generics cleanly.
3. Build functional data pipelines with Streams, handle files with NIO.2, and write concurrent code.
4. Build, validate, persist (JDBC/JPA), and test (JUnit 5/Mockito) Spring Boot REST APIs.
5. Reason about JVM memory/garbage collection, Virtual Threads, Records/Sealed types, Spring Security, and resilient microservices.

---

## Full Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - [1.1 What Is Java? (JDK vs JRE vs JVM)](#11-what-is-java-jdk-vs-jre-vs-jvm)
  - [1.2 Installing JDK 21/25 LTS](#12-installing-jdk-2125-lts)
  - [1.3 Your First Program — Line by Line](#13-your-first-program--line-by-line)
  - [1.4 Variables, Types, Control Flow & Methods](#14-variables-types-control-flow--methods)
  - [1.5 Packages & Build Tools (Maven vs Gradle)](#15-packages--build-tools-maven-vs-gradle)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - [2.1 Primitives vs Objects, Stack vs Heap & Strings](#21-primitives-vs-objects-stack-vs-heap--strings)
  - [2.2 Arrays & Text Blocks](#22-arrays--text-blocks)
  - [2.3 Object-Oriented Programming (The 4 Pillars)](#23-object-oriented-programming-the-4-pillars)
  - [2.4 Java Collections Framework (`List`, `Set`, `Map`)](#24-java-collections-framework-list-set-map)
  - [2.5 Exception Handling & `try-with-resources`](#25-exception-handling--try-with-resources)
  - [2.6 Generics & Type Safety](#26-generics--type-safety)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - [3.1 Lambdas, Streams API & `Optional`](#31-lambdas-streams-api--optional)
  - [3.2 Modern File I/O with NIO.2](#32-modern-file-io-with-nio2)
  - [3.3 Multithreading & `ExecutorService`](#33-multithreading--executorservice)
  - [3.4 Database Access: JDBC & JPA/Hibernate](#34-database-access-jdbc--jpahibernate)
  - [3.5 Spring Boot REST APIs, DI/IoC & Validation](#35-spring-boot-rest-apis-diioc--validation)
  - [3.6 Testing with JUnit 5 & Mockito](#36-testing-with-junit-5--mockito)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
  - [4.1 JVM Memory Model & Garbage Collection (G1 / ZGC)](#41-jvm-memory-model--garbage-collection-g1--zgc)
  - [4.2 Modern Concurrency: `CompletableFuture`, Locks & Virtual Threads](#42-modern-concurrency-completablefuture-locks--virtual-threads)
  - [4.3 Modern Java 21–25 Features](#43-modern-java-2125-features)
  - [4.4 Spring Security Essentials](#44-spring-security-essentials)
  - [4.5 Microservices, Kafka & Resilience4j](#45-microservices-kafka--resilience4j)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 What Is Java? (JDK vs JRE vs JVM)

Think of Java like writing sheet music:
- **You write human-readable `.java` source code.**
- The **compiler (`javac`)** translates it into universal **bytecode (`.class`)** — like standard sheet music.
- The **JVM (Java Virtual Machine)** plays that bytecode on *any* operating system (macOS, Linux, Windows). That's **"Write Once, Run Anywhere."**

```text
  HelloWorld.java  ──(javac)──►  HelloWorld.class  ──(JVM)──►  Windows / macOS / Linux
   (source code)                   (bytecode)                   (native execution)
```

- **JVM (Java Virtual Machine):** Executes bytecode, manages memory, runs Garbage Collection.
- **JRE (Java Runtime Environment):** JVM + standard libraries needed to *run* Java programs.
- **JDK (Java Development Kit):** JRE + compiler (`javac`), debugger, profiler, and dev tools. **As a developer, always install the JDK.**

---

### 1.2 Installing JDK 21/25 LTS

The cleanest way to install and switch Java versions on macOS/Linux is **SDKMAN!** (on Windows, use `winget` or download Eclipse Temurin).

```bash
# macOS / Linux via SDKMAN!
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install java 21.0.6-tem     # Or 25-tem when installing JDK 25 LTS

# macOS Homebrew alternative
brew install --cask temurin@21

# Windows (PowerShell)
# winget install EclipseAdoptium.Temurin.21.JDK

# Verify both runtime and compiler
java -version
javac -version
```

**Expected Output:**
```text
openjdk version "21.0.6" 2025-01-21 LTS
javac 21.0.6
```

---

### 1.3 Your First Program — Line by Line

Create `HelloWorld.java` (filename **must match** the `public class` name):

```java
// HelloWorld.java
public class HelloWorld {

    public static void main(String[] args) {
        String name = args.length > 0 ? args[0] : "Learner";
        System.out.println("Hello, " + name + "! Java version: " + System.getProperty("java.version"));
    }
}
```

Compile and run (two steps) — OR launch directly as a single-file source program (Java 11+):

```bash
# Classic two-step compile + run
javac HelloWorld.java
java HelloWorld Maya

# Quick single-file run (Java 11+)
java HelloWorld.java Arjun
```

**Expected Output:**
```text
Hello, Maya! Java version: 21.0.6
Hello, Arjun! Java version: 21.0.6
```

**Line-by-line anatomy:**
- `public class HelloWorld`: Everything in classic Java lives inside a class.
- `public static void main(String[] args)`: The entry point the JVM calls automatically.
  - `public`: visible to the JVM outside the class.
  - `static`: JVM can call it without creating an object first.
  - `void`: returns nothing to the JVM.
  - `String[] args`: command-line arguments array.
- `System.out.println(...)`: prints text followed by a newline.

> **Java 25 Note:** Modern Java 25 (JEP 512) allows **compact source files** with an instance `main()` method for tiny scripts and learning:
> ```java
> void main() {
>     IO.println("Hello from compact Java 25!");
> }
> ```
> You'll still see the classic `public class` form everywhere in real enterprise codebases, so learn it first.

---

### 1.4 Variables, Types, Control Flow & Methods

Java is **statically typed** — every variable has a fixed type checked at compile time.

```java
// BasicsDemo.java
public class BasicsDemo {
    public static void main(String[] args) {
        int age = 28;
        double salary = 85500.50;
        boolean active = true;
        char grade = 'A';
        var city = "London"; // Type inferred as String at compile time

        System.out.println(city + " | age=" + age + " | grade=" + grade + " | active=" + active);

        // Modern switch expression (returns a value — no accidental fall-through!)
        String day = "SATURDAY";
        String type = switch (day) {
            case "SATURDAY", "SUNDAY" -> "Weekend";
            default -> "Weekday";
        };
        System.out.println(day + " is a " + type);

        // Loop + helper method
        int sum = 0;
        for (int i = 1; i <= 5; i++) {
            sum += i;
        }
        System.out.println("Sum 1..5 = " + sum + ", Double = " + doubleIt(sum));
    }

    static int doubleIt(int n) {
        return n * 2;
    }
}
```

**Expected Output:**
```text
London | age=28 | grade=A | active=true
SATURDAY is a Weekend
Sum 1..5 = 15, Double = 30
```

---

### 1.5 Packages & Build Tools (Maven vs Gradle)

Real Java apps organize classes into **packages** (reverse-domain convention like `com.example.shop`) and use a build tool (**Maven** or **Gradle**) to download dependencies, compile, test, and package JAR files.

```text
my-app/
├── pom.xml                          # Maven config (or build.gradle.kts for Gradle)
└── src/
    ├── main/
    │   ├── java/com/example/App.java
    │   └── resources/application.yml
    └── test/
        └── java/com/example/AppTest.java
```

Minimal **Maven `pom.xml`**:
```xml
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>learn-java</artifactId>
  <version>1.0.0</version>
  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
</project>
```

Common commands:
| Task | Maven | Gradle |
|------|-------|--------|
| Compile & test | `mvn test` | `./gradlew test` |
| Build runnable JAR | `mvn package` | `./gradlew build` |
| Clean build | `mvn clean test` | `./gradlew clean test` |

---

## Module 2: Core Foundations

### 2.1 Primitives vs Objects, Stack vs Heap & Strings

Java has **8 primitives** (`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`) stored directly by value. Everything else is an **Object** living on the **Heap**, accessed via a reference on the **Stack**.

```text
    STACK (per thread)                    HEAP (shared memory)
    ──────────────────                    ────────────────────
    int count = 42                        ┌─────────────────────────┐
    String s1  ─────────────────────────► │ String "hello" (pooled) │
    String s2  ─────────────────────────► │ (same object!)          │
    String s3  ─────────────────────────► │ new String("hello")     │
                                          └─────────────────────────┘
```

**Golden Rule:**
- Use `==` to compare **primitives** (`a == b`).
- Use `.equals()` to compare **objects & Strings** (`s1.equals(s2)`).
- `String` is **immutable** — never concatenate inside a tight loop with `+`; use `StringBuilder`.

```java
String a = "hello";
String b = new String("hello");
System.out.println(a == b);       // false (different memory addresses!)
System.out.println(a.equals(b));  // true  (same characters)

StringBuilder sb = new StringBuilder();
for (int i = 1; i <= 5; i++) {
    sb.append(i).append("-");
}
System.out.println(sb.toString()); // 1-2-3-4-5-
```

---

### 2.2 Arrays & Text Blocks

```java
import java.util.Arrays;

int[] scores = { 88, 92, 75, 95 };
Arrays.sort(scores);
System.out.println(Arrays.toString(scores)); // [75, 88, 92, 95]

// Text block (Java 15+) — clean multiline SQL/JSON strings!
String json = """
        {
          "course": "Java Mastery",
          "version": 21
        }
        """;
System.out.println(json);
```

---

### 2.3 Object-Oriented Programming (The 4 Pillars)

1. **Encapsulation:** Hide internal state (`private` fields), expose controlled methods.
2. **Inheritance:** Reuse/extend behavior (`class Dog extends Animal`). Prefer *composition over inheritance* when unsure.
3. **Polymorphism:** One interface, many implementations (the right method runs at runtime).
4. **Abstraction:** Model *what* something does using `interface` or `abstract class`, hiding *how*.

```java
// OopDemo.java
interface PaymentMethod {
    void pay(double amount); // Abstraction
}

class CardPayment implements PaymentMethod {
    private final String last4; // Encapsulation

    CardPayment(String last4) {
        if (last4 == null || last4.length() != 4) {
            throw new IllegalArgumentException("last4 must be 4 digits");
        }
        this.last4 = last4;
    }

    @Override
    public void pay(double amount) {
        System.out.printf("Charged $%.2f to card ****%s%n", amount, last4);
    }
}

class UpiPayment implements PaymentMethod {
    private final String handle;

    UpiPayment(String handle) {
        this.handle = handle;
    }

    @Override
    public void pay(double amount) {
        System.out.printf("Paid $%.2f via UPI (%s)%n", amount, handle);
    }
}

public class OopDemo {
    static void checkout(PaymentMethod method, double total) {
        method.pay(total); // Polymorphism!
    }

    public static void main(String[] args) {
        checkout(new CardPayment("4242"), 49.99);
        checkout(new UpiPayment("maya@bank"), 19.50);
    }
}
```

**Expected Output:**
```text
Charged $49.99 to card ****4242
Paid $19.50 via UPI (maya@bank)
```

---

### 2.4 Java Collections Framework (`List`, `Set`, `Map`)

| Interface | Key Trait | Go-To Implementation |
|-----------|-----------|----------------------|
| `List<E>` | Ordered, allows duplicates | `ArrayList` (fast random access) |
| `Set<E>` | Unique elements only | `HashSet` (O(1) lookup), `TreeSet` (sorted) |
| `Map<K, V>` | Key → Value pairs | `HashMap` (O(1) lookup), `LinkedHashMap` (insertion order) |
| `Deque<E>` | Queue / Stack operations | `ArrayDeque` |

```java
import java.util.*;

public class CollectionsDemo {
    public static void main(String[] args) {
        // List
        List<String> tasks = new ArrayList<>(List.of("Design", "Code", "Test"));
        tasks.add("Deploy");

        // Set (duplicates automatically ignored)
        Set<String> tags = new HashSet<>(List.of("java", "backend", "java"));
        System.out.println("Unique tags: " + tags.size()); // 2

        // Map
        Map<String, Integer> stock = new HashMap<>();
        stock.put("apple", 10);
        stock.merge("apple", 5, Integer::sum); // Atomic-style add: 15
        System.out.println("Apples: " + stock.getOrDefault("apple", 0));

        // Iterate cleanly
        for (Map.Entry<String, Integer> entry : stock.entrySet()) {
            System.out.println(entry.getKey() + " -> " + entry.getValue());
        }
    }
}
```

> **Contract Rule:** If a custom class is used as a `HashMap` key or inside a `HashSet`, you **must** override both `equals()` and `hashCode()` consistently (or simply use a Java `record`, which generates both automatically!).

---

### 2.5 Exception Handling & `try-with-resources`

- **Checked exceptions** (e.g., `IOException`, `SQLException`): compiler forces you to handle or declare `throws`.
- **Unchecked exceptions** (subclasses of `RuntimeException`, e.g., `IllegalArgumentException`, `NullPointerException`): programming/domain errors.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

// Custom domain exception
class InsufficientFundsException extends RuntimeException {
    InsufficientFundsException(String message) {
        super(message);
    }
}

public class ExceptionDemo {
    static String readFirstLine(Path path) throws IOException {
        // try-with-resources AUTOMATICALLY closes reader even if an exception occurs!
        try (BufferedReader reader = Files.newBufferedReader(path)) {
            return reader.readLine();
        }
    }

    public static void main(String[] args) {
        try {
            double balance = 20.0;
            double withdraw = 50.0;
            if (withdraw > balance) {
                throw new InsufficientFundsException("Balance too low: $" + balance);
            }
        } catch (InsufficientFundsException ex) {
            System.out.println("Handled cleanly: " + ex.getMessage());
        }
    }
}
```

---

### 2.6 Generics & Type Safety

Generics catch type mistakes at **compile time** instead of crashing at runtime with `ClassCastException`.

```java
import java.util.List;

// Generic class
class Box<T> {
    private final T value;
    Box(T value) { this.value = value; }
    T get() { return value; }
}

public class GenericsDemo {
    // Bounded wildcard (PECS: Producer Extends, Consumer Super)
    static double sumNumbers(List<? extends Number> numbers) {
        double total = 0;
        for (Number n : numbers) {
            total += n.doubleValue();
        }
        return total;
    }

    public static void main(String[] args) {
        Box<String> greeting = new Box<>("Hi");
        System.out.println(greeting.get().toUpperCase()); // No cast needed!
        System.out.println(sumNumbers(List.of(1, 2.5, 3L))); // 6.5
    }
}
```

---

## Module 3: Intermediate Builder Level

### 3.1 Lambdas, Streams API & `Optional`

Think of a **Stream** like a factory conveyor belt: data flows through `filter` → `map` → `sorted` → `collect`, describing *what* you want rather than writing nested `for` loops.

```java
// StreamsDemo.java
import java.util.*;
import java.util.stream.Collectors;

record Order(String customer, String category, double amount) {}

public class StreamsDemo {
    public static void main(String[] args) {
        List<Order> orders = List.of(
            new Order("Maya", "Books", 45.0),
            new Order("Arjun", "Tech", 120.0),
            new Order("Maya", "Tech", 80.0),
            new Order("Lina", "Books", 30.0)
        );

        // Total revenue from Tech orders
        double techTotal = orders.stream()
            .filter(o -> o.category().equals("Tech"))
            .mapToDouble(Order::amount) // Method reference!
            .sum();
        System.out.println("Tech revenue: $" + techTotal);

        // Group spending by customer
        Map<String, Double> byCustomer = orders.stream()
            .collect(Collectors.groupingBy(
                Order::customer,
                Collectors.summingDouble(Order::amount)
            ));
        System.out.println("By customer: " + byCustomer);

        // Optional prevents silent NullPointerExceptions
        Optional<Order> bigOrder = orders.stream()
            .filter(o -> o.amount() > 100)
            .findFirst();
        System.out.println("First >$100: " + bigOrder.map(Order::customer).orElse("None"));
    }
}
```

**Expected Output:**
```text
Tech revenue: $200.0
By customer: {Lina=30.0, Arjun=120.0, Maya=125.0}
First >$100: Arjun
```

---

### 3.2 Modern File I/O with NIO.2

Prefer `java.nio.file.Path` and `Files` over the older `java.io.File` API.

```java
import java.io.IOException;
import java.nio.file.*;
import java.util.List;

public class NioDemo {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("demo-notes.txt");
        Files.write(file, List.of("Learn Java", "Master Streams", "Build Spring APIs"));

        // Stream lines lazily (great for huge files!)
        try (var lines = Files.lines(file)) {
            lines.filter(l -> l.contains("Java"))
                 .forEach(System.out::println);
        }
        Files.deleteIfExists(file);
    }
}
```

---

### 3.3 Multithreading & `ExecutorService`

Never spawn raw `new Thread(...)` manually in a loop. Use an **`ExecutorService`** thread pool to bound resources and reuse threads cleanly.

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class ExecutorDemo {
    public static void main(String[] args) throws Exception {
        AtomicInteger counter = new AtomicInteger(0); // Thread-safe counter!

        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
            var f1 = pool.submit(() -> {
                for (int i = 0; i < 1_000; i++) counter.incrementAndGet();
                return "task-1 done";
            });
            var f2 = pool.submit(() -> {
                for (int i = 0; i < 1_000; i++) counter.incrementAndGet();
                return "task-2 done";
            });

            System.out.println(f1.get() + ", " + f2.get());
            System.out.println("Safe count = " + counter.get()); // Always 2000!
        } // Java 19+: ExecutorService implements AutoCloseable!
    }
}
```

**Thread-Safety Toolkit:**
- `AtomicInteger` / `AtomicLong` for counters.
- `ConcurrentHashMap` instead of `HashMap` across threads.
- Avoid mutable shared state whenever possible (immutable objects are naturally thread-safe!).

---

### 3.4 Database Access: JDBC & JPA/Hibernate

**JDBC (Low-level, explicit SQL, zero SQL injection with `PreparedStatement`):**
```java
String sql = "SELECT id, name FROM users WHERE email = ?";
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, email);
    try (ResultSet rs = ps.executeQuery()) {
        if (rs.next()) {
            return new UserRow(rs.getLong("id"), rs.getString("name"));
        }
    }
}
```

**Spring Data JPA / Hibernate (Object-Relational Mapping):**
```java
@Entity
@Table(name = "books")
public class Book {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    private String author;
    // getters/setters & protected no-arg constructor
}

public interface BookRepository extends JpaRepository<Book, Long> {
    List<Book> findByAuthorIgnoreCase(String author);
}
```

> **Performance Watchout (N+1 Query Problem):** Loading a list of 100 `Author` entities and lazily accessing `author.getBooks()` triggers 101 SQL queries! Fix it with `JOIN FETCH` in JPQL or `@EntityGraph`.

---

### 3.5 Spring Boot REST APIs, DI/IoC & Validation

Spring Boot uses **Inversion of Control (IoC)** and **Dependency Injection (DI)**: instead of your controller doing `new BookService()`, Spring creates the objects ("beans") and injects them through your constructor.

```text
  HTTP Request ──► [ Controller ] ──► [ Service ] ──► [ Repository ] ──► Database
                    (@Valid DTO)      (business)      (JPA / SQL)
```

```java
// BookDtos.java
import jakarta.validation.constraints.NotBlank;

record CreateBookRequest(
    @NotBlank(message = "title is required") String title,
    @NotBlank(message = "author is required") String author
) {}

record BookResponse(Long id, String title, String author) {}
```

```java
// BookController.java
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/books")
public class BookController {
    private final BookService service;

    // Constructor injection — clean, testable, immutable!
    public BookController(BookService service) {
        this.service = service;
    }

    @GetMapping
    public List<BookResponse> list() {
        return service.findAll();
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public BookResponse create(@Valid @RequestBody CreateBookRequest req) {
        return service.create(req);
    }
}
```

**Global Error Handling (`@RestControllerAdvice`):**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(BookNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public Map<String, String> handleNotFound(BookNotFoundException ex) {
        return Map.of("error", ex.getMessage());
    }
}
```

---

### 3.6 Testing with JUnit 5 & Mockito

Follow the **Arrange – Act – Assert (AAA)** pattern for readable, fast unit tests.

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.*;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Optional;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class BookServiceTest {
    @Mock BookRepository repository;
    @InjectMocks BookService service;

    @Test
    void returnsBookWhenFound() {
        // Arrange
        Book saved = new Book(1L, "Effective Java", "Joshua Bloch");
        when(repository.findById(1L)).thenReturn(Optional.of(saved));

        // Act
        BookResponse result = service.findById(1L);

        // Assert
        assertEquals("Effective Java", result.title());
        verify(repository, times(1)).findById(1L);
    }
}
```

---

## Module 4: Advanced Mastery

### 4.1 JVM Memory Model & Garbage Collection (G1 / ZGC)

```text
  ┌───────────────────────── JVM Process Memory ──────────────────────────┐
  │  HEAP (objects)                                                       │
  │   ├─ Young Gen (Eden + Survivor S0/S1) — short-lived objects die here │
  │   └─ Old Gen (Tenured)                 — long-lived objects/caches    │
  │  NON-HEAP                                                             │
  │   ├─ Metaspace (class metadata)                                       │
  │   └─ Thread Stacks (local primitives, references, call frames)        │
  └───────────────────────────────────────────────────────────────────────┘
```

**Modern Garbage Collectors:**
- **G1GC (Default in Java 21+):** Great balanced throughput & predictable pauses for most services (`-XX:+UseG1GC`).
- **ZGC (`-XX:+UseZGC -XX:+ZGenerational`):** Sub-millisecond GC pauses even on huge multi-GB heaps — ideal for latency-sensitive systems.
- **Useful diagnostics:** `-Xms512m -Xmx512m` (fixed heap size in containers), `-XX:+HeapDumpOnOutOfMemoryError`.

---

### 4.2 Modern Concurrency: `CompletableFuture`, Locks & Virtual Threads

**1. Non-blocking composition with `CompletableFuture`:**
```java
CompletableFuture<String> userF = CompletableFuture.supplyAsync(() -> "Maya");
CompletableFuture<Integer> scoreF = CompletableFuture.supplyAsync(() -> 98);

String summary = userF.thenCombine(scoreF, (u, s) -> u + " scored " + s).join();
System.out.println(summary); // Maya scored 98
```

**2. Virtual Threads (Java 21+ — Project Loom):**
Platform threads map 1:1 to OS threads (~1 MB stack each — limited to thousands). **Virtual Threads** are ultra-lightweight JVM-managed threads: you can run **hundreds of thousands** of blocking I/O tasks cleanly with simple synchronous code!

```java
import java.util.concurrent.*;

try (ExecutorService vThreads = Executors.newVirtualThreadPerTaskExecutor()) {
    var tasks = java.util.stream.IntStream.range(0, 10_000)
        .mapToObj(i -> vThreads.submit(() -> {
            Thread.sleep(50); // Blocks virtual thread, NOT the OS carrier thread!
            return i;
        }))
        .toList();
    System.out.println("Launched " + tasks.size() + " virtual thread tasks!");
}
```

> **Note:** On JDK 21, holding a `synchronized` block during blocking I/O can "pin" a carrier thread (fixed in JDK 24 via JEP 491!). On JDK 21, prefer `ReentrantLock` around blocking I/O sections.

---

### 4.3 Modern Java 21–25 Features

Modern Java is concise, expressive, and safe:

```java
// Sealed interface restricts which types can implement it
sealed interface Shape permits Circle, Rectangle {}

// Records give immutable data carriers with equals/hashCode/toString/getters free!
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}

// Exhaustive pattern matching switch (compiler verifies ALL cases!)
static double area(Shape shape) {
    return switch (shape) {
        case Circle(double r) -> Math.PI * r * r;
        case Rectangle(double w, double h) -> w * h;
    };
}
```

Other standout modern features:
- **Sequenced Collections (`List.getFirst()`, `List.getLast()`, `reversed()`).**
- **Record Patterns & `instanceof` pattern matching** (`if (obj instanceof String s)`).
- **Scoped Values & Structured Concurrency** (Java 21–25 progression for safer request-scoped context than `ThreadLocal` and cleaner fan-out/fan-in tasks).

---

### 4.4 Spring Security Essentials

Every HTTP request passes through Spring Security's **SecurityFilterChain** before hitting your controllers:

```text
  Request ──► [ CORS ] ──► [ JWT Auth Filter ] ──► [ Authorization ] ──► Controller
```

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable) // Stateless JWT REST API
            .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health", "/api/auth/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

### 4.5 Microservices, Kafka & Resilience4j

- **Apache Kafka (Event-Driven Async):** Instead of Service A calling Service B synchronously for emails/analytics, Service A publishes an `OrderPlaced` event to a Kafka topic; multiple independent consumer groups process it reliably at their own pace.
- **Resilience4j:** Protects distributed calls with **Circuit Breakers** (stop hammering a failing service), **Retries** (with exponential backoff), **Timeouts**, and **Rate Limiters**.
- **Multi-Stage `Dockerfile` for Spring Boot:**
```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN ./mvnw -q package -DskipTests || mvn -q package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S spring && adduser -S spring -G spring
USER spring
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-XX:+UseG1GC", "-XX:MaxRAMPercentage=75.0", "-jar", "app.jar"]
```

---

## Module 5: 3 Progressive Mini-Projects

### Mini-Project 1 (Beginner): Console Student Gradebook

**Goal:** Store students and their scores, compute averages, letter grades, and class summary.  
**Skills Used:** Classes, `ArrayList`, `HashMap`, loops, formatted output.

```java
// GradebookApp.java
import java.util.*;

class Student {
    private final String name;
    private final List<Double> scores = new ArrayList<>();

    Student(String name) { this.name = name; }

    void addScore(double score) {
        if (score < 0 || score > 100) throw new IllegalArgumentException("Score must be 0..100");
        scores.add(score);
    }

    double average() {
        if (scores.isEmpty()) return 0;
        double sum = 0;
        for (double s : scores) sum += s;
        return sum / scores.size();
    }

    String letterGrade() {
        double avg = average();
        if (avg >= 90) return "A";
        if (avg >= 80) return "B";
        if (avg >= 70) return "C";
        if (avg >= 60) return "D";
        return "F";
    }

    String name() { return name; }
}

public class GradebookApp {
    public static void main(String[] args) {
        Map<String, Student> book = new LinkedHashMap<>();

        Student maya = new Student("Maya");
        maya.addScore(92); maya.addScore(96); maya.addScore(88);

        Student arjun = new Student("Arjun");
        arjun.addScore(78); arjun.addScore(84); arjun.addScore(81);

        book.put(maya.name(), maya);
        book.put(arjun.name(), arjun);

        System.out.println("=== Class Report ===");
        for (Student s : book.values()) {
            System.out.printf("%-10s | Avg: %5.1f | Grade: %s%n",
                s.name(), s.average(), s.letterGrade());
        }
    }
}
```

**Expected Output:**
```text
=== Class Report ===
Maya       | Avg:  92.0 | Grade: A
Arjun      | Avg:  81.0 | Grade: B
```

---

### Mini-Project 2 (Intermediate): Thread-Safe Task Service Core

**Goal:** Build a clean, immutable domain model using Java `record`s, custom exceptions, `ConcurrentHashMap`, and Streams filtering.

```java
// TaskApp.java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;

enum Priority { LOW, MEDIUM, HIGH }

record Task(long id, String title, Priority priority, boolean done) {
    Task markDone() {
        return new Task(id, title, priority, true);
    }
}

class TaskNotFoundException extends RuntimeException {
    TaskNotFoundException(long id) { super("Task not found: " + id); }
}

class TaskService {
    private final Map<Long, Task> store = new ConcurrentHashMap<>();
    private final AtomicLong ids = new AtomicLong(1);

    Task create(String title, Priority priority) {
        if (title == null || title.isBlank()) {
            throw new IllegalArgumentException("Title cannot be blank");
        }
        long id = ids.getAndIncrement();
        Task task = new Task(id, title.trim(), priority, false);
        store.put(id, task);
        return task;
    }

    Task complete(long id) {
        Task updated = store.computeIfPresent(id, (_k, t) -> t.markDone());
        if (updated == null) throw new TaskNotFoundException(id);
        return updated;
    }

    List<Task> listPendingByPriority(Priority priority) {
        return store.values().stream()
            .filter(t -> !t.done() && t.priority() == priority)
            .sorted(Comparator.comparingLong(Task::id))
            .toList();
    }
}

public class TaskApp {
    public static void main(String[] args) {
        TaskService service = new TaskService();
        Task t1 = service.create("Write JUnit tests", Priority.HIGH);
        service.create("Refactor DTOs", Priority.MEDIUM);
        service.create("Add Dockerfile", Priority.HIGH);

        service.complete(t1.id());
        System.out.println("Pending HIGH: " + service.listPendingByPriority(Priority.HIGH));
    }
}
```

**Expected Output:**
```text
Pending HIGH: [Task[id=3, title=Add Dockerfile, priority=HIGH, done=false]]
```

---

### Mini-Project 3 (Advanced): Concurrent Service Aggregator with Virtual Threads

**Goal:** Fetch 5 simulated downstream microservices concurrently using **Java 21+ Virtual Threads** and collect results safely. Total time ≈ slowest call (~120ms), NOT the sum (~500ms)!

```java
// AggregatorApp.java
import java.util.*;
import java.util.concurrent.*;

record ServiceResult(String service, String payload, long elapsedMs) {}

public class AggregatorApp {
    static ServiceResult callService(String name, long latencyMs) throws InterruptedException {
        long start = System.currentTimeMillis();
        Thread.sleep(latencyMs); // Simulates blocking HTTP/DB I/O
        return new ServiceResult(name, "OK", System.currentTimeMillis() - start);
    }

    public static void main(String[] args) throws Exception {
        Map<String, Long> services = Map.of(
            "profile", 80L,
            "orders", 120L,
            "recommendations", 100L,
            "wallet", 60L,
            "notifications", 90L
        );

        long wallStart = System.currentTimeMillis();
        try (ExecutorService vThreads = Executors.newVirtualThreadPerTaskExecutor()) {
            List<Future<ServiceResult>> futures = services.entrySet().stream()
                .map(e -> vThreads.submit(() -> callService(e.getKey(), e.getValue())))
                .toList();

            for (Future<ServiceResult> f : futures) {
                ServiceResult res = f.get(2, TimeUnit.SECONDS);
                System.out.printf("%-16s -> %s (%dms)%n", res.service(), res.payload(), res.elapsedMs());
            }
        }
        System.out.println("Total wall time: " + (System.currentTimeMillis() - wallStart) + "ms");
    }
}
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

### Exercise 1: FizzBuzz with Modern `switch`/Conditionals
Print numbers 1 to 15: `"Fizz"` for multiples of 3, `"Buzz"` for 5, `"FizzBuzz"` for both.

<details><summary><b>Solution 1</b></summary>

```java
for (int i = 1; i <= 15; i++) {
    if (i % 15 == 0) System.out.println("FizzBuzz");
    else if (i % 3 == 0) System.out.println("Fizz");
    else if (i % 5 == 0) System.out.println("Buzz");
    else System.out.println(i);
}
```
</details>

### Exercise 2: Word Frequency Counter
Given a sentence, return a `Map<String, Integer>` counting each lowercase word.

<details><summary><b>Solution 2</b></summary>

```java
import java.util.*;

static Map<String, Integer> wordCount(String text) {
    Map<String, Integer> freq = new HashMap<>();
    for (String word : text.toLowerCase().split("\\W+")) {
        if (!word.isBlank()) freq.merge(word, 1, Integer::sum);
    }
    return freq;
}
```
</details>

### Exercise 3: Palindrome Checker
Return `true` if a string reads the same forwards and backwards (ignoring case and spaces).

<details><summary><b>Solution 3</b></summary>

```java
static boolean isPalindrome(String input) {
    String clean = input.replaceAll("\\s+", "").toLowerCase();
    return clean.equals(new StringBuilder(clean).reverse().toString());
}
```
</details>

### Exercise 4: Generic `firstOrDefault` Helper
Write a generic method returning the first element of a `List<T>` or a default value if empty.

<details><summary><b>Solution 4</b></summary>

```java
static <T> T firstOrDefault(List<T> items, T fallback) {
    return (items == null || items.isEmpty()) ? fallback : items.getFirst();
}
```
</details>

### Exercise 5: Stream Filter & Transform
Given a list of integers, return a sorted list of squares of all even numbers.

<details><summary><b>Solution 5</b></summary>

```java
static List<Integer> evenSquaresSorted(List<Integer> nums) {
    return nums.stream()
        .filter(n -> n % 2 == 0)
        .map(n -> n * n)
        .sorted()
        .toList();
}
```
</details>

### Exercise 6: Immutable Money `record` with Validation
Create a `record Money(double amount, String currency)` rejecting negative amounts or blank currencies.

<details><summary><b>Solution 6</b></summary>

```java
record Money(double amount, String currency) {
    Money {
        if (amount < 0) throw new IllegalArgumentException("Amount must be >= 0");
        if (currency == null || currency.isBlank()) throw new IllegalArgumentException("Currency required");
    }
}
```
</details>

### Exercise 7: Safe Division Returning `Optional<Double>`
Return `Optional.empty()` when dividing by zero instead of throwing or returning `Infinity`.

<details><summary><b>Solution 7</b></summary>

```java
static Optional<Double> safeDivide(double a, double b) {
    return b == 0 ? Optional.empty() : Optional.of(a / b);
}
```
</details>

### Exercise 8: Read All Non-Empty Lines with NIO.2
Given a `Path`, return all trimmed, non-blank lines.

<details><summary><b>Solution 8</b></summary>

```java
static List<String> readCleanLines(Path path) throws IOException {
    try (var lines = Files.lines(path)) {
        return lines.map(String::trim).filter(s -> !s.isEmpty()).toList();
    }
}
```
</details>

### Exercise 9: Sealed Result Type + Pattern Matching
Model `Result` as either `Success(String data)` or `Failure(String error)` and format it.

<details><summary><b>Solution 9</b></summary>

```java
sealed interface Result permits Success, Failure {}
record Success(String data) implements Result {}
record Failure(String error) implements Result {}

static String format(Result r) {
    return switch (r) {
        case Success(String data) -> "OK: " + data;
        case Failure(String err) -> "ERR: " + err;
    };
}
```
</details>

### Exercise 10: Run Two Tasks in Parallel with `CompletableFuture`
Combine results from two async suppliers into one formatted string.

<details><summary><b>Solution 10</b></summary>

```java
CompletableFuture<Integer> a = CompletableFuture.supplyAsync(() -> 10);
CompletableFuture<Integer> b = CompletableFuture.supplyAsync(() -> 32);
int total = a.thenCombine(b, Integer::sum).join();
System.out.println("Total: " + total); // 42
```
</details>

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 10 Common Beginner Mistakes

| # | Mistake | Why It Hurts | Fix |
|---|---------|-------------|-----|
| 1 | Comparing Strings with `==` | Checks memory address, not characters | Always use `.equals()` |
| 2 | Concatenating Strings with `+` in tight loops | Creates thousands of temporary objects | Use `StringBuilder` |
| 3 | Forgetting `hashCode()` when overriding `equals()` | Breaks `HashMap` and `HashSet` lookups | Override both or use a `record` |
| 4 | Not closing files/DB connections | Leaks file descriptors & connections | Always use `try-with-resources` |
| 5 | Using `HashMap` across multiple threads | Race conditions & corrupted state | Use `ConcurrentHashMap` |
| 6 | Calling `raw new Thread()` per request | Exhausts OS memory under load | Use `ExecutorService` / Virtual Threads |
| 7 | Field injection (`@Autowired private Repo r`) | Harder to test & hides dependencies | Use constructor injection |
| 8 | Swallowing exceptions in empty `catch` blocks | Hides real bugs silently | Log with context & rethrow/handle |
| 9 | Ignoring JPA N+1 queries | 100× slower database reads | Use `JOIN FETCH` or `@EntityGraph` |
| 10 | Shipping JDK instead of JRE in Docker | Bloated container image & larger attack surface | Use multi-stage build with `eclipse-temurin:21-jre-alpine` |

### Self-Assessment Mastery Checklist

- **Level 1 — Beginner**
  - [ ] I can install JDK 21/25, compile (`javac`), and run (`java`) programs from the terminal.
  - [ ] I understand `public static void main`, packages, and Maven/Gradle project layout.
  - [ ] I can write variables, `switch` expressions, loops, and methods confidently.
- **Level 2 — Core Foundations**
  - [ ] I can explain primitives vs objects, Stack vs Heap, and why `==` differs from `.equals()`.
  - [ ] I can apply all 4 OOP pillars and choose `List`, `Set`, or `Map` appropriately.
  - [ ] I can use `try-with-resources`, custom exceptions, and Generics cleanly.
- **Level 3 — Intermediate Builder**
  - [ ] I can write Stream pipelines with `filter`/`map`/`collect`/`groupingBy` and `Optional`.
  - [ ] I can use `ExecutorService`, `PreparedStatement`, and JPA/Hibernate entities safely.
  - [ ] I can build, validate (`@Valid`), and unit-test (JUnit 5 + Mockito) Spring Boot REST APIs.
- **Level 4 — Advanced Mastery**
  - [ ] I understand JVM Heap/Metaspace and when to pick G1GC vs ZGC.
  - [ ] I can use `CompletableFuture`, Virtual Threads, Records, Sealed interfaces, and pattern matching `switch`.
  - [ ] I understand Spring Security filter chains, Kafka event-driven patterns, Resilience4j fault tolerance, and multi-stage Docker deployments.
