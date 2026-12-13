# Java Roadmap

Target: Java 25 (LTS). Everything here also works on Java 21 unless it is marked.

Markers:
- `[22]`, `[24]`, `[25]`: the feature is final only from that release onwards
- `[preview]`: preview or incubator feature in JDK 25; needs `--enable-preview` and may change

## How this repo works

- Each section below maps to a folder in this repo (zero-based numbering, e.g. `000. Java Fundamentals`).
- Notes inside a folder are numbered `001.`, `002.`, ... in the order listed.
- Practice code for a folder goes in a `practice/` subfolder inside it.
- Tick a box only when you have written the note AND can explain the topic without looking.
- When a new JDK ships (every March and September), add an entry to `001. Modern Java/024` and update any note it affects.

---

## 000. Java Fundamentals

A quick pass through the basics. The aim is the pitfalls and the exact rules, not syntax you already use every day.

### 1. Setup and tooling
- [ ] 001. JDK vs JRE vs JVM; how `javac` and `java` work; launching single-file and multi-file source programs `[22]`
- [ ] 002. JDK distributions (Temurin, Oracle, Corretto), SDKMAN, `JAVA_HOME`, switching versions
- [ ] 003. Packages, imports, classpath vs module path, naming conventions
- [ ] 004. Using `jshell` for quick experiments

### 2. Language core and pitfalls
- [ ] 005. Primitive Types
  - ranges, overflow, implicit vs explicit casting, floating-point precision
- [ ] 006. Wrapper Classes
  - autoboxing, `Integer` cache pitfalls, `NullPointerException` from unboxing
- [ ] 007. Operators
  - precedence, integer division, `==` vs `equals`
- [ ] 008. Loops
  - labeled `break`/`continue` (switch expressions are covered in 001)
- [ ] 009. Arrays
  - declaration, multi-dimensional, `Arrays` utility class
- [ ] 010. Methods
  - pass-by-value (even for references), varargs, overload resolution rules

### 3. Strings and text
- [ ] 011. String Pool and Immutability
  - `intern()`, compact strings
- [ ] 012. StringBuilder vs StringBuffer
  - when concatenation is fine (invokedynamic since Java 9)
- [ ] 013. String Methods and Text Blocks
  - common methods, `String.format`, `formatted`
- [ ] 014. Regex
  - `Pattern`, `Matcher`, groups, common mistakes
- [ ] 015. Character Encoding
  - UTF-8, `Charset`, bytes vs chars, UTF-8 as the default since Java 18

### 4. Object-oriented programming
- [ ] 016. Classes and Objects
  - constructors, `this`, initialization order (language rules)
- [ ] 017. Access Modifiers and Encapsulation
  - getters/setters vs immutability
- [ ] 018. static and final
  - static nested classes, initializer blocks
- [ ] 019. Inheritance
  - `super`, overriding, `@Override`, covariant return types
- [ ] 020. Polymorphism
  - dynamic dispatch, upcasting and downcasting
- [ ] 021. Abstract Classes vs Interfaces
  - default, static and private interface methods
- [ ] 022. Inner, Local and Anonymous Classes
- [ ] 023. The Object Class
  - `equals`, `hashCode`, `toString`, `clone`, and the contracts between them
- [ ] 024. Composition over Inheritance
- [ ] 025. Enums
  - fields, methods, abstract methods, `EnumMap`, `EnumSet`

### 5. Exceptions
- [ ] 026. Exception Hierarchy
  - `Throwable`, `Error`, checked vs unchecked
- [ ] 027. try, catch and finally
  - multi-catch, try-with-resources, `AutoCloseable`
- [ ] 028. Custom Exceptions
  - exception chaining, suppressed exceptions
- [ ] 029. Exception Best Practices
  - what to catch, what to log, what to rethrow
- [ ] 030. Assertions and Defensive Checks
  - `Objects.requireNonNull`, `Objects.checkIndex`

### 6. Generics
- [ ] 031. Generics Basics
  - generic classes, methods, interfaces
- [ ] 032. Bounded Types and Wildcards
  - PECS (producer extends, consumer super)
- [ ] 033. Type Erasure
  - and its consequences
- [ ] 034. Generics Pitfalls
  - arrays, raw types, heap pollution, `@SafeVarargs`

### 7. Core APIs
- [ ] 035. Date and Time API
  - `java.time`: `LocalDate`, `Instant`, `ZonedDateTime`, `Duration`, `Clock`, formatting
- [ ] 036. Optional
  - done right, and where not to use it
- [ ] 037. Math, BigDecimal and Random
  - `Math`, `BigInteger`, `BigDecimal` (money), `Random`, `RandomGenerator` (17), `SecureRandom`
- [ ] 038. File I/O with NIO
  - `java.nio.file`: `Path`, `Files`, reading, writing, walking directories
- [ ] 039. I/O Streams
  - byte and char streams (`InputStream`, `Reader`), buffering; Java serialization as legacy and a security risk
- [ ] 040. HTTP Client
  - `java.net.http.HttpClient`: sync, async, timeouts
- [ ] 041. Properties and Environment Variables
  - system properties, `Properties`, `Runtime`
- [ ] 042. Logging
  - `java.util.logging`, `System.Logger`, SLF4J + Logback

### 8. Reflection, annotations and proxies
- [ ] 043. Annotations
  - built-in, custom, retention, targets
- [ ] 044. Reflection API
  - classes, methods, fields, invoking, `setAccessible`, limits under the module system
- [ ] 045. Dynamic Proxies
  - JDK `Proxy` vs class-based proxies (CGLIB, ByteBuddy)
- [ ] 046. How Frameworks Use Reflection
  - Spring, Hibernate; why `@Transactional` on a self-invoked method does nothing

**Practice (`000. Java Fundamentals/practice`)**
- [ ] CLI expense tracker (classes, collections, `java.time`, file persistence), built with Maven and tested with JUnit
- [ ] Bank account model with custom exceptions and an immutable money type
- [ ] Mini dependency-injection container using reflection and annotations
- [ ] 30 small exercises (strings, arrays, recursion, OOP)

---

## 001. Modern Java (Java 8 to 25)

### 1. Functional style
- [ ] 001. Lambdas and Functional Interfaces
  - `Function`, `Predicate`, `Supplier`, `Consumer`, `BiFunction`
- [ ] 002. Method References
  - the four kinds
- [ ] 003. Streams API
  - `map`, `filter`, `flatMap`, `reduce`, `collect`, laziness, short-circuiting
- [ ] 004. Primitive and Parallel Streams
  - primitive streams; `parallelStream` and when not to use it (internals in 003)
- [ ] 005. Stream Gatherers `[24]`
  - `Stream.gather`, built-in gatherers, writing your own

### 2. Language features
- [ ] 006. var
  - local variable type inference and its limits
- [ ] 007. Switch Expressions
  - arrow labels, `yield`
- [ ] 008. Records
  - compact constructors, as DTOs and value objects, limits
- [ ] 009. Sealed Classes and Interfaces
- [ ] 010. Pattern Matching
  - `instanceof` and `switch`, guards (`when`), exhaustiveness
- [ ] 011. Record Patterns
  - nested deconstruction
- [ ] 012. Unnamed Variables and Patterns `[22]`
  - `_`
- [ ] 013. Flexible Constructor Bodies `[25]`
  - statements before `super(...)`
- [ ] 014. Compact Source Files `[25]`
  - instance `main` methods, `java.lang.IO`
- [ ] 015. Module Import Declarations `[25]`
  - `import module java.base;`
- [ ] 016. Markdown Doc Comments `[23]`
  - `///`

### 3. Concurrency features (overview; depth in 003)
- [ ] 017. Virtual Threads
  - what they are and the thread-per-request model (21)
- [ ] 018. Scoped Values `[25]`
  - a replacement for `ThreadLocal`
- [ ] 019. Structured Concurrency `[preview]`
  - `StructuredTaskScope`

### 4. Preview and incubating features
- [ ] 020. Preview Features
  - how they work: `--enable-preview`, `--release`, enabling them in Maven
- [ ] 021. Stable Values and Primitive Patterns `[preview]`
  - check their status in the latest JDK
- [ ] 022. Foreign Function and Memory API `[22]`
  - awareness; replaces JNI

### 5. Release history
- [ ] 023. LTS Release History
  - what changed: 8 -> 11 -> 17 -> 21 -> 25
- [ ] 024. Release Tracker
  - non-LTS releases after 25 (add an entry for each new release)

**Practice (`001. Modern Java/practice`)**
- [ ] Expression evaluator using sealed interfaces, records and pattern matching (no Visitor)
- [ ] Rewrite the 000 expense tracker using records, streams, gatherers and switch patterns

---

## 002. Collections

- [ ] 001. Collections Overview
  - the framework and its hierarchy
- [ ] 002. ArrayList vs LinkedList
  - growth and complexity
- [ ] 003. HashMap Internals
  - buckets, treeification, resizing, load factor; what bad `hashCode` and mutable keys do
- [ ] 004. Sets and Sorted Maps
  - `HashSet`, `LinkedHashMap` (access order, LRU cache), `TreeMap`, `TreeSet`, `NavigableMap`
- [ ] 005. Queues and Deques
  - `Queue`, `Deque`, `PriorityQueue`, `ArrayDeque`
- [ ] 006. Sequenced Collections
  - `SequencedCollection`, `SequencedMap`, `reversed()` (21)
- [ ] 007. Specialised Maps
  - `IdentityHashMap`, `WeakHashMap`, and when they matter
- [ ] 008. Immutable Collections
  - `List.of`, `Map.of`, `Collections.unmodifiable*`, `Stream.toList()`; null handling
- [ ] 009. Comparable vs Comparator
  - comparator chaining; sorting stability
- [ ] 010. Iterators
  - fail-fast vs fail-safe, `ConcurrentModificationException`
- [ ] 011. Collectors
  - `groupingBy` with downstream collectors, `partitioningBy`, `toMap` merge pitfalls, `teeing`
- [ ] 012. Time Complexity Cheat Sheet
  - for every collection
- [ ] 013. Choosing the Right Collection
  - decision guide

**Practice (`002. Collections/practice`)**
- [ ] Implement an LRU cache two ways: with `LinkedHashMap`, then from scratch
- [ ] Implement a simplified `HashMap` with resizing and compare it to the JDK version

---

## 003. Multithreading

Notes 001 to 026 already exist. Revisit them from the beginning, then continue from 027.
Before writing each new note, check whether the old notes already cover it. If they do, update the old note instead and renumber the rest.

- [ ] 027. Thread Pools
  - executor types, sizing, rejection policies, shutdown
- [ ] 028. CompletableFuture in Depth
  - composition, combining, error handling, custom executors
- [ ] 029. Concurrent Collections
  - `ConcurrentHashMap` internals, `CopyOnWriteArrayList`, `BlockingQueue` implementations
- [ ] 030. Synchronizers
  - `Semaphore`, `CountDownLatch`, `CyclicBarrier`, `Phaser`, `Exchanger`
- [ ] 031. ThreadLocal
  - inheritance, and leaks in thread pools
- [ ] 032. Java Memory Model
  - happens-before, `volatile`, safe publication, `final` field semantics
- [ ] 033. Atomics and CAS
  - `AtomicInteger`, `LongAdder`, `VarHandle`
- [ ] 034. ForkJoin Framework
  - work stealing, parallel streams in depth
- [ ] 035. Virtual Threads Deep Dive
  - carrier threads, pinning (no longer caused by `synchronized` since 24), when not to use them, pooling anti-patterns
- [ ] 036. Structured Concurrency and Scoped Values `[preview]` / `[25]`
  - in practice
- [ ] 037. Thread Dumps
  - diagnosing deadlocks and thread starvation (`jstack`, `jcmd Thread.dump_to_file`)
- [ ] 038. Testing Concurrent Code
  - see also `006. JUnit and Mockito/006`

**Practice (`003. Multithreading/practice`)**
- [ ] Concurrent web crawler using virtual threads, `HttpClient` and structured concurrency
- [ ] In-memory key-value store with TTL expiry, tested for thread safety
- [ ] Rate limiter (token bucket) that is safe under contention
- [ ] Write a deliberate deadlock, then find it from a thread dump

---

## 004. JVM Internals

- [ ] 001. JVM Architecture
  - class loader, runtime data areas, execution engine
- [ ] 002. Bytecode and javap
- [ ] 003. Class Loading
  - loading, linking, initialization; class loader hierarchy
- [ ] 004. JVM Memory
  - heap, stack, metaspace; object layout and compact object headers `[25]`; escape analysis
- [ ] 005. JIT Compilation
  - C1, C2, tiered compilation, warm-up
- [ ] 006. Garbage Collection
  - generations, G1 (default), generational ZGC, Shenandoah (generational mode in 25), Parallel, Serial; choosing a collector
- [ ] 007. GC Logs and Tuning
  - `-Xlog:gc*`, tuning basics, common JVM flags
- [ ] 008. The JVM in Containers
  - container awareness, `-XX:MaxRAMPercentage`, CPU limits, why a fixed `-Xmx` is risky
- [ ] 009. Memory Leaks and Heap Dumps
  - `OutOfMemoryError` types, VisualVM, Eclipse MAT
- [ ] 010. Profiling
  - Java Flight Recorder and JDK Mission Control, `jcmd`, `jstack`, `jmap`
- [ ] 011. Benchmarking with JMH
  - the pitfalls of micro-benchmarking
- [ ] 012. Startup Time
  - CDS, the AOT cache (Project Leyden) `[24]`/`[25]`, GraalVM native image (awareness)
- [ ] 013. Modules, jlink and jpackage
  - JPMS (awareness)

**Practice (`004. JVM Internals/practice`)**
- [ ] Write a deliberate memory leak, capture a heap dump, and find the leak in Eclipse MAT
- [ ] Profile a slow program with JFR and fix the hotspot
- [ ] Benchmark two implementations with JMH and explain the result

---

## 005. Maven and Gradle

- [ ] 001. Maven Basics
  - project layout, `pom.xml`, coordinates
- [ ] 002. Dependency Scopes
  - transitive dependencies, exclusions
- [ ] 003. Dependency Management and BOMs
- [ ] 004. Build Lifecycle
  - phases, plugin goals
- [ ] 005. Compiler Settings
  - `maven.compiler.release`, toolchains, enabling preview features
- [ ] 006. Surefire and Failsafe
  - test reports
- [ ] 007. Profiles and Properties
  - resource filtering
- [ ] 008. Multi-Module Builds
  - parent POMs
- [ ] 009. Debugging Dependencies
  - `dependency:tree`, `help:effective-pom`, `versions` plugin
- [ ] 010. Repositories and Publishing
  - `settings.xml`, publishing to Nexus/Artifactory
- [ ] 011. Maven Wrapper
  - reproducible builds
- [ ] 012. Gradle Basics
  - Kotlin DSL, tasks, version catalogs; Maven-to-Gradle mapping

---

## 006. JUnit and Mockito

- [ ] 001. JUnit Jupiter
  - lifecycle, assertions, `@Nested`, `@ParameterizedTest`, extensions
- [ ] 002. AssertJ
  - fluent assertions
- [ ] 003. Mockito
  - mocks, stubs, spies, verification, `ArgumentCaptor`; configuring the Mockito agent on JDK 21+
- [ ] 004. Test Design
  - arrange-act-assert, test data builders, avoiding over-mocking
- [ ] 005. Testcontainers
  - integration testing with a real database
- [ ] 006. Testing Concurrency and Time
  - `Clock` injection, Awaitility
- [ ] 007. Coverage and Mutation Testing
  - JaCoCo, PIT

---

## 007. Design Patterns and SOLID

- [ ] 001. SOLID Principles
  - with Java examples
- [ ] 002. Creational Patterns
  - builder, factory, singleton (and its problems)
- [ ] 003. Structural Patterns
  - adapter, decorator, facade, proxy
- [ ] 004. Behavioural Patterns
  - strategy, observer, template method, command
- [ ] 005. Patterns in Modern Java
  - strategy as a lambda, sealed types and pattern matching instead of Visitor, records as value objects
- [ ] 006. Clean Code
  - naming, small methods, immutability, avoiding nulls
- [ ] 007. Refactoring and Code Smells
- [ ] 008. Domain Modelling
  - value objects, entities, aggregates

---

## 008. Data Access and JSON

The bridge to Spring Boot. Spring Data and `@Transactional` make much more sense once you have done this by hand.

- [ ] 001. JDBC Basics
  - `DriverManager`, `Connection`, `PreparedStatement`, `ResultSet`, SQL injection
- [ ] 002. Transactions
  - commit, rollback, isolation levels, and the anomalies each one prevents
- [ ] 003. Connection Pooling
  - HikariCP
- [ ] 004. SQL Refresher
  - for Java developers: joins, indexes, the N+1 query problem, pagination
- [ ] 005. JSON with Jackson
  - `ObjectMapper`, annotations, records, `java.time` support, common errors

---

## Capstone

- [ ] A small REST-style service in plain Java: JDK `HttpServer` or a minimal library, JDBC with HikariCP, Jackson, virtual threads, JUnit + Testcontainers, and a Maven multi-module build
- [ ] Rebuild the same service in Spring Boot as the first project in the `spring-boot-notes` repo, and write a note comparing the two

---

## Suggested order

Weeks assume a full-time study pace. Alongside a job, expect roughly 12 to 14 weeks.

1. 005. Maven and Gradle (001 to 006) and 006. JUnit and Mockito (001 to 003) first, so every practice project has a build and tests from day one (week 1)
2. 000. Java Fundamentals (weeks 1 to 2)
3. 001. Modern Java and 002. Collections (weeks 3 to 4)
4. Rest of 005 and 006 alongside the above (weeks 3 to 4)
5. 003. Multithreading (weeks 5 to 7)
6. 004. JVM Internals (weeks 7 to 8)
7. 008. Data Access and JSON (week 9)
8. Capstone (week 10)
9. 007. Design Patterns and SOLID (ongoing; write a note whenever a pattern comes up in practice)

After this, move on to the `spring-boot-notes` repo.
