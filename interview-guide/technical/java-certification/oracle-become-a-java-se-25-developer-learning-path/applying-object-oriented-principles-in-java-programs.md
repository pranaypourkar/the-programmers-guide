# Applying Object-Oriented Principles in Java Programs

### 1. Overview

Java is an object-oriented programming language built around classes, objects, inheritance, encapsulation and polymorphism.

Understanding object-oriented programming requires more than knowing how to declare a class. You must understand how Java creates objects, initializes fields, resolves method calls, enforces access restrictions and applies inheritance rules.

This topic covers:

* Classes, objects and encapsulation.
* Fields, methods and initialization.
* Constructors and constructor chaining.
* Access modifiers and non-access modifiers.
* Inheritance and method overriding.
* Method overloading and polymorphism.
* Abstract classes and interfaces.
* Static members and initialization order.
* Nested, local and anonymous classes.
* Records and enums.
* Sealed classes and interfaces.
* Object equality, immutability and common Java contracts.

For certification preparation, pay particular attention to compile-time rules, runtime method dispatch, constructor execution order, access restrictions and code snippets involving inheritance.

### 2. Classes and Objects

#### 2.1 Class

A class defines the structure and behavior of objects.

```
public class Employee {

    private String name;
    private double salary;

    public void displayDetails() {
        System.out.println(name + ": " + salary);
    }
}
```

A class can contain:

* Fields (instance variables and static variables).
* Methods.
* Constructors.
* Initializer blocks.
* Nested classes, interfaces, enums and records.

#### 2.2 Object

An object is an instance of a class.

```
Employee employee = new Employee();
```

The `new` operator creates an object and returns a reference to it.

An object has:

* State: represented by its fields.
* Behavior: represented by its methods.
* Identity: distinguishes it from other objects.

Two objects can have identical field values but still be different objects.

```
Employee first = new Employee();
Employee second = new Employee();

System.out.println(first == second); // false
```

#### 2.3 Reference Variables

A reference variable stores a reference to an object, not the object itself.

```
Employee first = new Employee();
Employee second = first;

System.out.println(first == second); // true
```

Both variables refer to the same object.

Changing the object through either reference affects the same object.

```
StringBuilder first = new StringBuilder("Java");
StringBuilder second = first;

second.append(" SE");

System.out.println(first); // Java SE
```

Assigning `null` to a reference does not destroy the object if another reachable reference still points to it.

```
Employee employee = new Employee();
Employee another = employee;

employee = null;

// another still refers to the object
```

### 3. Fields and Methods

#### 3.1 Instance Fields

Instance fields belong to individual objects.

```
class Employee {
    String name;
    double salary;
}
```

Each object gets its own instance fields.

```
Employee first = new Employee();
Employee second = new Employee();

first.name = "Alex";
second.name = "John";
```

#### 3.2 Static Fields

Static fields belong to the class rather than individual instances.

```
class Employee {

    static String company = "ABC Bank";

    String name;
}
```

All instances share the same static field.

```
Employee first = new Employee();
Employee second = new Employee();

System.out.println(Employee.company);
```

Prefer accessing static members using the class name.

#### 3.3 Instance Methods

Instance methods operate on an object and can access its instance and static members.

```
class Employee {

    private String name;

    void setName(String name) {
        this.name = name;
    }
}
```

#### 3.4 Static Methods

Static methods belong to the class.

```
class Calculator {

    static int add(int first, int second) {
        return first + second;
    }
}
```

Call a static method using the class name:

```
int result = Calculator.add(10, 20);
```

A static method cannot directly access instance members because it does not have an implicit `this` reference.

```
class Employee {

    String name;

    static void display() {
        // Compilation error
        // System.out.println(name);
    }
}
```

A static method can access instance members through an explicit object reference.

### 4. Encapsulation

Encapsulation combines data and behavior within a class while controlling access to its internal state.

A common implementation uses private fields and public methods.

```
class BankAccount {

    private double balance;

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Invalid amount");
        }

        balance += amount;
    }

    public double getBalance() {
        return balance;
    }
}
```

Benefits include:

* Protecting object state.
* Enforcing validation.
* Reducing dependencies on internal implementation.
* Allowing implementation changes without exposing them to callers.

A field should not automatically be made public merely because other classes need access to its value. Provide an appropriate API.

### 5. Access Modifiers

Java provides four access levels.

| Modifier                  | Same Class | Same Package | Subclass in Other Package                    | Other Package |
| ------------------------- | ---------- | ------------ | -------------------------------------------- | ------------- |
| `private`                 | Yes        | No           | No                                           | No            |
| Default (package-private) | Yes        | Yes          | No, except through applicable package access | No            |
| `protected`               | Yes        | Yes          | Yes, subject to access rules                 | No            |
| `public`                  | Yes        | Yes          | Yes                                          | Yes           |

#### 5.1 private

Accessible only within the declaring top-level class and its associated nest.

```
class Employee {

    private double salary;

    private void calculateSalary() {
    }
}
```

A separate top-level class cannot directly access the private field.

#### 5.2 Package-Private

When no access modifier is specified, the member has package-private access.

```
class Employee {

    String name;

    void display() {
    }
}
```

It is accessible to classes in the same package.

#### 5.3 protected

A protected member is accessible:

* Within the same package.
* In subclasses outside the package, subject to additional access restrictions.

An important certification trap is that cross-package protected access is not unrestricted.

For example, a subclass in another package can access an inherited protected instance member through itself or an appropriate reference whose type is that subclass, but cannot freely access it through an arbitrary superclass reference.

#### 5.4 public

Public members can be accessed from anywhere the declaring type itself is accessible.

#### 5.5 Access Modifiers on Top-Level Types

A top-level class can be:

* `public`
* Package-private

A top-level class cannot be declared `private` or `protected`.

Nested classes can use all four access levels.

### 6. Constructors

A constructor initializes a newly created object.

It has:

* The same name as the class.
* No return type, not even `void`.
* An optional parameter list.
* An optional constructor body.

```
class Employee {

    String name;

    Employee(String name) {
        this.name = name;
    }
}
```

#### 6.1 Default Constructor

If a class declares no constructor, the compiler provides a default constructor.

```
class Employee {
    String name;
}
```

The compiler provides a no-argument constructor equivalent in effect to a constructor that invokes the superclass no-argument constructor.

If any constructor is explicitly declared, the compiler does not generate the default constructor.

```
class Employee {

    Employee(String name) {
    }
}

// Employee employee = new Employee(); // Compilation error
```

#### 6.2 No-Argument Constructor

A no-argument constructor is any constructor with no parameters.

```
class Employee {

    Employee() {
        System.out.println("Created");
    }
}
```

A no-argument constructor is not necessarily a compiler-generated default constructor.

#### 6.3 Parameterized Constructor

```
class Employee {

    String name;
    int age;

    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

#### 6.4 Constructor Overloading

A class can define multiple constructors with different parameter lists.

```
class Employee {

    String name;
    int age;

    Employee() {
        this("Unknown", 0);
    }

    Employee(String name) {
        this(name, 0);
    }

    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

Constructor overloading provides multiple ways to initialize an object.

#### 6.5 this()

The `this()` constructor invocation calls another constructor in the same class.

```
class Employee {

    String name;
    int age;

    Employee() {
        this("Unknown", 0);
    }

    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

Before Java 25, an explicit `this()` or `super()` constructor invocation had to be the first statement in a constructor.

Java 25 finalized Flexible Constructor Bodies, which permits certain statements before an explicit constructor invocation. The restrictions on the constructor prologue still apply.

See the existing Java 25 feature page for **Flexible Constructor Bodies** for the detailed Java 25 rules.

#### 6.6 super()

The `super()` constructor invocation calls a superclass constructor.

```
class Person {

    Person(String name) {
        System.out.println("Person: " + name);
    }
}

class Employee extends Person {

    Employee() {
        super("Alex");
        System.out.println("Employee created");
    }
}
```

If a constructor does not explicitly invoke another constructor using `this()` or `super()`, Java inserts an implicit no-argument superclass constructor invocation when applicable.

If the superclass has no accessible no-argument constructor, the subclass must explicitly invoke an accessible superclass constructor.

#### 6.7 Constructor Chaining

Constructor chaining occurs when one constructor invokes another constructor.

```
class Person {

    Person() {
        System.out.println("Person");
    }
}

class Employee extends Person {

    Employee() {
        this("Alex");
        System.out.println("Employee no-arg");
    }

    Employee(String name) {
        super();
        System.out.println("Employee: " + name);
    }
}
```

Creating an `Employee` executes the constructor chain in order:

1. The superclass constructor executes.
2. The target subclass constructor executes.
3. Control returns to the constructor that invoked `this()`, which completes.

#### 6.8 Constructors Are Not Inherited or Overridden

Constructors are not inherited by subclasses and cannot be overridden.

A subclass defines its own constructors and explicitly or implicitly invokes a superclass constructor.

### 7. Object Initialization Order

Initialization order is a frequent source of certification questions.

When creating a new object, Java follows a defined initialization process.

For a class hierarchy, the important order is:

1. Memory for the object is allocated and instance fields receive default values.
2. The superclass constructor chain is processed.
3. Superclass instance field initializers and instance initializer blocks execute in textual order.
4. The superclass constructor body executes.
5. Subclass instance field initializers and instance initializer blocks execute in textual order.
6. The subclass constructor body executes.

Consider:

```
class Parent {

    int value = 10;

    {
        System.out.println("Parent initializer");
    }

    Parent() {
        System.out.println("Parent constructor");
    }
}

class Child extends Parent {

    int value = 20;

    {
        System.out.println("Child initializer");
    }

    Child() {
        System.out.println("Child constructor");
    }
}
```

Creating `new Child()` produces:

```
Parent initializer
Parent constructor
Child initializer
Child constructor
```

#### 7.1 Default Field Values

Instance fields receive default values before explicit initialization.

| Type               | Default    |
| ------------------ | ---------- |
| Numeric primitives | Zero       |
| `char`             | `'\u0000'` |
| `boolean`          | `false`    |
| Reference types    | `null`     |

Local variables do not receive automatic default values.

#### 7.2 Textual Order of Initializers

Field initializers and instance initializer blocks execute in textual order within their class.

```
class Example {

    int first = 10;

    {
        first = 20;
    }

    int second = first + 5;

    Example() {
        System.out.println(second);
    }
}
```

The value of `second` is `25`.

#### 7.3 Static Initialization

Static field initializers and static initializer blocks execute once when the class is initialized.

```
class Example {

    static int first = 10;

    static {
        first = first + 5;
    }

    static int second = first * 2;
}
```

The initialization of `second` observes the updated value of `first`.

Static initializers execute in textual order.

### 8. Inheritance

Inheritance allows one class to acquire and extend the behavior of another class.

```
class Person {

    String name;

    void display() {
        System.out.println(name);
    }
}

class Employee extends Person {

    int employeeId;
}
```

`Employee` inherits accessible members of `Person`.

#### 8.1 extends

A class uses `extends` to inherit from another class.

```
class Vehicle {
}

class Car extends Vehicle {
}
```

Java supports single class inheritance: a class can directly extend only one class.

```
// Invalid: Java does not support multiple class inheritance
// class C extends A, B { }
```

#### 8.2 Multilevel Inheritance

```
class A {
}

class B extends A {
}

class C extends B {
}
```

Class `C` indirectly inherits from `A`.

#### 8.3 Hierarchical Inheritance

Multiple classes can extend the same superclass.

```
class Animal {
}

class Dog extends Animal {
}

class Cat extends Animal {
}
```

#### 8.4 The Object Class

Every class that does not explicitly extend another class implicitly extends `java.lang.Object`, except for the special root type itself.

Common `Object` methods include:

* `toString()`
* `equals(Object obj)`
* `hashCode()`
* `getClass()`
* `clone()`
* `wait()`
* `notify()`
* `notifyAll()`

The `finalize()` method is deprecated for removal and should not be used for resource management.

#### 8.5 final Classes

A final class cannot be extended.

```
final class SecurityService {
}

// Compilation error
// class CustomSecurityService extends SecurityService { }
```

Final classes are useful when inheritance should be prohibited.

### 9. Method Overloading

Method overloading allows multiple methods with the same name but different parameter lists.

```
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

Methods can be overloaded by changing:

* Number of parameters.
* Parameter types.
* Parameter order.

Return type alone cannot distinguish overloaded methods.

```
class Example {

    int calculate(int value) {
        return value;
    }

    // Compilation error: only return type differs
    // double calculate(int value) {
    //     return value;
    // }
}
```

#### 9.1 Overload Resolution

The compiler selects an overloaded method at compile time.

Java's method invocation resolution considers applicable methods in phases. In simplified terms, it prefers:

1. Applicable methods using strict invocation, including identity and widening conversions.
2. Applicable methods using boxing and unboxing.
3. Applicable methods using variable-arity invocation.

This ordering explains why widening can be preferred over boxing, and boxing can be preferred over varargs.

Example:

```
class Example {

    void display(long value) {
        System.out.println("long");
    }

    void display(Integer value) {
        System.out.println("Integer");
    }

    public static void main(String[] args) {
        new Example().display(10);
    }
}
```

Output:

```
long
```

The `int` argument can be widened to `long`. That conversion is considered before boxing it to `Integer`.

#### 9.2 Ambiguous Overloading

An invocation can be ambiguous if multiple overloads are equally applicable and neither is more specific.

```
class Example {

    void display(String value) {
    }

    void display(Integer value) {
    }

    // display(null) is ambiguous
}
```

`null` can be passed to either reference type, and neither parameter type is more specific than the other.

### 10. Method Overriding

Method overriding allows a subclass to provide a new implementation of an inherited instance method.

```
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
```

#### 10.1 Overriding Rules

An overriding method must satisfy the relevant method signature and access rules.

Important rules:

* The method name and parameter types must match the overridden method.
* The return type must be the same or covariant.
* The overriding method cannot reduce accessibility.
* It cannot declare broader checked exceptions than permitted by the overridden method.
* A `final` method cannot be overridden.
* A `private` method is not inherited and therefore cannot be overridden.
* Static methods are hidden, not overridden.

Use `@Override` to have the compiler verify that a method actually overrides or implements an inherited method.

#### 10.2 Covariant Return Types

An overriding method may return a subtype of the original method's return type.

```
class Animal {
}

class Dog extends Animal {
}

class Parent {

    Animal create() {
        return new Animal();
    }
}

class Child extends Parent {

    @Override
    Dog create() {
        return new Dog();
    }
}
```

The return type `Dog` is covariant with `Animal`.

#### 10.3 Checked Exceptions in Overriding

An overriding method cannot declare a broader checked exception than the overridden method.

```
import java.io.IOException;

class Parent {

    void process() throws IOException {
    }
}

class Child extends Parent {

    @Override
    void process() throws IOException {
    }
}
```

The overriding method can:

* Declare the same checked exception.
* Declare a narrower checked exception.
* Declare no checked exception.

It cannot declare an unrelated or broader checked exception.

Unchecked exceptions are not restricted by this checked-exception rule.

#### 10.4 final Methods

A final method cannot be overridden.

```
class Parent {

    final void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {

    // Compilation error
    // void display() {
    // }
}
```

#### 10.5 Private Methods

Private methods are not inherited by subclasses.

A method in a subclass with the same signature as a private superclass method is a separate method, not an override.

### 11. Polymorphism

Polymorphism allows a superclass reference to refer to an object of a subclass.

```
class Animal {

    void sound() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog");
    }
}

Animal animal = new Dog();

animal.sound();
```

Output:

```
Dog
```

The method implementation is selected at runtime based on the actual object type. This is dynamic method dispatch.

#### 11.1 Reference Type vs Object Type

Consider:

```
Animal animal = new Dog();
```

There are two relevant types:

* Reference type: `Animal`
* Runtime object type: `Dog`

The reference type determines which members are available at compile time.

The runtime object type determines which overridden instance method implementation executes.

#### 11.2 Field Hiding

Fields are not polymorphic in the same way as overridden instance methods.

```
class Parent {

    int value = 10;
}

class Child extends Parent {

    int value = 20;
}

Parent object = new Child();

System.out.println(object.value);
```

Output:

```
10
```

Field access is resolved using the reference type.

#### 11.3 Static Method Hiding

Static methods are resolved using the reference type and are hidden rather than overridden.

```
class Parent {

    static void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {

    static void display() {
        System.out.println("Child");
    }
}

Parent object = new Child();

object.display();
```

Output:

```
Parent
```

Although calling static methods through object references is legal, it is clearer to use the class name.

#### 11.4 Runtime Casting

A superclass reference can be cast to a subclass reference when the actual object is compatible.

```
Animal animal = new Dog();

Dog dog = (Dog) animal;
```

An invalid downcast causes `ClassCastException`.

```
Animal animal = new Animal();

// Runtime ClassCastException
// Dog dog = (Dog) animal;
```

Use `instanceof` or pattern matching to check the runtime type before casting.

```
if (animal instanceof Dog dog) {
    dog.sound();
}
```

### 12. Abstract Classes

An abstract class cannot be instantiated directly.

It can contain:

* Abstract methods.
* Concrete methods.
* Fields.
* Constructors.
* Static members.
* Initializer blocks.

```
abstract class Animal {

    abstract void sound();

    void sleep() {
        System.out.println("Sleeping");
    }
}
```

A subclass must implement inherited abstract methods unless the subclass is also abstract.

```
class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```

#### 12.1 Abstract Method Rules

An abstract method has no method body.

```
abstract void process();
```

A class containing an abstract method must itself be declared abstract.

A constructor cannot be abstract.

A private method cannot be abstract because an abstract method must be implemented through inheritance, while a private method is not inherited.

A final method cannot be abstract because a final method cannot be overridden.

### 13. Interfaces

An interface defines a contract that classes can implement.

```
interface PaymentService {

    void pay(double amount);
}

class CardPaymentService implements PaymentService {

    @Override
    public void pay(double amount) {
        System.out.println("Paid: " + amount);
    }
}
```

A class can implement multiple interfaces.

```
interface Printable {
    void print();
}

interface Exportable {
    void export();
}

class Report implements Printable, Exportable {

    public void print() {
    }

    public void export() {
    }
}
```

#### 13.1 Interface Methods

An interface can declare:

* Abstract methods.
* Default methods.
* Static methods.
* Private methods.
* Private static methods.

```
interface Logger {

    void log(String message);

    default void info(String message) {
        log("INFO: " + message);
    }

    static Logger console() {
        return message -> System.out.println(message);
    }

    private void validate(String message) {
        if (message == null) {
            throw new IllegalArgumentException();
        }
    }
}
```

Interface methods declared without `private`, `default` or `static` are implicitly public and abstract, subject to the applicable interface method rules.

#### 13.2 Interface Fields

Fields declared in an interface are implicitly:

* `public`
* `static`
* `final`

```
interface Constants {

    int MAX_RETRIES = 3;
}
```

This is equivalent to:

```
public static final int MAX_RETRIES = 3;
```

An interface cannot have ordinary instance fields.

#### 13.3 Default Methods

Default methods provide an implementation that implementing classes inherit.

```
interface Vehicle {

    default void start() {
        System.out.println("Starting");
    }
}
```

A class can override a default method.

#### 13.4 Static Interface Methods

Static interface methods belong to the interface itself.

```
interface Utility {

    static void display() {
        System.out.println("Utility");
    }
}

Utility.display();
```

Static interface methods are not inherited as instance methods by implementing classes.

#### 13.5 Private Interface Methods

Private methods allow interfaces to share implementation logic between their default and static methods.

```
interface Logger {

    default void info(String message) {
        validate(message);
        System.out.println("INFO: " + message);
    }

    private void validate(String message) {
        if (message == null) {
            throw new IllegalArgumentException();
        }
    }
}
```

#### 13.6 Default Method Conflicts

If a class inherits conflicting default methods from unrelated interfaces, it must resolve the conflict by overriding the method.

```
interface A {

    default void display() {
        System.out.println("A");
    }
}

interface B {

    default void display() {
        System.out.println("B");
    }
}

class C implements A, B {

    @Override
    public void display() {
        A.super.display();
    }
}
```

The syntax `A.super.display()` explicitly invokes the selected interface's default implementation.

A class method takes precedence over an interface default method.

If one interface extends another and both provide the same default method, the more specific interface's implementation takes precedence.

### 14. Abstract Class vs Interface

| Feature              | Abstract Class                         | Interface                           |
| -------------------- | -------------------------------------- | ----------------------------------- |
| Instantiation        | Cannot be instantiated                 | Cannot be instantiated              |
| Constructors         | Yes                                    | No                                  |
| Instance fields      | Yes                                    | No                                  |
| Static fields        | Yes                                    | Yes, implicitly public static final |
| Abstract methods     | Yes                                    | Yes                                 |
| Concrete methods     | Yes                                    | Yes                                 |
| Default methods      | No special default keyword requirement | Yes                                 |
| Static methods       | Yes                                    | Yes                                 |
| Private methods      | Yes                                    | Yes                                 |
| Multiple inheritance | One superclass                         | Multiple interfaces                 |

Use an abstract class when related classes share state or common implementation.

Use an interface when defining a contract that can be implemented by otherwise unrelated classes.

### 15. The final Keyword

The `final` keyword has different meanings depending on where it is used.

#### 15.1 final Variables

A final variable can be assigned only once.

```
final int value = 10;

// Compilation error
// value = 20;
```

A final reference cannot be reassigned, but the referenced object may still be mutable.

```
final StringBuilder builder = new StringBuilder("Java");

builder.append(" SE"); // Valid

// Compilation error
// builder = new StringBuilder("Other");
```

#### 15.2 Blank final Variables

A blank final variable is declared without an initializer and must be definitely assigned before the constructor completes.

```
class Employee {

    final int id;

    Employee(int id) {
        this.id = id;
    }
}
```

A blank final instance field can be assigned in a constructor or an appropriate initializer.

A blank final static field must be assigned in a static initializer.

#### 15.3 final Parameters

A final parameter cannot be reassigned inside the method.

```
void process(final int value) {
    // value = 20; // Compilation error
}
```

#### 15.4 final Methods and Classes

* A final method cannot be overridden.
* A final class cannot be extended.

### 16. static Keyword

The `static` keyword indicates that a member belongs to the class rather than an individual instance.

It can be used with:

* Fields.
* Methods.
* Initializer blocks.
* Nested classes.

#### 16.1 Static Initialization Blocks

```
class Configuration {

    static String environment;

    static {
        environment = "PRODUCTION";
        System.out.println("Initialized");
    }
}
```

Static initializer blocks execute during class initialization.

They execute in textual order and run once for each class initialization.

#### 16.2 Static Nested Classes

A static nested class is associated with the enclosing class but does not require an enclosing instance.

```
class Outer {

    static class Nested {
        void display() {
            System.out.println("Nested");
        }
    }
}
```

Create it using:

```
Outer.Nested nested = new Outer.Nested();
```

A static nested class can access the enclosing class's static members directly, but it cannot directly access enclosing instance members without an enclosing object reference.

### 17. Nested Classes

A nested class is a class declared inside another class or interface.

Java supports:

* Static nested classes.
* Inner member classes.
* Local classes.
* Anonymous classes.

#### 17.1 Inner Member Classes

An inner class is a non-static member class.

```
class Outer {

    private String message = "Hello";

    class Inner {

        void display() {
            System.out.println(message);
        }
    }
}
```

An inner class has an enclosing instance and can access its enclosing class's instance members.

Create an inner class using an enclosing object:

```
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
```

#### 17.2 Local Classes

A local class is declared inside a method, constructor or initializer block.

```
class Outer {

    void process() {

        class Local {

            void display() {
                System.out.println("Local class");
            }
        }

        Local local = new Local();
        local.display();
    }
}
```

Its scope is limited to the enclosing block.

A local class can access local variables and parameters that are final or effectively final.

#### 17.3 Anonymous Classes

An anonymous class is a class expression without a declared class name.

```
abstract class Greeting {
    abstract void sayHello();
}

class Example {

    void process() {

        Greeting greeting = new Greeting() {

            @Override
            void sayHello() {
                System.out.println("Hello");
            }
        };

        greeting.sayHello();
    }
}
```

Anonymous classes are useful for one-off implementations.

They can extend one class or implement one interface as their direct type, and they cannot declare explicit constructors.

#### 17.4 Nested Type Comparison

| Type                | Requires Enclosing Instance? | Typical Declaration     |
| ------------------- | ---------------------------- | ----------------------- |
| Static nested class | No                           | `static class Nested`   |
| Inner member class  | Yes                          | `class Inner`           |
| Local class         | Depends on how it is used    | Declared inside a block |
| Anonymous class     | Depends on how it is used    | `new Type() { ... }`    |

### 18. Enums

An enum defines a fixed set of named constants.

```
enum Status {
    NEW,
    PROCESSING,
    COMPLETED
}
```

Use an enum when a variable should have one value from a predefined set.

```
Status status = Status.PROCESSING;
```

#### 18.1 Enum Methods

Enums provide useful built-in methods.

```
Status status = Status.NEW;

System.out.println(status.name());
System.out.println(status.ordinal());
System.out.println(Status.valueOf("NEW"));
System.out.println(Status.values().length);
```

* `name()` returns the declared constant name.
* `ordinal()` returns its declaration position, starting from zero.
* `valueOf()` returns the constant with the specified name.
* `values()` returns the enum constants in declaration order.

Avoid using `ordinal()` as a persistent identifier because changing declaration order changes the ordinal values.

#### 18.2 Enum Constructors and Fields

Enums can have fields, constructors and methods.

```
enum Status {

    NEW("New"),
    PROCESSING("Processing"),
    COMPLETED("Completed");

    private final String description;

    Status(String description) {
        this.description = description;
    }

    public String getDescription() {
        return description;
    }
}
```

Enum constructors cannot be public or protected. Enum constants are the only way to create instances of an enum type.

#### 18.3 Enum Constant-Specific Class Bodies

An enum constant can provide its own implementation of an abstract enum method.

```
enum Operation {

    ADD {
        int apply(int a, int b) {
            return a + b;
        }
    },

    MULTIPLY {
        int apply(int a, int b) {
            return a * b;
        }
    };

    abstract int apply(int a, int b);
}
```

Each constant can have a different implementation.

#### 18.4 Enums and Switch

Enums work naturally with switch statements and expressions.

```
Status status = Status.PROCESSING;

String result = switch (status) {
    case NEW -> "New";
    case PROCESSING -> "In progress";
    case COMPLETED -> "Finished";
};
```

The compiler can verify exhaustiveness when all enum constants are covered.

### 19. Records

Records are a concise way to declare classes that primarily represent data.

Records became a permanent feature in Java 16.

```
record Employee(String name, int age) {
}
```

The compiler provides:

* A private final field for each record component.
* A public accessor method for each component.
* A canonical constructor.
* `equals()`.
* `hashCode()`.
* `toString()`.

Example:

```
Employee employee = new Employee("Alex", 30);

System.out.println(employee.name());
System.out.println(employee.age());
```

Record accessors use the component name, not the JavaBean `getXxx()` naming convention.

#### 19.1 Canonical Constructor

The canonical constructor has the same component parameter list as the record declaration.

```
record Employee(String name, int age) {

    Employee {
        if (age < 0) {
            throw new IllegalArgumentException("Invalid age");
        }
    }
}
```

This is a compact canonical constructor.

The compiler assigns the parameters to the record fields after the compact constructor body completes normally.

#### 19.2 Explicit Canonical Constructor

A record can also declare an explicit canonical constructor.

```
record Employee(String name, int age) {

    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

#### 19.3 Additional Constructors

A non-canonical record constructor must delegate to another constructor using `this()`.

```
record Employee(String name, int age) {

    Employee(String name) {
        this(name, 0);
    }
}
```

A record constructor cannot bypass initialization of its record components.

#### 19.4 Record Restrictions

Records:

* Are implicitly final.
* Cannot extend another class.
* Can implement interfaces.
* Cannot declare additional non-static instance fields.
* Can declare static fields and methods.
* Can declare instance methods.
* Can declare nested types.
* Cannot explicitly extend another class.

```
record Employee(String name) implements Serializable {
}
```

#### 19.5 Records Are Shallowly Immutable

Record component fields are final, but referenced objects may still be mutable.

```
record Team(List<String> members) {
}
```

The `members` reference cannot be reassigned, but the list itself may be modified.

If defensive immutability is required, make defensive copies.

```
record Team(List<String> members) {

    Team {
        members = List.copyOf(members);
    }
}
```

The generated accessor returns the immutable list stored by the record.

### 20. Sealed Classes and Interfaces

Sealed classes and interfaces restrict which types can extend or implement them.

They became a permanent feature in Java 17.

```
public sealed class Shape
        permits Circle, Rectangle {
}
```

Only the permitted types can directly extend `Shape`.

#### 20.1 Permitted Subclasses

A permitted subclass must declare one of these modifiers:

* `final`
* `sealed`
* `non-sealed`

```
final class Circle extends Shape {
}

sealed class Rectangle extends Shape
        permits Square {
}

non-sealed class Triangle extends Shape {
}

final class Square extends Rectangle {
}
```

#### 20.2 final

A final permitted subclass cannot be extended.

#### 20.3 sealed

A sealed permitted subclass can further restrict its own subclasses.

#### 20.4 non-sealed

A non-sealed permitted subclass removes the inheritance restriction for its own hierarchy.

#### 20.5 Sealed Interfaces

Interfaces can also be sealed.

```
sealed interface Payment
        permits CardPayment, CashPayment {
}

final class CardPayment implements Payment {
}

final class CashPayment implements Payment {
}
```

#### 20.6 Sealed Types and Records

Records are implicitly final, so they can directly implement a sealed interface when permitted.

```
sealed interface Result
        permits Success, Failure {
}

record Success(String value) implements Result {
}

record Failure(String reason) implements Result {
}
```

Sealed hierarchies are useful for modeling a controlled set of alternatives and can work with exhaustive pattern matching switch expressions.

### 21. Object Equality and Hashing

Every Java class inherits `equals()`, `hashCode()` and `toString()` from `Object`.

#### 21.1 equals()

The default `Object.equals()` implementation compares object identity.

```
Employee first = new Employee("Alex", 30);
Employee second = new Employee("Alex", 30);

System.out.println(first.equals(second));
```

Unless `equals()` is overridden, this normally returns `false` because the objects are distinct.

A class can override `equals()` to define logical equality.

```
class Employee {

    private final String name;
    private final int age;

    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Employee other)) {
            return false;
        }

        return age == other.age
                && java.util.Objects.equals(name, other.name);
    }

    @Override
    public int hashCode() {
        return java.util.Objects.hash(name, age);
    }
}
```

#### 21.2 equals() Contract

An implementation of `equals()` should satisfy:

* Reflexive: `x.equals(x)` is true.
* Symmetric: if `x.equals(y)` is true, then `y.equals(x)` is true.
* Transitive: if `x.equals(y)` and `y.equals(z)` are true, then `x.equals(z)` is true.
* Consistent: repeated calls return the same result while relevant state remains unchanged.
* Non-null: `x.equals(null)` returns false.

#### 21.3 hashCode()

The `hashCode()` contract requires:

* If two objects are equal according to `equals()`, they must have the same hash code.
* Unequal objects may have the same hash code.
* Repeated calls should return the same value while relevant state remains unchanged.

Always consider overriding `hashCode()` when overriding `equals()`.

This is important when objects are used as keys in hash-based collections such as `HashMap` and `HashSet`.

#### 21.4 toString()

The `toString()` method returns a string representation of an object.

```
@Override
public String toString() {
    return "Employee{name='" + name + "', age=" + age + "}";
}
```

It is commonly used for logging and debugging.

### 22. Immutability

An immutable object cannot have its observable state changed after construction.

Typical practices include:

* Declare the class final when subclassing could undermine immutability.
* Make fields private and final.
* Initialize fields through constructors.
* Do not expose mutable internal objects directly.
* Return defensive copies or immutable views where appropriate.
* Avoid setters.

Example:

```
public final class Employee {

    private final String name;
    private final List<String> roles;

    public Employee(String name, List<String> roles) {
        this.name = name;
        this.roles = List.copyOf(roles);
    }

    public String name() {
        return name;
    }

    public List<String> roles() {
        return roles;
    }
}
```

The list is defensively copied into an unmodifiable list.

Remember that `final` references alone do not guarantee deep immutability.

### 23. Class Initialization and Class Loading

Class loading, linking and initialization are distinct JVM processes.

For certification purposes, understand the initialization rules.

A class is initialized when required by the Java language and JVM rules, such as when:

* An instance of the class is created.
* A static method declared by the class is invoked.
* A static field declared by the class is assigned.
* A non-constant static field declared by the class is accessed.

Accessing a compile-time constant variable does not necessarily trigger initialization of its declaring class.

```
class Example {

    static {
        System.out.println("Initialized");
    }

    static final int VALUE = 100;
}
```

Accessing `Example.VALUE` from another class does not necessarily initialize `Example`, because it is a compile-time constant variable.

By contrast, accessing a non-constant static field can trigger initialization.

Class initialization is synchronized by the JVM. A class is initialized at most once by a given class loader.

### 24. Common Certification Traps

Pay particular attention to these rules:

1. A reference variable holds a reference, not the object itself.
2. Multiple references can point to the same object.
3. Instance fields belong to objects; static fields belong to classes.
4. Static methods cannot directly access instance members.
5. A top-level class can be public or package-private, not private or protected.
6. Protected access across packages has additional restrictions.
7. The compiler generates a default constructor only when no constructor is declared.
8. Constructors are not inherited or overridden.
9. `this()` invokes another constructor in the same class.
10. `super()` invokes a superclass constructor.
11. Constructor chaining must satisfy the constructor invocation rules.
12. Java 25 permits restricted constructor prologue statements before explicit constructor invocation.
13. Superclass initialization completes before subclass instance initialization.
14. Field and initializer-block execution follows textual order within a class.
15. Java supports single class inheritance but multiple interface implementation.
16. Overloading is resolved at compile time.
17. Return type alone cannot distinguish overloaded methods.
18. Overriding requires compatible signatures and access rules.
19. An overriding method can use a covariant return type.
20. An overriding method cannot declare broader checked exceptions.
21. Private methods are not overridden.
22. Static methods are hidden, not overridden.
23. Final methods cannot be overridden.
24. Final classes cannot be extended.
25. Overridden instance methods use runtime dispatch.
26. Field access is resolved using the reference type.
27. A downcast can cause `ClassCastException`.
28. An abstract class cannot be instantiated directly.
29. An interface can contain default, static and private methods.
30. Interface fields are implicitly public, static and final.
31. Conflicting interface default methods may require an explicit override.
32. A static nested class does not require an enclosing instance.
33. An inner member class requires an enclosing instance.
34. Local classes can access final or effectively final local variables and parameters.
35. Enum constructors cannot be public or protected.
36. Record accessors use component names.
37. Records are implicitly final and cannot extend another class.
38. Records are only shallowly immutable by default.
39. A non-canonical record constructor must delegate to another constructor.
40. Sealed types restrict direct subclasses or implementors.
41. A permitted direct subclass of a sealed class must be `final`, `sealed` or `non-sealed`.
42. Equal objects must have equal hash codes.
43. Accessing a compile-time constant does not necessarily initialize its declaring class.

### 25. Practical Development Considerations

#### Class design

* Use encapsulation to protect internal state.
* Keep responsibilities focused.
* Prefer composition when inheritance does not represent a genuine subtype relationship.
* Avoid unnecessarily deep inheritance hierarchies.

#### Inheritance and polymorphism

* Use interfaces to define capabilities and contracts.
* Use abstract classes when related types share state and implementation.
* Use `@Override` to make overriding intent explicit.
* Avoid field hiding and static method hiding when they make code confusing.

#### Records and immutable objects

* Use records for data-centric types.
* Use defensive copies when record components refer to mutable objects.
* Use immutable value objects where stable equality and safe sharing are important.

#### Object contracts

* Override `equals()` and `hashCode()` together.
* Avoid mutable fields in objects used as hash-based collection keys.
* Implement useful `toString()` methods for diagnostics without exposing sensitive information.

### 26. Official References

* [Java SE 25 Documentation](https://docs.oracle.com/en/java/javase/25/)
* [Java Language Specification, Java SE 25](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)
* [JLS Chapter 8: Classes](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
* [JLS Chapter 9: Interfaces](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)
* [JLS Chapter 10: Arrays](https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html)
* [JLS Chapter 15: Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
* [Object API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)
* [Class API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html)

***

### 27. Study Checklist

* Understand classes, objects and references.
* Understand instance fields, static fields and methods.
* Understand encapsulation and access modifiers.
* Understand constructors, default constructors and overloading.
* Understand `this()`, `super()` and constructor chaining.
* Understand Java 25 flexible constructor bodies.
* Understand instance and static initialization order.
* Understand inheritance and the `Object` class.
* Understand method overloading and overload resolution.
* Understand method overriding and covariant returns.
* Understand checked exception restrictions in overriding.
* Understand polymorphism, field hiding and static method hiding.
* Understand upcasting, downcasting and `instanceof`.
* Understand abstract classes and interfaces.
* Understand interface default, static and private methods.
* Understand default method conflicts.
* Understand `final`, `static` and their restrictions.
* Understand nested, inner, local and anonymous classes.
* Understand enum constants, constructors and methods.
* Understand records and canonical constructors.
* Understand sealed classes and interfaces.
* Understand `equals()`, `hashCode()` and `toString()`.
* Understand immutability and defensive copying.
* Understand class initialization and compile-time constants.

**Completion goal:** Be able to analyze Java class hierarchies, constructors and initialization sequences; determine method resolution at compile time and runtime; identify invalid inheritance or access patterns; and explain the behavior of records, enums, interfaces and sealed types.
