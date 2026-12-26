# Using Arrays and Collections to Store and Retrieve Data

### 1. Overview

Java provides two major mechanisms for storing and managing groups of data:

1. **Arrays** – fixed-size data structures that store elements of a particular component type.
2. **Collections Framework** – interfaces and implementations for dynamically managing groups of objects.

For the Java SE 25 Developer certification, understand:

* Array declaration, creation, initialization, and access.
* Single-dimensional and multidimensional arrays.
* Array copying, comparison, and utility methods.
* Varargs and their relationship with arrays.
* Generics and type safety.
* The Collections Framework hierarchy.
* `List`, `Set`, `Queue`, `Deque`, and `Map`.
* Common collection implementations and their behavior.
* Iterators and collection modification.
* Sorting and searching.
* Immutable and unmodifiable collections.

***

### 2. Arrays in Java

An array is an object that stores a fixed number of elements of the same component type.

Arrays can store:

* Primitive values.
* Object references.

The size of an array is established when it is created and cannot be changed afterward.

#### 2.1 Array declaration

There are two common declaration styles:

```
int[] numbers;
```

```
int numbers[];
```

Both are valid, but the first is generally preferred.

The array variable is a reference variable. Declaring it does not create the array object.

```
int[] numbers;

numbers = new int[5];
```

#### 2.2 Array creation

Use the `new` operator to create an array.

```
int[] numbers = new int[5];
```

This creates an array with five elements.

The elements receive default values:

```
System.out.println(numbers[0]);
```

Output:

```
0
```

Default values depend on the component type.

| Component type                 | Default value |
| ------------------------------ | ------------- |
| `byte`, `short`, `int`, `long` | `0`           |
| `float`, `double`              | `0.0`         |
| `char`                         | `'\u0000'`    |
| `boolean`                      | `false`       |
| Reference types                | `null`        |

#### 2.3 Array initialization

An array can be initialized during declaration.

```
int[] numbers = {10, 20, 30, 40};
```

The array size is inferred from the number of elements.

Equivalent explicit initialization:

```
int[] numbers = new int[]{10, 20, 30, 40};
```

The explicit form is useful when the array initializer is used outside a declaration.

```
int[] numbers;

numbers = new int[]{10, 20, 30};
```

This is invalid:

```
int[] numbers;
numbers = {10, 20, 30}; // Compilation error
```

An array initializer without `new` is permitted only in an array variable declaration.

#### 2.4 Accessing array elements

Array indexing starts at zero.

```
int[] numbers = {10, 20, 30};

System.out.println(numbers[0]);
System.out.println(numbers[2]);
```

Output:

```
10
30
```

The valid index range is:

\[\
0 \leq index < array.length\
]

Accessing an invalid index throws `ArrayIndexOutOfBoundsException`.

```
int[] numbers = {10, 20};

System.out.println(numbers[2]);
```

#### 2.5 Array length

Use the `length` field to obtain the number of elements.

```
int[] numbers = {10, 20, 30};

System.out.println(numbers.length);
```

Output:

```
3
```

Remember:

* Arrays use `length`.
* Strings use `length()`.
* Collections generally use `size()`.

These are different APIs.

***

### 3. Array References and Assignment

An array variable holds a reference to an array object.

Assigning one array variable to another copies the reference, not the array contents.

```
int[] first = {10, 20, 30};

int[] second = first;

second[0] = 100;

System.out.println(first[0]);
```

Output:

```
100
```

Both variables refer to the same array object.

#### 3.1 Comparing arrays with ==

The `==` operator compares array references.

```
int[] first = {1, 2, 3};
int[] second = {1, 2, 3};

System.out.println(first == second);
```

Output:

```
false
```

The arrays have equal contents but are different objects.

#### 3.2 Array equality

Use `Arrays.equals()` to compare one-dimensional array contents.

```
import java.util.Arrays;

int[] first = {1, 2, 3};
int[] second = {1, 2, 3};

System.out.println(Arrays.equals(first, second));
```

Output:

```
true
```

For nested arrays, use `Arrays.deepEquals()` when recursive content comparison is required.

***

### 4. Multidimensional Arrays

Java supports multidimensional arrays through arrays whose elements are themselves arrays.

#### 4.1 Two-dimensional arrays

```
int[][] matrix = new int[2][3];
```

This creates:

* Two rows.
* Three columns in each row.

Example:

```
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};

System.out.println(matrix[0][1]);
System.out.println(matrix[1][2]);
```

Output:

```
2
6
```

#### 4.2 Iterating through a two-dimensional array

Using nested loops:

```
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};

for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        System.out.print(matrix[i][j] + " ");
    }

    System.out.println();
}
```

Output:

```
1 2 3
4 5 6
```

Using enhanced for loops:

```
for (int[] row : matrix) {
    for (int value : row) {
        System.out.print(value + " ");
    }

    System.out.println();
}
```

#### 4.3 Jagged arrays

Java multidimensional arrays do not require every row to have the same length.

```
int[][] numbers = new int[3][];

numbers[0] = new int[]{1, 2};
numbers[1] = new int[]{3, 4, 5};
numbers[2] = new int[]{6};
```

The rows have different lengths.

```
System.out.println(numbers[0].length);
System.out.println(numbers[1].length);
System.out.println(numbers[2].length);
```

Output:

```
2
3
1
```

#### 4.4 Partially initialized multidimensional arrays

```
int[][] numbers = new int[3][];

System.out.println(numbers[0]);
```

Output:

```
null
```

Only the outer array has been created. Its elements are references to inner arrays, initially set to `null`.

Accessing an inner array before initializing it causes `NullPointerException`.

```
int[][] numbers = new int[3][];

numbers[0][0] = 10; // NullPointerException
```

#### 4.5 Multidimensional array length

```
int[][] matrix = {
    {1, 2},
    {3, 4, 5},
    {6}
};

System.out.println(matrix.length);
System.out.println(matrix[1].length);
```

Output:

```
3
3
```

`matrix.length` returns the number of rows. `matrix[1].length` returns the number of elements in the second row.

***

### 5. Arrays and Object Types

Arrays are objects in Java.

Every array has an object type and inherits behavior from `Object`.

#### 5.1 Arrays of objects

```
String[] names = new String[3];

names[0] = "Java";
names[1] = "Spring";
names[2] = "Maven";
```

The array initially contains three `null` references.

Creating an array of object references does not automatically create the individual objects.

#### 5.2 Array covariance

Java arrays are covariant.

This means an array of a subtype can be assigned to an array reference of a supertype.

```
class Animal {
}

class Dog extends Animal {
}

Animal[] animals = new Dog[2];
```

This is valid.

However, the runtime array type remains `Dog[]`.

Attempting to store a different subtype can cause `ArrayStoreException`.

```
animals[0] = new Dog();
animals[1] = new Animal(); // ArrayStoreException
```

The compiler permits the assignment because the reference type is `Animal[]`, but the runtime array checks the actual component type.

#### 5.3 Array covariance vs. generics

Arrays are covariant, but generic types are invariant.

```
Animal[] animals = new Dog[2]; // Valid
```

However:

```
List<Animal> animals = new ArrayList<Dog>();
// Compilation error
```

A `List<Dog>` is not a subtype of `List<Animal>`.

This distinction is important when working with arrays, collections, and generic method parameters.

***

### 6. Copying Arrays

Java provides several ways to copy arrays.

#### 6.1 System.arraycopy()

`System.arraycopy()` copies elements from one array into another.

```
int[] source = {10, 20, 30, 40};
int[] destination = new int[4];

System.arraycopy(
    source,
    0,
    destination,
    0,
    source.length
);
```

Method signature:

```
System.arraycopy(
    Object source,
    int sourcePosition,
    Object destination,
    int destinationPosition,
    int length
);
```

It supports partial copying and copying within the same array.

#### 6.2 Arrays.copyOf()

```
import java.util.Arrays;

int[] original = {10, 20, 30};

int[] copy = Arrays.copyOf(original, 5);

System.out.println(Arrays.toString(copy));
```

Output:

```
[10, 20, 30, 0, 0]
```

If the requested size is larger, the additional elements receive default values.

If the requested size is smaller, the array is truncated.

#### 6.3 Arrays.copyOfRange()

```
import java.util.Arrays;

int[] numbers = {10, 20, 30, 40, 50};

int[] copy = Arrays.copyOfRange(numbers, 1, 4);

System.out.println(Arrays.toString(copy));
```

Output:

```
[20, 30, 40]
```

The starting index is inclusive and the ending index is exclusive.

#### 6.4 Shallow copying

Copying an array of objects copies references, not the referenced objects.

```
StringBuilder[] original = {
    new StringBuilder("Java")
};

StringBuilder[] copy = original.clone();

copy[0].append(" 25");

System.out.println(original[0]);
```

Output:

```
Java 25
```

Both arrays refer to the same `StringBuilder` object.

This is a shallow copy.

***

### 7. Useful Methods from java.util.Arrays

The `Arrays` utility class provides operations for manipulating arrays.

Commonly used methods include:

| Method                                | Purpose                                                   |
| ------------------------------------- | --------------------------------------------------------- |
| `Arrays.toString(array)`              | Converts a one-dimensional array into a readable string.  |
| `Arrays.deepToString(array)`          | Converts nested arrays into a readable string.            |
| `Arrays.equals(a, b)`                 | Compares array contents.                                  |
| `Arrays.deepEquals(a, b)`             | Recursively compares nested array contents.               |
| `Arrays.sort(array)`                  | Sorts array elements.                                     |
| `Arrays.binarySearch(array, key)`     | Searches a sorted array.                                  |
| `Arrays.copyOf(array, length)`        | Copies an array to a specified length.                    |
| `Arrays.copyOfRange(array, from, to)` | Copies a selected range.                                  |
| `Arrays.fill(array, value)`           | Assigns a value to all elements.                          |
| `Arrays.compare(a, b)`                | Compares arrays lexicographically.                        |
| `Arrays.mismatch(a, b)`               | Returns the first differing index, or `-1` if they match. |
| `Arrays.asList(array)`                | Creates a fixed-size list backed by an object array.      |

#### 7.1 Arrays.toString()

```
int[] numbers = {10, 20, 30};

System.out.println(Arrays.toString(numbers));
```

Output:

```
[10, 20, 30]
```

Printing an array directly does not display its elements in this format.

```
System.out.println(numbers);
```

This normally displays a type-and-identity-style representation.

#### 7.2 Arrays.deepToString()

```
int[][] matrix = {
    {1, 2},
    {3, 4}
};

System.out.println(Arrays.deepToString(matrix));
```

Output:

```
[[1, 2], [3, 4]]
```

#### 7.3 Arrays.fill()

```
int[] numbers = new int[4];

Arrays.fill(numbers, 5);

System.out.println(Arrays.toString(numbers));
```

Output:

```
[5, 5, 5, 5]
```

A range can also be filled:

```
int[] numbers = {1, 2, 3, 4, 5};

Arrays.fill(numbers, 1, 4, 9);

System.out.println(Arrays.toString(numbers));
```

Output:

```
[1, 9, 9, 9, 5]
```

The starting index is inclusive and the ending index is exclusive.

#### 7.4 Arrays.sort()

```
int[] numbers = {5, 2, 8, 1};

Arrays.sort(numbers);

System.out.println(Arrays.toString(numbers));
```

Output:

```
[1, 2, 5, 8]
```

For object arrays, natural ordering or a supplied comparator can be used.

#### 7.5 Arrays.binarySearch()

```
int[] numbers = {10, 20, 30, 40, 50};

int index = Arrays.binarySearch(numbers, 30);

System.out.println(index);
```

Output:

```
2
```

The array must be sorted according to the same ordering used for the search.

If the key is not found, the result is a negative value representing the insertion point:

\[\
-(insertionPoint) - 1\
]

For example:

```
int[] numbers = {10, 20, 30, 40};

System.out.println(Arrays.binarySearch(numbers, 25));
```

Output:

```
-3
```

The insertion point is index `2`, so the result is `-(2) - 1`, which equals `-3`.

***

### 8. Varargs

Varargs allow a method to accept a variable number of arguments.

Syntax:

```
void process(String... values) {
    // Method body
}
```

Inside the method, the varargs parameter behaves as an array.

Example:

```
public class VarargsExample {

    static void printValues(String... values) {
        for (String value : values) {
            System.out.println(value);
        }
    }

    public static void main(String[] args) {
        printValues("Java", "Spring", "Maven");
    }
}
```

Output:

```
Java
Spring
Maven
```

#### 8.1 Calling varargs methods

A varargs method can be called with:

* Zero arguments.
* One argument.
* Multiple arguments.
* An array of the declared component type.

```
printValues();
printValues("Java");
printValues("Java", "Spring");

String[] values = {"Java", "Spring"};
printValues(values);
```

#### 8.2 Varargs parameter position

A varargs parameter must be the last parameter in a method declaration.

Valid:

```
void process(int id, String... values) {
}
```

Invalid:

```
void process(String... values, int id) {
    // Compilation error
}
```

Only one varargs parameter is permitted in a method declaration.

#### 8.3 Varargs and overloading

Varargs can participate in method overloading.

```
public class VarargsOverload {

    static void display(int value) {
        System.out.println("Single");
    }

    static void display(int... values) {
        System.out.println("Varargs");
    }

    public static void main(String[] args) {
        display(10);
    }
}
```

Output:

```
Single
```

Java selects the fixed-arity overload before considering variable-arity invocation.

Overload resolution follows phases that prioritize applicable fixed-arity methods over variable-arity methods.

#### 8.4 Passing null to varargs

Consider:

```
static void process(String... values) {
    System.out.println(values == null);
}
```

These calls are different:

```
process((String) null);
process((String[]) null);
process(null);
```

* `process((String) null)` passes one null element in a newly formed varargs array.
* `process((String[]) null)` passes a null array reference.
* `process(null)` is potentially ambiguous in intent and is treated as a null array argument in this context, with a compiler warning that may be issued.

The last form does not mean an array containing one null element. Cast explicitly when the distinction matters.

***

### 9. Generics

Generics allow classes, interfaces, and methods to operate on different reference types while preserving compile-time type safety.

#### 9.1 Generic classes

```
class Box<T> {

    private T value;

    public void setValue(T value) {
        this.value = value;
    }

    public T getValue() {
        return value;
    }
}
```

Usage:

```
Box<String> box = new Box<>();

box.setValue("Java");

String value = box.getValue();
```

The type parameter `T` is replaced with `String` for this parameterized type.

#### 9.2 Generic methods

```
public class GenericMethodExample {

    static <T> void print(T value) {
        System.out.println(value);
    }

    public static void main(String[] args) {
        print("Java");
        print(100);
    }
}
```

The compiler infers the type argument from the method invocation.

#### 9.3 Multiple type parameters

```
class Pair<K, V> {

    private K key;
    private V value;

    Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }
}
```

Usage:

```
Pair<String, Integer> pair =
    new Pair<>("Age", 29);
```

#### 9.4 Bounded type parameters

A type parameter can be restricted using `extends`.

```
class NumberBox<T extends Number> {

    private T value;

    NumberBox(T value) {
        this.value = value;
    }
}
```

Valid:

```
NumberBox<Integer> first = new NumberBox<>(10);
NumberBox<Double> second = new NumberBox<>(10.5);
```

Invalid:

```
NumberBox<String> invalid = new NumberBox<>("Java");
```

`String` does not extend `Number`.

#### 9.5 Multiple bounds

A type parameter can have multiple bounds.

```
<T extends Number & Comparable<T>>
```

The class bound, if present, must appear first, followed by interface bounds.

Example:

```
static <T extends Number & Comparable<T>>
T maximum(T first, T second) {
    return first.compareTo(second) >= 0 ? first : second;
}
```

#### 9.6 Generic type invariance

Generic types are invariant.

```
List<Integer> integers = new ArrayList<>();

// List<Number> numbers = integers; // Compilation error
```

Although `Integer` extends `Number`, `List<Integer>` does not extend `List<Number>`.

Use wildcards when a more flexible type relationship is needed.

***

### 10. Wildcards in Generics

Java supports wildcard type arguments using `?`.

#### 10.1 Unbounded wildcard

```
List<?> values;
```

This represents a list of an unknown type.

You can safely read elements as `Object`:

```
static void print(List<?> values) {
    for (Object value : values) {
        System.out.println(value);
    }
}
```

You cannot add arbitrary non-null values because the actual element type is unknown.

The only universally safe value to add is `null`, assuming the underlying list permits it.

#### 10.2 Upper-bounded wildcard

```
List<? extends Number>
```

This represents a list whose element type is `Number` or a subtype of `Number`.

Example:

```
static double total(List<? extends Number> numbers) {
    double sum = 0;

    for (Number number : numbers) {
        sum += number.doubleValue();
    }

    return sum;
}
```

Valid arguments include:

```
List<Integer>
List<Double>
List<Number>
```

You can read values as `Number`, but cannot safely add an arbitrary `Integer`, `Double`, or `Number`.

#### 10.3 Lower-bounded wildcard

```
List<? super Integer>
```

This represents a list whose element type is `Integer` or a supertype of `Integer`.

Example:

```
static void addValues(List<? super Integer> values) {
    values.add(10);
    values.add(20);
}
```

Valid arguments include:

```
List<Integer>
List<Number>
List<Object>
```

When reading, the compiler guarantees only that the result is an `Object`.

#### 10.4 PECS principle

A useful rule for choosing wildcard bounds is:

* Producer Extends.
* Consumer Super.

Use `? extends T` when the structure primarily produces values for reading.

Use `? super T` when the structure primarily consumes values for writing.

#### 10.5 Wildcard comparison

| Type                     | Safe to read as | Safe to add                |
| ------------------------ | --------------- | -------------------------- |
| `List<?>`                | `Object`        | `null` only                |
| `List<? extends Number>` | `Number`        | `null` only                |
| `List<? super Integer>`  | `Object`        | `Integer` and its subtypes |

***

### 11. Type Erasure and Generic Restrictions

Java implements generics primarily through type erasure.

Generic type information is largely removed from ordinary runtime type representations.

This leads to several restrictions.

#### 11.1 Primitive types cannot be type arguments

Invalid:

```
List<int> numbers;
```

Valid:

```
List<Integer> numbers;
```

Wrapper types are used when storing primitive values in generic collections.

Autoboxing and unboxing help convert between primitive and wrapper types.

#### 11.2 Cannot instantiate a type parameter

Invalid:

```
class Box<T> {
    T value = new T(); // Compilation error
}
```

The compiler cannot directly instantiate `T`.

#### 11.3 Cannot create arrays of parameterized types

Invalid:

```
List<String>[] values = new List<String>[10];
```

This restriction exists because generic types are not fully reified at runtime.

#### 11.4 Generic type arguments cannot be used in instanceof

Invalid:

```
if (value instanceof List<String>) {
}
```

A parameterized type such as `List<String>` is generally not reifiable.

A wildcard form can be used:

```
if (value instanceof List<?>) {
}
```

#### 11.5 Generic classes cannot extend Throwable

Invalid:

```
class GenericException<T> extends Exception {
}
```

Generic classes cannot directly or indirectly extend `Throwable`.

This is because exception handling relies on runtime exception types, while generic type parameters are subject to erasure.

***

### 12. The Collections Framework

The Java Collections Framework provides interfaces and implementations for managing groups of objects.

The major collection interfaces are:

* `Collection`
* `List`
* `Set`
* `Queue`
* `Deque`

`Map` is part of the Collections Framework but does not extend `Collection`.

#### 12.1 Simplified hierarchy

```
Iterable
   |
Collection
   |
   +-- List
   |     +-- ArrayList
   |     +-- LinkedList
   |
   +-- Set
   |     +-- HashSet
   |     +-- LinkedHashSet
   |     +-- SortedSet
   |            +-- NavigableSet
   |                   +-- TreeSet
   |
   +-- Queue
         +-- PriorityQueue
         +-- Deque
                +-- ArrayDeque
                +-- LinkedList


Map
   +-- HashMap
   +-- LinkedHashMap
   +-- SortedMap
          +-- NavigableMap
                 +-- TreeMap
```

This is a simplified view of the common interfaces and implementations.

***

### 13. Collection Interface

`Collection<E>` is the root interface for most collection types.

Common methods include:

| Method                    | Purpose                                    |
| ------------------------- | ------------------------------------------ |
| `add(E)`                  | Adds an element.                           |
| `addAll(Collection)`      | Adds all elements from another collection. |
| `remove(Object)`          | Removes an element.                        |
| `removeAll(Collection)`   | Removes matching elements.                 |
| `retainAll(Collection)`   | Retains only matching elements.            |
| `contains(Object)`        | Checks whether an element exists.          |
| `containsAll(Collection)` | Checks whether all elements exist.         |
| `size()`                  | Returns the number of elements.            |
| `isEmpty()`               | Checks whether the collection is empty.    |
| `clear()`                 | Removes all elements.                      |
| `iterator()`              | Returns an iterator.                       |
| `toArray()`               | Converts elements into an array.           |

Example:

```
import java.util.ArrayList;
import java.util.Collection;

Collection<String> names = new ArrayList<>();

names.add("Java");
names.add("Spring");

System.out.println(names.contains("Java"));
System.out.println(names.size());
```

Output:

```
true
2
```

***

### 14. List Interface

A `List` represents an ordered collection that allows duplicate elements.

Common implementations:

* `ArrayList`
* `LinkedList`

#### 14.1 ArrayList

`ArrayList` is a resizable array implementation.

```
import java.util.ArrayList;
import java.util.List;

List<String> names = new ArrayList<>();

names.add("Java");
names.add("Spring");
names.add("Maven");

System.out.println(names.get(1));
```

Output:

```
Spring
```

Characteristics:

* Maintains insertion order.
* Allows duplicate elements.
* Allows null elements.
* Supports index-based access.
* Provides efficient random access.
* Inserting or removing elements in the middle can require shifting elements.

#### 14.2 LinkedList

`LinkedList` is a doubly linked list implementation.

```
import java.util.LinkedList;

LinkedList<String> names = new LinkedList<>();

names.add("Java");
names.add("Spring");
names.addFirst("Maven");
names.addLast("Docker");

System.out.println(names);
```

Output:

```
[Maven, Java, Spring, Docker]
```

Characteristics:

* Maintains insertion order.
* Allows duplicates.
* Allows null elements.
* Supports index-based operations, but accessing by index requires traversal.
* Implements both `List` and `Deque`.

#### 14.3 ArrayList vs. LinkedList

| Characteristic         | ArrayList         | LinkedList               |
| ---------------------- | ----------------- | ------------------------ |
| Internal structure     | Resizable array   | Doubly linked list       |
| Random access          | Efficient         | Requires traversal       |
| Insertion at beginning | Requires shifting | Can update links         |
| Insertion at end       | Usually efficient | Efficient                |
| Memory overhead        | Generally lower   | Higher due to node links |
| Implements List        | Yes               | Yes                      |
| Implements Deque       | No                | Yes                      |

The actual performance of insertions depends on the operation and position. `LinkedList` is not automatically faster for every insertion or removal.

***

### 15. Set Interface

A `Set` represents a collection that does not contain duplicate elements according to its equality rules.

Common implementations:

* `HashSet`
* `LinkedHashSet`
* `TreeSet`

#### 15.1 HashSet

`HashSet` stores unique elements using hash-based storage.

```
import java.util.HashSet;
import java.util.Set;

Set<String> names = new HashSet<>();

names.add("Java");
names.add("Spring");
names.add("Java");

System.out.println(names.size());
```

Output:

```
2
```

Characteristics:

* Does not guarantee iteration order.
* Does not allow duplicates.
* Allows one null element.
* Uses `hashCode()` and `equals()` to determine element identity.

#### 15.2 LinkedHashSet

`LinkedHashSet` maintains insertion order.

```
Set<String> names = new LinkedHashSet<>();

names.add("Java");
names.add("Spring");
names.add("Maven");

System.out.println(names);
```

Output:

```
[Java, Spring, Maven]
```

It combines hash-based lookup with predictable insertion-order iteration.

#### 15.3 TreeSet

`TreeSet` stores unique elements in sorted order.

```
import java.util.TreeSet;

TreeSet<Integer> numbers = new TreeSet<>();

numbers.add(30);
numbers.add(10);
numbers.add(20);

System.out.println(numbers);
```

Output:

```
[10, 20, 30]
```

Characteristics:

* Maintains sorted order.
* Does not allow duplicates according to its ordering comparison.
* Uses natural ordering or a supplied comparator.
* Common operations such as `add`, `remove`, and `contains` have logarithmic time complexity.

A `TreeSet` using natural ordering generally does not accept null elements. A custom comparator may define a null ordering, but this depends on the comparator.

#### 15.4 Set implementation comparison

| Implementation  | Ordering            | Null support                                         | Duplicate elements |
| --------------- | ------------------- | ---------------------------------------------------- | ------------------ |
| `HashSet`       | No guaranteed order | One null                                             | Not allowed        |
| `LinkedHashSet` | Insertion order     | One null                                             | Not allowed        |
| `TreeSet`       | Sorted order        | Depends on comparator; natural ordering rejects null | Not allowed        |

***

### 16. Queue Interface

A `Queue` is generally designed for holding elements before processing.

Many queue implementations follow FIFO ordering:

First In, First Out.

#### 16.1 Queue methods

Queue provides two groups of methods for inserting, removing, and inspecting elements.

| Operation | Throws exception | Special return value |
| --------- | ---------------- | -------------------- |
| Insert    | `add(e)`         | `offer(e)`           |
| Remove    | `remove()`       | `poll()`             |
| Inspect   | `element()`      | `peek()`             |

Differences:

* `add()` may throw an exception if insertion is not possible.
* `offer()` returns `false` if insertion is not possible.
* `remove()` throws an exception when the queue is empty.
* `poll()` returns `null` when the queue is empty.
* `element()` throws an exception when the queue is empty.
* `peek()` returns `null` when the queue is empty.

Example:

```
import java.util.LinkedList;
import java.util.Queue;

Queue<String> queue = new LinkedList<>();

queue.offer("First");
queue.offer("Second");
queue.offer("Third");

System.out.println(queue.poll());
System.out.println(queue.peek());
```

Output:

```
First
Second
```

After `poll()`, the first element is removed. `peek()` returns the next element without removing it.

***

### 17. Deque Interface

`Deque` stands for double-ended queue.

It allows insertion and removal at both ends.

Common implementations:

* `ArrayDeque`
* `LinkedList`

Example:

```
import java.util.ArrayDeque;
import java.util.Deque;

Deque<String> deque = new ArrayDeque<>();

deque.addFirst("B");
deque.addLast("C");
deque.addFirst("A");

System.out.println(deque);
```

Output:

```
[A, B, C]
```

#### 17.1 Important Deque methods

| First end       | Last end       |
| --------------- | -------------- |
| `addFirst(e)`   | `addLast(e)`   |
| `offerFirst(e)` | `offerLast(e)` |
| `removeFirst()` | `removeLast()` |
| `pollFirst()`   | `pollLast()`   |
| `getFirst()`    | `getLast()`    |
| `peekFirst()`   | `peekLast()`   |

#### 17.2 ArrayDeque

`ArrayDeque` is a resizable-array implementation of `Deque`.

Characteristics:

* Supports insertion and removal at both ends.
* Does not allow null elements.
* Does not permit duplicates to be excluded; duplicates are allowed.
* Is not thread-safe.
* Can be used as a queue or stack.

Example as a stack:

```
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop());
```

Output:

```
30
```

`push()` adds to the front, and `pop()` removes from the front.

For ordinary stack usage, `ArrayDeque` is generally preferred over the legacy `Stack` class.

***

### 18. PriorityQueue

`PriorityQueue` processes elements according to priority rather than insertion order.

By default, it uses natural ordering.

```
import java.util.PriorityQueue;

PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll());
System.out.println(queue.poll());
System.out.println(queue.poll());
```

Output:

```
10
20
30
```

Important characteristics:

* The head represents the least element under natural ordering.
* A comparator can define a different priority.
* Null elements are not permitted.
* Duplicate elements are permitted.
* Iterating over the queue does not guarantee sorted iteration order.

Example with reverse ordering:

```
PriorityQueue<Integer> queue =
    new PriorityQueue<>(Comparator.reverseOrder());

queue.offer(10);
queue.offer(30);
queue.offer(20);

System.out.println(queue.poll());
```

Output:

```
30
```

The comparator determines which element has the highest priority for removal.

***

### 19. Map Interface

A `Map<K, V>` stores key-value associations.

Unlike `Collection`, `Map` is not a subtype of `Collection`.

Characteristics:

* Keys are unique.
* Values can be duplicated.
* A key maps to at most one value at a time.
* Adding an existing key replaces its associated value.

#### 19.1 Creating a map

```
import java.util.HashMap;
import java.util.Map;

Map<Integer, String> employees = new HashMap<>();

employees.put(101, "John");
employees.put(102, "David");
employees.put(103, "Sarah");

System.out.println(employees.get(102));
```

Output:

```
David
```

#### 19.2 Updating an existing key

```
employees.put(101, "Michael");

System.out.println(employees.get(101));
```

Output:

```
Michael
```

The existing value is replaced.

#### 19.3 Common Map methods

| Method                            | Purpose                                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------ |
| `put(key, value)`                 | Adds or replaces a mapping.                                                                      |
| `get(key)`                        | Retrieves a value.                                                                               |
| `getOrDefault(key, defaultValue)` | Returns the value or a default.                                                                  |
| `putIfAbsent(key, value)`         | Adds a mapping if the key is absent or mapped to null, subject to the implementation's contract. |
| `remove(key)`                     | Removes a mapping.                                                                               |
| `containsKey(key)`                | Checks whether a key exists.                                                                     |
| `containsValue(value)`            | Checks whether a value exists.                                                                   |
| `keySet()`                        | Returns a view of the keys.                                                                      |
| `values()`                        | Returns a view of the values.                                                                    |
| `entrySet()`                      | Returns a view of key-value entries.                                                             |
| `size()`                          | Returns the number of mappings.                                                                  |
| `isEmpty()`                       | Checks whether the map is empty.                                                                 |
| `clear()`                         | Removes all mappings.                                                                            |
| `replace(key, value)`             | Replaces an existing mapping.                                                                    |
| `computeIfAbsent(key, function)`  | Computes and inserts a value when absent or mapped to null.                                      |
| `merge(key, value, function)`     | Merges a value with an existing mapping.                                                         |

#### 19.4 Iterating over a Map

Using `entrySet()` is usually the preferred way to process keys and values together.

```
for (Map.Entry<Integer, String> entry : employees.entrySet()) {
    System.out.println(
        entry.getKey() + " = " + entry.getValue()
    );
}
```

Using `keySet()`:

```
for (Integer key : employees.keySet()) {
    System.out.println(key + " = " + employees.get(key));
}
```

Using `values()`:

```
for (String value : employees.values()) {
    System.out.println(value);
}
```

#### 19.5 HashMap

`HashMap` uses hash-based storage.

Characteristics:

* Does not guarantee iteration order.
* Allows one null key.
* Allows multiple null values.
* Replacing a value for an existing key does not create another mapping.
* Not thread-safe.

#### 19.6 LinkedHashMap

`LinkedHashMap` maintains a predictable iteration order.

By default, this is insertion order.

It can also be configured for access-order iteration, which is useful for implementing cache-like structures.

```
Map<Integer, String> map = new LinkedHashMap<>();

map.put(1, "A");
map.put(2, "B");
map.put(3, "C");

System.out.println(map);
```

Output:

```
{1=A, 2=B, 3=C}
```

It supports the same general null behavior as `HashMap`.

#### 19.7 TreeMap

`TreeMap` stores mappings sorted by keys.

```
Map<Integer, String> map = new TreeMap<>();

map.put(30, "C");
map.put(10, "A");
map.put(20, "B");

System.out.println(map);
```

Output:

```
{10=A, 20=B, 30=C}
```

Characteristics:

* Maintains keys in sorted order.
* Uses natural ordering or a supplied comparator.
* Does not permit null keys with natural ordering.
* A custom comparator may support null keys.
* Allows null values.
* Common operations have logarithmic time complexity.

#### 19.8 Map implementation comparison

| Implementation  | Ordering                   | Null key                                             | Null values |
| --------------- | -------------------------- | ---------------------------------------------------- | ----------- |
| `HashMap`       | No guaranteed order        | One                                                  | Multiple    |
| `LinkedHashMap` | Insertion order by default | One                                                  | Multiple    |
| `TreeMap`       | Sorted by key              | Depends on comparator; natural ordering rejects null | Allowed     |

***

### 20. Map Views

Methods such as `keySet()`, `values()`, and `entrySet()` return collection views backed by the map.

Changes made through a supported view operation are reflected in the underlying map.

Example:

```
Map<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Spring");

map.keySet().remove(1);

System.out.println(map);
```

Output:

```
{2=Spring}
```

Removing the key through the key-set view removes the corresponding mapping.

These views are backed by the original map rather than independent copies.

***

### 21. Comparable and Comparator

Java provides two main mechanisms for defining ordering.

#### 21.1 Comparable

`Comparable<T>` defines the natural ordering of objects.

Its key method is:

```
int compareTo(T other);
```

Example:

```
class Employee implements Comparable<Employee> {

    private final int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.id, other.id);
    }

    @Override
    public String toString() {
        return "Employee " + id;
    }
}
```

Usage:

```
List<Employee> employees = new ArrayList<>();

employees.add(new Employee(30));
employees.add(new Employee(10));
employees.add(new Employee(20));

Collections.sort(employees);

System.out.println(employees);
```

Output:

```
[Employee 10, Employee 20, Employee 30]
```

#### 21.2 Comparator

`Comparator<T>` defines an external ordering.

Its key method is:

```
int compare(T first, T second);
```

Example:

```
Comparator<Employee> byIdDescending =
    (first, second) ->
        Integer.compare(second.getId(), first.getId());
```

Usage:

```
employees.sort(byIdDescending);
```

#### 21.3 Comparable vs. Comparator

| Comparable                              | Comparator                      |
| --------------------------------------- | ------------------------------- |
| Defines natural ordering                | Defines an alternative ordering |
| Implemented by the class being compared | Defined separately              |
| Uses `compareTo()`                      | Uses `compare()`                |
| Usually one natural ordering            | Multiple comparators can exist  |

#### 21.4 Comparator utility methods

Java provides convenient methods for building comparators.

```
Comparator<Employee> byName =
    Comparator.comparing(Employee::getName);
```

Reverse ordering:

```
Comparator<Employee> reversed =
    byName.reversed();
```

Secondary ordering:

```
Comparator<Employee> comparator =
    Comparator.comparing(Employee::getDepartment)
              .thenComparing(Employee::getName);
```

Null handling:

```
Comparator<String> comparator =
    Comparator.nullsFirst(Comparator.naturalOrder());
```

These utilities are frequently useful with sorting and sorted collections.

#### 21.5 compareTo and equals

A natural ordering should ideally be consistent with `equals()`.

Consistency means:

```
a.compareTo(b) == 0
```

should have the same logical result as:

```
a.equals(b)
```

When ordering is inconsistent with equality, sorted collections such as `TreeSet` and `TreeMap` can behave differently from hash-based collections.

For example, a `TreeSet` uses comparison to determine whether elements are duplicates. Two unequal objects that compare as zero may be treated as the same set element.

***

### 22. Sorting Collections

Java provides multiple ways to sort collections.

#### 22.1 Collections.sort()

```
List<Integer> numbers =
    new ArrayList<>(List.of(30, 10, 20));

Collections.sort(numbers);

System.out.println(numbers);
```

Output:

```
[10, 20, 30]
```

#### 22.2 List.sort()

```
numbers.sort(Comparator.reverseOrder());

System.out.println(numbers);
```

Output:

```
[30, 20, 10]
```

#### 22.3 Sorting strings

```
List<String> names =
    new ArrayList<>(List.of("David", "Alice", "John"));

names.sort(Comparator.naturalOrder());

System.out.println(names);
```

Output:

```
[Alice, David, John]
```

#### 22.4 Stable sorting

A stable sorting algorithm preserves the relative order of elements that compare as equal.

Java's object sorting methods provide stable sorting behavior.

For example, if employees are sorted by department, employees with the same department retain their relative order from before the sort.

***

### 23. Searching Collections

#### 23.1 Collections.binarySearch()

```
List<Integer> numbers =
    new ArrayList<>(List.of(10, 20, 30, 40));

int index = Collections.binarySearch(numbers, 30);

System.out.println(index);
```

Output:

```
2
```

The list must be sorted according to the same ordering used for the search.

If the element is not found, the method returns:

\[\
-(insertionPoint) - 1\
]

#### 23.2 Searching with a comparator

The comparator used for binary search must be consistent with the ordering used to sort the list.

```
List<String> names =
    new ArrayList<>(List.of("Java", "Spring", "Maven"));

names.sort(Comparator.reverseOrder());

int index =
    Collections.binarySearch(
        names,
        "Java",
        Comparator.reverseOrder()
    );
```

#### 23.3 contains()

`contains()` uses the collection's equality semantics.

For ordinary collections, this generally relies on `equals()`.

For hash-based collections, hash codes are also important when locating elements.

***

### 24. equals() and hashCode() in Collections

Correct implementation of `equals()` and `hashCode()` is important when storing custom objects in hash-based collections.

The contract requires:

* If two objects are equal according to `equals()`, they must have the same hash code.
* Unequal objects may have the same hash code.
* `equals()` must satisfy its general contract, including reflexivity, symmetry, transitivity, consistency, and non-null comparison.

Example:

```
class Employee {

    private final int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Employee other)) {
            return false;
        }

        return id == other.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}
```

Usage:

```
Set<Employee> employees = new HashSet<>();

employees.add(new Employee(101));
employees.add(new Employee(101));

System.out.println(employees.size());
```

Output:

```
1
```

The objects are considered equal, so the set retains one logical element.

**Certification trap:** Overriding `equals()` without correctly overriding `hashCode()` can produce unexpected behavior in `HashSet` and `HashMap`.

#### 24.1 Mutable objects as map keys

Avoid modifying fields that participate in `equals()` and `hashCode()` after inserting an object into a hash-based collection.

Changing those fields can change the object's hash code and make the mapping difficult to retrieve.

Prefer immutable key objects.

***

### 25. Iterators

An iterator provides a way to traverse collection elements.

The `Iterator` interface provides:

```
boolean hasNext();
E next();
void remove();
```

Example:

```
List<String> names =
    new ArrayList<>(List.of("Java", "Spring", "Maven"));

Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

#### 25.1 Iterator.remove()

An iterator can remove the current element through its `remove()` method, when supported.

```
List<String> names =
    new ArrayList<>(List.of("Java", "Spring", "Maven"));

Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();

    if (name.equals("Spring")) {
        iterator.remove();
    }
}

System.out.println(names);
```

Output:

```
[Java, Maven]
```

Calling `remove()` before `next()` or calling it more than once for the same element without another `next()` results in `IllegalStateException`.

Some iterators do not support removal and may throw `UnsupportedOperationException`.

#### 25.2 ListIterator

`ListIterator` is available for lists and supports bidirectional traversal.

Additional operations include:

* `hasPrevious()`
* `previous()`
* `nextIndex()`
* `previousIndex()`
* `add(E)`
* `set(E)`

Example:

```
List<String> names =
    new ArrayList<>(List.of("Java", "Spring", "Maven"));

ListIterator<String> iterator = names.listIterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

A `ListIterator` can also traverse backward using `hasPrevious()` and `previous()`.

***

### 26. Fail-Fast Iterators

Many standard collection iterators are fail-fast.

They may throw `ConcurrentModificationException` if the collection is structurally modified outside the iterator while iteration is in progress.

Example:

```
List<String> names =
    new ArrayList<>(List.of("Java", "Spring", "Maven"));

for (String name : names) {
    if (name.equals("Spring")) {
        names.remove(name);
    }
}
```

This can throw `ConcurrentModificationException`.

Correct approach:

```
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();

    if (name.equals("Spring")) {
        iterator.remove();
    }
}
```

Important points:

* Fail-fast behavior is best-effort.
* It is not a synchronization guarantee.
* Do not rely on `ConcurrentModificationException` for program correctness.
* Some collections, such as `CopyOnWriteArrayList`, provide different iteration behavior.

***

### 27. Immutable and Unmodifiable Collections

Java provides several ways to create collections that cannot be modified through a particular reference.

#### 27.1 List.of()

```
List<String> names =
    List.of("Java", "Spring", "Maven");
```

The resulting list is unmodifiable.

Attempting to add an element throws `UnsupportedOperationException`.

```
names.add("Docker"); // UnsupportedOperationException
```

Important characteristics:

* Null elements are not allowed.
* Duplicate elements are allowed.
* The collection cannot be structurally modified.
* The returned list is not a mutable `ArrayList`.

#### 27.2 Set.of()

```
Set<String> languages =
    Set.of("Java", "Kotlin", "Scala");
```

Characteristics:

* Unmodifiable.
* Null elements are not allowed.
* Duplicate elements are not allowed.
* Supplying duplicate elements causes `IllegalArgumentException`.

#### 27.3 Map.of()

```
Map<Integer, String> employees =
    Map.of(
        101, "John",
        102, "David"
    );
```

Characteristics:

* Unmodifiable.
* Null keys are not allowed.
* Null values are not allowed.
* Duplicate keys cause `IllegalArgumentException`.

#### 27.4 Map.ofEntries()

For larger maps, use `Map.ofEntries()`.

```
Map<Integer, String> employees = Map.ofEntries(
    Map.entry(101, "John"),
    Map.entry(102, "David"),
    Map.entry(103, "Sarah")
);
```

The resulting map is unmodifiable.

#### 27.5 Arrays.asList()

```
String[] values = {"Java", "Spring", "Maven"};

List<String> names = Arrays.asList(values);
```

This returns a fixed-size list backed by the original array.

Consequences:

* `set()` is supported.
* `add()` and `remove()` are not supported.
* Changes to array elements are reflected in the list.
* Changes through `set()` are reflected in the array.

Example:

```
String[] values = {"Java", "Spring"};

List<String> names = Arrays.asList(values);

names.set(0, "Kotlin");

System.out.println(values[0]);
```

Output:

```
Kotlin
```

#### 27.6 Collections.unmodifiableList()

```
List<String> original =
    new ArrayList<>(List.of("Java", "Spring"));

List<String> view =
    Collections.unmodifiableList(original);
```

The returned list is an unmodifiable view of the original list.

Changes to the original list can still be visible through the view.

```
original.add("Maven");

System.out.println(view);
```

Output:

```
[Java, Spring, Maven]
```

However:

```
view.add("Docker");
```

throws `UnsupportedOperationException`.

#### 27.7 Comparing collection creation methods

| Method                           | Add/remove                 | Set existing element       | Null support            | Backed by another structure           |
| -------------------------------- | -------------------------- | -------------------------- | ----------------------- | ------------------------------------- |
| `List.of()`                      | Not supported              | Not supported              | No                      | No mutable backing collection exposed |
| `Set.of()`                       | Not supported              | Not applicable             | No                      | No mutable backing collection exposed |
| `Map.of()`                       | Not supported              | Not applicable             | No keys or values       | No mutable backing map exposed        |
| `Arrays.asList()`                | Not supported              | Supported                  | Yes                     | Backed by array                       |
| `Collections.unmodifiableList()` | Not supported through view | Not supported through view | Depends on backing list | Backed by original list               |

**Important distinction:** Unmodifiable collections do not automatically make their contained objects immutable. If a collection contains mutable objects, those objects may still be changed.

***

### 28. Collections Utility Class

The `Collections` class provides static utility methods for working with collections.

Common methods include:

| Method                         | Purpose                              |
| ------------------------------ | ------------------------------------ |
| `sort(list)`                   | Sorts a list.                        |
| `reverse(list)`                | Reverses the order.                  |
| `shuffle(list)`                | Randomly rearranges elements.        |
| `binarySearch(list, key)`      | Searches a sorted list.              |
| `min(collection)`              | Returns the minimum element.         |
| `max(collection)`              | Returns the maximum element.         |
| `frequency(collection, value)` | Counts matching elements.            |
| `replaceAll(list, old, new)`   | Replaces matching elements.          |
| `rotate(list, distance)`       | Rotates elements.                    |
| `swap(list, i, j)`             | Swaps elements at two positions.     |
| `unmodifiableList(list)`       | Returns an unmodifiable list view.   |
| `synchronizedList(list)`       | Returns a synchronized list wrapper. |

#### 28.1 Reverse

```
List<Integer> numbers =
    new ArrayList<>(List.of(1, 2, 3));

Collections.reverse(numbers);

System.out.println(numbers);
```

Output:

```
[3, 2, 1]
```

#### 28.2 Shuffle

```
Collections.shuffle(numbers);
```

This randomly rearranges the list.

#### 28.3 Frequency

```
List<String> names =
    List.of("Java", "Spring", "Java", "Maven");

System.out.println(Collections.frequency(names, "Java"));
```

Output:

```
2
```

#### 28.4 Rotate

```
List<Integer> numbers =
    new ArrayList<>(List.of(1, 2, 3, 4));

Collections.rotate(numbers, 1);

System.out.println(numbers);
```

Output:

```
[4, 1, 2, 3]
```

A positive rotation moves elements toward higher indexes, wrapping around to the beginning.

***

### 29. Common Collection Implementation Comparison

| Implementation  | Allows duplicates | Ordering                   | Null support                       | Typical use                                |
| --------------- | ----------------- | -------------------------- | ---------------------------------- | ------------------------------------------ |
| `ArrayList`     | Yes               | Insertion order            | Yes                                | General-purpose list and random access     |
| `LinkedList`    | Yes               | Insertion order            | Yes                                | List and deque operations                  |
| `HashSet`       | No                | No guaranteed order        | One null                           | Unique elements and hash-based lookup      |
| `LinkedHashSet` | No                | Insertion order            | One null                           | Unique elements with predictable iteration |
| `TreeSet`       | No                | Sorted                     | Depends on comparator              | Sorted unique elements                     |
| `PriorityQueue` | Yes               | Priority-based head        | No                                 | Priority processing                        |
| `ArrayDeque`    | Yes               | Deque order                | No                                 | Queue and stack operations                 |
| `HashMap`       | Keys unique       | No guaranteed order        | One null key, multiple null values | General-purpose key-value storage          |
| `LinkedHashMap` | Keys unique       | Insertion order by default | One null key, multiple null values | Predictable map iteration                  |
| `TreeMap`       | Keys unique       | Sorted keys                | Depends on comparator              | Sorted key-value storage                   |

***

### 30. Common Certification Traps

| Topic                   | Rule to remember                                                       |
| ----------------------- | ---------------------------------------------------------------------- |
| Array size              | Fixed after creation.                                                  |
| Array default values    | Assigned automatically when an array is created.                       |
| Array indexing          | Starts at zero.                                                        |
| Array length            | Use `length`, not `length()`.                                          |
| Array assignment        | Copies the reference, not the contents.                                |
| Array equality          | `==` compares references.                                              |
| Array covariance        | `Dog[]` can be assigned to `Animal[]`.                                 |
| ArrayStoreException     | Can occur when storing an incompatible object in a covariant array.    |
| Multidimensional arrays | Can be jagged; rows may have different lengths.                        |
| Nested array references | Inner arrays can initially be null.                                    |
| Array copying           | `clone()` and copy utilities perform shallow copies for object arrays. |
| Binary search           | Input must be sorted according to the search ordering.                 |
| Binary search failure   | Returns `-(insertionPoint) - 1`.                                       |
| Varargs                 | A method can declare only one varargs parameter, and it must be last.  |
| Varargs implementation  | Behaves as an array inside the method.                                 |
| Generics                | Type parameters cannot be primitive types.                             |
| Generic invariance      | `List<Integer>` is not a subtype of `List<Number>`.                    |
| Wildcards               | `extends` is useful for producers; `super` for consumers.              |
| Type erasure            | Generic type arguments are largely erased at runtime.                  |
| Map                     | Does not extend `Collection`.                                          |
| List                    | Allows duplicates and maintains positional order.                      |
| Set                     | Prevents duplicates according to its equality or ordering rules.       |
| HashSet                 | Does not guarantee iteration order.                                    |
| LinkedHashSet           | Maintains insertion order.                                             |
| TreeSet                 |                                                                        |
