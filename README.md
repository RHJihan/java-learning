# Java Learning Guide for Beginners
A structured reference for learning Java fundamentals, with clear explanations and practical examples.

---

## Table of Contents

1. [Introduction to Java](#1-introduction-to-java)
2. [Java Development Kit (JDK) Setup](#2-java-development-kit-jdk-setup)
3. [Your First Java Program](#3-your-first-java-program)
4. [How Java Works — JDK, JRE & JVM](#4-how-java-works--jdk-jre--jvm)
5. [Variables](#5-variables)
6. [Data Types](#6-data-types)
7. [Literals](#7-literals)
8. [Type Conversion](#8-type-conversion)
9. [Operators](#9-operators)
10. [Control Flow — If / Else / Ternary / Switch](#10-control-flow--if--else--ternary--switch)
11. [Loops](#11-loops)
12. [Classes and Objects](#12-classes-and-objects)
13. [Methods](#13-methods)
14. [Method Overloading](#14-method-overloading)
15. [Stack and Heap Memory](#15-stack-and-heap-memory)
16. [Arrays](#16-arrays)
17. [Strings](#17-strings)
18. [Static Variables, Blocks & Methods](#18-static-variables-blocks--methods)
19. [Encapsulation, Getters & Setters](#19-encapsulation-getters--setters)
20. [The `this` Keyword](#20-the-this-keyword)
21. [Constructors](#21-constructors)
22. [Naming Conventions & Anonymous Objects](#22-naming-conventions--anonymous-objects)
23. [Inheritance](#23-inheritance)
24. [Method Overriding & Polymorphism](#24-method-overriding--polymorphism)
25. [Packages & Access Modifiers](#25-packages--access-modifiers)
26. [The `final` Keyword & Object Class](#26-the-final-keyword--object-class)
27. [Upcasting & Downcasting](#27-upcasting--downcasting)
28. [Abstract Classes](#28-abstract-classes)
29. [Inner Classes & Anonymous Inner Classes](#29-inner-classes--anonymous-inner-classes)
30. [Interfaces](#30-interfaces)
31. [Enums](#31-enums)
32. [Annotations & Functional Interfaces](#32-annotations--functional-interfaces)
33. [Lambda Expressions](#33-lambda-expressions)
34. [Exception Handling](#34-exception-handling)
35. [User Input](#35-user-input)
36. [Threads & Concurrency](#36-threads--concurrency)
37. [Collections API](#37-collections-api)
38. [Stream API](#38-stream-api)

---

## 1. Introduction to Java

Java is a **high-level, object-oriented programming language** developed by Sun Microsystems in 1995 (now owned by Oracle). It follows the **"Write Once, Run Anywhere"** principle — Java code is compiled into bytecode that runs on the Java Virtual Machine (JVM), making it platform-independent.

**Common uses of Java:**
- Android app development
- Enterprise-level web applications
- Desktop applications
- Backend APIs and microservices

---

## 2. Java Development Kit (JDK) Setup

### What You Need
- **JDK (Java Development Kit)** — tools to *write and compile* Java code (includes the compiler `javac`)
- **JRE (Java Runtime Environment)** — tools to *run* Java programs

### Installing on Debian/Ubuntu Linux

```bash
# Install JRE (to run Java programs)
sudo apt install default-jre

# Install JDK (to compile and run — recommended for developers)
sudo apt install default-jdk

# Verify Java installation
java --version

# Verify compiler installation
javac --version
```

**Expected output:**
```
openjdk 17.0.x ...
javac 17.0.x
```

### Installing on Windows / macOS
Download the installer from [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/) and follow the setup wizard. After installation, verify with `java --version` in your terminal.

---

## 3. Your First Java Program

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

**How to run it:**
```bash
javac HelloWorld.java   # Compiles to HelloWorld.class (bytecode)
java HelloWorld         # Runs the program
```

**Breaking it down:**
| Part | Meaning |
|------|---------|
| `public class HelloWorld` | Defines a class named `HelloWorld` (filename must match) |
| `public static void main` | Entry point — Java starts execution here |
| `String[] args` | Command-line arguments passed to the program |
| `System.out.println(...)` | Prints text followed by a newline |

---

## 4. How Java Works — JDK, JRE & JVM

```
  Your Code (.java)
        │
        ▼
  javac Compiler  ◄-- Part of JDK
        │
        ▼
  Bytecode (.class)
        │
        ▼
  JVM (Java Virtual Machine)  ◄-- Part of JRE
        │
        ▼
  Machine-specific output (runs on any OS)
```

| Component | Full Name | Role |
|-----------|-----------|------|
| **JDK** | Java Development Kit | Complete toolkit for developers: compiler + JRE |
| **JRE** | Java Runtime Environment | Runs compiled Java programs; includes JVM + libraries |
| **JVM** | Java Virtual Machine | Executes bytecode; makes Java platform-independent |

> **Key insight:** JDK ⊃ JRE ⊃ JVM. If you're developing, install the JDK.

---

## 5. Variables

A variable is a **named container** that stores a value in memory.

```java
int age = 25;           // integer
double price = 9.99;    // decimal number
char grade = 'A';       // single character
boolean isJavaFun = true;
String name = "Alice";  // text (String is a class, not a primitive)
```

**Rules for variable names:**
- Must start with a letter, `$`, or `_`
- Cannot use Java reserved keywords (e.g., `int`, `class`)
- Case-sensitive: `age` and `Age` are different variables
- Use `camelCase` by convention: `myVariableName`

---

## 6. Data Types

Java is **statically typed** — every variable must have a declared type.

### Primitive Data Types

| Type | Size | Range / Example |
|------|------|-----------------|
| `byte` | 1 byte | -128 to 127 |
| `short` | 2 bytes | -32,768 to 32,767 |
| `int` | 4 bytes | ~±2.1 billion |
| `long` | 8 bytes | very large integers; suffix `L` e.g. `100L` |
| `float` | 4 bytes | decimal; suffix `f` e.g. `3.14f` |
| `double` | 8 bytes | precise decimal e.g. `3.14159` |
| `char` | 2 bytes | single character e.g. `'A'` |
| `boolean` | 1 bit | `true` or `false` |

### Non-Primitive (Reference) Types
- `String`, arrays, classes, interfaces — stored as references pointing to objects in heap memory.

```java
int x = 10;           // primitive — value stored directly
String s = "Hello";   // reference — points to object in heap
```

---

## 7. Literals

A **literal** is a fixed value written directly in the source code.

```java
int decimal   = 100;        // decimal literal
int hex       = 0x1F;       // hexadecimal literal (= 31)
int binary    = 0b1010;     // binary literal (= 10)
long bigNum   = 10_000_000L; // underscore for readability
double pi     = 3.14159;
float temp    = 98.6f;
char letter   = 'Z';
boolean flag  = true;
String text   = "Java";     // String literal
```

---

## 8. Type Conversion

### Widening (Implicit) — Safe, automatic
Converting a smaller type to a larger one — no data loss.

```java
int i = 100;
long l = i;       // int → long (automatic)
double d = i;     // int → double (automatic)
```

### Narrowing (Explicit Cast) — Possible data loss
Converting a larger type to a smaller one — requires a cast.

```java
double d = 9.99;
int i = (int) d;   // i = 9 (decimal part is truncated, not rounded)

long bigNum = 1234567890123L;
int smaller = (int) bigNum;  // data may be lost
```

---

## 9. Operators

### Assignment Operators
```java
int x = 10;
x += 5;   // x = x + 5  → 15
x -= 3;   // x = x - 3  → 12
x *= 2;   // x = x * 2  → 24
x /= 4;   // x = x / 4  → 6
x %= 4;   // x = x % 4  → 2
```

### Relational (Comparison) Operators
```java
int a = 5, b = 10;
System.out.println(a == b);   // false — equal to
System.out.println(a != b);   // true  — not equal
System.out.println(a > b);    // false — greater than
System.out.println(a < b);    // true  — less than
System.out.println(a >= 5);   // true  — greater than or equal
System.out.println(b <= 10);  // true  — less than or equal
```

### Logical Operators
```java
boolean x = true, y = false;
System.out.println(x && y);  // false — AND: both must be true
System.out.println(x || y);  // true  — OR:  at least one true
System.out.println(!x);      // false — NOT: inverts value
```

---

## 10. Control Flow — If / Else / Ternary / Switch

### if / else if / else
```java
int score = 75;

if (score >= 90) {
    System.out.println("Grade: A");
} else if (score >= 75) {
    System.out.println("Grade: B");
} else if (score >= 60) {
    System.out.println("Grade: C");
} else {
    System.out.println("Grade: F");
}
```

### Ternary Operator
A compact alternative to a simple `if-else`.

```java
// Syntax: condition ? value_if_true : value_if_false
int age = 20;
String status = (age >= 18) ? "Adult" : "Minor";
System.out.println(status);  // Adult
```

### Switch Statement
Use when comparing a single variable against multiple specific values.

```java
int day = 3;

switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Other day");
}
```

> **`break`** stops execution from falling through to the next case. Without it, Java continues running subsequent cases.

---

## 11. Loops

Use loops to repeat a block of code.

### Why Loops?
Without loops, printing numbers 1–1000 would require 1000 `println` lines. Loops eliminate this repetition.

### while Loop
Use when you don't know in advance how many times to loop.

```java
int i = 1;
while (i <= 5) {
    System.out.println(i);
    i++;
}
```

### do-while Loop
Executes the body **at least once** before checking the condition.

```java
int i = 1;
do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

### for Loop
Use when you know exactly how many times to iterate.

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

### Which Loop to Use?

| Situation | Best Loop |
|-----------|-----------|
| Known number of iterations | `for` |
| Unknown iterations, check condition first | `while` |
| Must run at least once | `do-while` |
| Iterating over an array/collection | enhanced `for` (see Arrays section) |

---

## 12. Classes and Objects

### Theory
Java is object-oriented. Everything revolves around **classes** (blueprints) and **objects** (instances built from blueprints).

- **Class** → the blueprint (e.g., a `Car` design)
- **Object** → the actual thing (e.g., your specific red Toyota)

### Practical Example

```java
// Class definition (blueprint)
class Car {
    // Fields (attributes / state)
    String brand;
    int year;
    String color;

    // Method (behavior)
    void startEngine() {
        System.out.println(brand + " engine started!");
    }
}

// Main class to create and use objects
public class Main {
    public static void main(String[] args) {
        // Creating objects using the 'new' keyword
        Car car1 = new Car();
        car1.brand = "Toyota";
        car1.year = 2022;
        car1.color = "Red";

        Car car2 = new Car();
        car2.brand = "Honda";
        car2.year = 2021;

        car1.startEngine();  // Toyota engine started!
        car2.startEngine();  // Honda engine started!
    }
}
```

---

## 13. Methods

A **method** is a named block of code that performs a task and can be reused.

```java
class Calculator {

    // Method with no return value
    void greet() {
        System.out.println("Welcome to Calculator!");
    }

    // Method that takes parameters and returns a value
    int add(int a, int b) {
        return a + b;
    }

    double divide(double a, double b) {
        if (b == 0) {
            System.out.println("Error: Division by zero");
            return 0;
        }
        return a / b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        calc.greet();
        System.out.println(calc.add(5, 3));         // 8
        System.out.println(calc.divide(10.0, 4.0)); // 2.5
    }
}
```

---

## 14. Method Overloading

**Method overloading** allows multiple methods with the **same name** but **different parameters** within a class. Java determines which method to call based on the argument types/count.

```java
public class Sum {

    // Two int parameters
    public int sum(int x, int y) {
        return x + y;
    }

    // Three int parameters
    public int sum(int x, int y, int z) {
        return x + y + z;
    }

    // Two double parameters
    public double sum(double x, double y) {
        return x + y;
    }

    public static void main(String[] args) {
        Sum s = new Sum();
        System.out.println(s.sum(10, 20));         // 30
        System.out.println(s.sum(10, 20, 30));     // 60
        System.out.println(s.sum(10.5, 20.5));     // 31.0
    }
}
```

> Overloading is resolved at **compile time** (static polymorphism).

---

## 15. Stack and Heap Memory

Java manages memory in two primary areas:

### Stack Memory
- Stores **local variables**, **method calls**, and **primitive values**
- Automatically allocated when a method is called and freed when it returns
- Fast access, but limited in size
- If it overflows: `StackOverflowError` (usually caused by infinite recursion)

### Heap Memory
- Stores **objects** (anything created with `new`)
- Managed by the **Garbage Collector** — automatically frees unused objects
- Larger, but slower to access than stack

```java
public class MemoryDemo {
    public static void main(String[] args) {
        int x = 5;             // stored on STACK
        String s = "Hello";    // "Hello" object stored on HEAP; reference 's' on STACK
        int[] arr = new int[3]; // array object on HEAP; reference 'arr' on STACK
    }
}
```

---

## 16. Arrays

### Why Arrays?
When you need to store many values of the same type (e.g., 100 student scores), declaring 100 separate variables is impractical. An array groups them under one name.

### Creating Arrays

```java
// Declaration and initialization
int[] numbers = {10, 20, 30, 40, 50};

// Declaration then allocation
int[] scores = new int[5]; // creates array of 5 zeros
scores[0] = 95;
scores[1] = 87;

// Access by index (0-based)
System.out.println(numbers[0]); // 10
System.out.println(numbers.length); // 5
```

### Enhanced for Loop (for-each)
A cleaner way to iterate over arrays and collections:

```java
int[] nums = {1, 2, 3, 4, 5};
for (int n : nums) {
    System.out.println(n);
}
```

### Multi-Dimensional Arrays

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
System.out.println(matrix[1][2]); // 6 (row 1, column 2)
```

### Jagged Arrays (rows of different lengths)

```java
int[][] jagged = new int[3][];
jagged[0] = new int[]{1, 2};
jagged[1] = new int[]{3, 4, 5};
jagged[2] = new int[]{6};
```

### 3D Arrays

```java
int[][][] cube = new int[2][3][4]; // 2 layers, 3 rows, 4 columns
```

### Array of Objects

```java
class Student {
    String name;
    int grade;
}

Student[] students = new Student[3];
students[0] = new Student();
students[0].name = "Alice";
students[0].grade = 90;
```

### Drawbacks of Arrays
- **Fixed size** — can't grow or shrink after creation
- **No built-in utilities** — no easy insert/delete
- **Single type only** — can't mix data types
- Use `ArrayList` (from Collections) when you need a resizable list.

---

## 17. Strings

### What is a String?
A `String` is an object that stores a **sequence of characters** using UTF-16 encoding (2 bytes per character). Strings are **immutable** — once created, the value cannot be changed.

### Creating Strings

```java
// String literal (stored in String Constant Pool — memory-efficient)
String s1 = "Hello";

// Using 'new' keyword (always creates a new object in heap)
String s2 = new String("Hello");
```

> Prefer string literals for efficiency. If `"Hello"` already exists in the pool, Java reuses it rather than creating a new object.

### Common String Methods

```java
String str = "Java Programming";

System.out.println(str.length());          // 16
System.out.println(str.toUpperCase());     // JAVA PROGRAMMING
System.out.println(str.toLowerCase());     // java programming
System.out.println(str.charAt(0));         // J
System.out.println(str.indexOf("Pro"));    // 5
System.out.println(str.substring(5, 10));  // Progr
System.out.println(str.contains("Java"));  // true
System.out.println(str.replace("Java", "Python")); // Python Programming
System.out.println(str.trim());            // removes leading/trailing spaces
```

### Mutable vs Immutable

```java
String immutable = "Hello";
immutable = immutable + " World"; // creates a NEW String object; old one is discarded

// For frequent modifications, use StringBuilder (not thread-safe, faster)
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");
sb.insert(5, ",");
sb.reverse();
System.out.println(sb.toString()); // dlroW ,olleH

// StringBuffer — same as StringBuilder but thread-safe (synchronized)
StringBuffer sbf = new StringBuffer("Thread-safe");
sbf.append(" string");
```

| | `String` | `StringBuilder` | `StringBuffer` |
|--|----------|-----------------|----------------|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes | No | Yes |
| Performance | Slow for many changes | Fast | Moderate |

---

## 18. Static Variables, Blocks & Methods

### Static Variable
Belongs to the **class**, not any individual object. All objects share the same static variable.

```java
class Mobile {
    String name;
    int price;
    static int count = 0; // shared across all instances

    public Mobile() {
        count++; // increments every time a new object is created
    }
}

public class Main {
    public static void main(String[] args) {
        Mobile m1 = new Mobile();
        Mobile m2 = new Mobile();
        System.out.println(Mobile.count); // 2
    }
}
```

### Static Block
Runs **once** when the class is first loaded into memory. Used for one-time initialization logic.

```java
class Config {
    static String dbUrl;

    static {
        // Runs once when Config class is loaded
        dbUrl = "jdbc:mysql://localhost:3306/mydb";
        System.out.println("Static block executed!");
    }
}
```

### Static Method
Belongs to the class; can be called without creating an object. Cannot access non-static (instance) variables directly.

```java
class MathUtils {
    // Static method — called via class name
    public static int square(int n) {
        return n * n;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(MathUtils.square(5)); // 25
    }
}
```

---

## 19. Encapsulation, Getters & Setters

**Encapsulation** is an OOP principle of bundling data (fields) and the methods that operate on it into a single class, while **restricting direct access** to the data using access modifiers.

### Why Encapsulate?
- Protects internal state from invalid values
- Makes code easier to maintain and change
- Hides implementation details

```java
class Person {
    // Private fields — cannot be accessed directly from outside
    private String name;
    private int age;

    // Getter — read the value
    public String getName() {
        return name;
    }

    // Setter — write/update with optional validation
    public void setName(String name) {
        if (name != null && !name.isEmpty()) {
            this.name = name;
        }
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age > 0 && age < 150) { // validation
            this.age = age;
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Person p = new Person();
        p.setName("Alice");
        p.setAge(30);
        System.out.println(p.getName() + " is " + p.getAge()); // Alice is 30
    }
}
```

---

## 20. The `this` Keyword

`this` refers to the **current object** — the instance on which a method or constructor is being called. It is commonly used to:
- Distinguish between instance variables and local parameters with the same name
- Call another constructor from within a constructor

```java
class Student {
    String name;
    int age;

    // 'this.name' = instance variable; 'name' = parameter
    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    void display() {
        System.out.println(this.name + ", Age: " + this.age);
    }
}
```

---

## 21. Constructors

A **constructor** is a special method that is called automatically when an object is created with `new`. It initializes the object's state.

### Rules:
- Same name as the class
- No return type (not even `void`)

### Default vs Parameterized Constructor

```java
class Person {
    String name;
    int age;

    // Default constructor (no parameters)
    Person() {
        name = "Unknown";
        age = 0;
    }

    // Parameterized constructor
    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    void display() {
        System.out.println(name + " : " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Person p1 = new Person();              // uses default
        Person p2 = new Person("Alice", 28);  // uses parameterized

        p1.display(); // Unknown : 0
        p2.display(); // Alice : 28
    }
}
```

### `this()` and `super()` — Constructor Chaining

```java
class Animal {
    String type;
    Animal(String type) {
        this.type = type;
    }
}

class Dog extends Animal {
    String name;

    // Call parent constructor with super()
    Dog(String name) {
        super("Mammal"); // must be the first statement
        this.name = name;
    }
}
```

---

## 22. Naming Conventions & Anonymous Objects

### Java Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Class | PascalCase | `BankAccount`, `StudentRecord` |
| Method | camelCase | `calculateTotal()`, `getName()` |
| Variable | camelCase | `firstName`, `totalAmount` |
| Constant | UPPER_SNAKE_CASE | `MAX_SIZE`, `PI` |
| Package | lowercase | `com.myapp.utils` |

### Anonymous Objects
An object created without assigning it to a variable — used when you only need it once.

```java
class Printer {
    void print(String msg) {
        System.out.println(msg);
    }
}

public class Main {
    public static void main(String[] args) {
        // Anonymous object — used once, then eligible for garbage collection
        new Printer().print("Hello from anonymous object!");
    }
}
```

---

## 23. Inheritance

### Why Inheritance?
Avoids code duplication. A `Dog` and `Cat` both `eat()` and `breathe()` — instead of writing this twice, put it in an `Animal` parent class.

### What is Inheritance?
A mechanism where a child (subclass) **inherits** fields and methods from a parent (superclass) using the `extends` keyword.

### Single Inheritance

```java
class Animal {
    String name;

    void eat() {
        System.out.println(name + " is eating.");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println(name + " is barking!");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.name = "Rex";
        d.eat();  // inherited from Animal
        d.bark(); // defined in Dog
    }
}
```

### Multilevel Inheritance

```java
class Vehicle { void move() { System.out.println("Moving..."); } }
class Car extends Vehicle { void honk() { System.out.println("Beep!"); } }
class ElectricCar extends Car { void charge() { System.out.println("Charging..."); } }
```

### Multiple Inheritance
Java **does not support** multiple class inheritance (to avoid the "Diamond Problem"). However, a class can implement **multiple interfaces**.

```java
// NOT allowed:
// class C extends A, B {}

// Allowed via interfaces:
class C implements InterfaceA, InterfaceB {}
```

---

## 24. Method Overriding & Polymorphism

### Method Overriding
A subclass provides its **own implementation** of a method already defined in the parent class.

```java
class Animal {
    void speak() {
        System.out.println("Animal makes a sound.");
    }
}

class Dog extends Animal {
    @Override
    void speak() {
        System.out.println("Dog barks: Woof!");
    }
}

class Cat extends Animal {
    @Override
    void speak() {
        System.out.println("Cat meows: Meow!");
    }
}
```

### Polymorphism & Dynamic Method Dispatch
A parent-type reference can hold a child-type object. The **actual method called is decided at runtime** (dynamic dispatch).

```java
public class Main {
    public static void main(String[] args) {
        Animal a;

        a = new Dog();
        a.speak(); // Dog barks: Woof!

        a = new Cat();
        a.speak(); // Cat meows: Meow!
    }
}
```

> Overloading is **compile-time** (static) polymorphism. Overriding is **runtime** (dynamic) polymorphism.

---

## 25. Packages & Access Modifiers

### Packages
Packages are namespaces that organize related classes (like folders for files).

```java
package com.myapp.models; // declare package at top of file

import java.util.ArrayList; // import from another package
```

### Access Modifiers

| Modifier | Same Class | Same Package | Subclass | Everywhere |
|----------|-----------|--------------|----------|------------|
| `private` | Yes | No | No | No |
| (default) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes | No |
| `public` | Yes | Yes | Yes | Yes |

```java
public class BankAccount {
    private double balance;       // only within this class
    protected String ownerName;   // this class + subclasses
    public String bankName;       // accessible from anywhere

    public double getBalance() {  // controlled access via public getter
        return balance;
    }
}
```

---

## 26. The `final` Keyword & Object Class

### `final` Keyword

```java
// Final variable — constant; cannot be reassigned
final double PI = 3.14159;

// Final method — cannot be overridden in a subclass
public final void criticalMethod() { ... }

// Final class — cannot be subclassed
public final class ImmutableConfig { ... }
```

### The Object Class
Every Java class implicitly extends `Object`. Key methods from `Object`:

```java
class Person {
    String name;
    int age;

    // Override equals() to compare by content, not memory address
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Person)) return false;
        Person other = (Person) obj;
        return this.age == other.age && this.name.equals(other.name);
    }

    // Override toString() to give a readable representation
    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + "}";
    }
}

public class Main {
    public static void main(String[] args) {
        Person p = new Person();
        p.name = "Alice";
        p.age = 30;
        System.out.println(p); // Person{name='Alice', age=30}
    }
}
```

---

## 27. Upcasting & Downcasting

**Casting** allows you to treat an object as a different type in its hierarchy.

```java
class Animal { void sound() { System.out.println("..."); } }
class Dog extends Animal {
    @Override void sound() { System.out.println("Woof"); }
    void fetch() { System.out.println("Fetching!"); }
}

public class Main {
    public static void main(String[] args) {
        // Upcasting — implicit, always safe
        Animal a = new Dog();  // Dog treated as Animal
        a.sound(); // Woof (dynamic dispatch)
        // a.fetch(); fetch() not visible through Animal reference

        // Downcasting — explicit, must verify type first
        if (a instanceof Dog) {
            Dog d = (Dog) a;  // cast back to Dog
            d.fetch(); // now accessible
        }
    }
}
```

---

## 28. Abstract Classes

An **abstract class** cannot be instantiated directly. It serves as a template with some methods defined and some left abstract (to be implemented by subclasses).

```java
abstract class Shape {
    String color;

    // Abstract method — no body, must be implemented by subclass
    abstract double area();

    // Concrete method — shared by all shapes
    void describe() {
        System.out.println("This is a " + color + " shape.");
    }
}

class Circle extends Shape {
    double radius;

    Circle(double radius, String color) {
        this.radius = radius;
        this.color = color;
    }

    @Override
    double area() {
        return Math.PI * radius * radius;
    }
}

public class Main {
    public static void main(String[] args) {
        // Shape s = new Shape(); cannot instantiate abstract class
        Circle c = new Circle(5.0, "red");
        c.describe();
        System.out.printf("Area: %.2f%n", c.area()); // Area: 78.54
    }
}
```

---

## 29. Inner Classes & Anonymous Inner Classes

### Inner Class
A class defined **inside another class**. Can access the outer class's private members.

```java
class Outer {
    private int x = 10;

    class Inner {
        void show() {
            System.out.println("x = " + x); // access outer private field
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();
        inner.show(); // x = 10
    }
}
```

### Anonymous Inner Class
A class **without a name**, defined and instantiated in a single expression. Often used to provide a one-time implementation of an interface or abstract class.

```java
abstract class Greeter {
    abstract void greet();
}

public class Main {
    public static void main(String[] args) {
        // Anonymous inner class — implements Greeter on the spot
        Greeter g = new Greeter() {
            @Override
            public void greet() {
                System.out.println("Hello from anonymous class!");
            }
        };
        g.greet();
    }
}
```

---

## 30. Interfaces

### What is an Interface?
An interface is a **fully abstract contract** that defines what a class can do (behavior), without specifying how. A class `implements` an interface and must provide the method bodies.

### Need for Interfaces
- Enables **multiple inheritance** of behavior
- Supports **loose coupling** (depend on behavior, not implementation)
- Enables **polymorphism** across unrelated class hierarchies

```java
interface Drawable {
    void draw(); // implicitly public and abstract
}

interface Resizable {
    void resize(int factor);
}

// A class can implement multiple interfaces
class Rectangle implements Drawable, Resizable {
    int width, height;

    Rectangle(int w, int h) { width = w; height = h; }

    @Override
    public void draw() {
        System.out.println("Drawing rectangle " + width + "x" + height);
    }

    @Override
    public void resize(int factor) {
        width *= factor;
        height *= factor;
    }
}
```

### Types of Interfaces

| Type | Description |
|------|-------------|
| Normal | Has multiple abstract methods |
| Functional | Has **exactly one** abstract method (used with lambdas) |
| Marker | No methods; marks a class for special treatment (e.g., `Serializable`) |

---

## 31. Enums

An **enum** (enumeration) defines a fixed set of named constants. Use it when a variable should only hold one of a predefined set of values.

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

public class Main {
    public static void main(String[] args) {
        Day today = Day.WEDNESDAY;

        // Enum with if
        if (today == Day.SATURDAY || today == Day.SUNDAY) {
            System.out.println("Weekend!");
        } else {
            System.out.println("Weekday: " + today);
        }

        // Enum with switch
        switch (today) {
            case MONDAY: System.out.println("Start of the week"); break;
            case FRIDAY: System.out.println("Almost there!"); break;
            default:     System.out.println("Midweek");
        }
    }
}
```

### Enum Class (with fields and methods)

```java
enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    EARTH  (5.976e+24, 6.37814e6);

    private final double mass;
    private final double radius;

    Planet(double mass, double radius) {
        this.mass = mass;
        this.radius = radius;
    }

    double surfaceGravity() {
        final double G = 6.67300E-11;
        return G * mass / (radius * radius);
    }
}
```

---

## 32. Annotations & Functional Interfaces

### Annotations
Annotations provide **metadata** to the compiler or runtime. They start with `@`.

| Annotation | Purpose |
|-----------|---------|
| `@Override` | Checks that a method correctly overrides a parent method |
| `@Deprecated` | Marks a method as outdated; warns callers |
| `@SuppressWarnings` | Suppresses specific compiler warnings |
| `@FunctionalInterface` | Ensures an interface has exactly one abstract method |

### Functional Interface
An interface with **exactly one abstract method**, enabling the use of **lambda expressions**.

```java
@FunctionalInterface
interface MathOperation {
    int operate(int a, int b); // single abstract method
}
```

---

## 33. Lambda Expressions

A **lambda expression** is a concise way to implement a functional interface — essentially an anonymous function.

**Syntax:** `(parameters) -> expression` or `(parameters) -> { body }`

```java
@FunctionalInterface
interface Greeting {
    void greet(String name);
}

public class Main {
    public static void main(String[] args) {

        // Without lambda (anonymous class)
        Greeting g1 = new Greeting() {
            public void greet(String name) {
                System.out.println("Hello, " + name);
            }
        };

        // With lambda — much cleaner!
        Greeting g2 = name -> System.out.println("Hello, " + name);

        g2.greet("Alice"); // Hello, Alice

        // Lambda with return
        MathOperation add = (a, b) -> a + b;
        MathOperation multiply = (a, b) -> {
            int result = a * b;
            return result;
        };

        System.out.println(add.operate(5, 3));      // 8
        System.out.println(multiply.operate(5, 3)); // 15
    }
}

@FunctionalInterface
interface MathOperation {
    int operate(int a, int b);
}
```

---

## 34. Exception Handling

### What is an Exception?
An **exception** is an unexpected event at runtime that disrupts normal program flow (e.g., dividing by zero, accessing an invalid array index, file not found).

### try-catch-finally

```java
public class Main {
    public static void main(String[] args) {
        int n = 10, m = 0;

        try {
            int result = n / m; // throws ArithmeticException
            System.out.println(result);
        } catch (ArithmeticException e) {
            System.out.println("Error: " + e.getMessage()); // / by zero
        } finally {
            System.out.println("This always runs."); // cleanup code
        }
    }
}
```

### Multiple catch Blocks

```java
try {
    int[] arr = new int[5];
    arr[10] = 100; // ArrayIndexOutOfBoundsException
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array index error: " + e.getMessage());
} catch (Exception e) {
    System.out.println("General error: " + e.getMessage());
}
```

### Exception Hierarchy

```
Throwable
├── Error (serious JVM errors — don't catch these)
│   ├── OutOfMemoryError
│   └── StackOverflowError
└── Exception
    ├── Checked Exceptions (must be handled or declared)
    │   ├── IOException
    │   └── SQLException
    └── RuntimeException (unchecked)
        ├── NullPointerException
        ├── ArithmeticException
        └── ArrayIndexOutOfBoundsException
```

### `throw` — Manually Throw an Exception

```java
void setAge(int age) {
    if (age < 0 || age > 150) {
        throw new IllegalArgumentException("Invalid age: " + age);
    }
    this.age = age;
}
```

### Custom Exception

```java
// Define custom exception
class InsufficientFundsException extends Exception {
    InsufficientFundsException(double amount) {
        super("Insufficient funds. Need $" + amount + " more.");
    }
}

// Use it
class BankAccount {
    double balance = 100;

    void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException(amount - balance);
        }
        balance -= amount;
    }
}
```

### `throws` — Ducking (Declaring) Exceptions

```java
// Method declares it might throw; caller must handle it
void readFile(String path) throws IOException {
    FileReader reader = new FileReader(path); // may throw IOException
}
```

### try-with-resources
Automatically closes resources (like files) when done — no need for `finally`.

```java
try (FileReader reader = new FileReader("data.txt")) {
    // use reader
} catch (IOException e) {
    System.out.println("File error: " + e.getMessage());
}
// reader is automatically closed here
```

---

## 35. User Input

### Using BufferedReader (Classic approach)

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Enter your name: ");
        String name = br.readLine();
        System.out.println("Hello, " + name + "!");
    }
}
```

### Using Scanner (Simpler, more common)

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your age: ");
        int age = sc.nextInt();

        System.out.print("Enter your name: ");
        String name = sc.next(); // reads one word; use nextLine() for full line

        System.out.println(name + " is " + age + " years old.");
        sc.close();
    }
}
```

---

## 36. Threads & Concurrency

### What are Threads?
A **thread** is the smallest unit of execution. Java allows **multithreading** — running multiple threads simultaneously for better performance.

### Creating Threads — `extends Thread`

```java
class PrintTask extends Thread {
    String message;
    PrintTask(String msg) { this.message = msg; }

    @Override
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println(message);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        PrintTask t1 = new PrintTask("Hello");
        PrintTask t2 = new PrintTask("World");
        t1.start(); // starts thread — do NOT call run() directly
        t2.start();
    }
}
```

### Creating Threads — `implements Runnable` (preferred)
Preferred because Java supports only single inheritance — using `Runnable` keeps your class free to extend something else.

```java
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Running in: " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t = new Thread(new MyTask());
        t.start();

        // Or with a lambda:
        Thread t2 = new Thread(() -> System.out.println("Lambda thread!"));
        t2.start();
    }
}
```

### Thread Priority & Sleep

```java
Thread t = new Thread(() -> System.out.println("Low priority task"));
t.setPriority(Thread.MIN_PRIORITY); // 1
t.start();

// Pause current thread
try {
    Thread.sleep(1000); // sleep 1 second
} catch (InterruptedException e) {
    e.printStackTrace();
}
```

### Thread States

```
NEW → RUNNABLE → RUNNING → (BLOCKED/WAITING/TIMED_WAITING) → TERMINATED
```

### Race Condition
Occurs when multiple threads access and modify shared data concurrently, leading to unpredictable results.

```java
class Counter {
    int count = 0;

    // 'synchronized' ensures only one thread executes this at a time
    public synchronized void increment() {
        count++;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();

        Thread t1 = new Thread(() -> { for (int i = 0; i < 10000; i++) c.increment(); });
        Thread t2 = new Thread(() -> { for (int i = 0; i < 10000; i++) c.increment(); });

        t1.start(); t2.start();
        t1.join();  t2.join(); // wait for both threads to finish

        System.out.println(c.count); // 20000 (correct with synchronized)
    }
}
```

---

## 37. Collections API

The **Collections Framework** provides ready-made data structures. Unlike arrays, they are **dynamically sized** and offer rich utility methods.

### ArrayList — Ordered, allows duplicates, resizable

```java
import java.util.ArrayList;

ArrayList<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
names.add("Alice"); // duplicates allowed

System.out.println(names);         // [Alice, Bob, Alice]
System.out.println(names.get(1));  // Bob
names.remove("Bob");
System.out.println(names.size());  // 2
```

### Set (HashSet) — Unordered, no duplicates

```java
import java.util.HashSet;

HashSet<Integer> nums = new HashSet<>();
nums.add(1); nums.add(2); nums.add(1); // duplicate ignored

System.out.println(nums);      // [1, 2]
System.out.println(nums.size()); // 2
```

### Map (HashMap) — Key-value pairs, no duplicate keys

```java
import java.util.HashMap;

HashMap<String, Integer> scores = new HashMap<>();
scores.put("Alice", 95);
scores.put("Bob", 87);
scores.put("Alice", 98); // updates Alice's value

System.out.println(scores.get("Alice")); // 98
System.out.println(scores.containsKey("Bob")); // true

for (String key : scores.keySet()) {
    System.out.println(key + " → " + scores.get(key));
}
```

### Comparator vs Comparable

| | `Comparable` | `Comparator` |
|--|---|---|
| Package | `java.lang` | `java.util` |
| Method | `compareTo()` — in the class itself | `compare()` — separate class or lambda |
| Use when | Natural/default ordering | Custom/multiple orderings |

```java
import java.util.*;

class Student implements Comparable<Student> {
    String name; int age;
    Student(String name, int age) { this.name = name; this.age = age; }

    @Override
    public int compareTo(Student other) {
        return this.age - other.age; // natural order: by age
    }
}

public class Main {
    public static void main(String[] args) {
        List<Student> list = new ArrayList<>();
        list.add(new Student("Charlie", 22));
        list.add(new Student("Alice", 19));

        Collections.sort(list); // uses compareTo()
        list.forEach(s -> System.out.println(s.name + " - " + s.age));

        // Custom order with Comparator (by name)
        list.sort(Comparator.comparing(s -> s.name));
    }
}
```

---

## 38. Stream API

### Why Stream API?
Streams allow you to **process collections in a functional, declarative style** — filtering, mapping, sorting, and reducing data with clean, readable code.

### `forEach` Method

```java
List<String> names = List.of("Alice", "Bob", "Charlie");
names.forEach(name -> System.out.println(name));
// Or with method reference:
names.forEach(System.out::println);
```

### Map, Filter, Reduce, Sorted

```java
import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // filter — keep even numbers
        List<Integer> evens = numbers.stream()
            .filter(n -> n % 2 == 0)
            .collect(Collectors.toList());
        System.out.println(evens); // [2, 4, 6, 8, 10]

        // map — transform each element
        List<Integer> squares = numbers.stream()
            .map(n -> n * n)
            .collect(Collectors.toList());
        System.out.println(squares); // [1, 4, 9, 16, ...]

        // sorted
        List<String> names = List.of("Charlie", "Alice", "Bob");
        names.stream()
             .sorted()
             .forEach(System.out::println); // Alice, Bob, Charlie

        // reduce — collapse to a single value
        int sum = numbers.stream()
            .reduce(0, (a, b) -> a + b);
        System.out.println("Sum: " + sum); // Sum: 55

        // chaining — filter + map + reduce
        int sumOfEvenSquares = numbers.stream()
            .filter(n -> n % 2 == 0)
            .map(n -> n * n)
            .reduce(0, Integer::sum);
        System.out.println("Sum of even squares: " + sumOfEvenSquares); // 220
    }
}
```

---

## Quick Reference Cheat Sheet

```
PRIMITIVES:   byte  short  int  long  float  double  char  boolean
OOP PILLARS:  Encapsulation · Inheritance · Polymorphism · Abstraction
ACCESS:       private < (default) < protected < public
LOOPS:        for · while · do-while · enhanced-for
EXCEPTIONS:   try · catch · finally · throw · throws
COLLECTIONS:  List(ArrayList) · Set(HashSet) · Map(HashMap)
THREADS:      extends Thread  OR  implements Runnable (preferred)
STREAMS:      filter · map · sorted · reduce · forEach · collect
```
