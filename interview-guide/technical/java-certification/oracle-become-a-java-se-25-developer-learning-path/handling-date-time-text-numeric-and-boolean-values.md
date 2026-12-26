# Handling Date, Time, Text, Numeric and Boolean Values

### 1. Overview

Java provides primitive data types, wrapper classes, operators, text-processing APIs and date-time APIs to represent and manipulate application data.

This topic focuses on understanding how Java handles values, how expressions are evaluated, how text is represented and manipulated, and how dates and times are calculated and formatted.

For the Java SE 25 Developer certification, it is important to understand not only the APIs but also:

* Compile-time rules and type compatibility.
* Implicit and explicit type conversions.
* Operator precedence and evaluation order.
* Primitive and reference value behavior.
* String immutability and object identity.
* Date-time calculations, time zones and daylight-saving transitions.
* Common runtime exceptions and edge cases.

### 2. Primitive Data Types

Java has eight primitive data types.

| Type      | Size                         | Range / Values           | Default Value |
| --------- | ---------------------------- | ------------------------ | ------------- |
| `byte`    | 8 bits                       | -128 to 127              | `0`           |
| `short`   | 16 bits                      | -32,768 to 32,767        | `0`           |
| `int`     | 32 bits                      | -2³¹ to 2³¹ - 1          | `0`           |
| `long`    | 64 bits                      | -2⁶³ to 2⁶³ - 1          | `0L`          |
| `float`   | 32 bits                      | IEEE 754 floating point  | `0.0f`        |
| `double`  | 64 bits                      | IEEE 754 floating point  | `0.0d`        |
| `char`    | 16 bits                      | `'\u0000'` to `'\uFFFF'` | `'\u0000'`    |
| `boolean` | JVM-dependent representation | `true` or `false`        | `false`       |

**Important points**

* `char` represents a UTF-16 code unit, not necessarily a complete Unicode character.
* `boolean` has only two values: `true` and `false`.
* `float` and `double` use binary floating-point representation and cannot exactly represent every decimal fraction.
* Default values apply to fields and array elements. Local variables must be definitely assigned before use.

#### 2.1 Integer Literals

Integer literals are normally of type `int`, unless the literal is suffixed with `L` or `l`, in which case it is of type `long`.

```
int decimal = 100;
int binary = 0b1100100;
int octal = 0144;
int hexadecimal = 0x64;

long population = 8_000_000_000L;
```

Java supports:

* Decimal literals: `100`
* Binary literals: `0b1100100`
* Octal literals: `0144`
* Hexadecimal literals: `0x64`

Underscores can improve readability in numeric literals.

```
int amount = 1_000_000;
long accountNumber = 123_456_789L;
```

Underscores cannot be placed:

* At the beginning or end of a literal.
* Immediately before or after a decimal point.
* Before an `L`, `F` or `D` suffix.
* In positions where they would separate a prefix from its digits.

#### 2.2 Floating-Point Literals

A floating-point literal is `double` by default.

```
double rate = 10.5;
float percentage = 10.5f;
double scientific = 1.25e3;
```

The suffix `f` or `F` identifies a `float` literal. The suffix `d` or `D` identifies a `double` literal, although it is optional.

```
float value = 10.5;   // Compilation error
float valid = 10.5f;  // Valid
```

#### 2.3 Character Literals

A `char` is a 16-bit unsigned integral type representing a UTF-16 code unit.

```
char letter = 'A';
char digit = '7';
char newline = '\n';
char unicode = '\u0041';
```

A `char` can participate in arithmetic because it is an integral type.

```
char ch = 'A';
int next = ch + 1;

System.out.println(next); // 66
System.out.println((char) next); // B
```

Some Unicode characters require two UTF-16 code units. Such characters are represented using a surrogate pair and cannot be stored in a single `char`.

#### 2.4 Boolean Values

The `boolean` type represents logical values.

```
boolean active = true;
boolean eligible = false;

boolean result = active && !eligible;
```

Unlike some other languages, Java does not allow implicit conversion between numeric values and boolean values.

```
int value = 1;

// Compilation error
// boolean result = value;
```

Boolean expressions are commonly used with conditional statements, loops and logical operators.

### 3. Wrapper Classes

Java provides wrapper classes for all primitive types.

| Primitive | Wrapper     |
| --------- | ----------- |
| `byte`    | `Byte`      |
| `short`   | `Short`     |
| `int`     | `Integer`   |
| `long`    | `Long`      |
| `float`   | `Float`     |
| `double`  | `Double`    |
| `char`    | `Character` |
| `boolean` | `Boolean`   |

Wrapper classes are immutable reference types.

They are useful when:

* A value must be stored in a collection.
* An API requires an object instead of a primitive.
* A value may be absent and represented by `null`.
* Utility methods such as parsing and conversion are required.

#### 3.1 Autoboxing

Autoboxing automatically converts a primitive value into its corresponding wrapper object.

```
int number = 100;
Integer wrapped = number;
```

Conceptually, the assignment behaves like:

```
Integer wrapped = Integer.valueOf(number);
```

#### 3.2 Unboxing

Unboxing converts a wrapper object into its primitive value.

```
Integer wrapped = 100;
int number = wrapped;
```

Conceptually:

```
int number = wrapped.intValue();
```

**Important: Unboxing null causes NullPointerException.**

```
Integer value = null;

// Runtime NullPointerException
int result = value;
```

This is an important distinction between primitive values and wrapper references.

#### 3.3 Wrapper Identity and Equality

Use `equals()` to compare wrapper values.

```
Integer first = 100;
Integer second = 100;

System.out.println(first == second);
System.out.println(first.equals(second));
```

The `==` operator compares references when both operands are references. `equals()` compares the wrapped values.

Java caches certain boxed values, including `Integer` values from -128 through 127. Other values may also be cached depending on the wrapper type and implementation.

Do not depend on wrapper identity for value comparison.

```
Integer first = 1000;
Integer second = 1000;

System.out.println(first.equals(second)); // true
```

#### 3.4 Parsing and Conversion

Wrapper classes provide parsing and conversion methods.

```
int number = Integer.parseInt("123");
double amount = Double.parseDouble("99.50");
boolean enabled = Boolean.parseBoolean("true");
```

The distinction between `parseXxx()` and `valueOf()` is useful:

```
int number = Integer.parseInt("100");
Integer object = Integer.valueOf("100");
```

* `parseInt()` returns a primitive `int`.
* `valueOf()` returns an `Integer` object.

Invalid numeric text can cause `NumberFormatException`.

```
int value = Integer.parseInt("ABC"); // NumberFormatException
```

`Boolean.parseBoolean()` is different: it returns `true` only when the input string equals `"true"` ignoring case. Other values, including `null`, produce `false`.

### 4. Type Conversion and Casting

Java supports widening and narrowing primitive conversions.

#### 4.1 Widening Primitive Conversion

Widening converts a value to a type that can represent a broader range of values.

```
int number = 100;
long longNumber = number;

float floatNumber = longNumber;
double doubleNumber = floatNumber;
```

Common widening conversions include:

* `byte` to `short`, `int`, `long`, `float`, `double`
* `short` to `int`, `long`, `float`, `double`
* `char` to `int`, `long`, `float`, `double`
* `int` to `long`, `float`, `double`
* `long` to `float`, `double`
* `float` to `double`

Widening is generally performed automatically, but it does not always preserve exact numeric precision. For example, a large `long` converted to `float` may lose precision.

#### 4.2 Narrowing Primitive Conversion

Narrowing converts a value to a type with a smaller range or precision. An explicit cast is generally required.

```
int number = 130;
byte result = (byte) number;

System.out.println(result); // -126
```

The result is not an exception. The value is converted according to the narrowing conversion rules, which can discard high-order bits.

#### 4.3 Constant Narrowing

Certain constant expressions can be assigned to smaller integral types without an explicit cast if the value is representable by the target type.

```
byte value = 100; // Valid
```

However:

```
int number = 100;

// Compilation error
// byte value = number;
```

Although `number` currently contains 100, it is a variable rather than a constant expression.

A `final` variable initialized with a constant expression may qualify:

```
final int number = 100;
byte value = number; // Valid
```

#### 4.4 Compound Assignment

Compound assignment operators perform an implicit conversion back to the left-hand operand's type.

```
byte value = 10;

value += 5;
```

This is valid. It is conceptually similar to:

```
value = (byte) (value + 5);
```

But the following does not compile:

```
byte value = 10;

// Compilation error
// value = value + 5;
```

The expression `value + 5` is evaluated as an `int`.

### 5. Numeric Operations and Operators

Java supports arithmetic, relational, logical, bitwise, shift and assignment operators.

#### 5.1 Arithmetic Operators

| Operator | Meaning        |
| -------- | -------------- |
| `+`      | Addition       |
| `-`      | Subtraction    |
| `*`      | Multiplication |
| `/`      | Division       |
| `%`      | Remainder      |

```
int result = 10 + 5;
int remainder = 10 % 3;
```

Integer division discards the fractional part by truncating toward zero.

```
System.out.println(10 / 3);   // 3
System.out.println(-10 / 3);  // -3
System.out.println(10 / 3.0); // 3.333...
```

Integer division or remainder by zero causes `ArithmeticException`.

```
int result = 10 / 0; // ArithmeticException
```

Floating-point division by zero follows IEEE 754 behavior:

```
System.out.println(10.0 / 0.0);  // Infinity
System.out.println(-10.0 / 0.0); // -Infinity
System.out.println(0.0 / 0.0);  // NaN
```

#### 5.2 Binary Numeric Promotion

When arithmetic operations involve different numeric types, Java applies binary numeric promotion.

In general:

* If either operand is `double`, both are promoted to `double`.
* Otherwise, if either is `float`, both are promoted to `float`.
* Otherwise, if either is `long`, both are promoted to `long`.
* Otherwise, both are promoted to `int`.

This means `byte`, `short` and `char` operands are generally promoted to `int` during arithmetic.

```
byte first = 10;
byte second = 20;

// Compilation error
// byte result = first + second;

int result = first + second;
```

#### 5.3 Increment and Decrement

```
int value = 10;

int first = value++;
int second = ++value;
```

* Post-increment returns the original value and then increments.
* Pre-increment increments first and returns the updated value.

For the example above:

* `first` is `10`.
* `value` becomes `11`.
* `second` is `12`.
* `value` becomes `12`.

#### 5.4 Relational and Equality Operators

Relational operators:

`<`, `>`, `<=`, `>=`

Equality operators:

`==`, `!=`

For primitive values, `==` compares values. For references, it compares object identity.

```
int first = 10;
int second = 10;

System.out.println(first == second); // true
```

```
String first = new String("Java");
String second = new String("Java");

System.out.println(first == second);      // false
System.out.println(first.equals(second)); // true
```

#### 5.5 Logical Operators

| Operator | Meaning                    |                          |                |
| -------- | -------------------------- | ------------------------ | -------------- |
| `&&`     | Conditional AND            |                          |                |
| \`       |                            | \`                       | Conditional OR |
| `!`      | Logical NOT                |                          |                |
| `&`      | Boolean AND or bitwise AND |                          |                |
| \`       | \`                         | Boolean OR or bitwise OR |                |
| `^`      | Boolean XOR or bitwise XOR |                          |                |

Short-circuit operators evaluate the second operand only when necessary.

```
int value = 10;

boolean result = value > 5 || ++value > 10;

System.out.println(value); // 10
```

Because the first operand is `true`, the second operand is not evaluated.

With `&` and `|` applied to boolean operands, both operands are evaluated.

```
int value = 10;

boolean result = value > 5 | ++value > 10;

System.out.println(value); // 11
```

#### 5.6 Bitwise and Shift Operators

Bitwise operators work on integral types.

| Operator | Meaning              |    |
| -------- | -------------------- | -- |
| `&`      | AND                  |    |
| \`       | \`                   | OR |
| `^`      | XOR                  |    |
| `~`      | Complement           |    |
| `<<`     | Left shift           |    |
| `>>`     | Signed right shift   |    |
| `>>>`    | Unsigned right shift |    |

```
int first = 5;  // 0101
int second = 3; // 0011

System.out.println(first & second); // 1
System.out.println(first | second); // 7
System.out.println(first ^ second); // 6
```

For `int` values, only the lower five bits of the right operand determine the shift distance. For `long`, the lower six bits are used.

```
int value = 8;

System.out.println(value << 1); // 16
System.out.println(value >> 1); // 4
```

`>>` preserves the sign bit. `>>>` shifts in zero bits from the left.

#### 5.7 Operator Precedence

Operator precedence determines how an expression is grouped.

For example:

```
int result = 10 + 5 * 2;

System.out.println(result); // 20
```

Multiplication is evaluated before addition.

Parentheses can make expressions clearer:

```
int result = (10 + 5) * 2; // 30
```

Precedence determines grouping, while operand evaluation follows Java's evaluation rules. For operands and method arguments, evaluation is left to right.

#### 5.8 Overflow

Integer arithmetic does not automatically throw an exception on overflow.

```
int value = Integer.MAX_VALUE;
value++;

System.out.println(value); // -2147483648
```

Use exact arithmetic methods when overflow must be detected.

```
int result = Math.addExact(Integer.MAX_VALUE, 1);
// ArithmeticException
```

Other useful methods include:

* `Math.subtractExact()`
* `Math.multiplyExact()`
* `Math.incrementExact()`
* `Math.decrementExact()`
* `Math.negateExact()`
* `Math.toIntExact()`

#### 5.9 Math API

The `Math` class provides commonly used mathematical operations.

```
Math.abs(-10);
Math.max(10, 20);
Math.min(10, 20);
Math.sqrt(25);
Math.pow(2, 3);
Math.ceil(10.2);
Math.floor(10.8);
Math.round(10.5);
```

Other useful methods include:

* `Math.random()`
* `Math.signum()`
* `Math.copySign()`
* `Math.nextUp()`
* `Math.nextDown()`
* `Math.addExact()`
* `Math.multiplyExact()`
* `Math.clamp()`

`Math.clamp()` restricts a value to a specified range.

```
int result = Math.clamp(150, 0, 100);

System.out.println(result); // 100
```

For floating-point calculations, understand the special values `NaN`, positive infinity and negative infinity.

```
double value = Double.NaN;

System.out.println(value == Double.NaN); // false
System.out.println(Double.isNaN(value)); // true
```

`NaN` is not equal to any value, including itself.

### 6. Floating-Point Precision and BigDecimal

#### 6.1 Floating-Point Precision

`float` and `double` use binary floating-point representation. Some decimal values cannot be represented exactly.

```
double result = 0.1 + 0.2;

System.out.println(result); // 0.30000000000000004
```

This behavior is expected and is not a Java defect.

For approximate numerical calculations, use an appropriate tolerance when comparing floating-point values.

```
double first = 0.1 + 0.2;
double second = 0.3;

boolean equal = Math.abs(first - second) < 0.000001;
```

#### 6.2 BigDecimal

`BigDecimal` supports arbitrary-precision decimal arithmetic and is useful when decimal precision is important, such as financial calculations.

```
BigDecimal first = new BigDecimal("0.10");
BigDecimal second = new BigDecimal("0.20");

BigDecimal result = first.add(second);

System.out.println(result); // 0.30
```

Prefer constructing `BigDecimal` from a string or using `BigDecimal.valueOf()` rather than passing a `double` directly.

```
BigDecimal amount = new BigDecimal("0.1");

// Avoid for exact decimal calculations
BigDecimal approximate = new BigDecimal(0.1);
```

#### 6.3 BigDecimal Comparison

`equals()` considers both numerical value and scale.

```
BigDecimal first = new BigDecimal("10.0");
BigDecimal second = new BigDecimal("10.00");

System.out.println(first.equals(second)); // false
System.out.println(first.compareTo(second)); // 0
```

* `equals()` checks value and scale.
* `compareTo()` compares numerical values.

Division may require an explicit rounding strategy when the result has a non-terminating decimal expansion.

```
BigDecimal result = new BigDecimal("10")
        .divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP);

System.out.println(result); // 3.33
```

Important concepts include:

* `RoundingMode`
* `setScale()`
* `stripTrailingZeros()`
* `precision()`
* `scale()`
* `compareTo()`

### 7. String and Text Manipulation

#### 7.1 String Immutability

`String` objects are immutable. Once created, their contents cannot be changed.

```
String value = "Java";
value.concat(" SE 25");

System.out.println(value); // Java
```

The `concat()` method creates a new string. It does not modify the original.

```
value = value.concat(" SE 25");

System.out.println(value); // Java SE 25
```

This behavior is important when evaluating string expressions and method calls.

#### 7.2 String Pool

Java maintains a pool of interned strings.

```
String first = "Java";
String second = "Java";

System.out.println(first == second); // true
```

Both references can refer to the same pooled string object.

However:

```
String first = new String("Java");
String second = new String("Java");

System.out.println(first == second); // false
System.out.println(first.equals(second)); // true
```

The `new` operator creates a distinct object.

The `intern()` method returns the canonical pooled representation of a string.

```
String first = new String("Java");
String second = first.intern();

System.out.println(second == "Java"); // true
```

#### 7.3 Common String Methods

| Method          | Purpose                                                        |
| --------------- | -------------------------------------------------------------- |
| `length()`      | Returns the number of UTF-16 code units                        |
| `isEmpty()`     | Checks whether length is zero                                  |
| `isBlank()`     | Checks whether the string is empty or contains only whitespace |
| `charAt()`      | Returns a UTF-16 code unit at an index                         |
| `substring()`   | Extracts a portion of a string                                 |
| `contains()`    | Checks whether a sequence exists                               |
| `startsWith()`  | Checks a prefix                                                |
| `endsWith()`    | Checks a suffix                                                |
| `indexOf()`     | Finds the first occurrence                                     |
| `lastIndexOf()` | Finds the last occurrence                                      |
| `replace()`     | Replaces literal character or sequence matches                 |
| `replaceAll()`  | Replaces matches using a regular expression                    |
| `split()`       | Splits using a regular expression                              |
| `strip()`       | Removes leading and trailing Unicode whitespace                |
| `trim()`        | Removes leading and trailing characters up to U+0020           |
| `toUpperCase()` | Converts using a locale                                        |
| `toLowerCase()` | Converts using a locale                                        |
| `formatted()`   | Formats a string using format specifiers                       |
| `repeat()`      | Repeats a string                                               |

Example:

```
String value = "  Java SE 25  ";

System.out.println(value.strip());       // Java SE 25
System.out.println(value.isBlank());     // false
System.out.println(value.contains("SE")); // true
System.out.println("Java".repeat(2));    // JavaJava
```

#### 7.4 String Formatting

The `String.format()` method and `formatted()` instance method support formatted output.

```
String name = "Java";
int version = 25;

String result = String.format("%s SE %d", name, version);

System.out.println(result); // Java SE 25
```

Common format specifiers:

| Specifier | Meaning                          |
| --------- | -------------------------------- |
| `%s`      | String representation            |
| `%d`      | Decimal integer                  |
| `%f`      | Floating-point value             |
| `%b`      | Boolean representation           |
| `%c`      | Character                        |
| `%n`      | Platform-specific line separator |
| `%%`      | Literal percent sign             |

#### 7.5 StringBuilder

`StringBuilder` is mutable and is useful when repeatedly modifying text.

```
StringBuilder builder = new StringBuilder();

builder.append("Java");
builder.append(" SE");
builder.append(" 25");

System.out.println(builder); // Java SE 25
```

Common methods:

* `append()`
* `insert()`
* `delete()`
* `deleteCharAt()`
* `replace()`
* `reverse()`
* `charAt()`
* `setCharAt()`
* `substring()`
* `length()`
* `capacity()`
* `ensureCapacity()`
* `setLength()`

Example:

```
StringBuilder builder = new StringBuilder("Java");

builder.insert(4, " SE");
builder.append(" 25");

System.out.println(builder); // Java SE 25
```

#### 7.6 StringBuilder Capacity

Capacity represents the allocated character storage, while length represents the number of characters currently stored.

```
StringBuilder builder = new StringBuilder();

System.out.println(builder.length());   // 0
System.out.println(builder.capacity()); // 16
```

Capacity can grow automatically as characters are added.

`ensureCapacity()` can request a minimum capacity.

#### 7.7 StringBuffer

`StringBuffer` is also mutable but its methods are synchronized.

| Feature                            | StringBuilder                 | StringBuffer             |
| ---------------------------------- | ----------------------------- | ------------------------ |
| Mutable                            | Yes                           | Yes                      |
| Synchronized methods               | No                            | Yes                      |
| Thread-safe for individual methods | No                            | Yes                      |
| Typical performance                | Faster in single-threaded use | Synchronization overhead |

Synchronization of individual methods does not automatically make a multi-step operation atomic.

#### 7.8 String Concatenation

The `+` operator can concatenate strings.

```
String result = "Java" + " SE " + 25;
```

When one operand is a string, the other operand is converted to a string representation.

```
System.out.println(10 + 20 + "Java"); // 30Java
System.out.println("Java" + 10 + 20); // Java1020
```

Evaluation proceeds from left to right.

#### 7.9 Text Blocks

Text blocks provide a convenient way to represent multi-line strings.

```
String json = """
        {
          "name": "Java",
          "version": 25
        }
        """;
```

Important points:

* A text block starts with three double quotes followed by a line terminator.
* The closing delimiter influences incidental indentation.
* Escape sequences are still interpreted.
* Text blocks are still `String` values and are immutable.

Text blocks are useful for JSON, SQL, XML and other multi-line content.

#### 7.10 Unicode and Code Points

Java strings use UTF-16 encoding internally.

A string's `length()` returns the number of UTF-16 code units, not necessarily the number of Unicode code points or user-perceived characters.

```
String value = "A😀";

System.out.println(value.length()); // 3
System.out.println(value.codePointCount(0, value.length())); // 2
```

The emoji requires a surrogate pair.

Useful methods include:

* `codePointAt()`
* `codePointBefore()`
* `codePointCount()`
* `offsetByCodePoints()`
* `chars()`
* `codePoints()`

Use code-point-aware operations when processing supplementary Unicode characters.

### 8. Date and Time API

Java's modern date-time API is available in the `java.time` package.

It was introduced in Java 8 and provides immutable, thread-safe types for representing dates, times, instants, durations and time zones.

#### 8.1 Important Date-Time Classes

| Class            | Purpose                        | Contains Time Zone?   |
| ---------------- | ------------------------------ | --------------------- |
| `LocalDate`      | Date without time              | No                    |
| `LocalTime`      | Time without date              | No                    |
| `LocalDateTime`  | Date and time                  | No                    |
| `Instant`        | Point on the UTC timeline      | UTC-based instant     |
| `OffsetDateTime` | Date and time with UTC offset  | Offset                |
| `OffsetTime`     | Time with UTC offset           | Offset                |
| `ZonedDateTime`  | Date and time with a time zone | Yes                   |
| `ZoneId`         | Time-zone identifier           | Represents zone rules |
| `ZoneOffset`     | Fixed offset from UTC          | Offset only           |
| `Duration`       | Time-based amount              | Not applicable        |
| `Period`         | Date-based amount              | Not applicable        |

#### 8.2 LocalDate

`LocalDate` represents a calendar date without a time or time zone.

```
LocalDate today = LocalDate.now();

LocalDate date = LocalDate.of(2026, 12, 26);

System.out.println(date.getYear());
System.out.println(date.getMonth());
System.out.println(date.getDayOfMonth());
```

Common operations:

```
LocalDate tomorrow = date.plusDays(1);
LocalDate nextMonth = date.plusMonths(1);
LocalDate previousYear = date.minusYears(1);

boolean leapYear = date.isLeapYear();
```

`LocalDate` is immutable. Operations return new objects.

#### 8.3 LocalTime

`LocalTime` represents a time of day without a date or time zone.

```
LocalTime time = LocalTime.of(14, 30, 45);

System.out.println(time.getHour());
System.out.println(time.getMinute());
System.out.println(time.getSecond());
```

It supports operations such as:

```
LocalTime later = time.plusHours(2);
LocalTime earlier = time.minusMinutes(15);
```

#### 8.4 LocalDateTime

`LocalDateTime` combines a date and time but does not contain a time zone or UTC offset.

```
LocalDateTime dateTime =
        LocalDateTime.of(2026, 12, 26, 14, 30);

System.out.println(dateTime);
```

It is not sufficient on its own to identify a unique global instant.

For example, `2026-12-26T14:30` can refer to different actual moments depending on the time zone.

#### 8.5 Instant

`Instant` represents a point on the UTC timeline.

```
Instant now = Instant.now();

System.out.println(now);
```

It is commonly used for:

* Event timestamps.
* Audit records.
* Distributed systems.
* Comparing moments across different time zones.

Convert between `Instant` and a zoned date-time:

```
Instant instant = Instant.now();

ZonedDateTime indiaTime =
        instant.atZone(ZoneId.of("Asia/Kolkata"));
```

#### 8.6 OffsetDateTime and ZonedDateTime

`OffsetDateTime` stores a date-time with a fixed UTC offset.

```
OffsetDateTime value =
        OffsetDateTime.parse("2026-12-26T14:30:00+05:30");
```

`ZonedDateTime` stores a date-time with a time-zone identifier and its associated rules.

```
ZonedDateTime indiaTime =
        ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
```

A region-based zone such as `Europe/Paris` contains time-zone rules that can change due to daylight-saving transitions or government decisions.

A fixed offset such as `+05:30` does not contain those regional rules.

#### 8.7 ZoneId and ZoneOffset

Use `ZoneId` to identify a region-based time zone.

```
ZoneId zone = ZoneId.of("Asia/Kolkata");
```

Use `ZoneOffset` for a fixed offset from UTC.

```
ZoneOffset offset = ZoneOffset.ofHoursMinutes(5, 30);
```

A zone identifier and an offset are not interchangeable concepts.

#### 8.8 Period and Duration

`Period` represents a date-based amount in years, months and days.

```
Period period = Period.ofMonths(2).plusDays(5);

LocalDate result = LocalDate.now().plus(period);
```

`Duration` represents a time-based amount in seconds and nanoseconds.

```
Duration duration = Duration.ofHours(5);

LocalTime result = LocalTime.now().plus(duration);
```

Key distinction:

* `Period` is generally appropriate for calendar-based calculations.
* `Duration` is appropriate for elapsed-time calculations.

A `Duration` of one day is exactly 24 hours. A calendar day in a time zone may not always be 24 hours because of daylight-saving transitions.

#### 8.9 Calculating Differences

Use `Period.between()` for date-based differences.

```
LocalDate start = LocalDate.of(2026, 1, 1);
LocalDate end = LocalDate.of(2026, 3, 15);

Period difference = Period.between(start, end);

System.out.println(difference.getMonths());
System.out.println(difference.getDays());
```

Use `Duration.between()` for time-based differences.

```
LocalTime start = LocalTime.of(10, 0);
LocalTime end = LocalTime.of(12, 30);

Duration difference = Duration.between(start, end);

System.out.println(difference.toMinutes()); // 150
```

For elapsed time between two instants, use `Duration.between()`.

#### 8.10 Daylight-Saving Time

Some time zones change their UTC offset during the year.

This can create:

* A gap, where some local times do not exist.
* An overlap, where some local times occur twice.

For example, a clock moving forward can skip local times. A clock moving backward can repeat local times.

`ZonedDateTime` applies the zone's rules when resolving these situations.

For a gap, Java generally adjusts the local date-time forward by the length of the gap.

For an overlap, Java generally selects the earlier offset unless explicitly instructed otherwise.

Useful methods include:

* `withEarlierOffsetAtOverlap()`
* `withLaterOffsetAtOverlap()`
* `getValidOffsets()`
* `getTransition()`

#### 8.11 withZoneSameInstant and withZoneSameLocal

These methods have different meanings.

`withZoneSameInstant()` preserves the actual instant and changes the displayed local date-time.

```
ZonedDateTime india =
        ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));

ZonedDateTime london =
        india.withZoneSameInstant(ZoneId.of("Europe/London"));
```

`withZoneSameLocal()` attempts to preserve the local date-time while changing the zone. The actual instant may therefore change.

Use `withZoneSameInstant()` when converting a timestamp between regions.

#### 8.12 Date-Time Formatting

`DateTimeFormatter` supports parsing and formatting date-time values.

```
LocalDate date = LocalDate.of(2026, 12, 26);

DateTimeFormatter formatter =
        DateTimeFormatter.ofPattern("dd-MM-uuuu");

String formatted = date.format(formatter);

System.out.println(formatted); // 26-12-2026
```

Parsing:

```
LocalDate parsed =
        LocalDate.parse("26-12-2026", formatter);
```

Important pattern symbols:

| Symbol | Meaning                    |
| ------ | -------------------------- |
| `y`    | Year of era                |
| `u`    | Proleptic year             |
| `M`    | Month of year              |
| `d`    | Day of month               |
| `D`    | Day of year                |
| `E`    | Day of week                |
| `H`    | Hour of day (0–23)         |
| `h`    | Clock-hour of AM/PM (1–12) |
| `m`    | Minute                     |
| `s`    | Second                     |
| `S`    | Fraction of second         |
| `a`    | AM/PM marker               |
| `z`    | Time-zone name             |
| `V`    | Time-zone ID               |
| `X`    | ISO-style offset           |

Be careful with:

* `M` versus `m`: month versus minute.
* `d` versus `D`: day of month versus day of year.
* `H` versus `h`: 24-hour versus 12-hour clock.
* `u` versus `y`: proleptic year versus year of era.

For ISO date and time representations, predefined formatters are often preferable:

* `ISO_DATE`
* `ISO_TIME`
* `ISO_DATE_TIME`
* `ISO_LOCAL_DATE`
* `ISO_LOCAL_TIME`
* `ISO_LOCAL_DATE_TIME`
* `ISO_INSTANT`
* `ISO_OFFSET_DATE_TIME`
* `ISO_ZONED_DATE_TIME`

#### 8.13 Clock

`Clock` provides a controllable abstraction for obtaining the current instant and time zone.

```
Clock clock = Clock.systemUTC();

Instant now = Instant.now(clock);
```

It is useful for testing time-dependent code because a fixed clock can be supplied.

```
Instant fixedInstant =
        Instant.parse("2026-12-26T10:00:00Z");

Clock fixedClock =
        Clock.fixed(fixedInstant, ZoneOffset.UTC);

Instant result = Instant.now(fixedClock);
```

This avoids tests depending on the actual system clock.

#### 8.14 Legacy Date and Calendar

Older Java APIs include:

* `java.util.Date`
* `java.util.Calendar`
* `java.text.SimpleDateFormat`

The modern `java.time` API is generally preferred for new development.

When working with legacy APIs, understand that `Date` represents an instant with millisecond precision, while `Calendar` provides calendar-based manipulation.

`SimpleDateFormat` is mutable and not thread-safe. `DateTimeFormatter` is immutable and thread-safe.

### 9. Common Certification Traps

Pay particular attention to the following rules when analyzing code:

1. Local variables do not receive automatic default values.
2. Fields and array elements receive default values.
3. Integer literals are normally `int`; `L` identifies a `long` literal.
4. Floating-point literals are `double` by default.
5. Arithmetic involving `byte`, `short` or `char` generally promotes operands to `int`.
6. A narrowing conversion can lose information without throwing an exception.
7. Compound assignment includes an implicit conversion back to the left-hand type.
8. Wrapper unboxing of `null` causes `NullPointerException`.
9. Wrapper `==` compares references, not numerical values.
10. `Integer` caching must not be used as a value-comparison strategy.
11. Integer division truncates toward zero.
12. Integer overflow does not automatically throw an exception.
13. `NaN` is not equal to itself.
14. `&&` and `||` use short-circuit evaluation.
15. `&` and `|` evaluate both boolean operands.
16. `String` is immutable; methods that appear to modify it return a new string.
17. `StringBuilder` is mutable; `StringBuffer` synchronizes its methods.
18. `String.length()` counts UTF-16 code units, not Unicode code points.
19. `BigDecimal.equals()` considers scale; `compareTo()` compares numerical value.
20. `LocalDateTime` does not contain a time zone.
21. `Instant` represents a point on the UTC timeline.
22. `ZoneOffset` is a fixed offset; `ZoneId` can represent regional time-zone rules.
23. `Period` is date-based; `Duration` is time-based.
24. `withZoneSameInstant()` preserves the instant; `withZoneSameLocal()` preserves the local date-time where possible.
25. Daylight-saving transitions can create invalid or ambiguous local times.

### 10. Practical Development Considerations

The certification focuses on Java language and API behavior, but these concepts also appear frequently in backend development.

#### Numeric values

* Use `BigDecimal` for monetary values and calculations requiring decimal precision.
* Avoid using `double` for exact financial arithmetic.
* Validate numeric input before parsing.
* Consider overflow when performing arithmetic on bounded integer types.

#### Text processing

* Use `String` for values that do not need modification.
* Use `StringBuilder` for repeated string construction.
* Use locale-aware formatting when presenting text or numbers to users.
* Use code-point-aware processing when supplementary Unicode characters matter.

#### Date and time

* Use `Instant` for event timestamps and audit records.
* Use `LocalDate` for business dates that do not represent a moment in time.
* Use `ZonedDateTime` when regional time-zone rules matter.
* Use `Duration` for elapsed-time calculations.
* Use `Period` for calendar-based date calculations.
* Avoid relying on the server's default time zone in business logic.
* Inject `Clock` into time-dependent services to improve testability.

### 11. Official References

Use the Java SE 25 documentation as the primary reference for API behavior and language rules.

* [Java SE 25 Documentation](https://docs.oracle.com/en/java/javase/25/)
* [Java SE 25 API Specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
* [Java Language Specification, Java SE 25](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)
* [Java Virtual Machine Specification, Java SE 25](https://docs.oracle.com/javase/specs/jvms/se25/html/index.html)
* [java.lang Package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/package-summary.html)
* [java.math Package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/package-summary.html)
* [java.time Package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/package-summary.html)
* [java.time.format Package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/package-summary.html)

***

### 12. Study Checklist

Use this checklist to verify your understanding before moving to the next certification domain.

* Understand all eight primitive types, their ranges and default values.
* Understand integer, floating-point and character literals.
* Understand wrapper classes, autoboxing and unboxing.
* Understand wrapper identity, equality and caching.
* Understand widening, narrowing and constant narrowing.
* Understand binary numeric promotion and compound assignment.
* Understand arithmetic, relational, logical and bitwise operators.
* Understand operator precedence and short-circuit evaluation.
* Understand integer overflow and floating-point special values.
* Understand `Math` and `BigDecimal`.
* Understand `String` immutability and the string pool.
* Understand common `String` methods and formatting.
* Understand `StringBuilder` and `StringBuffer`.
* Understand text blocks and Unicode code points.
* Understand the core `java.time` classes.
* Understand `Period`, `Duration` and date-time calculations.
* Understand `ZoneId`, `ZoneOffset` and daylight-saving transitions.
* Understand date-time parsing and formatting.
* Understand the differences between modern and legacy date-time APIs.

**Completion goal:** Be able to read Java code involving these types and APIs, determine whether it compiles, predict its output or runtime behavior, and explain why.
