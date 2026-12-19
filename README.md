# Java Notes

Notes and a roadmap for learning Java in depth, from the fundamentals to multithreading, JVM internals and beyond.

The notes are written in plain English. Most of them start with a problem, build up to the solution with small code examples, and end with the common mistakes and a quick summary.

They target **Java 25 (LTS)**.

## Who is this for?

- **You are new to Java, but know basic programming** (variables, conditions, loops). Start with the fundamentals and follow the notes in order.
- **You already work with Java.** Use the notes to revisit a topic, understand why something works the way it does, or catch up on newer features.

The [Roadmap](ROADMAP.md#where-to-start) has a suggested path for both.

## What's inside

The full list of topics, including the ones still to be written, is in the [Roadmap](ROADMAP.md).

### [000. Java Fundamentals](000.%20Java%20Fundamentals)

| Section | Status |
| --- | --- |
| [000. Setup and Tooling](000.%20Java%20Fundamentals/000.%20Setup%20and%20Tooling) | Done |
| [001. Language Core and Pitfalls](000.%20Java%20Fundamentals/001.%20Language%20Core%20and%20Pitfalls) | Done |
| [002. Strings and Text](000.%20Java%20Fundamentals/002.%20Strings%20and%20Text) | Done |
| [003. Object-Oriented Programming](000.%20Java%20Fundamentals/003.%20Object-Oriented%20Programming) | In progress |
| 004. Exceptions | Planned |
| 005. Generics | Planned |
| 006. Core APIs | Planned |
| 007. Reflection, Annotations and Proxies | Planned |

### Other topics

| Topic | Status |
| --- | --- |
| 001. Modern Java (Java 8 to 25) | Planned |
| 002. Collections | Planned |
| [003. Multithreading](003.%20Multithreading) | In progress |
| 004. JVM Internals | Planned |
| 005. Maven and Gradle | Planned |
| 006. JUnit and Mockito | Planned |
| 007. Design Patterns and SOLID | Planned |
| 008. Data Access and JSON | Planned |

## How to read the notes

Folders and notes are numbered, so you can follow them in order. Each note covers one topic, so you can also jump straight to the one you need.

To track your own progress, fork this repo and tick off the topics in the roadmap as you go.

## Running the examples

Many examples in the fundamentals notes are written as **compact source files**, which means there is no class or `public static void main` around the code:

```java
void main() {
    IO.println("Hello, Java!");
}
```

This needs **JDK 25 or later**. To try an example, save it in a file such as `Main.java` and run:

```
java Main.java
```

Some snippets show only the important lines, so put those inside `void main() { ... }` first.
