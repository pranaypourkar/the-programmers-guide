# Processing Data Using Streams and Lambda Expressions

### 1. Overview

Java provides functional programming capabilities through lambda expressions, functional interfaces, method references, and the Stream API.

These features allow developers to express data-processing operations declaratively rather than writing explicit iteration logic.

This domain covers:

* Functional interfaces and the `java.util.function` package
* Lambda expressions and method references
* Stream creation and pipeline execution
* Intermediate and terminal operations
* Primitive streams
* Reduction and collection operations
* The `Optional` API
* Parallel stream processing
* Stream execution behavior and common pitfalls

***

### 2. Functional Programming Fundamentals

Java supports functional programming through functional interfaces and lambda expressions.

A functional programming approach generally emphasizes:

* Passing behavior as arguments.
* Treating functions as values through functional interfaces.
* Transforming data through operations.
* Reducing unnecessary mutable state and side effects.

#### 2.1 Functional Interfaces

A functional interface is an interface containing exactly one abstract method.

It may also contain:

* Default methods.
* Static methods.
* Private methods.
* Methods corresponding to public methods of `Object`, such as `equals()`.

The `@FunctionalInterface` annotation is optional but instructs the compiler to validate the interface's functional-interface contract.

```
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}
```

Valid functional interface:

```
@FunctionalInterface
interface Processor {
    void process();

    default void log() {
        System.out.println("Logging");
    }

    static void info() {
        System.out.println("Information");
    }
}
```

Invalid functional interface:

```
@FunctionalInterface
interface InvalidProcessor {
    void process();
    void execute();
}
```

The last example does not compile because it declares two unrelated abstract methods.

#### 2.2 Common Functional Interfaces

The `java.util.function` package provides commonly used functional interfaces.

| Interface           | Abstract method          | Purpose                               |
| ------------------- | ------------------------ | ------------------------------------- |
| `Predicate<T>`      | `boolean test(T t)`      | Tests a condition                     |
| `Function<T,R>`     | `R apply(T t)`           | Transforms a value                    |
| `Consumer<T>`       | `void accept(T t)`       | Consumes a value                      |
| `Supplier<T>`       | `T get()`                | Supplies a value                      |
| `UnaryOperator<T>`  | `T apply(T t)`           | Transforms a value into the same type |
| `BinaryOperator<T>` | `T apply(T a, T b)`      | Combines two values of the same type  |
| `BiPredicate<T,U>`  | `boolean test(T t, U u)` | Tests two inputs                      |
| `BiFunction<T,U,R>` | `R apply(T t, U u)`      | Transforms two inputs                 |
| `BiConsumer<T,U>`   | `void accept(T t, U u)`  | Consumes two inputs                   |

Examples:

```
Predicate<String> isLong = s -> s.length() > 5;

Function<String, Integer> length = s -> s.length();

Consumer<String> printer = s -> System.out.println(s);

Supplier<String> supplier = () -> "Java";

UnaryOperator<Integer> square = n -> n * n;

BinaryOperator<Integer> sum = (a, b) -> a + b;
```

Usage:

```
System.out.println(isLong.test("Programming")); // true
System.out.println(length.apply("Java"));       // 4

printer.accept("Hello");

System.out.println(supplier.get());             // Java
System.out.println(square.apply(5));             // 25
System.out.println(sum.apply(10, 20));           // 30
```

#### 2.3 Primitive Functional Interfaces

Java provides primitive-specialized functional interfaces to avoid unnecessary boxing and unboxing.

Important examples:

| Interface           | Purpose                             |
| ------------------- | ----------------------------------- |
| `IntPredicate`      | Tests an `int`                      |
| `LongPredicate`     | Tests a `long`                      |
| `DoublePredicate`   | Tests a `double`                    |
| `IntFunction<R>`    | Accepts an `int`, returns an object |
| `ToIntFunction<T>`  | Accepts an object, returns an `int` |
| `IntUnaryOperator`  | Transforms an `int` into an `int`   |
| `IntBinaryOperator` | Combines two `int` values           |
| `IntConsumer`       | Consumes an `int`                   |
| `IntSupplier`       | Supplies an `int`                   |

Example:

```
IntPredicate positive = n -> n > 0;

ToIntFunction<String> stringLength = String::length;

IntUnaryOperator doubled = n -> n * 2;

System.out.println(positive.test(10));       // true
System.out.println(stringLength.applyAsInt("Java")); // 4
System.out.println(doubled.applyAsInt(5));   // 10
```

Primitive specializations are especially useful when processing large numeric datasets.

***

### 3. Lambda Expressions

A lambda expression provides an implementation of a functional interface's abstract method.

General syntax:

```
(parameters) -> expression
```

Or:

```
(parameters) -> {
    statements;
}
```

#### 3.1 Lambda Syntax Variations

No parameters:

```
() -> System.out.println("Hello");
```

One parameter:

```
name -> System.out.println(name);
```

One parameter with parentheses:

```
(name) -> System.out.println(name);
```

Multiple parameters:

```
(a, b) -> a + b;
```

Explicit parameter types:

```
(int a, int b) -> a + b;
```

Block body:

```
(a, b) -> {
    int result = a + b;
    return result;
}
```

#### 3.2 Expression Body vs Block Body

An expression body can return its expression's result without an explicit `return`.

```
Function<String, Integer> length = s -> s.length();
```

A block body that returns a value must use `return`.

```
Function<String, Integer> length = s -> {
    return s.length();
};
```

The following does not compile:

```
Function<String, Integer> length = s -> {
    s.length();
};
```

A block body for a value-returning functional method must return a compatible value on every applicable execution path.

For a void-compatible functional method, a statement expression can be used without a return value:

```
Consumer<String> printer = s -> System.out.println(s);
```

#### 3.3 Target Typing

A lambda expression does not have a standalone functional-interface type. Its type is determined by the target context.

```
Predicate<String> predicate = s -> s.isEmpty();
```

The target type is `Predicate<String>`.

A lambda can also be passed directly to a method expecting a functional interface:

```
static void process(Predicate<String> predicate) {
    System.out.println(predicate.test("Java"));
}

process(s -> s.startsWith("J"));
```

However, this is invalid because the compiler cannot determine the target functional-interface type:

```
var predicate = s -> s.isEmpty(); // Does not compile
```

`var` does not provide a target type for an implicitly typed lambda expression.

#### 3.4 Variable Capture and Effectively Final Variables

A lambda can access local variables from its enclosing scope if those variables are final or effectively final.

Effectively final means the variable is assigned once and is not reassigned.

```
int limit = 10;

Predicate<Integer> predicate = n -> n > limit;
```

This is valid.

The following does not compile:

```
int limit = 10;

Predicate<Integer> predicate = n -> n > limit;

limit = 20;
```

The captured local variable is no longer effectively final.

A lambda can still modify the state of an object referenced by a captured variable, provided the reference itself is not reassigned.

```
List<String> names = new ArrayList<>();

Consumer<String> addName = name -> names.add(name);

addName.accept("Java");

System.out.println(names); // [Java]
```

The reference `names` remains effectively final, even though the referenced list changes.

#### 3.5 The Meaning of `this` in Lambdas

Inside a lambda expression, `this` refers to the enclosing instance.

A lambda does not introduce a new `this` scope.

```
class Example {
    private String name = "Outer";

    void execute() {
        Runnable task = () ->
            System.out.println(this.name);

        task.run();
    }
}
```

Output:

```
Outer
```

This differs from an anonymous inner class, where `this` refers to the anonymous class instance.

#### 3.6 Checked Exceptions in Lambdas

A lambda's checked exceptions must be compatible with the throws clause of the functional interface's abstract method.

For example, `Runnable.run()` does not declare checked exceptions.

```
Runnable task = () -> {
    // A checked IOException cannot be thrown directly here.
};
```

A custom functional interface can declare a checked exception:

```
@FunctionalInterface
interface FileProcessor {
    void process() throws IOException;
}

FileProcessor processor = () -> {
    throw new IOException("File error");
};
```

The exception rules are determined by the target functional interface, not by the lambda syntax itself.

***

### 4. Method References

Method references provide a shorter syntax for certain lambda expressions.

They use the `::` operator.

There are four common forms.

#### 4.1 Static Method Reference

Syntax:

```
ClassName::staticMethod
```

Example:

```
Function<String, Integer> parser = Integer::parseInt;

System.out.println(parser.apply("100")); // 100
```

Equivalent lambda:

```
Function<String, Integer> parser = s -> Integer.parseInt(s);
```

#### 4.2 Bound Instance Method Reference

A bound method reference uses an existing object.

Syntax:

```
object::instanceMethod
```

Example:

```
String text = "Java";

Supplier<String> supplier = text::toUpperCase;

System.out.println(supplier.get()); // JAVA
```

The receiver object is already known.

#### 4.3 Unbound Instance Method Reference

An unbound method reference uses a class name, and the first functional-interface argument becomes the receiver.

Syntax:

```
ClassName::instanceMethod
```

Example:

```
Function<String, String> upper = String::toUpperCase;

System.out.println(upper.apply("java")); // JAVA
```

Equivalent lambda:

```
Function<String, String> upper = s -> s.toUpperCase();
```

#### 4.4 Constructor Reference

Syntax:

```
ClassName::new
```

Example:

```
Supplier<ArrayList<String>> supplier = ArrayList::new;

ArrayList<String> list = supplier.get();
```

A constructor reference can also accept arguments:

```
Function<String, StringBuilder> builder = StringBuilder::new;

StringBuilder result = builder.apply("Java");
```

#### 4.5 Array Constructor Reference

Array constructor references use the array type.

```
IntFunction<String[]> arrayCreator = String[]::new;

String[] names = arrayCreator.apply(3);
```

The resulting array contains three null elements.

#### 4.6 Method Reference Compatibility

A method reference must be compatible with the target functional interface.

The compiler determines which overloaded method or constructor applies based on the target type and method-reference context.

Do not assume that every method reference is interchangeable with every lambda that appears similar. Parameter types, return types, overload resolution and checked exceptions still apply.

***

### 5. Stream API Fundamentals

The Stream API is used to process sequences of data.

A stream is not a data structure. It does not store elements independently. Instead, it represents a sequence of elements and a pipeline of operations.

A stream pipeline typically contains:

1. A source.
2. Zero or more intermediate operations.
3. A terminal operation.

Example:

```
List<String> names = List.of(
    "Alice", "Bob", "Andrew", "Charlie"
);

List<String> result = names.stream()
    .filter(name -> name.startsWith("A"))
    .map(String::toUpperCase)
    .toList();

System.out.println(result);
```

Output:

```
[ALICE, ANDREW]
```

#### 5.1 Creating Streams

From a collection:

```
Stream<String> stream = List.of("A", "B", "C").stream();
```

From values:

```
Stream<String> stream = Stream.of("A", "B", "C");
```

Empty stream:

```
Stream<String> stream = Stream.empty();
```

From an array:

```
String[] names = {"A", "B", "C"};

Stream<String> stream = Arrays.stream(names);
```

From a range:

```
IntStream stream = IntStream.range(1, 5);
```

Output when consumed:

```
1, 2, 3, 4
```

Using `rangeClosed`:

```
IntStream stream = IntStream.rangeClosed(1, 5);
```

Output:

```
1, 2, 3, 4, 5
```

From a generated sequence:

```
Stream<Double> randomValues =
    Stream.generate(Math::random);
```

From an iterated sequence:

```
Stream<Integer> numbers =
    Stream.iterate(1, n -> n + 1);
```

A bounded iterate operation can stop at a condition:

```
Stream<Integer> numbers =
    Stream.iterate(1, n -> n <= 5, n -> n + 1);
```

#### 5.2 Object Arrays vs Primitive Arrays

Be careful when using `Stream.of()` with arrays.

For an object array, the varargs behavior produces a stream of its elements:

```
String[] names = {"A", "B"};

Stream<String> stream = Stream.of(names);
```

For a primitive array, the result is different:

```
int[] numbers = {1, 2, 3};

Stream<int[]> stream = Stream.of(numbers);
```

This creates a stream containing one `int[]` element.

Use:

```
IntStream stream = Arrays.stream(numbers);
```

or:

```
IntStream stream = IntStream.of(numbers);
```

to process the individual primitive values.

***

### 6. Intermediate Operations

Intermediate operations transform a stream into another stream.

They are generally lazy: they do not process elements until a terminal operation is invoked.

#### 6.1 `filter()`

Filters elements based on a predicate.

```
List<Integer> result = Stream.of(1, 2, 3, 4, 5)
    .filter(n -> n % 2 == 0)
    .toList();

System.out.println(result); // [2, 4]
```

#### 6.2 `map()`

Transforms each element into another value.

```
List<Integer> result = Stream.of("Java", "Spring")
    .map(String::length)
    .toList();

System.out.println(result); // [4, 6]
```

#### 6.3 `flatMap()`

Transforms each element into a stream and flattens the resulting streams into one stream.

```
List<List<String>> data = List.of(
    List.of("A", "B"),
    List.of("C", "D")
);

List<String> result = data.stream()
    .flatMap(List::stream)
    .toList();

System.out.println(result); // [A, B, C, D]
```

Difference:

* `map()` produces one mapped result for each input element.
* `flatMap()` can produce zero, one or multiple output elements for each input element.

#### 6.4 `mapMulti()`

`mapMulti()` allows an operation to emit zero or more elements through a consumer, without explicitly creating a separate stream for each input.

```
List<Integer> result = Stream.of(1, 2, 3)
    .<Integer>mapMulti((number, consumer) -> {
        consumer.accept(number);
        consumer.accept(number * 10);
    })
    .toList();

System.out.println(result); // [1, 10, 2, 20, 3, 30]
```

This operation is useful for certain one-to-many transformations.

#### 6.5 `distinct()`

Removes duplicate elements according to equality.

```
List<Integer> result = Stream.of(1, 2, 2, 3, 3)
    .distinct()
    .toList();

System.out.println(result); // [1, 2, 3]
```

For ordered streams, the first occurrence is retained.

#### 6.6 `sorted()`

Sorts stream elements.

Natural ordering:

```
List<Integer> result = Stream.of(5, 1, 3, 2)
    .sorted()
    .toList();

System.out.println(result); // [1, 2, 3, 5]
```

Custom ordering:

```
List<String> result = Stream.of("Java", "C", "Spring")
    .sorted(Comparator.comparingInt(String::length))
    .toList();
```

#### 6.7 `limit()` and `skip()`

`limit()` retains at most the specified number of elements.

```
List<Integer> result = Stream.of(1, 2, 3, 4, 5)
    .limit(3)
    .toList();

System.out.println(result); // [1, 2, 3]
```

`skip()` discards the first specified number of elements.

```
List<Integer> result = Stream.of(1, 2, 3, 4, 5)
    .skip(2)
    .toList();

System.out.println(result); // [3, 4, 5]
```

#### 6.8 `takeWhile()` and `dropWhile()`

These operations are especially important for ordered streams.

`takeWhile()` retains elements while the predicate remains true.

```
List<Integer> result = Stream.of(2, 4, 6, 7, 8, 10)
    .takeWhile(n -> n % 2 == 0)
    .toList();

System.out.println(result); // [2, 4, 6]
```

It stops at the first element that fails the condition.

`dropWhile()` discards elements while the predicate remains true, then retains the remaining elements.

```
List<Integer> result = Stream.of(2, 4, 6, 7, 8, 10)
    .dropWhile(n -> n % 2 == 0)
    .toList();

System.out.println(result); // [7, 8, 10]
```

For unordered streams, the behavior is not based on a guaranteed encounter-order prefix.

#### 6.9 `peek()`

`peek()` allows an action to observe elements as they pass through a pipeline.

```
List<Integer> result = Stream.of(1, 2, 3)
    .peek(n -> System.out.println("Before: " + n))
    .map(n -> n * 2)
    .peek(n -> System.out.println("After: " + n))
    .toList();
```

`peek()` is primarily intended for debugging.

Do not depend on it for essential business side effects. Lazy evaluation and short-circuiting can mean that not every element reaches the operation.

***

### 7. Terminal Operations

A terminal operation triggers stream pipeline execution and produces a result or side effect.

After a terminal operation, the stream is consumed and cannot be reused.

#### 7.1 `forEach()`

Performs an action for each element.

```
Stream.of("A", "B", "C")
    .forEach(System.out::println);
```

For parallel streams, the action execution order is not guaranteed.

#### 7.2 `forEachOrdered()`

Processes elements in encounter order when an encounter order exists.

```
Stream.of("A", "B", "C")
    .parallel()
    .forEachOrdered(System.out::println);
```

The output respects encounter order.

#### 7.3 `count()`

Returns the number of elements.

```
long count = Stream.of("A", "B", "C").count();

System.out.println(count); // 3
```

#### 7.4 `min()` and `max()`

Return an `Optional` containing the minimum or maximum element.

```
Optional<Integer> max = Stream.of(5, 2, 9, 1)
    .max(Integer::compareTo);

System.out.println(max.orElse(-1)); // 9
```

#### 7.5 Matching Operations

| Operation     | Meaning                      |
| ------------- | ---------------------------- |
| `anyMatch()`  | At least one element matches |
| `allMatch()`  | Every element matches        |
| `noneMatch()` | No element matches           |

These operations short-circuit when the result can be determined.

Example:

```
boolean result = Stream.of(2, 4, 6)
    .anyMatch(n -> n % 2 != 0);

System.out.println(result); // false
```

An important edge case: matching operations on an empty stream follow logical vacuous truth.

```
System.out.println(Stream.<Integer>empty().anyMatch(n -> n > 0));  // false
System.out.println(Stream.<Integer>empty().allMatch(n -> n > 0));  // true
System.out.println(Stream.<Integer>empty().noneMatch(n -> n > 0)); // true
```

#### 7.6 `findFirst()` and `findAny()`

Both return an `Optional`.

```
Optional<Integer> first = Stream.of(10, 20, 30)
    .findFirst();
```

* `findFirst()` returns the first element in encounter order, if one exists.
* `findAny()` may return any element and is particularly useful when processing in parallel.

Neither operation returns `null` as the result. If the selected element is null, the stream operation throws `NullPointerException`.

***

### 8. Reduction Operations

Reduction combines stream elements into a single result.

#### 8.1 `reduce()` Without Identity

```
Optional<Integer> result = Stream.of(1, 2, 3, 4)
    .reduce(Integer::sum);

System.out.println(result.orElse(0)); // 10
```

Without an identity, the result is an `Optional`, because the stream might be empty.

#### 8.2 `reduce()` With Identity

```
int result = Stream.of(1, 2, 3, 4)
    .reduce(0, Integer::sum);

System.out.println(result); // 10
```

The identity is returned for an empty stream.

#### 8.3 `reduce()` With Identity, Accumulator and Combiner

```
int result = Stream.of("A", "BB", "CCC")
    .reduce(
        0,
        (total, text) -> total + text.length(),
        Integer::sum
    );

System.out.println(result); // 6
```

The three parameters are:

* Identity: initial value.
* Accumulator: combines the current result with an element.
* Combiner: combines partial results, especially in parallel execution.

#### 8.4 Reduction Requirements

For reliable reduction, especially in parallel streams:

* The identity must be an appropriate neutral value.
* The accumulator and combiner must be compatible.
* The reduction operation should be associative.
* The operation should not depend on uncontrolled mutable state.

For example, addition is associative:

\[\
(a+b)+c = a+(b+c)\
]

Subtraction is not:

\[\
(a-b)-c \neq a-(b-c)\
]

Using non-associative operations can produce unexpected results in parallel reductions.

***

### 9. Collecting Stream Results

The `collect()` terminal operation gathers stream elements into a result container or performs a mutable reduction.

#### 9.1 `Collectors.toList()`

```
List<String> result = Stream.of("A", "B", "C")
    .collect(Collectors.toList());
```

Do not rely on the returned list being mutable or immutable. The API does not guarantee a particular mutability, implementation type or thread-safety characteristic.

#### 9.2 `Stream.toList()`

```
List<String> result = Stream.of("A", "B", "C")
    .toList();
```

`Stream.toList()` returns an unmodifiable list.

```
result.add("D"); // UnsupportedOperationException
```

Important distinction:

| API                               | Mutability guarantee    |
| --------------------------------- | ----------------------- |
| `Stream.toList()`                 | Unmodifiable            |
| `Collectors.toList()`             | No mutability guarantee |
| `Collectors.toUnmodifiableList()` | Unmodifiable            |

#### 9.3 `Collectors.toSet()`

```
Set<Integer> result = Stream.of(1, 2, 2, 3)
    .collect(Collectors.toSet());

System.out.println(result); // Contains 1, 2, 3
```

Do not assume a particular set implementation or iteration order.

#### 9.4 `Collectors.toMap()`

```
Map<String, Integer> result = Stream.of("Java", "Spring")
    .collect(Collectors.toMap(
        Function.identity(),
        String::length
    ));
```

The first function produces the map key. The second produces the value.

If two elements produce the same key, the collector throws `IllegalStateException` unless a merge function is supplied.

Example with a merge function:

```
Map<Integer, String> result = Stream.of("Java", "Go", "SQL")
    .collect(Collectors.toMap(
        String::length,
        Function.identity(),
        (existing, replacement) -> existing + "," + replacement
    ));

System.out.println(result);
```

The merge function determines how duplicate keys are handled.

#### 9.5 Grouping with `groupingBy()`

Groups elements based on a classifier function.

```
Map<Integer, List<String>> result =
    Stream.of("Java", "Go", "Spring")
        .collect(Collectors.groupingBy(String::length));
```

Conceptually:

```
2 -> [Go]
4 -> [Java]
6 -> [Spring]
```

#### 9.6 Grouping with Downstream Collectors

You can apply another collector to each group.

Count elements per group:

```
Map<Integer, Long> result =
    Stream.of("Java", "Go", "Spring")
        .collect(Collectors.groupingBy(
            String::length,
            Collectors.counting()
        ));
```

Collect only mapped values:

```
Map<Integer, List<String>> result =
    Stream.of("Java", "Go", "Spring")
        .collect(Collectors.groupingBy(
            String::length,
            Collectors.mapping(
                String::toUpperCase,
                Collectors.toList()
            )
        ));
```

#### 9.7 Partitioning with `partitioningBy()`

Partitions elements into two groups based on a predicate.

```
Map<Boolean, List<Integer>> result =
    Stream.of(1, 2, 3, 4, 5, 6)
        .collect(Collectors.partitioningBy(
            n -> n % 2 == 0
        ));
```

The map contains two Boolean keys: `true` and `false`. Either partition can have an empty list.

#### 9.8 Other Important Collectors

| Collector             | Purpose                                                     |
| --------------------- | ----------------------------------------------------------- |
| `joining()`           | Joins strings                                               |
| `counting()`          | Counts elements                                             |
| `summingInt()`        | Sums integer values                                         |
| `averagingInt()`      | Calculates average                                          |
| `summarizingInt()`    | Produces count, sum, min, max and average statistics        |
| `mapping()`           | Maps elements before downstream collection                  |
| `filtering()`         | Filters elements before downstream collection               |
| `flatMapping()`       | Flattens mapped streams before downstream collection        |
| `collectingAndThen()` | Applies a finishing transformation                          |
| `reducing()`          | Performs a reduction                                        |
| `teeing()`            | Sends elements to two collectors and combines their results |

Examples:

Joining:

```
String result = Stream.of("Java", "Spring", "SQL")
    .collect(Collectors.joining(", "));

System.out.println(result); // Java, Spring, SQL
```

Summing:

```
int sum = Stream.of(1, 2, 3, 4)
    .collect(Collectors.summingInt(Integer::intValue));

System.out.println(sum); // 10
```

Statistics:

```
IntSummaryStatistics stats =
    Stream.of(10, 20, 30)
        .collect(Collectors.summarizingInt(Integer::intValue));

System.out.println(stats.getCount());   // 3
System.out.println(stats.getSum());     // 60
System.out.println(stats.getMin());     // 10
System.out.println(stats.getMax());     // 30
System.out.println(stats.getAverage()); // 20.0
```

Collecting and then transforming:

```
List<String> result = Stream.of("a", "b", "c")
    .collect(Collectors.collectingAndThen(
        Collectors.toList(),
        Collections::unmodifiableList
    ));
```

Teeing:

```
String result = Stream.of(1, 2, 3, 4)
    .collect(Collectors.teeing(
        Collectors.summingInt(Integer::intValue),
        Collectors.counting(),
        (sum, count) -> sum + " / " + count
    ));

System.out.println(result); // 10 / 4
```

`teeing()` runs two downstream collectors over the same input and combines their results.

***

### 10. Primitive Streams

Java provides specialized streams for primitive values:

* `IntStream`
* `LongStream`
* `DoubleStream`

These avoid much of the boxing overhead associated with object streams.

#### 10.1 Creating Primitive Streams

```
IntStream numbers = IntStream.of(1, 2, 3, 4);

IntStream range = IntStream.range(1, 5);

IntStream closedRange = IntStream.rangeClosed(1, 5);
```

#### 10.2 Primitive Stream Operations

```
int sum = IntStream.of(1, 2, 3, 4)
    .sum();

System.out.println(sum); // 10
```

Other common operations include:

* `average()`
* `min()`
* `max()`
* `count()`
* `summaryStatistics()`

Some operations return `OptionalInt`, `OptionalLong` or `OptionalDouble`.

```
OptionalDouble average = IntStream.of(10, 20, 30)
    .average();

System.out.println(average.getAsDouble()); // 20.0
```

#### 10.3 Converting Between Object and Primitive Streams

Object stream to primitive stream:

```
IntStream lengths = Stream.of("Java", "Spring")
    .mapToInt(String::length);
```

Primitive stream to object stream:

```
Stream<Integer> numbers = IntStream.rangeClosed(1, 5)
    .boxed();
```

Primitive conversion methods include:

* `mapToInt()`
* `mapToLong()`
* `mapToDouble()`
* `asLongStream()`
* `asDoubleStream()`
* `boxed()`

***

### 11. Optional API

`Optional<T>` represents a value that may or may not be present.

It is commonly returned by stream operations such as:

* `findFirst()`
* `findAny()`
* `min()`
* `max()`
* `reduce()` without an identity

#### 11.1 Creating Optional Values

```
Optional<String> value = Optional.of("Java");
```

`Optional.of()` throws `NullPointerException` if passed null.

```
Optional<String> value = Optional.ofNullable(null);
```

This creates an empty optional.

```
Optional<String> value = Optional.empty();
```

#### 11.2 Checking and Retrieving Values

```
Optional<String> value = Optional.of("Java");

if (value.isPresent()) {
    System.out.println(value.get());
}
```

`get()` throws `NoSuchElementException` if the optional is empty.

Prefer methods that provide explicit fallback behavior when appropriate.

#### 11.3 `orElse()` vs `orElseGet()`

`orElse()` evaluates its argument before the method is called.

```
String result = Optional.of("Java")
    .orElse(expensiveDefault());
```

The fallback expression is evaluated even though the optional contains a value.

`orElseGet()` accepts a supplier that is invoked only when the optional is empty.

```
String result = Optional.of("Java")
    .orElseGet(() -> expensiveDefault());
```

Important distinction:

| Method                  | Fallback behavior                                     |
| ----------------------- | ----------------------------------------------------- |
| `orElse(value)`         | Argument is evaluated eagerly                         |
| `orElseGet(supplier)`   | Supplier is invoked only when empty                   |
| `orElseThrow()`         | Throws `NoSuchElementException` if empty              |
| `orElseThrow(supplier)` | Throws an exception supplied by the supplier if empty |

#### 11.4 Transforming Optional Values

`map()` transforms a present value.

```
Optional<Integer> length = Optional.of("Java")
    .map(String::length);

System.out.println(length.get()); // 4
```

`flatMap()` transforms a present value into another optional without nesting.

```
Optional<String> result = Optional.of("Java")
    .flatMap(value -> Optional.of(value.toUpperCase()));
```

`filter()` retains the value only if the predicate matches.

```
Optional<String> result = Optional.of("Java")
    .filter(value -> value.length() > 3);
```

#### 11.5 Optional Actions

```
Optional<String> value = Optional.of("Java");

value.ifPresent(System.out::println);
```

`ifPresentOrElse()` provides an action for both present and empty cases.

```
Optional<String> value = Optional.empty();

value.ifPresentOrElse(
    System.out::println,
    () -> System.out.println("No value")
);
```

#### 11.6 Optional Best Practices

* Avoid calling `get()` without checking presence.
* Prefer `orElseGet()` when the fallback is expensive or has side effects.
* Use `map()` for transformations and `flatMap()` when the mapper already returns an `Optional`.
* Do not normally use `Optional` as a replacement for every nullable field or method parameter.
* Avoid using `Optional` as a collection or serialization substitute without understanding the API contract.

***

### 12. Stream Laziness and Execution

One of the most important Stream API concepts is lazy evaluation.

Intermediate operations do not execute immediately.

```
Stream<String> stream = Stream.of("Java", "Spring", "SQL")
    .filter(value -> {
        System.out.println("Filtering: " + value);
        return value.length() > 3;
    });

System.out.println("Pipeline created");
```

Output:

```
Pipeline created
```

No filtering has happened yet.

Execution begins when a terminal operation is invoked:

```
stream.count();
```

#### 12.1 Stream Operations Are Often Fused

A stream pipeline can process elements through multiple operations without necessarily creating a separate collection for each intermediate step.

For example:

```
long count = Stream.of(1, 2, 3, 4, 5)
    .filter(n -> n % 2 == 0)
    .map(n -> n * 10)
    .count();
```

The pipeline can process elements through the filter and map stages as part of terminal execution.

#### 12.2 Short-Circuiting Operations

Some operations do not need to process every element.

Examples:

* `findFirst()`
* `findAny()`
* `anyMatch()`
* `allMatch()`
* `noneMatch()`
* `limit()`

Example:

```
boolean result = Stream.of(1, 2, 3, 4, 5)
    .anyMatch(n -> n == 2);
```

Once a matching element is found, further processing may stop.

#### 12.3 Stream Reuse Is Not Allowed

A stream should be operated on only once.

```
Stream<String> stream = Stream.of("A", "B", "C");

stream.count();

stream.forEach(System.out::println); // Illegal reuse
```

The second terminal operation throws `IllegalStateException`.

Create a new stream from the source when another pipeline is needed.

#### 12.4 Avoid Stateful Side Effects

Avoid modifying shared mutable state from stream operations.

Problematic example:

```
List<Integer> results = new ArrayList<>();

Stream.of(1, 2, 3, 4)
    .parallel()
    .forEach(results::add);
```

This is unsafe because `ArrayList` is not designed for concurrent modifications.

Prefer a collector:

```
List<Integer> results = Stream.of(1, 2, 3, 4)
    .parallel()
    .toList();
```

Stream behavioral parameters should generally be stateless and non-interfering.

***

### 13. Parallel Streams

Parallel streams allow stream processing to be divided across multiple threads.

They can be created using:

```
list.parallelStream();
```

Or:

```
list.stream().parallel();
```

A parallel stream may use multiple worker threads, commonly through the shared ForkJoinPool infrastructure.

#### 13.1 Sequential vs Parallel

Sequential:

```
int sum = IntStream.rangeClosed(1, 100)
    .sum();
```

Parallel:

```
int sum = IntStream.rangeClosed(1, 100)
    .parallel()
    .sum();
```

Both produce:

```
5050
```

#### 13.2 Ordering

Parallel execution does not automatically preserve the order in which actions execute.

```
List<Integer> numbers = List.of(1, 2, 3, 4);

numbers.parallelStream()
    .forEach(System.out::println);
```

The print order is not guaranteed.

Use:

```
numbers.parallelStream()
    .forEachOrdered(System.out::println);
```

when encounter order must be respected.

#### 13.3 Parallel Stream Considerations

Parallel streams are not automatically faster.

They may be useful when:

* The dataset is large.
* Processing is CPU-intensive.
* Operations can execute independently.
* Splitting and combining the data is efficient.
* Shared mutable state is avoided.

They may perform poorly when:

* The dataset is small.
* Operations are inexpensive.
* The workload is I/O-bound.
* Synchronization is required.
* Ordering constraints are expensive.
* The source splits poorly.

#### 13.4 Parallel Reduction

Reduction operations must be designed for parallel execution.

For example:

```
int result = IntStream.rangeClosed(1, 100)
    .parallel()
    .reduce(0, Integer::sum);
```

This is safe because addition is associative and zero is an appropriate identity.

Do not use shared mutable state as a substitute for proper reduction or collection.

***

### 14. Stream Gatherers (Java 24)

Stream Gatherers were finalized in Java 24 through JEP 485.

Gatherers extend stream processing by supporting more flexible intermediate operations, including operations that maintain state across elements.

They complement existing operations such as `map`, `filter` and `flatMap`.

Examples of use cases include:

* Windowing or batching.
* Custom stateful transformations.
* Processing sequences with more complex intermediate behavior.

This is a newer API worth recognizing, but the core certification preparation should prioritize standard Stream API operations and their execution semantics.

Refer to the existing Java 25 feature guide for a dedicated explanation of Stream Gatherers rather than duplicating its full coverage here.

***

### 15. Common Certification Traps

1. **Functional interfaces:** A functional interface can have multiple default and static methods, but only one abstract method.
2. **Lambda target typing:** A lambda cannot be assigned to `var` without a target functional-interface type.
3. **Effectively final variables:** Captured local variables cannot be reassigned after capture.
4. **Lambda `this`:** It refers to the enclosing instance, unlike `this` in an anonymous inner class.
5. **Block lambda:** A value-returning block lambda must explicitly return a compatible value.
6. **Method references:** The target functional-interface type determines parameter and return compatibility.
7. **Stream laziness:** Intermediate operations do not execute until a terminal operation triggers the pipeline.
8. **Stream reuse:** A stream cannot be reused after a terminal operation.
9. **`map()` vs `flatMap()`:** `map()` transforms; `flatMap()` transforms and flattens.
10. **`distinct()`:** Uses equality semantics, not object identity.
11. **`sorted()`:** Natural sorting requires elements to be mutually comparable.
12. **`takeWhile()`:** For ordered streams, it stops at the first element that fails the predicate.
13. **`peek()`:** It is not a reliable place for mandatory side effects.
14. **Short-circuiting:** Operations such as `anyMatch()` may stop before processing all elements.
15. **Empty stream matching:** `allMatch()` and `noneMatch()` return true for an empty stream; `anyMatch()` returns false.
16. **`findFirst()` vs `findAny()`:** `findAny()` does not guarantee the first encountered element.
17. **`Stream.toList()`:** Returns an unmodifiable list.
18. **`Collectors.toList()`:** Does not guarantee mutability, implementation or thread safety.
19. **`Collectors.toMap()`:** Duplicate keys cause `IllegalStateException` without a merge function.
20. **`groupingBy()` vs `partitioningBy()`:** Grouping can create multiple classifier groups; partitioning creates Boolean groups.
21. **Primitive arrays:** `Stream.of(intArray)` produces a stream containing the array, not individual integers.
22. **Optional:** `orElse()` evaluates its fallback eagerly; `orElseGet()` invokes its supplier only when needed.
23. **Optional transformations:** Use `flatMap()` when the mapping function already returns an `Optional`.
24. **Parallel execution:** `forEach()` does not guarantee encounter order for parallel streams.
25. **Reduction:** Parallel reductions require an appropriate identity and associative operation.
26. **Shared mutable state:** Modifying a non-thread-safe collection inside a parallel stream is unsafe.

***

### 16. Practical Development Considerations

When using lambdas and streams in production applications:

* Prefer readable pipelines over excessively long chained expressions.
* Extract complex predicates and transformations into named methods.
* Avoid unnecessary side effects in intermediate operations.
* Use primitive streams for numeric processing where appropriate.
* Use collectors instead of manually modifying shared collections.
* Use parallel streams only after considering workload characteristics and measuring performance.
* Handle `Optional` explicitly rather than relying on unchecked `get()`.
* Ensure custom reduction operations are associative and have valid identity values.
* Avoid reusing consumed streams.
* Be careful with expensive operations inside `orElse()`.

For backend services, streams are useful for in-memory transformations and aggregation. They should not be used as a substitute for database-side filtering, pagination or aggregation when those operations can be performed more efficiently by the database.

***

### 17. Official References

* [Java 25 Stream API Package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html)
* [Stream Interface](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
* [Collectors API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html)
* [Optional API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html)
* [Functional Interfaces Package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/package-summary.html)
* [Java Language Specification – Lambda Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.27)

***

### 18. Study Checklist

Before moving to the next domain, ensure you can:

* Identify functional interfaces and their abstract methods.
* Recognize standard and primitive functional interfaces.
* Write lambda expressions using different syntax forms.
* Explain target typing and effectively final variables.
* Explain the behavior of `this` inside a lambda.
* Identify the four common method-reference forms.
* Create streams from collections, arrays, values and ranges.
* Distinguish object streams from primitive streams.
* Explain intermediate and terminal operations.
* Differentiate `map()`, `flatMap()` and `mapMulti()`.
* Explain lazy execution and short-circuiting.
* Use `reduce()` correctly.
* Use collectors including `toMap()`, `groupingBy()` and `partitioningBy()`.
* Explain `Stream.toList()` versus `Collectors.toList()`.
* Work with `Optional` and distinguish `orElse()` from `orElseGet()`.
* Explain sequential and parallel stream behavior.
* Identify unsafe side effects and invalid parallel reductions.
* Recognize the purpose of Java 24 Stream Gatherers.

**Completion objective:** Be able to read a lambda or stream pipeline and determine whether it compiles, which elements are processed, what result is produced, and whether execution order or side effects are guaranteed.
