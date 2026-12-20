# Java Basics

First steps in Java: your first program, type casting, method overloading and simple OOP classes.

## How to run

```bash
cd java_basics
javac -d out $(find src -name "*.java")
java -cp out java_basics.FirstProgram
```

## What's inside (`java_basics/src/`)

| File | Topic |
|---|---|
| `java_basics/FirstProgram.java` | Hello World, `main` method, printing |
| `java_basics/TypeCasting.java` | Implicit and explicit type casting |
| `java_basics/MethodOverload.java` | Method overloading |
| `OOPS/Book.java`, `OOPS/Instructor.java` | Classes, objects, constructors |
| `OOPS/CustomerOrder.java` | Encapsulation with getters and setters |
| `OOPS/mainClass.java`, `OOPS/Test.java` | Using the classes above |

**Next:** move on to the `java-learning` repo for interfaces, streams and reflection.
