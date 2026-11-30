# Object-Oriented Programming (OOP) with Java

> A structured, beginner-to-advanced reference for learning Object-Oriented Programming using Java.  
> Covers OOP fundamentals, the four pillars, classifications, Java syntax, relationships, keywords, examples, comparisons, practice programs, and revision questions.

---

## Contents

- [1. Introduction to OOP](#1-introduction-to-oop)
- [2. OOP at a glance](#2-oop-at-a-glance)
- [3. Classes and objects](#3-classes-and-objects)
- [4. Fields, methods, and constructors](#4-fields-methods-and-constructors)
- [5. The four pillars of OOP](#5-the-four-pillars-of-oop)
  - [5.1 Encapsulation](#51-encapsulation)
  - [5.2 Inheritance](#52-inheritance)
  - [5.3 Polymorphism](#53-polymorphism)
  - [5.4 Abstraction](#54-abstraction)
- [6. Relationships between classes](#6-relationships-between-classes)
- [7. Other important OOP concepts](#7-other-important-oop-concepts)
- [8. Java language features used in OOP](#8-java-language-features-used-in-oop)
- [9. Access modifiers](#9-access-modifiers)
- [10. Important comparisons](#10-important-comparisons)
- [11. Designing an object-oriented program](#11-designing-an-object-oriented-program)
- [12. Advantages and limitations of OOP](#12-advantages-and-limitations-of-oop)
- [13. Common mistakes and misconceptions](#13-common-mistakes-and-misconceptions)
- [14. Practice programs](#14-practice-programs)
- [15. Quick revision sheet](#15-quick-revision-sheet)
- [16. Further learning](#16-further-learning)
- [17. OOP questions and answers](#17-oop-questions-and-answers)
- [18. Remember these concepts](#18-remember-these-concepts)

---

# 1. Introduction to OOP

## 1.1 What is programming?

Programming is the process of writing instructions that tell a computer how to perform a task. A programming language provides rules and features for expressing those instructions.

Different programming approaches organise code in different ways. Two commonly studied approaches are:

- **Procedural programming:** organises a program around procedures or functions.
- **Object-oriented programming:** organises a program around objects that combine data and behaviour.

## 1.2 Definition of Object-Oriented Programming

**Object-Oriented Programming (OOP)** is a programming paradigm in which software is designed using objects. An object has:

1. **State** — the data or information it currently holds.
2. **Behaviour** — the operations it can perform.
3. **Identity** — what distinguishes it from other objects.

For example, consider a student in a college application.

| Object aspect | Example |
|---|---|
| State | Name, USN, branch, semester |
| Behaviour | `attendClass()`, `study()`, `submitAssignment()` |
| Identity | A particular student's record/object |

OOP groups related data and operations into classes and objects. It also provides principles for controlling access, reusing behaviour, and designing flexible programs.

## 1.3 Why was OOP introduced?

As software becomes larger, managing separate data and functions can become difficult. OOP provides a way to organise a system into smaller, related components.

OOP is useful for:

- Modelling entities and their relationships.
- Organising large programs into classes.
- Reusing and extending existing code.
- Protecting an object's internal state.
- Separating what an object does from how it does it.
- Supporting multiple implementations through common interfaces.
- Improving maintainability when the design is appropriate.

## 1.4 Procedural programming vs object-oriented programming

| Procedural programming | Object-oriented programming |
|---|---|
| Organises code mainly around functions or procedures. | Organises code around classes and objects. |
| Data and functions are often designed separately. | Related state and behaviour are grouped in classes. |
| Commonly follows a sequence of operations. | Models collaborating objects and their responsibilities. |
| Reuse is commonly achieved through functions and modules. | Reuse can be achieved through composition, interfaces, inheritance, and methods. |
| Data protection depends on the language and program design. | Encapsulation provides access-control mechanisms. |
| Can be effective for small, linear tasks and data processing. | Can be effective for systems with interacting entities and evolving behaviour. |

Neither approach is universally better. Choose the approach that suits the problem.

## 1.5 Languages that support OOP

Examples include:

- Java
- C++
- C#
- Python
- Ruby
- Kotlin
- Swift

Languages differ in how they implement object-oriented features. These notes use **Java** for syntax and examples.

---

# 2. OOP at a Glance

Object-Oriented Programming (OOP) can be understood through a set of related concepts and principles. These concepts describe how objects are created, how they interact, how data is managed, and how object-oriented designs are implemented in Java.

## 2.1 Classification of Object-Oriented Programming

## 2.1 Classification of Object-Oriented Programming
```text
OBJECT-ORIENTED PROGRAMMING (OOP)
|
+-- 1. FUNDAMENTAL CONCEPTS
|   +-- Class
|   +-- Object
|   +-- State
|   +-- Behaviour
|   +-- Identity
|   +-- Attributes (Fields)
|   +-- Methods
|   +-- Constructors
|
+-- 2. FOUR PILLARS OF OOP
|   +-- Encapsulation
|   +-- Inheritance
|   +-- Polymorphism
|   +-- Abstraction
|
+-- 3. RELATIONSHIPS BETWEEN OBJECTS
|   +-- Association
|   +-- Aggregation
|   +-- Composition
|   +-- Dependency
|   +-- Inheritance (IS-A Relationship)
|
+-- 4. SUPPORTING OOP CONCEPTS
|   +-- Message Passing
|   +-- Binding
|   |   +-- Static Binding
|   |   +-- Dynamic Binding
|   +-- Coupling
|   +-- Cohesion
|
+-- 5. IMPLEMENTATION OF OOP IN JAVA
    +-- Classes and Objects
    +-- Abstract Classes
    +-- Interfaces
    +-- Methods and Constructors
    +-- Access Modifiers
    +-- Packages
    +-- Object References
    +-- OOP-Related Keywords
```
## 2.2 Understanding the Classification

| Category | Purpose |
|---|---|
| Fundamental Concepts | Introduces the basic structure and characteristics of objects. |
| Four Pillars of OOP | Explains the core principles that make object-oriented programming possible. |
| Object Relationships | Describes how classes and objects are connected and interact. |
| Supporting OOP Concepts | Explains object communication, method execution, and software design quality. |
| Java Implementation | Describes the language features used to implement OOP concepts in Java. |

**Note:** This is a structured learning classification, not a universally prescribed formal taxonomy. Some concepts may be grouped differently across textbooks and programming languages.

## 2.2 The learning order

| Stage | Learn | Why it comes here |
|---:|---|---|
| 1 | Class and object | Understand the basic units of OOP. |
| 2 | Fields and methods | Understand state and behaviour. |
| 3 | Constructors | Understand object initialisation. |
| 4 | Encapsulation | Learn to protect and validate object state. |
| 5 | Inheritance | Learn class extension and hierarchies. |
| 6 | Polymorphism | Learn how one reference can work with different object types. |
| 7 | Abstraction | Learn to define essential behaviour without exposing implementation. |
| 8 | Object relationships | Learn how objects are connected. |
| 9 | Supporting concepts | Learn communication, binding, coupling, and cohesion. |
| 10 | Java features | Apply keywords, interfaces, packages, and access control. |

# 3. Classes and objects

## 3.1 Class

A **class** is a user-defined reference type that describes the data and behaviour its objects can have. It is commonly explained as a blueprint for objects.

### Syntax

```java
class ClassName {
    // Fields

    // Constructors

    // Methods
}
```

### Example

```java
class Student {
    String name;
    int semester;

    void study() {
        System.out.println(name + " is studying.");
    }
}
```

In this example:

- `Student` is the class name.
- `name` and `semester` are instance fields.
- `study()` is an instance method.

A class declaration defines a type. It does not, by itself, create a `Student` object.

## 3.2 Object

An **object** is an instance of a class. A class-typed variable holds a reference to an object; it is not the object itself.

### Creating an object

```java
Student student1 = new Student();
```

This statement has three important parts:

| Part | Meaning |
|---|---|
| `Student` | Declared reference variable type |
| `student1` | Reference variable name |
| `new Student()` | Creates an object and invokes a constructor |

### Using the object

```java
class Student {
    String name;
    int semester;

    void displayDetails() {
        System.out.println("Name: " + name);
        System.out.println("Semester: " + semester);
    }

    public static void main(String[] args) {
        Student student1 = new Student();

        student1.name = "Asha";
        student1.semester = 3;

        student1.displayDetails();
    }
}
```

**Output**

```text
Name: Asha
Semester: 3
```

## 3.3 Multiple objects

A single class can be used to create many independent objects.

```java
class Student {
    String name;

    void display() {
        System.out.println(name);
    }

    public static void main(String[] args) {
        Student first = new Student();
        Student second = new Student();

        first.name = "Asha";
        second.name = "Rahul";

        first.display();
        second.display();
    }
}
```

Each object has its own instance field values.

## 3.4 State, behaviour, and identity

| Property | Explanation | Java example |
|---|---|---|
| State | Values stored by an object | `name`, `semester` |
| Behaviour | Operations available to an object | `study()`, `display()` |
| Identity | Distinguishes one object from another | Two separately created objects |

## 3.5 Reference variables

A reference variable refers to an object. Several reference variables can refer to the same object.

```java
Student first = new Student();
Student second = first;

first.name = "Asha";

System.out.println(second.name); // Asha
```

`first` and `second` refer to the same object. Updating the object's field through one reference is visible through the other.

A reference can also hold `null`, which means it currently refers to no object.

```java
Student student = null;
```

Trying to access an instance member through a `null` reference causes a `NullPointerException`.

## 3.6 Anonymous objects

An object can be created and used without storing its reference in a named variable.

```java
new Student().display();
```

This is useful for one-time use when the method call is appropriate.

## 3.7 Important points

- A class defines a type; an object is an instance of that type.
- A class can create many objects.
- Each object has its own instance state.
- `new` is commonly used to create class instances.
- A reference variable stores a reference, not the complete object.
- Objects are accessed through references.

---

# 4. Fields, methods, and constructors

## 4.1 Fields (data members)

A **field** is a variable declared inside a class but outside its methods, constructors, and blocks.

Fields describe the state associated with a class or its objects.

### Types of fields

```text
FIELDS
|
+-- Instance fields
|   +-- Belong to individual objects
|   +-- Each object has its own value
|
+-- Static fields
    +-- Belong to the class
    +-- One class-level variable is shared by instances
```

Example:

```java
class Employee {
    String name;                    // Instance field
    static String company = "ABC"; // Static field
}
```

## 4.2 Local variables

A **local variable** is declared inside a method, constructor, or block.

```java
void calculate() {
    int total = 100; // Local variable
    System.out.println(total);
}
```

Local variables must be definitely assigned before they are read. Unlike fields, they do not receive automatic default values.

## 4.3 Methods

A **method** is a named block of code that performs an operation. Methods define much of an object's behaviour.

### General syntax

```java
accessModifier returnType methodName(parameters) {
    // Method body
}
```

Example:

```java
int add(int first, int second) {
    return first + second;
}
```

### Method classification

A useful Java study classification is:

```text
METHODS
|
+-- By ownership
|   +-- Instance methods
|   +-- Static methods
|
+-- By return value
|   +-- Methods that return a value
|   +-- void methods
|
+-- By parameters
    +-- Methods with parameters
    +-- Methods without parameters
```

These are different ways to classify methods; they are not mutually exclusive. For example, a static method can accept parameters and return a value.

### Instance method

An instance method is invoked on an object and can directly use that object's instance members.

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        Calculator calculator = new Calculator();
        System.out.println(calculator.add(10, 20));
    }
}
```

### Static method

A static method belongs to the class rather than to a particular object.

```java
class Calculator {
    static int square(int number) {
        return number * number;
    }

    public static void main(String[] args) {
        System.out.println(Calculator.square(5));
    }
}
```

A static method cannot directly access an instance field or invoke an instance method without an object reference.

## 4.4 Constructors

A **constructor** is a special class member used to initialise a new object. It has the same name as its class and has no return type—not even `void`.

### Constructor syntax

```java
class Student {
    String name;

    Student() {
        name = "Unknown";
    }
}
```

### Constructor characteristics

- Constructor name must match the class name.
- A constructor has no return type.
- It is invoked as part of object creation.
- Constructors can be overloaded.
- Constructors are not inherited.
- A constructor cannot be declared `static`, `final`, or `abstract`.
- A constructor can use access modifiers.
- A constructor can call another constructor using `this(...)` or a superclass constructor using `super(...)`, subject to Java's constructor-invocation rules.

### Constructor classification

```text
CONSTRUCTORS
|
+-- Compiler-provided default constructor
|   +-- Supplied only when no constructor is declared
|
+-- User-declared constructors
    +-- No-argument constructor
    +-- Parameterized constructor
    +-- Overloaded constructors
```

**Important terminology:** A *default constructor* is the no-argument constructor implicitly provided by the compiler when a class declares no constructor. A no-argument constructor written by a programmer is a *user-declared no-argument constructor*, not the compiler-provided default constructor.

### A. Compiler-provided default constructor

```java
class Student {
    String name;
}

class Main {
    public static void main(String[] args) {
        Student student = new Student();
        System.out.println(student.name); // null
    }
}
```

Because `Student` declares no constructor, Java provides a default constructor. The instance field `name` receives its default value, `null`.

If a class declares any constructor, Java does not automatically provide the default constructor.

### B. No-argument constructor written by the programmer

```java
class Student {
    String name;

    Student() {
        name = "Not assigned";
    }
}
```

### C. Parameterized constructor

```java
class Student {
    String name;
    int semester;

    Student(String studentName, int studentSemester) {
        name = studentName;
        semester = studentSemester;
    }
}
```

Usage:

```java
Student student = new Student("Asha", 3);
```

### D. Constructor overloading

A class can declare multiple constructors with different parameter lists.

```java
class Student {
    String name;
    int semester;

    Student() {
        name = "Unknown";
        semester = 1;
    }

    Student(String name) {
        this.name = name;
        semester = 1;
    }

    Student(String name, int semester) {
        this.name = name;
        this.semester = semester;
    }
}
```

### Using `this` in constructors

`this` refers to the current object. It is commonly used to distinguish instance fields from parameters with the same name.

```java
class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}
```

### Constructor chaining

One constructor can invoke another constructor in the same class using `this(...)`.

```java
class Product {
    String name;
    double price;

    Product() {
        this("Unknown", 0.0);
    }

    Product(String name, double price) {
        this.name = name;
        this.price = price;
    }
}
```

A call to `this(...)` must be the first constructor statement in Java versions before compact constructor-body rules; in modern Java, constructor prologues have additional rules. For beginner code, place it as the first statement.

## 4.5 Initialisation order: a useful overview

When an object is created, Java performs class initialisation and instance initialisation according to defined language rules. For a beginner-level model, remember:

1. Static fields and static initialisers run as part of class initialisation.
2. Instance fields receive default values.
3. Superclass instance initialisation occurs before subclass instance initialisation.
4. Instance field initialisers and instance initialiser blocks run in textual order.
5. The constructor body runs after the required initialisation steps.

For complex inheritance hierarchies, study the Java Language Specification's exact initialisation order.

---

# 5. The four pillars of OOP

## Classification of the Four Pillars of OOP in Java

```text

OBJECT-ORIENTED PROGRAMMING
|
+-- 1. ENCAPSULATION
|   +-- Data Hiding
|   |   +-- private
|   |   +-- protected
|   |   +-- public
|   +-- Controlled Access
|   |   +-- Getters
|   |   +-- Setters
|   +-- Data Binding
|   +-- Read-Only / Write-Only Access
|   +-- Keywords: private, public, protected, final
|
+-- 2. INHERITANCE
|   +-- Single Inheritance
|   +-- Multilevel Inheritance
|   +-- Hierarchical Inheritance
|   +-- Multiple Inheritance
|   +-- Hybrid Inheritance
|   +-- IS-A Relationship
|   +-- Keywords: extends, implements, super
|
+-- 3. POLYMORPHISM
|   +-- Compile-Time Polymorphism (Static)
|   |   +-- Method Overloading
|   |   +-- Constructor Overloading
|   |
|   +-- Runtime Polymorphism (Dynamic)
|       +-- Method Overriding
|       +-- Dynamic Method Dispatch
|   +-- Keywords: @Override, super, final
|
+-- 4. ABSTRACTION
    +-- Abstract Class
    |   +-- Abstract Methods
    |   +-- Concrete Methods
    +-- Interface
        +-- Abstract Methods
        +-- Default Methods
        +-- Static Methods
        +-- Private Methods
    +-- Keywords: abstract, interface, implements

```

The four pillars are the central principles commonly used to explain object-oriented design:
| Pillar | Central idea | Simple memory phrase |
|---|---|---|
|1. Encapsulation | Bundle data and methods; control access to internal state. | Protect data |
|2. Inheritance | Derive a class from another class. | Extend a class |
|3. Polymorphism | Use a common type or operation with different implementations. | Many forms |
|4. Abstraction | Expose essential behaviour and hide implementation details. | Show what, hide how |

Study each pillar separately: definition → need → classification → Java implementation → example → advantages.

---

## 5.1 Encapsulation

### Definition

**Encapsulation** is the process of bundling data and the methods that operate on that data inside a class, while controlling how the internal state is accessed or modified.

In Java, encapsulation is commonly implemented using:

- `private` fields.
- Public or otherwise appropriately scoped methods.
- Validation inside methods or constructors.

### Why is encapsulation needed?

If every part of a program can freely modify an object's data, invalid states may be created.

For example, a bank account balance should not be changed to an arbitrary negative value through unrestricted direct access. The class should control the operations that modify it.

### Classification / implementation pattern

```text
ENCAPSULATION
|
+-- Keep fields private
|
+-- Provide controlled operations
|   +-- Getter methods (read access)
|   +-- Setter methods (controlled write access)
|   +-- Business methods (domain operations)
|
+-- Validate data before changing state
```

This is a common implementation pattern, not a required list of separate types of encapsulation.

### Example: without controlled access

```java
class BankAccount {
    public double balance;
}
```

Any code with access to the field can assign an invalid value:

```java
BankAccount account = new BankAccount();
account.balance = -5000;
```

### Example: using encapsulation

```java
class BankAccount {
    private double balance;

    public BankAccount(double openingBalance) {
        if (openingBalance < 0) {
            throw new IllegalArgumentException(
                "Opening balance cannot be negative"
            );
        }

        balance = openingBalance;
    }

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Deposit must be positive"
            );
        }

        balance += amount;
    }

    public boolean withdraw(double amount) {
        if (amount <= 0 || amount > balance) {
            return false;
        }

        balance -= amount;
        return true;
    }
}

class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount(1000);

        account.deposit(500);
        account.withdraw(200);

        System.out.println(account.getBalance()); // 1300.0
    }
}
```

### Advantages

- Protects internal state from uncontrolled modification.
- Allows validation before updates.
- Reduces dependency on implementation details.
- Makes future changes easier when public behaviour remains stable.
- Improves maintainability.

### Important points

- Encapsulation is not simply writing getters and setters for every field.
- A class should expose meaningful operations, not necessarily every internal value.
- `private` supports information hiding, while encapsulation is the broader design principle.

---

## 5.2 Inheritance

### Definition

**Inheritance** is an OOP mechanism in which a class derives from another class and can reuse or specialise its accessible members.

- **Superclass / parent class / base class:** the class being extended.
- **Subclass / child class / derived class:** the class that extends another class.

Inheritance commonly represents an **IS-A** relationship.

Example: A `Car` is a `Vehicle`.

### Why is inheritance used?

- To share common behaviour among related classes.
- To specialise an existing class.
- To support runtime polymorphism through overriding.
- To reduce repeated code when a genuine parent-child relationship exists.

### Java syntax

```java
class Parent {
    // Members
}

class Child extends Parent {
    // Additional or specialised members
}
```

### Types of inheritance

The common textbook classification is:

```text
TYPES OF INHERITANCE
|
+-- 1. Single
|
+-- 2. Multilevel
|
+-- 3. Hierarchical
|
+-- 4. Multiple
|
+-- 5. Hybrid
```

The distinction between conceptual inheritance forms and Java class inheritance is important.

### 1. Single inheritance

One subclass inherits from one superclass.

```text
Animal
   |
  Dog
```

```java
class Animal {
    void eat() {
        System.out.println("Animal eats");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}
```

### 2. Multilevel inheritance

A class inherits from a class that itself inherits from another class.

```text
Animal
   |
 Mammal
   |
  Dog
```

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Mammal extends Animal {
    void walk() {
        System.out.println("Walking");
    }
}

class Dog extends Mammal {
    void bark() {
        System.out.println("Barking");
    }
}
```

### 3. Hierarchical inheritance

Multiple subclasses inherit from the same superclass.

```text
       Animal
       /    \
     Dog    Cat
```

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}

class Cat extends Animal {
    void meow() {
        System.out.println("Meowing");
    }
}
```

### 4. Multiple inheritance

A class has more than one direct parent.

```text
ParentA   ParentB
    \      /
     Child
```

**Java does not support multiple inheritance of classes.** A Java class can extend only one class.

Java can support multiple inheritance of type/contract through interfaces:

```java
interface Camera {
    void takePhoto();
}

interface MusicPlayer {
    void playMusic();
}

class Smartphone implements Camera, MusicPlayer {
    public void takePhoto() {
        System.out.println("Taking photo");
    }

    public void playMusic() {
        System.out.println("Playing music");
    }
}
```

### 5. Hybrid inheritance

Hybrid inheritance combines two or more inheritance forms.

A conceptual example may combine hierarchical and multiple inheritance. Java cannot implement a structure requiring a class to extend multiple classes, but interfaces can represent multiple contracts.

### Java support summary

| Inheritance form | Supported by Java classes? | Notes |
|---|---|---|
| Single | Yes | One direct superclass |
| Multilevel | Yes | A chain of classes |
| Hierarchical | Yes | Multiple subclasses share a superclass |
| Multiple | No | A class cannot extend multiple classes |
| Multiple interface implementation | Yes | A class can implement multiple interfaces |
| Hybrid | Partly / by design | Can be modelled with classes and interfaces where valid |

### The `super` keyword

`super` refers to the superclass part of the current object. It can be used to:

- Call a superclass constructor using `super(...)`.
- Access an accessible superclass field hidden by a subclass field.
- Invoke an overridden superclass method using `super.methodName()`.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        super.sound();
        System.out.println("Dog barks");
    }
}
```

A superclass constructor invocation must follow Java's constructor invocation rules. In ordinary beginner examples, write `super(...)` as the first statement in the subclass constructor.

### Method overriding and inheritance

A subclass can override an inherited instance method when the method's signature and access rules permit it.

```java
class Animal {
    void sound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```

### Advantages

- Reuses suitable common behaviour.
- Supports class specialisation.
- Enables overriding and runtime polymorphism.
- Can make related class hierarchies easier to understand.

### Limitations and cautions

- Deep inheritance hierarchies can become difficult to maintain.
- A subclass can become tightly coupled to its superclass.
- Inheritance should represent a genuine IS-A relationship.
- Prefer composition when a class merely needs to use another object's functionality.

---

## 5.3 Polymorphism

### Definition

**Polymorphism** means "many forms." In OOP, it allows a common operation or reference type to work with objects that provide different behaviour.

Example: Different animals respond differently to `sound()`.

### Main classification

```text
POLYMORPHISM
|
+-- 1. Compile-time polymorphism
|   +-- Method overloading
|   +-- Constructor overloading
|
+-- 2. Runtime polymorphism
    +-- Method overriding
    +-- Dynamic method dispatch
```

This is the common introductory Java classification.

### 1. Compile-time polymorphism (static polymorphism)

The compiler selects the applicable overloaded method using the method name and argument list.

#### Method overloading

Multiple methods in the same class can have the same name but different parameter lists.

Methods can be overloaded by changing:

- Number of parameters.
- Types of parameters.
- Order of parameter types.

Changing only the return type does **not** create a valid overload.

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    double add(double a, double b) {
        return a + b;
    }
}

class Main {
    public static void main(String[] args) {
        Calculator calculator = new Calculator();

        System.out.println(calculator.add(10, 20));
        System.out.println(calculator.add(10, 20, 30));
        System.out.println(calculator.add(2.5, 3.5));
    }
}
```

#### Constructor overloading

A class can provide multiple constructors with different parameter lists.

```java
class Book {
    String title;
    double price;

    Book() {
        this("Untitled", 0.0);
    }

    Book(String title) {
        this(title, 0.0);
    }

    Book(String title, double price) {
        this.title = title;
        this.price = price;
    }
}
```

### 2. Runtime polymorphism (dynamic polymorphism)

The method implementation for an overridden instance method is selected at runtime according to the actual object's class.

#### Method overriding

A subclass provides its own implementation of an inherited instance method.

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

class Main {
    public static void main(String[] args) {
        Animal first = new Dog();
        Animal second = new Cat();

        first.sound();
        second.sound();
    }
}
```

**Output**

```text
Dog barks
Cat meows
```

The reference type is `Animal`, but the actual objects are `Dog` and `Cat`. The overridden method is selected using the actual object type.

### Dynamic method dispatch

Dynamic method dispatch is the mechanism through which an overridden instance method call is resolved at runtime.

```java
Animal animal = new Dog();
animal.sound(); // Dog's implementation
```

### Overloading vs overriding

| Method overloading | Method overriding |
|---|---|
| Same method name with different parameter lists. | Subclass redefines an inherited instance method. |
| Commonly used within one class; can also occur across inherited members. | Requires inheritance or an applicable subtype relationship. |
| Resolved during compile-time overload selection. | Overridden instance method implementation is selected at runtime. |
| Return type alone cannot distinguish overloads. | Return type must be compatible; covariant reference returns are allowed. |
| Static methods can be overloaded. | Static methods are hidden, not overridden. |

### Important rules for overriding

- The overriding method cannot reduce the access level of the inherited method.
- The return type must be the same or covariant for reference types.
- Checked exceptions cannot be broadened beyond the overridden method's allowed exceptions.
- `final` methods cannot be overridden.
- `private` methods are not inherited and therefore are not overridden.
- Static methods are hidden rather than overridden.
- Use `@Override` to let the compiler verify the intended override.

### Advantages

- Allows one common type to represent different implementations.
- Reduces conditional logic in extensible designs.
- Supports flexible and reusable APIs.
- Makes it easier to add new implementations behind an interface or superclass.

---

## 5.4 Abstraction

### Definition

**Abstraction** means exposing essential operations while hiding unnecessary implementation details.

For example, a user can operate an ATM through a defined set of actions without needing to understand its internal software and hardware implementation.

### Why is abstraction needed?

- Reduces the amount of detail a user of a component must understand.
- Separates a contract from its implementation.
- Allows implementations to change while the public contract remains stable.
- Supports flexible designs.

### Abstraction in Java

Java commonly provides abstraction through:

1. Abstract classes.
2. Interfaces.

```text
ABSTRACTION IN JAVA
|
+-- Abstract class
|   +-- Declared using abstract
|   +-- Can have abstract and concrete methods
|   +-- Can have fields and constructors
|   +-- Cannot be instantiated directly
|
+-- Interface
    +-- Declared using interface
    +-- Defines a contract/type
    +-- Can contain abstract methods
    +-- Can also contain default, static and private methods
    +-- A class can implement multiple interfaces
```

### 1. Abstract class

An abstract class is declared with the `abstract` keyword. It cannot be instantiated directly.

```java
abstract class Shape {
    abstract double area();

    void display() {
        System.out.println("Calculating area");
    }
}

class Circle extends Shape {
    private final double radius;

    Circle(double radius) {
        this.radius = radius;
    }

    @Override
    double area() {
        return Math.PI * radius * radius;
    }
}

class Main {
    public static void main(String[] args) {
        Shape shape = new Circle(5);
        shape.display();
        System.out.println(shape.area());
    }
}
```

An abstract class can contain:

- Abstract methods.
- Concrete methods.
- Instance fields.
- Static fields and methods.
- Constructors.
- Initialiser blocks.

A concrete subclass must implement inherited abstract methods unless it is also abstract.

### 2. Interface

An interface defines a reference type and a contract that implementing classes agree to fulfil.

```java
interface Payment {
    void pay(double amount);
}

class UpiPayment implements Payment {
    @Override
    public void pay(double amount) {
        System.out.println("Paid using UPI: " + amount);
    }
}

class CardPayment implements Payment {
    @Override
    public void pay(double amount) {
        System.out.println("Paid using card: " + amount);
    }
}

class Main {
    public static void main(String[] args) {
        Payment payment = new UpiPayment();
        payment.pay(500);
    }
}
```

An interface can contain:

- Abstract method declarations.
- `default` methods.
- Static methods.
- Private helper methods (Java 9+).
- Constants, which are implicitly `public static final`.

Interfaces cannot be instantiated directly.

### Abstract class vs interface

| Abstract class | Interface |
|---|---|
| Declared with `abstract class`. | Declared with `interface`. |
| A class extends one direct superclass. | A class can implement multiple interfaces. |
| Can have instance state and constructors. | Cannot have ordinary per-instance fields or constructors. |
| Can have abstract and concrete methods. | Can have abstract, default, static and private methods, subject to Java rules. |
| Useful for shared state and common base behaviour. | Useful for defining a capability or contract across different class hierarchies. |

### Abstraction vs encapsulation

| Abstraction | Encapsulation |
|---|---|
| Focuses on what an object exposes. | Focuses on bundling state and behaviour and controlling access. |
| Hides implementation complexity behind a contract. | Protects internal state through controlled access. |
| Commonly implemented using interfaces and abstract classes. | Commonly implemented using private fields and controlled methods. |

They are related but not the same concept.

---

# 6. Relationships between classes

Objects often collaborate. OOP design describes these connections using relationships.

## 6.1 Association

**Association** is a general relationship between two or more independent classes or objects.

Example: A teacher teaches students. The teacher and student can exist independently.

```text
Teacher  --------  Student
        teaches
```

```java
class Teacher {
    String name;

    Teacher(String name) {
        this.name = name;
    }

    void teach(Student student) {
        System.out.println(name + " teaches " + student.name);
    }
}

class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}
```

Association may be described by:

- One-to-one.
- One-to-many.
- Many-to-one.
- Many-to-many.

These labels describe multiplicity, not different ownership strengths.

## 6.2 Aggregation

**Aggregation** is a whole–part relationship in which the part can exist independently of the whole. It is commonly described as a weak HAS-A relationship.

Example: A department has professors, but a professor can exist independently of a particular department.

```text
Department ◇-------- Professor
           has
```

The hollow diamond is commonly used in UML to represent aggregation.

```java
import java.util.List;

class Professor {
    String name;

    Professor(String name) {
        this.name = name;
    }
}

class Department {
    private final List<Professor> professors;

    Department(List<Professor> professors) {
        this.professors = professors;
    }

    void showProfessors() {
        for (Professor professor : professors) {
            System.out.println(professor.name);
        }
    }
}
```

The `Professor` objects are created independently and passed to the `Department`.

## 6.3 Composition

**Composition** is a stronger whole–part relationship in which the whole owns or controls the lifecycle of its parts in the model. It is commonly described as a strong HAS-A relationship.

Example: A house is composed of rooms in a simplified model. The rooms are treated as parts owned by that house.

```text
House ◆-------- Room
       contains
```

The filled diamond is commonly used in UML to represent composition.

```java
import java.util.ArrayList;
import java.util.List;

class Room {
    private final String name;

    Room(String name) {
        this.name = name;
    }

    void display() {
        System.out.println(name);
    }
}

class House {
    private final List<Room> rooms = new ArrayList<>();

    House() {
        rooms.add(new Room("Kitchen"));
        rooms.add(new Room("Bedroom"));
        rooms.add(new Room("Living room"));
    }

    void showRooms() {
        for (Room room : rooms) {
            room.display();
        }
    }
}
```

Java does not automatically destroy an object when its containing object becomes unreachable. Composition is a design/lifecycle relationship, not a special Java memory-management feature.

## 6.4 Association vs aggregation vs composition

| Feature | Association | Aggregation | Composition |
|---|---|---|---|
| Meaning | General relationship | Whole–part, weak ownership | Whole–part, strong ownership |
| Ownership | Not implied | Part is independently managed | Whole controls part lifecycle in the model |
| Part can exist independently? | Usually yes | Yes | Usually not in the intended model |
| UML notation | Solid line | Hollow diamond | Filled diamond |
| Example | Teacher and student | Department and professor | House and room (simplified model) |

**Remember:** Aggregation and composition are specialised forms of association in common UML-based modelling.

---

# 7. Other important OOP concepts

## 7.1 Message passing

**Message passing** describes how objects communicate by invoking methods and supplying arguments.

```java
class Printer {
    void printMessage(String message) {
        System.out.println(message);
    }
}

class Main {
    public static void main(String[] args) {
        Printer printer = new Printer();
        printer.printMessage("Hello from another object");
    }
}
```

Here, the call to `printMessage` communicates a request to the `Printer` object.

## 7.2 Binding

**Binding** is the association of a method call with the code that will execute.

### Types commonly taught

```text
BINDING
|
+-- Static binding (early binding)
|   +-- Resolved at compile time
|
+-- Dynamic binding (late binding)
    +-- Resolved at runtime for overridden instance methods
```

### Static binding

Examples include overloaded method selection and calls to static, private, or final methods where the implementation is not dynamically overridden.

### Dynamic binding

An overridden instance method is selected based on the actual object's class at runtime.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Bark");
    }
}

class Main {
    public static void main(String[] args) {
        Animal animal = new Dog();
        animal.sound(); // Dynamic dispatch: Dog.sound()
    }
}
```

## 7.3 Coupling

**Coupling** describes the degree of dependency between software components.

- **Low coupling:** components depend less on the internal details of other components.
- **High coupling:** components depend strongly on one another.

Low coupling is generally preferred because it makes components easier to change, test, and reuse.

## 7.4 Cohesion

**Cohesion** describes how closely the responsibilities within a class or module belong together.

- **High cohesion:** a class has a focused, clearly defined responsibility.
- **Low cohesion:** a class handles unrelated responsibilities.

High cohesion is generally preferred.

## 7.5 Coupling vs cohesion

| Coupling | Cohesion |
|---|---|
| Measures dependency between components. | Measures relatedness within a component. |
| Lower coupling is generally preferred. | Higher cohesion is generally preferred. |
| Concerned with connections between classes/modules. | Concerned with responsibilities inside a class/module. |

## 7.6 IS-A and HAS-A relationships

- **IS-A:** inheritance or subtype relationship. Example: `Dog` IS-A `Animal`.
- **HAS-A:** one object holds or uses another object. Example: `Car` HAS-A `Engine`.

Use inheritance for a valid subtype relationship. Use composition or association when one class needs another object to perform its work.

---

# 8. Java language features used in OOP

This section is a practical reference to the Java keywords and language features most often used when implementing OOP.

## 8.1 `class`

Declares a class.

```java
class Student {
}
```

## 8.2 `new`

Creates an object or array and returns a reference to it.

```java
Student student = new Student();
```

## 8.3 `this`

Refers to the current object in an instance context.

Common uses:

- Distinguish a field from a parameter.
- Invoke another constructor using `this(...)`.
- Pass or return the current object.

```java
class Student {
    private String name;

    Student(String name) {
        this.name = name;
    }
}
```

## 8.4 `super`

Refers to the superclass portion of the current object.

Common uses:

- Invoke a superclass constructor.
- Access an accessible superclass member.
- Invoke a superclass method implementation.

```java
class Person {
    void display() {
        System.out.println("Person");
    }
}

class Student extends Person {
    @Override
    void display() {
        super.display();
        System.out.println("Student");
    }
}
```

## 8.5 `static`

Declares a class-level member rather than an instance member.

```java
class Counter {
    static int count = 0;

    Counter() {
        count++;
    }
}
```

A static field is shared by instances of the class.

## 8.6 `final`

The meaning depends on what it modifies.

| Usage | Meaning |
|---|---|
| Final variable | Can be assigned only once. |
| Final reference | Cannot be reassigned to another object; the referenced object may still be mutable. |
| Final method | Cannot be overridden in a subclass. |
| Final class | Cannot be subclassed. |

```java
final class Utility {
}

class Example {
    final int id = 10;

    final void display() {
        System.out.println(id);
    }
}
```

## 8.7 `extends`

Declares that a class extends another class, or that an interface extends another interface.

```java
class Dog extends Animal {
}
```

## 8.8 `implements`

Declares that a class implements one or more interfaces.

```java
class UpiPayment implements Payment {
    public void pay(double amount) {
        System.out.println(amount);
    }
}
```

## 8.9 `interface`

Declares an interface.

```java
interface Printable {
    void print();
}
```

## 8.10 `abstract`

Declares an abstract class or abstract method.

```java
abstract class Shape {
    abstract double area();
}
```

## 8.11 `instanceof`

Tests whether an object is compatible with a specified type.

```java
if (animal instanceof Dog) {
    System.out.println("The object is a Dog");
}
```

Modern Java also supports pattern matching for `instanceof`:

```java
if (animal instanceof Dog dog) {
    dog.sound();
}
```

## 8.12 `default`

In an interface, `default` declares an instance method with an implementation.

```java
interface Logger {
    default void log(String message) {
        System.out.println(message);
    }
}
```

The word `default` is also used in other Java contexts, such as switch labels and annotation elements. Its meaning depends on context.

## 8.13 `package` and `import`

- `package` declares the package of a compilation unit.
- `import` allows types or static members to be referred to by simple name.

```java
package college;

import java.util.ArrayList;
```

## 8.14 Java keyword reference

The following are especially relevant to introductory OOP:

| Keyword | Main purpose |
|---|---|
| `class` | Declare a class |
| `interface` | Declare an interface |
| `new` | Create an object or array |
| `this` | Refer to the current object |
| `super` | Refer to superclass members or constructors |
| `extends` | Inherit from a class / extend an interface |
| `implements` | Implement interfaces |
| `abstract` | Declare abstract class or method |
| `final` | Restrict reassignment, overriding, or inheritance |
| `static` | Declare class-level members |
| `private` | Restrict access to the declaring top-level class and its nested context |
| `protected` | Package access plus subclass access subject to Java rules |
| `public` | Broadest ordinary member/type access |
| `instanceof` | Test runtime type compatibility |
| `default` | Interface default method or other context-specific use |
| `package` | Declare a package |
| `import` | Import types or static members |

**Note:** Java has reserved keywords and contextual/restricted identifiers. Not every word that looks important in OOP is a Java keyword. For example, `main`, `String`, `void`, `System`, `println`, `extends` and `implements` do not all belong to the same category: `extends` and `implements` are keywords, while `String` and `System` are type names and `main` is a method name.

---

# 9. Access modifiers

Access modifiers control where classes and members can be accessed.

## 9.1 Four access levels

Java has four commonly described access levels:

1. `private`
2. Package-private (no modifier; sometimes informally called default access)
3. `protected`
4. `public`

### Access table for class members

| Access level | Same class | Same package | Subclass in another package | Other package, non-subclass |
|---|---:|---:|---:|---:|
| `private` | Yes | No | No | No |
| Package-private | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes, subject to protected-access rules | No |
| `public` | Yes | Yes | Yes | Yes |

**Protected-access note:** Across packages, a subclass can access a protected instance member through the subclass's own inheritance context; it cannot freely access that member through an arbitrary superclass-typed reference. The table is a high-level summary.

## 9.2 `private`

Accessible within the declaring top-level class and its permitted nested context.

```java
class Account {
    private double balance;
}
```

## 9.3 Package-private (no modifier)

Accessible to types in the same package.

```java
class Account {
    double balance;
}
```

## 9.4 `protected`

Accessible within the same package and, subject to Java's protected-access rules, from subclasses in other packages.

```java
class Person {
    protected String name;
}
```

## 9.5 `public`

Accessible wherever the declaring type/member is accessible.

```java
public class Student {
    public void display() {
        System.out.println("Student");
    }
}
```

## 9.6 Top-level class access

A top-level class can generally be declared `public` or package-private. A top-level class cannot be declared `private` or `protected`.

---

# 10. Important comparisons

## 10.1 Class vs object

| Class | Object |
|---|---|
| Defines a reference type. | Is an instance of a class. |
| Describes possible state and behaviour. | Has actual state and identity. |
| Declared using `class`. | Commonly created using `new`. |
| Example: `Student` | Example: `new Student()` |

## 10.2 Instance members vs static members

| Instance member | Static member |
|---|---|
| Associated with an object. | Associated with the class. |
| Each object has its own instance fields. | A static field is shared at class level. |
| Instance methods can directly use instance and static members. | Static methods cannot directly access instance members without an object reference. |
| Commonly accessed through an object. | Commonly accessed through the class name. |

## 10.3 Constructor vs method

| Constructor | Method |
|---|---|
| Initialises a new object. | Performs an operation. |
| Name matches the class name. | Can have any valid method name. |
| Has no return type. | Has a return type or `void`. |
| Invoked during object construction. | Invoked through a method call. |
| Is not inherited. | Can be inherited subject to access and method rules. |
| Can be overloaded. | Can be overloaded and, where applicable, overridden. |

## 10.4 Overloading vs overriding

| Overloading | Overriding |
|---|---|
| Same method name, different parameter list. | Subclass provides a compatible implementation of an inherited instance method. |
| Selected during compile-time overload resolution. | Runtime dispatch selects the overridden implementation. |
| Return type alone is insufficient to distinguish methods. | Return type must be compatible. |
| Does not require a subclass relationship in the same class. | Requires an inheritance/subtype relationship. |

## 10.5 Abstract class vs interface

See [Section 5.4](#54-abstraction). Use an abstract class when related classes need shared state or base implementation. Use an interface when you want to define a contract that different classes can implement.

## 10.6 Encapsulation vs abstraction

| Encapsulation | Abstraction |
|---|---|
| Bundles data and behaviour and controls access. | Exposes essential behaviour while hiding implementation details. |
| Protects object state. | Reduces the complexity visible to a caller. |
| Commonly uses access modifiers and methods. | Commonly uses interfaces and abstract classes. |

## 10.7 Inheritance vs composition

| Inheritance | Composition |
|---|---|
| Represents an IS-A relationship. | Represents a HAS-A / whole–part relationship. |
| A subclass extends a superclass. | An object contains or uses another object. |
| Creates a subtype relationship. | Delegates work to a collaborator. |
| Can tightly couple a subclass to its base class. | Often allows more flexible replacement of components. |

---

# 11. Designing an object-oriented program

Knowing definitions is not enough. OOP is also about deciding which class should be responsible for each task.

## 11.1 A simple design process

1. Understand the problem and requirements.
2. Identify important entities and responsibilities.
3. Decide which entities should become classes.
4. Identify each class's fields and methods.
5. Decide how objects relate to each other.
6. Apply encapsulation to protect valid state.
7. Use interfaces or abstract classes where a common contract is useful.
8. Use inheritance only for genuine subtype relationships.
9. Keep classes focused and reduce unnecessary dependencies.
10. Test the behaviour of each class and the collaboration between objects.

## 11.2 Example: simple college canteen model

A canteen application might contain these classes:

```text
                 User
                   |
          +--------+--------+
          |                 |
        Student            Owner

Student -------- places -------- Order
Order   -------- contains ------ OrderItem
OrderItem ------ refers to ----- FoodItem
Owner   -------- manages ------- Canteen
Canteen -------- offers -------- FoodItem
```

Possible responsibilities:

| Class | Example responsibility |
|---|---|
| `User` | Common account information |
| `Student` | Student-specific information and actions |
| `Owner` | Owner-specific actions |
| `Canteen` | Manage menu and canteen information |
| `FoodItem` | Store item name, price, and availability |
| `Order` | Manage an order and its status |
| `OrderItem` | Store an item and quantity within an order |

This is an illustrative design, not the only correct way to model a canteen system.

## 11.3 Prefer composition when it fits

A `Car` is not an `Engine`; a car **has an** engine. This is a better fit for composition than inheritance.

```java
class Engine {
    void start() {
        System.out.println("Engine started");
    }
}

class Car {
    private final Engine engine;

    Car() {
        engine = new Engine();
    }

    void startCar() {
        engine.start();
        System.out.println("Car is ready");
    }
}
```

## 11.4 Design principles to remember

- Give each class a clear responsibility.
- Keep fields private unless there is a good reason otherwise.
- Validate data at the point where it enters the object.
- Program to interfaces when that improves flexibility.
- Prefer composition over inheritance when there is no true IS-A relationship.
- Avoid unnecessarily deep inheritance hierarchies.
- Do not add getters and setters automatically; expose meaningful operations.
- Keep dependencies understandable and testable.

---

# 12. Advantages and limitations of OOP

## 12.1 Advantages

1. **Modularity:** a program can be divided into classes with clear responsibilities.
2. **Reusability:** suitable methods, classes, and interfaces can be reused.
3. **Maintainability:** changes can be localised when responsibilities and dependencies are well designed.
4. **Data protection:** encapsulation supports controlled access to object state.
5. **Extensibility:** interfaces, composition, and inheritance can support new behaviour.
6. **Real-world modelling:** classes can represent entities and their relationships.
7. **Flexibility:** polymorphism allows different implementations to be used through common types.

## 12.2 Limitations

1. OOP designs can introduce extra classes and structure for very small tasks.
2. Poorly designed class hierarchies can become complex.
3. Excessive inheritance can create tight coupling.
4. Object creation and indirection can add overhead in some situations.
5. Developers must plan responsibilities and relationships carefully.
6. OOP is not always the simplest approach for every problem.

---

# 13. Common mistakes and misconceptions

| Mistake | Correct understanding |
|---|---|
| A class and an object are the same. | A class defines a type; an object is an instance. |
| A reference variable is the object. | A reference variable refers to an object. |
| A constructor has a return type. | A constructor has no return type. |
| Java always provides a default constructor. | It provides one only if the class declares no constructor. |
| A no-argument constructor is always a default constructor. | A programmer-written no-argument constructor is not the compiler-provided default constructor. |
| Java supports multiple class inheritance. | A Java class can extend only one class; it can implement multiple interfaces. |
| Overloading depends only on return type. | The parameter list must differ. |
| Static methods are overridden. | Static methods are hidden, not overridden. |
| Private methods are overridden. | Private methods are not inherited and are not overridden. |
| `final` makes an object immutable. | A final reference cannot be reassigned; the referenced object may still change. |
| Encapsulation means only getters and setters. | Encapsulation includes grouping state and behaviour and controlling access. |
| Abstraction and encapsulation are identical. | They solve related but different design problems. |
| Composition automatically deletes objects in Java. | Composition is a modelling/ownership concept; Java uses garbage collection for unreachable objects. |
| Inheritance should always be used for code reuse. | Use it for a valid subtype relationship; composition may be better for reuse. |

---

# 14. Practice programs

Create a separate `.java` file for each exercise. Compile and run each program, then modify it to test your understanding.

## 14.1 Beginner: classes and objects

1. `StudentDemo.java` — create a `Student` class and two objects.
2. `EmployeeDemo.java` — fields and methods.
3. `BookDemo.java` — object state and behaviour.
4. `CalculatorDemo.java` — methods with parameters and return values.
5. `StaticDemo.java` — static and instance members.

## 14.2 Constructors

6. `NoArgumentConstructorDemo.java`
7. `ParameterizedConstructorDemo.java`
8. `ConstructorOverloadingDemo.java`
9. `ConstructorChainingDemo.java`
10. `ThisKeywordDemo.java`

## 14.3 Encapsulation

11. `BankAccountDemo.java` — private balance and validated deposit/withdraw.
12. `StudentValidationDemo.java` — validate fields through methods.
13. `ImmutableClassDemo.java` — create a simple immutable class.

## 14.4 Inheritance

14. `SingleInheritanceDemo.java`
15. `MultilevelInheritanceDemo.java`
16. `HierarchicalInheritanceDemo.java`
17. `SuperKeywordDemo.java`
18. `MultipleInterfaceDemo.java`

## 14.5 Polymorphism

19. `MethodOverloadingDemo.java`
20. `ConstructorOverloadingDemo.java`
21. `MethodOverridingDemo.java`
22. `RuntimePolymorphismDemo.java`
23. `DynamicDispatchDemo.java`

## 14.6 Abstraction and relationships

24. `AbstractClassDemo.java`
25. `InterfaceDemo.java`
26. `AssociationDemo.java`
27. `AggregationDemo.java`
28. `CompositionDemo.java`

## 14.7 Consolidation projects

29. **Library Management System** — `Book`, `Member`, `Library`, and `Loan`.
30. **Banking System** — `Account`, `SavingsAccount`, `CurrentAccount`, and transaction operations.
31. **College Canteen System** — `User`, `Student`, `Owner`, `Canteen`, `FoodItem`, and `Order`.

For each project, identify the classes, fields, methods, constructors, relationships, and the OOP principles used.

---

# 15. Quick revision sheet

## 16.1 One-line definitions

| Term | Quick meaning |
|---|---|
| OOP | Programming organised around objects |
| Class | User-defined reference type / blueprint |
| Object | Instance of a class |
| State | Data held by an object |
| Behaviour | Operations an object performs |
| Identity | What distinguishes an object |
| Field | Variable declared as a class member |
| Method | Named operation defined in a class or interface |
| Constructor | Initialises a new object |
| Encapsulation | Bundle state and behaviour; control access |
| Inheritance | Derive a class from another class |
| Polymorphism | One common type or operation, different forms |
| Abstraction | Expose essentials and hide implementation details |
| Overloading | Same method name with different parameter lists |
| Overriding | Subclass supplies a compatible implementation of an inherited instance method |
| Interface | Reference type defining a contract |
| Abstract class | Class that cannot be directly instantiated |
| Association | General relationship between objects |
| Aggregation | Weak whole–part relationship |
| Composition | Strong whole–part ownership relationship |
| Binding | Connect a call to its implementation |
| Coupling | Dependency between components |
| Cohesion | Relatedness of responsibilities within a component |

## 16.2 Four pillars memory table

| Pillar | Remember |
|---|---|
| Encapsulation | Protect and control data |
| Inheritance | Extend a class |
| Polymorphism | Different behaviour through a common type |
| Abstraction | Hide implementation details |

## 16.3 Inheritance memory table

| Type | Structure |
|---|---|
| Single | A → B |
| Multilevel | A → B → C |
| Hierarchical | A → B and A → C |
| Multiple | A + B → C |
| Hybrid | Combination of inheritance forms |

Java supports single, multilevel, and hierarchical class inheritance. Multiple class inheritance is not supported; multiple interfaces can be implemented.

## 16.4 Polymorphism memory table

| Compile-time | Runtime |
|---|---|
| Method overloading | Method overriding |
| Constructor overloading | Dynamic method dispatch |
| Compiler selects overload | Runtime selects overridden instance method |

## 16.5 Essential Java OOP keywords

| Keyword | Remember |
|---|---|
| `class` | Define a class |
| `new` | Create an object |
| `this` | Current object |
| `super` | Superclass context |
| `static` | Class-level member |
| `final` | Restrict reassignment / overriding / inheritance |
| `extends` | Inherit or extend |
| `implements` | Implement an interface |
| `interface` | Define an interface |
| `abstract` | Declare abstract class or method |
| `instanceof` | Check type compatibility |
| `private` | Restrict access |
| `protected` | Package and subclass access |
| `public` | Broad access |

---

# 16. Further learning

To strengthen your understanding, continue with:

1. Java syntax, data types, operators, conditions, loops, arrays, and methods.
2. Classes, objects, constructors, and access control.
3. The four pillars of OOP.
4. Exception handling.
5. Collections Framework and generics.
6. File handling and input/output.
7. Unit testing and debugging.
8. Data Structures and Algorithms.
9. SOLID design principles and common design patterns.

For authoritative language details, use the official [Java Documentation](https://docs.oracle.com/en/java/) and [Java Language Specification](https://docs.oracle.com/javase/specs/).

---

## Final note

Use these notes as a reference, but learn OOP by writing and running programs. For every concept, try to:

1. Explain its meaning in your own words.
2. Draw its classification or relationship.
3. Write a small Java example without copying.
4. Run the program and inspect the output.
5. Change the code and observe the result.
6. Explain why the program behaves that way.

**Understanding the design behind the code is more important than memorising definitions.**

---

# 17. OOP questions and answers

Use these questions to check whether you can explain the concepts clearly, compare related ideas, and reason about Java code.

## 17.1 Fundamentals

### 1. What is Object-Oriented Programming?

Object-Oriented Programming is a programming paradigm in which software is organised around objects. Objects combine state (data) and behaviour (methods). Java uses classes to define object types and provides features such as encapsulation, inheritance, polymorphism, and abstraction.

### 2. What is the difference between a class and an object?

A class defines a type and describes the fields and methods its objects can have. An object is an instance of that class with its own identity and instance state. For example, `Student` is a class, while `new Student()` creates a `Student` object.

### 3. What are state, behaviour, and identity?

- **State:** the values stored by an object, such as a student's name and semester.
- **Behaviour:** the operations the object can perform, such as `study()` or `displayDetails()`.
- **Identity:** what distinguishes one object from another, even when their field values are equal.

### 4. What is a reference variable in Java?

A reference variable holds a reference to an object. It does not contain the entire object itself.

```java
Student first = new Student();
Student second = first;
```

Both variables refer to the same object. Therefore, a change made through `first` can be observed through `second`.

### 5. What is the difference between an instance field and a static field?

An instance field belongs to an individual object, so each object has its own value. A static field belongs to the class and is shared at class level by its instances.

### 6. What is a method?

A method is a named block of code that defines an operation. It may accept parameters and may return a value. Instance methods are invoked on objects; static methods belong to the class.

## 17.2 Constructors and methods

### 7. What is a constructor?

A constructor is a special class member used to initialise a newly created object. Its name matches the class name and it has no return type.

### 8. What is a default constructor?

The default constructor is the no-argument constructor provided by the Java compiler only when a class declares no constructor. If a programmer declares any constructor, Java does not automatically add the default constructor.

### 9. What is constructor overloading?

Constructor overloading means declaring multiple constructors in the same class with different parameter lists. It lets objects be initialised in different ways.

### 10. Can constructors be inherited or overridden?

No. Constructors are not inherited and cannot be overridden. A subclass constructor can call a superclass constructor using `super(...)`.

### 11. What is the purpose of `this`?

`this` refers to the current object. It is commonly used to distinguish instance fields from parameters, call another constructor in the same class using `this(...)`, or pass the current object to another method.

### 12. What is the purpose of `super`?

`super` refers to the superclass portion of the current object. It can call a superclass constructor, access an accessible superclass member, or invoke an overridden superclass method.

## 17.3 Four pillars of OOP

### 13. What are the four pillars of OOP?

The four commonly taught pillars are:

1. **Encapsulation:** bundle data and related methods and control access to internal state.
2. **Inheritance:** derive a class from another class.
3. **Polymorphism:** allow a common type or operation to represent different behaviours.
4. **Abstraction:** expose essential operations while hiding implementation details.

### 14. What is encapsulation, and how is it achieved in Java?

Encapsulation combines an object's state and behaviour within a class and controls access to that state. A common Java approach is to make fields `private` and provide meaningful public methods that validate changes.

### 15. Is encapsulation the same as data hiding?

They are related but not identical. Data hiding restricts direct access to implementation details. Encapsulation is the broader practice of grouping state and behaviour and providing controlled access to the object's functionality.

### 16. What is inheritance? Give an example.

Inheritance allows a class to derive from another class and reuse or specialise its accessible members.

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```

`Dog` inherits the accessible `eat()` method and adds its own `bark()` method.

### 17. What are the common types of inheritance?

The common textbook types are single, multilevel, hierarchical, multiple, and hybrid inheritance. Java supports single, multilevel, and hierarchical class inheritance. Java does not allow a class to extend multiple classes, but a class can implement multiple interfaces.

### 18. Why does Java not support multiple inheritance of classes?

Multiple class inheritance can create ambiguity when parent classes provide conflicting implementations or state. Java avoids this class-inheritance complexity by allowing one direct superclass. A class can still implement multiple interfaces and provide the required behaviour.

### 19. What is polymorphism?

Polymorphism means many forms. It allows the same method name, common interface, or parent reference to work with different implementations.

### 20. What are compile-time and runtime polymorphism?

- **Compile-time polymorphism:** commonly demonstrated through method overloading. The compiler selects the applicable overload based on the arguments.
- **Runtime polymorphism:** commonly demonstrated through method overriding. At runtime, Java selects the overridden instance method according to the actual object's class.

### 21. What is method overloading?

Method overloading means declaring methods with the same name but different parameter lists. The parameter list can differ in number, types, or order of parameters. Changing only the return type is not enough.

### 22. What is method overriding?

Method overriding occurs when a subclass provides a compatible implementation of an inherited instance method. When the method is called through a superclass reference, runtime dispatch selects the implementation for the actual object.

### 23. Can static methods be overridden?

No. Static methods are associated with the class, not dynamically dispatched as overridden instance methods. A subclass declaration with the same signature hides the superclass static method.

### 24. Can a final method be overridden?

No. A method declared `final` cannot be overridden by a subclass.

### 25. What is abstraction?

Abstraction exposes the essential operations of a type and hides implementation details that callers do not need to know. Java commonly uses abstract classes and interfaces to express abstraction.

### 26. What is the difference between an abstract class and an interface?

An abstract class can have constructors, instance fields, abstract methods, and concrete methods. An interface defines a contract and can be implemented by multiple unrelated classes. A class can extend only one class but can implement multiple interfaces.

### 27. Can an abstract class have a constructor?

Yes. An abstract class can have constructors. They are invoked as part of constructing a concrete subclass object and can initialise the superclass state.

## 17.4 Relationships and design

### 28. What is association?

Association is a general relationship between independent objects. For example, a teacher teaches students. Both teacher and student objects can exist independently.

### 29. What is aggregation?

Aggregation is a whole–part relationship in which the part can exist independently of the whole. For example, a professor can exist independently of a particular department.

### 30. What is composition?

Composition is a stronger whole–part relationship in which the whole owns or controls the lifecycle of its parts in the design model. For example, a house may be modelled as owning its rooms.

### 31. What is the difference between aggregation and composition?

In aggregation, the part can exist independently of the whole. In composition, the whole has stronger ownership and controls the part's lifecycle in the model. Both are design relationships; neither is a special Java keyword.

### 32. What is the difference between IS-A and HAS-A?

- **IS-A** describes a subtype relationship, commonly represented by inheritance. Example: a `Dog` is an `Animal`.
- **HAS-A** describes an object that contains or uses another object. Example: a `Car` has an `Engine`.

### 33. What is message passing?

Message passing describes communication between objects through method calls and arguments. For example, `account.deposit(500)` asks the account object to perform its deposit operation.

### 34. What is binding?

Binding is the association of a method call with the implementation that will execute. Static binding is resolved at compile time; dynamic binding selects an overridden instance method at runtime based on the actual object.

### 35. What are coupling and cohesion?

**Coupling** measures dependency between components. Lower coupling is generally preferred. **Cohesion** measures how closely the responsibilities inside a component belong together. Higher cohesion is generally preferred.

### 36. Why is composition often preferred over inheritance?

Composition allows a class to use another object's functionality without becoming a subtype of that object's class. It can reduce tight coupling and make components easier to replace. Inheritance is appropriate when a genuine IS-A relationship exists.

## 17.5 Java language and access control

### 37. What is the difference between `this` and `super`?

`this` refers to the current object. `super` is used to refer to accessible superclass members or invoke a superclass constructor.

### 38. What is the difference between `static` and `final`?

`static` makes a member belong to the class rather than to an individual instance. `final` restricts reassignment of a variable, overriding of a method, or inheritance of a class, depending on where it is used.

### 39. What are Java's access levels?

Java has four commonly described access levels:

- `private`: accessible within the declaring class and its permitted nested context.
- Package-private: accessible within the same package; no modifier is written.
- `protected`: accessible within the same package and to subclasses subject to protected-access rules.
- `public`: broadly accessible wherever the declaring type is accessible.

### 40. What is the difference between `extends` and `implements`?

`extends` is used by a class to inherit from a superclass and by an interface to extend another interface. `implements` is used by a class to declare that it implements one or more interfaces.

### 41. What is the purpose of `instanceof`?

`instanceof` checks whether an object reference is compatible with a specified type. It is often used before a type-specific operation, although well-designed polymorphic code can reduce the need for repeated type checks.

### 42. What happens when a reference is `null`?

A `null` reference does not refer to an object. Accessing an instance field or calling an instance method through it causes a `NullPointerException`.

### 43. Does `final` make an object immutable?

No. If a reference variable is `final`, it cannot be reassigned to refer to a different object. The referenced object may still be mutable unless its class is designed to be immutable.

### 44. Why should fields commonly be private?

Private fields prevent unrelated code from changing an object's internal state directly. The class can then validate updates and expose only meaningful operations. This supports encapsulation and maintainability.

## 17.6 Applying OOP

### 45. How would you design a simple college canteen system using OOP?

Identify the main entities and responsibilities. Possible classes include `User`, `Student`, `Owner`, `Canteen`, `FoodItem`, `Order`, and `OrderItem`. Use inheritance only where there is a valid IS-A relationship, such as `Student` and `Owner` extending a common `User` class. Use object relationships to connect orders, food items, and canteens. Keep important fields private and expose validated operations.
**Reference:** [Canteen](https://github.com/pavan-nagesh/Cantin)

### 46. How do you decide whether something should be a class?

Ask whether it represents a meaningful concept with its own state, behaviour, identity, or responsibility in the problem. Avoid creating a class for every noun automatically. A class should make the design clearer and give related responsibilities a suitable home.

### 47. What makes a well-designed OOP class?

A well-designed class has a clear responsibility, protects its valid state, exposes a small and meaningful public API, avoids unnecessary dependencies, and is straightforward to test. It should not take on unrelated responsibilities.

### 48. Is OOP always the best programming approach?

No. OOP is useful for many systems with interacting entities and evolving behaviour, but it is not automatically the best choice for every problem. The programming approach should fit the task, constraints, and complexity.

---

# 18. Remember these concepts

Use these links as a quick navigation index. Select a concept to jump directly to its explanation in this document.

## Core concepts

- [Introduction to OOP](#1-introduction-to-oop)
- [OOP classification](#2-oop-at-a-glance)
- [Class](#31-class)
- [Object](#32-object)
- [Fields and variables](#41-fields-data-members)
- [Methods](#43-methods)
- [Constructors](#44-constructors)

## Four pillars

- [Encapsulation](#51-encapsulation)
- [Inheritance](#52-inheritance)
- [Polymorphism](#53-polymorphism)
- [Abstraction](#54-abstraction)

## Inheritance types

- [Single inheritance](#1-single-inheritance)
- [Multilevel inheritance](#2-multilevel-inheritance)
- [Hierarchical inheritance](#3-hierarchical-inheritance)
- [Multiple inheritance and Java interfaces](#4-multiple-inheritance)
- [Hybrid inheritance](#5-hybrid-inheritance)

## Object relationships and supporting concepts

- [Association](#61-association)
- [Aggregation](#62-aggregation)
- [Composition](#63-composition)
- [Message passing](#71-message-passing)
- [Binding](#72-binding)
- [Coupling](#73-coupling)
- [Cohesion](#74-cohesion)
- [IS-A and HAS-A](#76-is-a-and-has-a-relationships)

## Java features

- [`this`](#83-this)
- [`super`](#84-super)
- [`static`](#85-static)
- [`final`](#86-final)
- [`extends`](#87-extends)
- [`implements`](#88-implements)
- [`abstract`](#810-abstract)
- [`instanceof`](#811-instanceof)
- [Access modifiers](#9-access-modifiers)

## Comparisons and practice

- [Important comparisons](#10-important-comparisons)
- [Object-oriented design](#11-designing-an-object-oriented-program)
- [Common mistakes](#13-common-mistakes-and-misconceptions)
- [Practice programs](#14-practice-programs)
- [Quick revision sheet](#15-quick-revision-sheet)
- [Questions and answers](#17-oop-questions-and-answers)

---

**Keep this rule in mind:** understand the concept, follow the link to its detailed explanation, run the Java example, and then try to explain it without looking at the notes.
