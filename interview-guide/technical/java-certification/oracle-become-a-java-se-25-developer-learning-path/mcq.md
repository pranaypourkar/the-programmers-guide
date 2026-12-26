# MCQ

### How to Use This Question Bank

This question bank contains original practice questions designed for the Oracle Certified Professional: Java SE 25 Developer certification (1Z0-831).

**Question guidelines:**

* Questions target medium and hard difficulty.
* Questions focus on practical application, code analysis, compilation rules, API behaviour and edge cases.
* Both single-select and multiple-select questions are included.
* Unless stated otherwise, assume Java SE 25.
* For multiple-select questions, select all correct answers.
* Code snippets are independent unless explicitly stated otherwise.

Each question includes its correct answer and an explanation.

***

## Domain 1 – Handling Date, Time, Text, Numeric and Boolean Values

### D01-Q01 – Compound Assignment and Numeric Overflow

**Topic:** Primitive types and compound assignment

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        byte value = 127;
        value++;
        System.out.println(value);
    }
}
```

**Options:**

A. `127`

B. `128`

C. `-128`

D. Compilation error

**Correct answer:** C

**Explanation:**

A `byte` has a range of -128 to 127.

The increment operation performs integer arithmetic and narrows the result back to `byte`. The value 128 is outside the `byte` range, so it wraps around to -128.

Compound assignment performs an implicit narrowing conversion:

```
value = (byte) (value + 1);
```

***

### D01-Q02 – Binary Numeric Promotion

**Topic:** Numeric promotion

**Difficulty:** Medium

**Question type:** Single-select

What is the inferred type of `result`?

```
public class Main {
    public static void main(String[] args) {
        byte a = 10;
        char b = 20;

        var result = a + b;

        System.out.println(((Object) result).getClass().getName());
    }
}
```

**Options:**

A. `java.lang.Byte`

B. `java.lang.Character`

C. `java.lang.Integer`

D. `java.lang.Long`

**Correct answer:** C

**Explanation:**

Binary numeric promotion converts `byte`, `short` and `char` operands to `int` when they participate in arithmetic operations.

Therefore, `a + b` has type `int`, and `var` infers `int`.

The cast to `Object` boxes the primitive into an `Integer`.

***

### D01-Q03 – Integer Overflow During Expression Evaluation

**Topic:** Integer arithmetic and overflow

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        int result = 1_000_000 * 1_000_000;
        System.out.println(result);
    }
}
```

**Options:**

A. `1000000000000`

B. `-727379968`

C. Compilation error

D. `Integer.MAX_VALUE`

**Correct answer:** B

**Explanation:**

Both operands are `int` literals. Multiplication is therefore performed using 32-bit integer arithmetic.

The mathematical result exceeds the maximum `int` value. Java integer overflow does not automatically throw an exception; the result wraps according to two's-complement arithmetic.

Using a `long` operand changes the calculation:

```
long result = 1_000_000L * 1_000_000;
```

***

### D01-Q04 – Floating-Point to Integer Conversion

**Topic:** Narrowing primitive conversion

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        double a = -12.9;
        double b = Double.NaN;
        double c = Double.POSITIVE_INFINITY;

        System.out.println((int) a);
        System.out.println((int) b);
        System.out.println((int) c);
    }
}
```

**Options:**

A.

```
-13
0
2147483647
```

B.

```
-12
0
2147483647
```

C.

```
-12
NaN
Infinity
```

D.

```
-13
0
Compilation error
```

**Correct answer:** B

**Explanation:**

When converting a floating-point value to an integer type:

* Fractional values are truncated toward zero, not rounded.
* `NaN` converts to zero.
* A value too large to represent is converted to the maximum value of the target integer type.
* A value too small to represent is converted to the minimum value.

Therefore, the results are `-12`, `0` and `2147483647`.

***

### D01-Q05 – Wrapper Object Identity and Caching

**Topic:** Wrapper classes and object identity

**Difficulty:** Hard

**Question type:** Multiple-select

Consider the following declarations:

```
Integer a = 127;
Integer b = 127;

Integer c = 128;
Integer d = 128;
```

Which statements are guaranteed to be true?

**Options:**

A. `a == b` evaluates to `true`.

B. `c == d` is guaranteed to evaluate to `false`.

C. `c.equals(d)` evaluates to `true`.

D. `a.equals(b)` compares object references.

**Correct answers:** A, C

**Explanation:**

Java guarantees identity preservation for boxing certain constant expressions in the range -128 through 127.

Therefore, `a` and `b` refer to the same cached `Integer` object.

The identity of separately boxed values outside the guaranteed range is not specified in the same way. Consequently, `c == d` must not be used to determine numeric equality.

`equals()` compares the wrapped integer values.

***

### D01-Q06 – Short-Circuit Evaluation and Boolean Unboxing

**Topic:** Boolean wrapper and short-circuit operators

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        Boolean flag = null;

        System.out.println(flag != null && flag);
        System.out.println(flag == null || flag);
    }
}
```

**Options:**

A.

```
false
true
```

B.

```
NullPointerException
NullPointerException
```

C.

```
false
NullPointerException
```

D. Compilation error

**Correct answer:** A

**Explanation:**

The `&&` and `||` operators use short-circuit evaluation.

For the first expression, `flag != null` is false, so the second operand is not evaluated.

For the second expression, `flag == null` is true, so the second operand is also skipped.

The nullable `Boolean` is never unboxed, so neither expression throws `NullPointerException`.

***

### D01-Q07 – Logical AND Versus Bitwise AND

**Topic:** Boolean operators and evaluation order

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    static boolean check() {
        System.out.println("checked");
        return false;
    }

    public static void main(String[] args) {
        boolean a = false && check();
        boolean b = false & check();
    }
}
```

**Options:**

A. Nothing is printed.

B. `checked` is printed once.

C. `checked` is printed twice.

D. Compilation error

**Correct answer:** B

**Explanation:**

For boolean operands:

* `&&` performs short-circuit logical AND.
* `&` evaluates both operands.

The first expression skips `check()` because its left operand is false. The second expression evaluates both operands, so `check()` executes once.

***

### D01-Q08 – Conditional Operator Numeric Promotion

**Topic:** Conditional operator and type inference

**Difficulty:** Medium

**Question type:** Single-select

What is the inferred type of `result`?

```
public class Main {
    public static void main(String[] args) {
        boolean condition = true;

        var result = condition ? 10 : 20L;

        System.out.println(((Object) result).getClass().getName());
    }
}
```

**Options:**

A. `java.lang.Integer`

B. `java.lang.Long`

C. `java.lang.Number`

D. Compilation error

**Correct answer:** B

**Explanation:**

The conditional operator must determine a common type for its second and third operands.

The first value is `int`, and the second is `long`. The resulting type is `long`.

`var` therefore infers `long`, which is boxed into `Long` when cast to `Object`.

***

### D01-Q09 – Compile-Time String Concatenation

**Topic:** String pool and compile-time constants

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        String first = "Java";
        String second = "Ja" + "va";
        String third = new String("Java");

        System.out.println(first == second);
        System.out.println(first == third);
        System.out.println(first.equals(third));
    }
}
```

**Options:**

A.

```
true
false
true
```

B.

```
false
false
true
```

C.

```
true
true
true
```

D.

```
false
true
false
```

**Correct answer:** A

**Explanation:**

`"Ja" + "va"` is a compile-time constant expression. It is evaluated at compile time and produces the interned string literal `"Java"`.

The `new String()` expression creates a separate object.

The `==` operator compares references, while `equals()` compares character content.

***

### D01-Q10 – Runtime String Concatenation

**Topic:** String concatenation and interning

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        String prefix = "Ja";
        String first = prefix + "va";
        String second = "Java";

        System.out.println(first == second);
        System.out.println(first.equals(second));
        System.out.println(first.intern() == second);
    }
}
```

**Options:**

A.

```
true
true
true
```

B.

```
false
true
true
```

C.

```
false
false
true
```

D.

```
false
true
false
```

**Correct answer:** B

**Explanation:**

`prefix` is not a compile-time constant variable because it is not declared `final`.

The concatenation is therefore performed at runtime. The resulting string has the same content as `"Java"`, but it is not required to be the same object.

`intern()` returns the canonical string from the string pool.

***

### D01-Q11 – String Immutability

**Topic:** String methods and immutability

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        String value = "Java";

        value.concat(" SE");
        value.toUpperCase();

        System.out.println(value);
    }
}
```

**Options:**

A. `JAVA SE`

B. `Java SE`

C. `Java`

D. Compilation error

**Correct answer:** C

**Explanation:**

`String` is immutable. Methods such as `concat()` and `toUpperCase()` return new string instances rather than modifying the original object.

Since neither result is assigned back to `value`, it still refers to `"Java"`.

***

### D01-Q12 – StringBuilder and Reference Sharing

**Topic:** Mutable strings and reference assignment

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        StringBuilder first = new StringBuilder("Java");
        StringBuilder second = first;

        second.append(" 25");

        System.out.println(first);
        System.out.println(second);
        System.out.println(first == second);
    }
}
```

**Options:**

A.

```
Java
Java 25
false
```

B.

```
Java 25
Java 25
true
```

C.

```
Java
Java
false
```

D.

```
Java 25
Java
true
```

**Correct answer:** B

**Explanation:**

Assigning `first` to `second` copies the reference, not the underlying object.

Both variables refer to the same mutable `StringBuilder`. Calling `append()` through either reference changes that shared object.

***

### D01-Q13 – String Replacement Methods

**Topic:** String API and regular expressions

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        String value = "a1b2c3";

        System.out.println(value.replace("1", "X"));
        System.out.println(value.replaceAll("\\d", "X"));
        System.out.println(value.replaceAll("\\d+", "Y"));
    }
}
```

**Options:**

A.

```
aXb2c3
aXbXcX
aYbYcY
```

B.

```
aXbXcX
aXbXcX
aYbYcY
```

C.

```
aXb2c3
aYbYcY
aYbYcY
```

D. Compilation error

**Correct answer:** A

**Explanation:**

`replace()` performs literal character-sequence replacement.

`replaceAll()` interprets its first argument as a regular expression:

* `\\d` matches a digit.
* `\\d+` matches one or more consecutive digits.

In this string, each digit is separated by a letter, so each digit is replaced independently.

***

### D01-Q14 – Unicode Whitespace and String Methods

**Topic:** String whitespace handling

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        String value = "\u2003Java\u2003";

        System.out.println(value.trim().equals("Java"));
        System.out.println(value.strip().equals("Java"));
        System.out.println(value.isBlank());
    }
}
```

**Options:**

A.

```
true
true
false
```

B.

```
false
true
false
```

C.

```
false
false
false
```

D.

```
true
false
true
```

**Correct answer:** B

**Explanation:**

`\u2003` represents an EM SPACE character.

`trim()` removes characters with code points up to U+0020. It does not remove this Unicode whitespace character.

`strip()` uses Unicode whitespace handling based on `Character.isWhitespace()`, so it removes the EM SPACE characters.

`isBlank()` returns false because the string contains `"Java"`.

***

### D01-Q15 – String Lines and Trailing Line Terminators

**Topic:** String lines API

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        String value = "Java\nSE\n";

        System.out.println(value.lines().count());
    }
}
```

**Options:**

A. `1`

B. `2`

C. `3`

D. Compilation error

**Correct answer:** B

**Explanation:**

`String.lines()` returns a stream of lines separated by line terminators.

A trailing line terminator does not create an additional empty line. The string contains two lines: `"Java"` and `"SE"`.

***

### D01-Q16 – BigDecimal Construction

**Topic:** BigDecimal precision

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        BigDecimal first = new BigDecimal(0.1);
        BigDecimal second = new BigDecimal("0.1");

        System.out.println(first.equals(second));
        System.out.println(first.compareTo(second) > 0);
    }
}
```

**Options:**

A.

```
true
false
```

B.

```
false
true
```

C.

```
false
false
```

D.

```
true
true
```

**Correct answer:** B

**Explanation:**

A `double` cannot represent decimal `0.1` exactly in binary floating-point.

`new BigDecimal(0.1)` captures the exact decimal representation of the already approximated binary value.

`new BigDecimal("0.1")` constructs the exact decimal value represented by the string.

The first value is slightly greater than the second. Therefore, `equals()` returns false and `compareTo()` returns a positive value.

***

### D01-Q17 – BigDecimal equals Versus compareTo

**Topic:** BigDecimal comparison semantics

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        BigDecimal first = new BigDecimal("10.0");
        BigDecimal second = new BigDecimal("10.00");

        System.out.println(first.equals(second));
        System.out.println(first.compareTo(second) == 0);
    }
}
```

**Options:**

A.

```
true
true
```

B.

```
false
true
```

C.

```
false
false
```

D.

```
true
false
```

**Correct answer:** B

**Explanation:**

`BigDecimal` stores an unscaled value and a scale.

`10.0` has scale 1, while `10.00` has scale 2.

`equals()` considers both numerical value and scale. `compareTo()` compares numerical magnitude, so the two values compare as equal.

***

### D01-Q18 – BigDecimal Division

**Topic:** BigDecimal arithmetic and rounding

**Difficulty:** Hard

**Question type:** Single-select

What happens when this code executes?

```
import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        BigDecimal result = new BigDecimal("10")
                .divide(new BigDecimal("3"));

        System.out.println(result);
    }
}
```

**Options:**

A. Prints `3.333333333333333333`

B. Prints `3.33`

C. Throws `ArithmeticException`

D. Throws `NumberFormatException`

**Correct answer:** C

**Explanation:**

The `divide(BigDecimal)` overload requires an exact result.

The decimal expansion of 10 divided by 3 is non-terminating, so it cannot be represented as a finite decimal value without rounding.

The method throws `ArithmeticException`.

A scale and rounding mode can be supplied:

```
BigDecimal result = new BigDecimal("10")
        .divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP);
```

***

### D01-Q19 – Math.round with Negative Values

**Topic:** Math API and rounding

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        System.out.println(Math.round(2.5));
        System.out.println(Math.round(-2.5));
        System.out.println(Math.floor(-2.5));
        System.out.println(Math.ceil(-2.5));
    }
}
```

**Options:**

A.

```
3
-3
-3.0
-2.0
```

B.

```
3
-2
-3.0
-2.0
```

C.

```
2
-2
-2.0
-3.0
```

D.

```
3
-3
-2.0
-3.0
```

**Correct answer:** B

**Explanation:**

`Math.round(double)` is equivalent to applying:

```
(long) Math.floor(value + 0.5d)
```

Therefore, `Math.round(2.5)` returns 3, while `Math.round(-2.5)` returns -2.

`Math.floor()` returns the greatest integer less than or equal to its argument. `Math.ceil()` returns the smallest integer greater than or equal to its argument.

***

### D01-Q20 – Exact Arithmetic Methods

**Topic:** Math exact arithmetic methods

**Difficulty:** Medium

**Question type:** Single-select

What happens when this code executes?

```
public class Main {
    public static void main(String[] args) {
        int value = Integer.MAX_VALUE;

        System.out.println(value + 1);
        System.out.println(Math.addExact(value, 1));
    }
}
```

**Options:**

A. Both statements print the same negative value.

B. Both statements throw `ArithmeticException`.

C. The first statement prints a negative value; the second throws `ArithmeticException`.

D. Compilation error

**Correct answer:** C

**Explanation:**

Normal integer addition silently overflows and produces `Integer.MIN_VALUE`.

`Math.addExact()` checks for overflow and throws `ArithmeticException` when the result cannot be represented by the target type.

Other exact arithmetic methods include `subtractExact()`, `multiplyExact()`, `incrementExact()`, `decrementExact()` and `negateExact()`.

***

### D01-Q21 – NaN Comparisons

**Topic:** Floating-point special values

**Difficulty:** Hard

**Question type:** Multiple-select

Which statements about `NaN` are correct?

```
double value = Double.NaN;
```

**Options:**

A. `value == value` evaluates to `true`.

B. `value != value` evaluates to `true`.

C. `value > 100` evaluates to `false`.

D. `value < 100` evaluates to `true`.

E. `Double.isNaN(value)` evaluates to `true`.

**Correct answers:** B, C, E

**Explanation:**

For comparisons involving `NaN`:

* Equality is false, including comparison with itself.
* Inequality is true.
* Greater-than and less-than comparisons are false.
* `Double.isNaN()` identifies a NaN value.

Do not use `==` to check whether a floating-point value is NaN.

***

### D01-Q22 – LocalDate Immutability

**Topic:** Date and Time API immutability

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
import java.time.LocalDate;

public class Main {
    public static void main(String[] args) {
        LocalDate date = LocalDate.of(2025, 1, 31);

        date.plusDays(1);

        System.out.println(date);
    }
}
```

**Options:**

A. `2025-02-01`

B. `2025-01-31`

C. `2025-03-03`

D. Compilation error

**Correct answer:** B

**Explanation:**

Classes such as `LocalDate`, `LocalTime`, `LocalDateTime`, `Instant` and `ZonedDateTime` are immutable.

`plusDays()` returns a new `LocalDate`; it does not modify the original object.

The returned value is ignored in this example.

***

### D01-Q23 – Period Versus Duration Across Daylight Saving Time

**Topic:** Period, Duration and time zones

**Difficulty:** Hard

**Question type:** Single-select

Assume the time zone `Europe/Paris` observes daylight saving time and clocks move forward on 30 March 2025.

What is the output?

```
import java.time.Duration;
import java.time.Period;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class Main {
    public static void main(String[] args) {
        ZonedDateTime start =
                ZonedDateTime.of(
                        2025, 3, 29, 12, 0, 0, 0,
                        ZoneId.of("Europe/Paris"));

        ZonedDateTime periodResult =
                start.plus(Period.ofDays(1));

        ZonedDateTime durationResult =
                start.plus(Duration.ofHours(24));

        System.out.println(periodResult);
        System.out.println(durationResult);
    }
}
```

**Options:**

A.

```
2025-03-30T12:00+02:00[Europe/Paris]
2025-03-30T12:00+02:00[Europe/Paris]
```

B.

```
2025-03-30T12:00+02:00[Europe/Paris]
2025-03-30T13:00+02:00[Europe/Paris]
```

C.

```
2025-03-30T13:00+02:00[Europe/Paris]
2025-03-30T12:00+02:00[Europe/Paris]
```

D.

```
2025-03-30T12:00+01:00[Europe/Paris]
2025-03-30T13:00+01:00[Europe/Paris]
```

**Correct answer:** B

**Explanation:**

`Period` represents a date-based amount of time. Adding one calendar day preserves the local clock time where possible.

`Duration` represents an elapsed amount of time. Twenty-four elapsed hours cross the daylight-saving transition, resulting in a local time of 13:00.

The UTC offset changes from +01:00 to +02:00 during the transition.

***

### D01-Q24 – Instant Versus LocalDateTime

**Topic:** Instant and local date-time semantics

**Difficulty:** Medium

**Question type:** Single-select

Which statement is correct?

**Options:**

A. `LocalDateTime` always represents a globally unique instant.

B. `Instant` stores a date, local time and time-zone identifier.

C. `Instant` represents a point on the UTC timeline, whereas `LocalDateTime` has no time-zone or offset information.

D. `LocalDateTime` automatically adjusts when daylight-saving rules change.

**Correct answer:** C

**Explanation:**

`Instant` represents a point on the global timeline.

`LocalDateTime` represents a local calendar date and clock time without an offset or time zone. It therefore does not identify a unique global moment.

Use `ZonedDateTime` to associate a local date-time with a time zone.

***

### D01-Q25 – DateTimeFormatter Pattern Differences

**Topic:** Date formatting patterns

**Difficulty:** Hard

**Question type:** Single-select

Which statement about the following pattern symbols is correct?

```
DateTimeFormatter formatter =
        DateTimeFormatter.ofPattern("yyyy-MM-dd");
```

**Options:**

A. `yyyy` represents the proleptic year, while `uuuu` represents the year-of-era.

B. `yyyy` represents the year-of-era, while `uuuu` represents the proleptic year.

C. `yyyy` and `uuuu` are always interchangeable in every parsing scenario.

D. Both patterns represent the week-based year.

**Correct answer:** B

**Explanation:**

The `DateTimeFormatter` pattern symbols have distinct meanings:

* `y` represents year-of-era.
* `u` represents the proleptic year.
* `Y` represents the week-based year.

For strict ISO-style date parsing, `uuuu-MM-dd` is often preferable when working with the proleptic year.

***

### D01-Q26 – Date Parsing and Invalid Calendar Dates

**Topic:** LocalDate parsing

**Difficulty:** Medium

**Question type:** Single-select

What happens when this code executes?

```
import java.time.LocalDate;

public class Main {
    public static void main(String[] args) {
        LocalDate date = LocalDate.parse("2025-02-29");
        System.out.println(date);
    }
}
```

**Options:**

A. Prints `2025-02-28`

B. Prints `2025-03-01`

C. Throws `DateTimeParseException`

D. Throws `NullPointerException`

**Correct answer:** C

**Explanation:**

2025 is not a leap year, so February has only 28 days.

`LocalDate.parse()` rejects invalid calendar dates. It does not automatically adjust an invalid day to the end of the month.

***

### D01-Q27 – Date Arithmetic at Month Boundaries

**Topic:** LocalDate month arithmetic

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.time.LocalDate;

public class Main {
    public static void main(String[] args) {
        LocalDate date = LocalDate.of(2025, 1, 31);

        System.out.println(date.plusMonths(1));
        System.out.println(date.plusDays(30));
    }
}
```

**Options:**

A.

```
2025-02-28
2025-03-02
```

B.

```
2025-03-03
2025-03-02
```

C.

```
2025-02-28
2025-02-28
```

D.

```
2025-03-01
2025-03-02
```

**Correct answer:** A

**Explanation:**

`plusMonths(1)` attempts to move to the same day in the next month. Since February 2025 has no 31st day, Java adjusts to the last valid day: February 28.

Adding 30 days is a different operation and produces March 2.

***

### D01-Q28 – DateTimeFormatter Immutability and Thread Safety

**Topic:** DateTimeFormatter API characteristics

**Difficulty:** Medium

**Question type:** Multiple-select

Which statements about `DateTimeFormatter` are correct?

**Options:**

A. `DateTimeFormatter` instances are immutable.

B. `DateTimeFormatter` instances are thread-safe.

C. A formatter can be shared safely between multiple threads.

D. Every formatter must be created separately for each parsing operation.

E. A formatter automatically uses the system default time zone for every temporal value.

**Correct answers:** A, B, C

**Explanation:**

`DateTimeFormatter` is immutable and thread-safe, so a single instance can be shared between threads without synchronization.

A formatter does not automatically attach a time zone to every temporal value. Zone behaviour depends on the formatter configuration and the temporal object being formatted or parsed.

***

### D01-Q29 – Boolean Wrapper Unboxing

**Topic:** Autounboxing and null values

**Difficulty:** Hard

**Question type:** Single-select

What happens when this code executes?

```
public class Main {
    public static void main(String[] args) {
        Boolean first = Boolean.TRUE;
        Boolean second = null;

        if (first && second) {
            System.out.println("A");
        } else {
            System.out.println("B");
        }
    }
}
```

**Options:**

A. Prints `A`

B. Prints `B`

C. Throws `NullPointerException`

D. Compilation error

**Correct answer:** C

**Explanation:**

The first operand is `Boolean.TRUE`, which is unboxed to `true`.

Because the first operand is true, `&&` must evaluate the second operand. Unboxing `null` to primitive `boolean` throws `NullPointerException`.

Short-circuit evaluation skips the second operand only when the first operand already determines the result.

***

### D01-Q30 – Numeric Wrapper Comparison and Unboxing

**Topic:** Wrapper equality and numeric promotion

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        Integer first = 100;
        Long second = 100L;

        System.out.println(first.equals(second));
        System.out.println(first.intValue() == second.intValue());
        System.out.println(first.longValue() == second.longValue());
    }
}
```

**Options:**

A.

```
true
true
true
```

B.

```
false
true
true
```

C.

```
false
false
true
```

D.

```
true
false
false
```

**Correct answer:** B

**Explanation:**

`Integer.equals()` returns false when compared with a `Long`, even if their numerical values are equal.

The second and third expressions explicitly extract primitive values. The primitive numeric comparisons evaluate to true.

***

## Domain 2 – Implementing Program Flow Control Using Decision and Looping Constructs

### D02-Q01 – Switch Statement Fall-Through

**Topic:** Traditional switch statements

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        int result = 0;

        switch (2) {
            case 1:
                result += 1;
            case 2:
                result += 2;
            case 3:
                result += 3;
                break;
            default:
                result += 10;
        }

        System.out.println(result);
    }
}
```

**Options:**

A. `2`

B. `3`

C. `5`

D. `15`

**Correct answer:** C

**Explanation:**

Traditional switch labels use fall-through unless execution is stopped by `break`, `return`, `throw` or another control-flow transfer.

Execution begins at `case 2`, adds 2, then continues into `case 3` and adds 3. The `break` exits the switch.

***

### D02-Q02 – Switch Expression and Yield

**Topic:** Switch expressions

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        int number = 2;

        int result = switch (number) {
            case 1 -> 10;
            case 2, 3 -> {
                int value = number * 5;
                yield value + 1;
            }
            default -> 0;
        };

        System.out.println(result);
    }
}
```

**Options:**

A. `10`

B. `11`

C. `15`

D. Compilation error

**Correct answer:** B

**Explanation:**

The arrow rule for `case 2, 3` executes a block.

A switch expression block must produce a value using `yield`, unless it completes abruptly by throwing an exception.

Here, `number * 5` is 10 and the yielded value is 11.

***

### D02-Q03 – Null in a Traditional Switch

**Topic:** Switch behaviour with reference types

**Difficulty:** Hard

**Question type:** Single-select

What happens when this code executes?

```
public class Main {
    public static void main(String[] args) {
        String value = null;

        switch (value) {
            case "JAVA":
                System.out.println("Java");
                break;
            default:
                System.out.println("Other");
        }
    }
}
```

**Options:**

A. Prints `Java`

B. Prints `Other`

C. Throws `NullPointerException`

D. Compilation error

**Correct answer:** C

**Explanation:**

A traditional switch statement using a `String` selector does not accept a null selector. Evaluating the switch with a null value throws `NullPointerException`.

Pattern matching switch supports explicit null handling:

```
switch (value) {
    case null -> System.out.println("Null");
    case "JAVA" -> System.out.println("Java");
    default -> System.out.println("Other");
}
```

***

### D02-Q04 – Labelled Continue

**Topic:** Nested loops and labelled statements

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        int count = 0;

        outer:
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (j == 2) {
                    continue outer;
                }
                count++;
            }
        }

        System.out.println(count);
    }
}
```

**Options:**

A. `1`

B. `3`

C. `6`

D. `9`

**Correct answer:** B

**Explanation:**

`continue outer` skips the remainder of the current outer-loop iteration and starts the next outer-loop iteration.

For every value of `i`, the inner loop increments `count` once when `j == 1`. When `j == 2`, control moves to the next outer iteration.

The count is therefore 3.

***

### D02-Q05 – Pattern Variable Scope After a Return

**Topic:** Pattern matching for instanceof

**Difficulty:** Hard

**Question type:** Single-select

Which statement about this code is correct?

```
public class Main {
    static void printLength(Object value) {
        if (!(value instanceof String text)) {
            return;
        }

        System.out.println(text.length());
    }
}
```

**Options:**

A. Compilation error because `text` is declared inside the `if`.

B. Compilation error because a pattern variable cannot be used after an `if`.

C. Compiles successfully because the branch where `text` is not matched exits the method.

D. Runtime `ClassCastException` if `value` is not a string.

**Correct answer:** C

**Explanation:**

Java uses flow scoping for pattern variables.

When the condition is false, `value` must have matched the `String` pattern. If it does not match, the method returns.

Consequently, after the `if` statement, `text` is definitely matched and is in scope.

***

### D02-Q06 – For Loop Evaluation Order

**Topic:** Traditional for loops

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 3; System.out.print(i++)) {
        }
    }
}
```

**Options:**

A. `012`

B. `123`

C. `0123`

D. Infinite loop

**Correct answer:** A

**Explanation:**

A traditional `for` loop executes:

1. Initialization once.
2. Condition before each iteration.
3. Body.
4. Update expression.
5. Repeats from the condition.

The body is empty. The update expression prints the current value and then increments `i`. The printed values are 0, 1 and 2.

***

### D02-Q07 – Enhanced For Loop and Primitive Variables

**Topic:** Enhanced for loop

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        int[] values = {1, 2, 3};

        for (int value : values) {
            value *= 2;
        }

        System.out.println(java.util.Arrays.toString(values));
    }
}
```

**Options:**

A. `[2, 4, 6]`

B. `[1, 2, 3]`

C. `[1, 4, 9]`

D. Compilation error

**Correct answer:** B

**Explanation:**

For an array of primitive values, the enhanced for loop variable receives a copy of each element's value.

Changing the local variable does not modify the original array element.

To update the array, use an indexed loop.

***

### D02-Q08 – Unreachable Statements

**Topic:** Reachability rules

**Difficulty:** Hard

**Question type:** Single-select

Which code snippet fails to compile?

**Options:**

A.

```
while (true) {
    break;
}
System.out.println("Done");
```

B.

```
while (true) {
}
System.out.println("Done");
```

C.

```
for (;;) {
    break;
}
System.out.println("Done");
```

D.

```
do {
    break;
} while (true);
System.out.println("Done");
```

**Correct answer:** B

**Explanation:**

Java defines specific compile-time reachability rules.

A `while (true)` statement with no reachable `break` that exits the loop is treated as unable to complete normally. The statement following it is unreachable, causing a compilation error.

In the other examples, the loop can complete normally because of a `break`.

***

### D02-Q09 – Do-While Execution

**Topic:** Do-while loops

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
public class Main {
    public static void main(String[] args) {
        int value = 5;

        do {
            System.out.println(value);
            value++;
        } while (value < 5);
    }
}
```

**Options:**

A. Nothing is printed.

B. `5`

C. `5 6`

D. Infinite loop

**Correct answer:** B

**Explanation:**

A `do-while` loop evaluates its condition after executing the body.

The body therefore executes at least once, even when its condition is initially false.

***

### D02-Q10 – Pattern Matching in Switch

**Topic:** Pattern matching switch and guarded patterns

**Difficulty:** Hard

**Question type:** Single-select

Assume the following code runs on Java 25. What is the output?

```
public class Main {
    static String describe(Object value) {
        return switch (value) {
            case null -> "Null";
            case String text when text.isBlank() -> "Blank";
            case String text -> "Text: " + text;
            case Integer number -> "Number: " + number;
            default -> "Other";
        };
    }

    public static void main(String[] args) {
        System.out.println(describe("   "));
        System.out.println(describe(25));
        System.out.println(describe(null));
    }
}
```

**Options:**

A.

```
Text:
Number: 25
Null
```

B.

```
Blank
Number: 25
Null
```

C. Compilation error because `case null` is not supported.

D. Compilation error because two `String` patterns are present.

**Correct answer:** B

**Explanation:**

Pattern matching switch supports type patterns, guarded patterns and explicit null handling.

The first string matches the guarded pattern because `isBlank()` returns true.

The integer matches the `Integer` pattern, and the null value matches `case null`.

The guarded string case must precede the general string case because the general case would otherwise make it unreachable.

***

## Domain 3 – Applying Object-Oriented Principles in Java Programs

### D03-Q01 – Overload Resolution and Widening Versus Boxing

**Topic:** Method overloading

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    static void display(long value) {
        System.out.println("long");
    }

    static void display(Integer value) {
        System.out.println("Integer");
    }

    public static void main(String[] args) {
        int number = 10;
        display(number);
    }
}
```

**Options:**

A. `long`

B. `Integer`

C. Compilation error due to ambiguity.

D. Runtime exception

**Correct answer:** A

**Explanation:**

Overload resolution prefers applicable methods using strict invocation conversions before considering boxing and unboxing.

Converting `int` to `long` is a widening primitive conversion and is applicable in an earlier overload-resolution phase than boxing `int` to `Integer`.

Therefore, `display(long)` is selected.

***

### D03-Q02 – Static Method Hiding and Instance Method Overriding

**Topic:** Static methods and polymorphism

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
class Parent {
    static void show() {
        System.out.println("Parent static");
    }

    void print() {
        System.out.println("Parent instance");
    }
}

class Child extends Parent {
    static void show() {
        System.out.println("Child static");
    }

    @Override
    void print() {
        System.out.println("Child instance");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent value = new Child();

        value.show();
        value.print();
    }
}
```

**Options:**

A.

```
Parent static
Parent instance
```

B.

```
Child static
Child instance
```

C.

```
Parent static
Child instance
```

D.

```
Child static
Parent instance
```

**Correct answer:** C

**Explanation:**

Static methods are hidden, not overridden. The static method selected is based on the compile-time reference type, which is `Parent`.

Instance methods use dynamic dispatch. The actual object is a `Child`, so the overridden `Child.print()` executes.

***

### D03-Q03 – Field Hiding Versus Method Overriding

**Topic:** Field access and runtime dispatch

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
class Parent {
    int value = 10;

    void display() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    int value = 20;

    @Override
    void display() {
        System.out.println("Child");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent reference = new Child();

        System.out.println(reference.value);
        reference.display();
    }
}
```

**Options:**

A.

```
10
Parent
```

B.

```
20
Child
```

C.

```
10
Child
```

D.

```
20
Parent
```

**Correct answer:** C

**Explanation:**

Fields are hidden rather than overridden. Field access is resolved using the compile-time type of the reference.

The method is an overridden instance method, so runtime dispatch invokes `Child.display()`.

***

### D03-Q04 – Object Initialization Order

**Topic:** Constructor and initialization order

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
class Parent {
    int value = print("Parent field");

    {
        print("Parent block");
    }

    Parent() {
        print("Parent constructor");
    }

    int print(String text) {
        System.out.println(text);
        return 1;
    }
}

class Child extends Parent {
    int value = print("Child field");

    {
        print("Child block");
    }

    Child() {
        print("Child constructor");
    }
}

public class Main {
    public static void main(String[] args) {
        new Child();
    }
}
```

**Options:**

A.

```
Parent field
Parent block
Parent constructor
Child field
Child block
Child constructor
```

B.

```
Child field
Child block
Parent field
Parent block
Parent constructor
Child constructor
```

C.

```
Parent constructor
Parent field
Parent block
Child constructor
Child field
Child block
```

D.

```
Parent field
Child field
Parent block
Child block
Parent constructor
Child constructor
```

**Correct answer:** A

**Explanation:**

During instance creation:

1. The superclass instance initialization runs first.
2. Superclass instance field initializers and instance initializer blocks execute in textual order.
3. The superclass constructor body executes.
4. Subclass instance field initializers and initializer blocks execute in textual order.
5. The subclass constructor body executes.

***

### D03-Q05 – Constructor Overloading and this()

**Topic:** Constructor chaining

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
class Example {
    Example() {
        this(10);
        System.out.println("Default");
    }

    Example(int value) {
        System.out.println(value);
    }
}

public class Main {
    public static void main(String[] args) {
        new Example();
    }
}
```

**Options:**

A.

```
Default
10
```

B.

```
10
Default
```

C. Compilation error because `this()` must be the first statement.

D. Runtime exception

**Correct answer:** B

**Explanation:**

An explicit constructor invocation using `this()` delegates to another constructor in the same class.

The delegated constructor runs first. After it completes, execution continues with the remaining statements in the calling constructor.

Java 25 also supports flexible constructor bodies, allowing certain statements before an explicit constructor invocation. The restrictions on the constructor prologue still apply; the `this()` invocation cannot be used as a general replacement for constructor chaining.

***

### D03-Q06 – Interface Default Method Conflict

**Topic:** Interface inheritance

**Difficulty:** Hard

**Question type:** Single-select

Which class declaration compiles successfully?

```
interface First {
    default void execute() {
        System.out.println("First");
    }
}

interface Second {
    default void execute() {
        System.out.println("Second");
    }
}
```

**Options:**

A.

```
class Service implements First, Second {
}
```

B.

```
class Service implements First, Second {
    public void execute() {
        First.super.execute();
    }
}
```

C.

```
abstract class Service implements First, Second {
}
```

D. Both A and C

**Correct answer:** D

**Explanation:**

A concrete class implementing two interfaces with conflicting default methods must resolve the conflict by overriding the method.

An abstract class can leave the conflict unresolved because it is not required to provide an implementation.

The concrete implementation in option B explicitly selects the `First` interface implementation.

**Correction to the options:** Option D should not be selected because it includes A, which does not compile for a concrete class. The correct answer is **B and C**.

***

### D03-Q07 – Covariant Return Types

**Topic:** Method overriding

**Difficulty:** Medium

**Question type:** Single-select

Which declaration is a valid override?

```
class Parent {
    Number getValue() {
        return 10;
    }
}
```

**Options:**

A.

```
class Child extends Parent {
    Integer getValue() {
        return 20;
    }
}
```

B.

```
class Child extends Parent {
    Object getValue() {
        return 20;
    }
}
```

C.

```
class Child extends Parent {
    String getValue() {
        return "20";
    }
}
```

D.

```
class Child extends Parent {
    int getValue() {
        return 20;
    }
}
```

**Correct answer:** A

**Explanation:**

An overriding method may return a subtype of the return type declared by the overridden method.

`Integer` is a subtype of `Number`, so the override is valid.

`Object` is too general, `String` is unrelated, and primitive `int` cannot be used as a covariant return type for `Number`.

***

### D03-Q08 – Sealed Class Inheritance Rules

**Topic:** Sealed classes

**Difficulty:** Hard

**Question type:** Single-select

Consider the following declaration:

```
sealed class Shape permits Circle, Rectangle {
}

class Circle extends Shape {
}

final class Rectangle extends Shape {
}
```

What happens?

**Options:**

A. Compiles successfully.

B. Compilation error because `Circle` must declare `final`, `sealed` or `non-sealed`.

C. Compilation error because a sealed class cannot permit final subclasses.

D. Runtime `ClassCastException`

**Correct answer:** B

**Explanation:**

Every direct permitted subclass of a sealed class must explicitly declare one of these modifiers:

* `final`
* `sealed`
* `non-sealed`

`Rectangle` is valid because it is final. `Circle` is invalid because it does not declare one of the required modifiers.

***

### D03-Q09 – Record Compact Constructor

**Topic:** Records and canonical constructors

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
record User(String name) {
    User {
        name = name.trim();
    }
}

public class Main {
    public static void main(String[] args) {
        User user = new User("  Java  ");
        System.out.println(user.name());
    }
}
```

**Options:**

A. `Java`

B. `Java`

C. Compilation error

D. Runtime exception

**Correct answer:** B

**Explanation:**

A compact record constructor allows validation and normalization of component parameters.

The implicit assignment to record fields occurs after the compact constructor body completes. Reassigning the constructor parameter therefore changes the value assigned to the corresponding component field.

***

### D03-Q10 – Record Equality and Object Identity

**Topic:** Record equals and reference identity

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
record Point(int x, int y) {
}

public class Main {
    public static void main(String[] args) {
        Point first = new Point(10, 20);
        Point second = new Point(10, 20);

        System.out.println(first == second);
        System.out.println(first.equals(second));
    }
}
```

**Options:**

A.

```
true
true
```

B.

```
false
true
```

C.

```
false
false
```

D.

```
true
false
```

**Correct answer:** B

**Explanation:**

Each `new` expression creates a distinct record instance, so reference equality is false.

Records automatically implement value-based `equals()` and `hashCode()` using their components. Since both components match, `equals()` returns true.

***

## Domain 4 – Implementing Exception Handling in Java Applications

### D04-Q01 – Catch Block Ordering

**Topic:** Checked exceptions and catch hierarchy

**Difficulty:** Hard

**Question type:** Single-select

What happens when this code is compiled?

```
import java.io.IOException;

public class Main {
    public static void main(String[] args) {
        try {
            throw new IOException();
        } catch (Exception e) {
            System.out.println("Exception");
        } catch (IOException e) {
            System.out.println("IOException");
        }
    }
}
```

**Options:**

A. Compiles and prints `IOException`.

B. Compiles and prints `Exception`.

C. Compilation error because the second catch is unreachable.

D. Runtime `IOException`

**Correct answer:** C

**Explanation:**

`IOException` is a subclass of `Exception`.

The first catch block can catch an `IOException`, so the second catch block is unreachable.

More specific exception types must be caught before their broader supertypes.

***

### D04-Q02 – Return From Finally

**Topic:** Finally block execution

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
public class Main {
    static int calculate() {
        try {
            return 10;
        } finally {
            return 20;
        }
    }

    public static void main(String[] args) {
        System.out.println(calculate());
    }
}
```

**Options:**

A. `10`

B. `20`

C. Compilation error

D. Runtime exception

**Correct answer:** B

**Explanation:**

The `finally` block executes before the method actually returns.

A return from `finally` overrides a pending return from the `try` block. Although legal, returning from `finally` is generally discouraged because it can hide exceptions and change control flow unexpectedly.

***

### D04-Q03 – Try-With-Resources Close Order

**Topic:** AutoCloseable and resource management

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
class Resource implements AutoCloseable {
    private final String name;

    Resource(String name) {
        this.name = name;
    }

    public void close() {
        System.out.println("close " + name);
    }
}

public class Main {
    public static void main(String[] args) {
        try (
            Resource first = new Resource("A");
            Resource second = new Resource("B")
        ) {
            System.out.println("body");
        }
    }
}
```

**Options:**

A.

```
body
close A
close B
```

B.

```
body
close B
close A
```

C.

```
close A
close B
body
```

D. Compilation error

**Correct answer:** B

**Explanation:**

Resources are closed in the reverse order of their initialization.

`first` is initialized before `second`, so `second` is closed first, followed by `first`.

***

### D04-Q04 – Suppressed Exceptions

**Topic:** Try-with-resources exception handling

**Difficulty:** Hard

**Question type:** Single-select

Consider the following code:

```
class Resource implements AutoCloseable {
    private final String name;

    Resource(String name) {
        this.name = name;
    }

    public void close() {
        throw new IllegalStateException(name);
    }
}

public class Main {
    public static void main(String[] args) {
        try (
            Resource first = new Resource("A");
            Resource second = new Resource("B")
        ) {
            throw new RuntimeException("Body");
        } catch (RuntimeException e) {
            System.out.println(e.getMessage());
            System.out.println(e.getSuppressed().length);
            System.out.println(e.getSuppressed()[0].getMessage());
        }
    }
}
```

**Options:**

A.

```
Body
2
B
```

B.

```
B
2
Body
```

C.

```
Body
0
```

D. The second close exception replaces the body exception.

**Correct answer:** A

**Explanation:**

The exception thrown by the try body is the primary exception.

Resources close in reverse order. Closing `second` throws an exception, which is recorded as suppressed. Closing `first` throws another exception, also recorded as suppressed.

The primary exception remains the `RuntimeException("Body")`.

***

### D04-Q05 – Multi-Catch Restrictions

**Topic:** Multi-catch

**Difficulty:** Medium

**Question type:** Single-select

Which catch declaration is invalid?

**Options:**

A.

```
catch (IOException | SQLException e) {
}
```

B.

```
catch (RuntimeException | IOException e) {
}
```

C.

```
catch (Exception | IOException e) {
}
```

D.

```
catch (FileNotFoundException | SQLException e) {
}
```

**Correct answer:** C

**Explanation:**

A multi-catch cannot contain alternatives where one type is a subtype of another.

`IOException` is already covered by `Exception`, so the alternatives overlap.

The other pairs are unrelated exception types.

***

### D04-Q06 – Throwing Null

**Topic:** Throw statement and NullPointerException

**Difficulty:** Medium

**Question type:** Single-select

What happens when this code executes?

```
public class Main {
    public static void main(String[] args) {
        RuntimeException exception = null;
        throw exception;
    }
}
```

**Options:**

A. Nothing happens.

B. Throws the original null reference as an exception.

C. Throws `NullPointerException`.

D. Compilation error.

**Correct answer:** C

**Explanation:**

A `throw` statement requires a non-null exception reference at runtime.

Throwing a null reference results in `NullPointerException`.

***

### D04-Q07 – Overriding and Checked Exceptions

**Topic:** Exception rules in overriding

**Difficulty:** Hard

**Question type:** Single-select

Which subclass method is a valid override?

```
import java.io.IOException;

class Parent {
    void load() throws IOException {
    }
}
```

**Options:**

A.

```
class Child extends Parent {
    @Override
    void load() throws Exception {
    }
}
```

B.

```
class Child extends Parent {
    @Override
    void load() throws java.io.FileNotFoundException {
    }
}
```

C.

```
class Child extends Parent {
    @Override
    void load() throws Throwable {
    }
}
```

D.

```
class Child extends Parent {
    @Override
    void load() throws InterruptedException {
    }
}
```

**Correct answer:** B

**Explanation:**

An overriding method cannot introduce broader checked exceptions than the overridden method declares.

It may declare the same checked exception, a narrower checked exception, or no checked exception.

`FileNotFoundException` is a subtype of `IOException`, so option B is valid.

***

### D04-Q08 – Exception Thrown From Finally

**Topic:** Exception replacement

**Difficulty:** Hard

**Question type:** Single-select

What is caught?

```
public class Main {
    public static void main(String[] args) {
        try {
            try {
                throw new IllegalArgumentException("Original");
            } finally {
                throw new IllegalStateException("Finally");
            }
        } catch (RuntimeException e) {
            System.out.println(e.getClass().getSimpleName());
            System.out.println(e.getMessage());
        }
    }
}
```

**Options:**

A.

```
IllegalArgumentException
Original
```

B.

```
IllegalStateException
Finally
```

C.

```
RuntimeException
Original
```

D. Both exceptions are automatically suppressed.

**Correct answer:** B

**Explanation:**

An exception thrown from `finally` replaces an exception already in flight from the `try` block.

The `IllegalArgumentException` is not automatically added as a suppressed exception. Suppression is handled automatically by try-with-resources, not by an ordinary `finally` block.

***

### D04-Q09 – Precise Rethrow

**Topic:** Exception analysis and rethrow

**Difficulty:** Hard

**Question type:** Single-select

What happens when this code is compiled?

```
import java.io.IOException;

public class Main {
    static void process() throws IOException {
        try {
            if (System.currentTimeMillis() > 0) {
                throw new IOException();
            }
        } catch (Exception e) {
            throw e;
        }
    }
}
```

**Options:**

A. Compilation error because `process()` must declare `throws Exception`.

B. Compiles because the compiler determines that the try block can throw only `IOException`.

C. Compilation error because checked exceptions cannot be rethrown.

D. Runtime `ClassCastException`

**Correct answer:** B

**Explanation:**

Java supports precise rethrow analysis.

Although the catch parameter is declared as `Exception`, the compiler can determine the checked exception types that can actually be thrown by the try block.

Here, the only checked exception thrown by the try block is `IOException`, so declaring `throws IOException` is sufficient.

***

### D04-Q10 – Checked Versus Unchecked Exceptions

**Topic:** Exception hierarchy

**Difficulty:** Medium

**Question type:** Multiple-select

Which statements are correct?

**Options:**

A. `RuntimeException` is a subclass of `Exception`.

B. `Error` is a subclass of `Exception`.

C. Checked exceptions must be caught or declared, subject to the Java language rules.

D. `NullPointerException` is a checked exception.

E. `IOException` is a checked exception.

**Correct answers:** A, C, E

**Explanation:**

`RuntimeException` and its subclasses are unchecked exceptions.

`Error` and its subclasses are also unchecked, but `Error` is not a subclass of `Exception`.

`NullPointerException` is unchecked, while `IOException` is checked.

***

## Domain 5 – Using Arrays and Collections to Store and Retrieve Data

### D05-Q01 – Array Covariance and ArrayStoreException

**Topic:** Array covariance

**Difficulty:** Hard

**Question type:** Single-select

What happens when this code executes?

```
public class Main {
    public static void main(String[] args) {
        Number[] values = new Integer[3];

        values[0] = 10;
        values[1] = 20.5;
    }
}
```

**Options:**

A. Compilation error on the array declaration.

B. Compilation error on the second assignment.

C. Runtime `ArrayStoreException` on the second assignment.

D. Both assignments succeed.

**Correct answer:** C

**Explanation:**

Arrays are covariant, so an `Integer[]` can be assigned to a `Number[]` reference.

However, the runtime array type remains `Integer[]`. Assigning a `Double` to it causes `ArrayStoreException`.

This is one reason generic parameterized types are invariant.

***

### D05-Q02 – Generic Invariance

**Topic:** Generics and type compatibility

**Difficulty:** Medium

**Question type:** Single-select

Which assignment compiles?

```
List<Integer> integers = new ArrayList<>();
```

**Options:**

A.

```
List<Number> numbers = integers;
```

B.

```
List<? extends Number> numbers = integers;
```

C.

```
List<Double> numbers = integers;
```

D.

```
ArrayList<Number> numbers = integers;
```

**Correct answer:** B

**Explanation:**

Generic types are invariant. `List<Integer>` is not a subtype of `List<Number>`, even though `Integer` is a subtype of `Number`.

A bounded wildcard allows a reference to a list of some unknown type that extends `Number`.

***

### D05-Q03 – List.remove Overload Selection

**Topic:** List API overloads

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> values =
                new ArrayList<>(List.of(10, 20, 30));

        values.remove(1);
        System.out.println(values);

        values.remove(Integer.valueOf(30));
        System.out.println(values);
    }
}
```

**Options:**

A.

```
[10, 30]
[10]
```

B.

```
[10, 20]
[10]
```

C.

```
[20, 30]
[20]
```

D.

```
[10, 20, 30]
[10, 20]
```

**Correct answer:** A

**Explanation:**

`List` has two relevant overloads:

* `remove(int index)` removes the element at an index.
* `remove(Object value)` removes the first matching value.

The literal `1` selects `remove(int)`, so the element at index 1 is removed. `Integer.valueOf(30)` selects the object-based overload.

***

### D05-Q04 – Arrays.asList Behaviour

**Topic:** Fixed-size lists backed by arrays

**Difficulty:** Hard

**Question type:** Single-select

What happens?

```
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        String[] array = {"A", "B"};
        List<String> values = Arrays.asList(array);

        values.set(0, "X");
        System.out.println(array[0]);

        values.add("C");
    }
}
```

**Options:**

A. Prints `X` and then prints `[X, B, C]`.

B. Prints `A` and then throws `UnsupportedOperationException`.

C. Prints `X` and then throws `UnsupportedOperationException`.

D. Compilation error.

**Correct answer:** C

**Explanation:**

`Arrays.asList()` returns a fixed-size list backed by the supplied array.

Calling `set()` changes the corresponding array element. Adding or removing elements is unsupported, so `add()` throws `UnsupportedOperationException`.

***

### D05-Q05 – Immutable Collection Factory Methods

**Topic:** List.of, Set.of and Map.of

**Difficulty:** Hard

**Question type:** Multiple-select

Which statements are correct?

**Options:**

A. `List.of("A", "A")` is valid.

B. `Set.of("A", "A")` throws `IllegalArgumentException`.

C. `Map.of("A", null)` creates a map with a null value.

D. Collections returned by `List.of()` are unmodifiable.

E. `List.of()` permits null elements.

**Correct answers:** A, B, D

**Explanation:**

`List.of()` creates an unmodifiable list, permits duplicates and rejects null elements.

`Set.of()` rejects duplicate elements and null elements.

`Map.of()` rejects null keys and values, as well as duplicate keys.

***

### D05-Q06 – TreeSet and Comparator Equality

**Topic:** Sorted sets and comparators

**Difficulty:** Hard

**Question type:** Single-select

What is the size of the set?

```
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        Set<String> values = new TreeSet<>(
                Comparator.comparingInt(String::length));

        values.add("Java");
        values.add("Code");
        values.add("SQL");

        System.out.println(values.size());
    }
}
```

**Options:**

A. `1`

B. `2`

C. `3`

D. Compilation error

**Correct answer:** B

**Explanation:**

The comparator orders strings by length.

`"Java"` and `"Code"` both have length 4, so the comparator returns zero when comparing them.

`TreeSet` uses its ordering comparison to determine element uniqueness. The second string is therefore treated as equivalent to the first for set membership.

***

### D05-Q07 – PriorityQueue Iteration

**Topic:** PriorityQueue ordering

**Difficulty:** Hard

**Question type:** Single-select

Which statement is guaranteed?

```
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> queue =
                new PriorityQueue<>();

        queue.add(30);
        queue.add(10);
        queue.add(20);

        System.out.println(queue.peek());
    }
}
```

**Options:**

A. `10`

B. `20`

C. `30`

D. The result depends on insertion order.

**Correct answer:** A

**Explanation:**

The natural ordering of integers is ascending, so the queue's head is 10.

A `PriorityQueue` guarantees access to the least element at the head under natural ordering. Its iterator does not guarantee a sorted traversal.

***

### D05-Q08 – Collections.binarySearch

**Topic:** Binary search and insertion points

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> values =
                Arrays.asList(10, 20, 30, 40);

        System.out.println(
                java.util.Collections.binarySearch(values, 25));
    }
}
```

**Options:**

A. `2`

B. `-2`

C. `-3`

D. `-4`

**Correct answer:** C

**Explanation:**

When the key is not found, `binarySearch()` returns:

```
-(insertion point) - 1
```

The value 25 would be inserted at index 2, between 20 and 30.

The result is therefore `-2 - 1`, which is `-3`.

The collection must be sorted according to the applicable ordering before performing binary search.

***

### D05-Q09 – Queue poll Versus remove

**Topic:** Queue API methods

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
import java.util.ArrayDeque;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<String> queue = new ArrayDeque<>();

        System.out.println(queue.poll());

        try {
            queue.remove();
        } catch (Exception e) {
            System.out.println(e.getClass().getSimpleName());
        }
    }
}
```

**Options:**

A.

```
null
NoSuchElementException
```

B.

```
NoSuchElementException
NoSuchElementException
```

C.

```
null
null
```

D. Compilation error

**Correct answer:** A

**Explanation:**

The `Queue` API offers paired methods:

* `poll()` returns null when the queue is empty.
* `remove()` throws `NoSuchElementException` when the queue is empty.

Similarly, `peek()` returns null for an empty queue, while `element()` throws an exception.

***

### D05-Q10 – PECS and Wildcard Bounds

**Topic:** Generics and wildcard usage

**Difficulty:** Hard

**Question type:** Single-select

Which method declaration correctly copies values from a source list into a destination list?

**Options:**

A.

```
static <T> void copy(
        List<T> source,
        List<T> destination) {
}
```

B.

```
static <T> void copy(
        List<? extends T> source,
        List<? super T> destination) {
}
```

C.

```
static <T> void copy(
        List<? super T> source,
        List<? extends T> destination) {
}
```

D.

```
static void copy(
        List<Object> source,
        List<Object> destination) {
}
```

**Correct answer:** B

**Explanation:**

The PECS principle means Producer Extends, Consumer Super.

The source produces values, so it uses `? extends T`.

The destination consumes values, so it uses `? super T`.

This permits copying values of type `T` from a compatible producer into a compatible consumer.

***

## Domain 6 – Processing Data Using Streams and Lambda Expressions

### D06-Q01 – Stream Laziness

**Topic:** Intermediate and terminal operations

**Difficulty:** Hard

**Question type:** Single-select

What is the most accurate statement about this code?

```
import java.util.List;

public class Main {
    public static void main(String[] args) {
        long count = List.of("A", "B", "C")
                .stream()
                .peek(System.out::println)
                .count();

        System.out.println("Count: " + count);
    }
}
```

**Options:**

A. It must print all three elements before printing the count.

B. It may print only the count because the stream implementation can derive the count directly from the sized source.

C. It throws `IllegalStateException`.

D. It prints only the first element.

**Correct answer:** B

**Explanation:**

Stream intermediate operations are lazy.

The stream implementation may optimize a terminal operation when the result can be derived without traversing the elements. For a sized source, `count()` may obtain the count directly.

Consequently, the `peek()` action is not guaranteed to execute for every element. Do not rely on `peek()` for essential side effects.

***

### D06-Q02 – Reusing a Stream

**Topic:** Stream lifecycle

**Difficulty:** Medium

**Question type:** Single-select

What happens?

```
import java.util.stream.Stream;

public class Main {
    public static void main(String[] args) {
        Stream<String> stream = Stream.of("A", "B");

        System.out.println(stream.count());
        System.out.println(stream.findFirst());
    }
}
```

**Options:**

A.

```
2
Optional[A]
```

B. The second operation throws `IllegalStateException`.

C. The stream restarts automatically.

D. Compilation error

**Correct answer:** B

**Explanation:**

A stream should be operated on only once.

After a terminal operation such as `count()`, the stream is considered consumed. Attempting another terminal operation on the same stream generally throws `IllegalStateException`.

Create a new stream from the source when another traversal is required.

***

### D06-Q03 – Optional.orElse Versus orElseGet

**Topic:** Optional evaluation behaviour

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.util.Optional;

public class Main {
    static String createDefault() {
        System.out.println("Creating");
        return "Default";
    }

    public static void main(String[] args) {
        Optional<String> value = Optional.of("Java");

        String first = value.orElse(createDefault());
        String second = value.orElseGet(Main::createDefault);

        System.out.println(first);
        System.out.println(second);
    }
}
```

**Options:**

A.

```
Java
Java
```

B.

```
Creating
Java
Java
```

C.

```
Creating
Creating
Java
Java
```

D. Compilation error

**Correct answer:** B

**Explanation:**

The argument to `orElse()` is evaluated before the method is called. Therefore, `createDefault()` executes even though the optional contains a value.

`orElseGet()` receives a supplier that is invoked only when the optional is empty.

***

### D06-Q04 – Optional.map and Null Results

**Topic:** Optional transformations

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        Optional<String> value = Optional.of("Java");

        Optional<String> result =
                value.map(text -> null);

        System.out.println(result.isEmpty());
    }
}
```

**Options:**

A. `true`

B. `false`

C. Throws `NullPointerException`

D. Compilation error

**Correct answer:** A

**Explanation:**

`Optional.map()` applies the mapper and wraps its result as an optional.

If the mapper returns null, the result is an empty optional.

This differs from `Optional.of(null)`, which throws `NullPointerException`.

***

### D06-Q05 – flatMap Versus map

**Topic:** Stream flattening

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<List<Integer>> values =
                List.of(
                        List.of(1, 2),
                        List.of(3, 4));

        long count = values.stream()
                .flatMap(List::stream)
                .filter(value -> value % 2 == 0)
                .count();

        System.out.println(count);
    }
}
```

**Options:**

A. `2`

B. `4`

C. `1`

D. Compilation error

**Correct answer:** A

**Explanation:**

The source stream contains two lists.

`flatMap()` converts each inner list into a stream and flattens the resulting streams into one stream containing 1, 2, 3 and 4.

Only 2 and 4 satisfy the filter, so the count is 2.

***

### D06-Q06 – Collectors.toMap and Duplicate Keys

**Topic:** Map collectors

**Difficulty:** Hard

**Question type:** Single-select

What happens?

```
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        var result = List.of("Java", "Java")
                .stream()
                .collect(Collectors.toMap(
                        value -> value,
                        String::length));

        System.out.println(result);
    }
}
```

**Options:**

A. Prints `{Java=4}`.

B. Prints `{Java=8}`.

C. Throws `IllegalStateException`.

D. Throws `NullPointerException`.

**Correct answer:** C

**Explanation:**

The two source elements produce the same map key.

The two-argument `Collectors.toMap()` overload does not define a merge function. When duplicate keys are encountered, collection fails with `IllegalStateException`.

A merge function can be supplied when duplicates need to be handled.

***

### D06-Q07 – reduce Identity

**Topic:** Stream reduction

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.util.List;

public class Main {
    public static void main(String[] args) {
        int result = List.of(1, 2, 3)
                .stream()
                .reduce(10, Integer::sum);

        System.out.println(result);
    }
}
```

**Options:**

A. `6`

B. `10`

C. `16`

D. Compilation error

**Correct answer:** C

**Explanation:**

The supplied identity value is 10.

The reduction adds each stream element to the identity:

```
10 + 1 + 2 + 3 = 16
```

The identity must satisfy the identity requirements of the reduction operation, particularly when used with parallel streams.

***

### D06-Q08 – Lambda and Effectively Final Variables

**Topic:** Lambda variable capture

**Difficulty:** Hard

**Question type:** Single-select

What happens when this code is compiled?

```
import java.util.function.Supplier;

public class Main {
    public static void main(String[] args) {
        int value = 10;

        Supplier<Integer> supplier = () -> value;

        value++;

        System.out.println(supplier.get());
    }
}
```

**Options:**

A. Prints `10`.

B. Prints `11`.

C. Compilation error because `value` is not effectively final.

D. Runtime `IllegalStateException`.

**Correct answer:** C

**Explanation:**

A local variable captured by a lambda must be final or effectively final.

Because `value` is incremented after being captured, it is not effectively final.

The code fails to compile.

***

### D06-Q09 – Parallel Stream Ordering

**Topic:** Parallel streams and ordering

**Difficulty:** Hard

**Question type:** Single-select

Which statement is correct?

```
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> values = List.of(1, 2, 3, 4);

        values.parallelStream().forEach(System.out::print);
    }
}
```

**Options:**

A. The output is guaranteed to be `1234`.

B. The output is guaranteed to be `4321`.

C. The elements may be processed in an order different from their encounter order.

D. Parallel streams cannot execute `forEach()`.

**Correct answer:** C

**Explanation:**

`forEach()` does not guarantee encounter-order processing for parallel streams.

Use `forEachOrdered()` when the encounter order must be preserved. It may reduce the benefits of parallel execution because ordered processing introduces additional constraints.

***

### D06-Q10 – mapMulti

**Topic:** Stream mapMulti

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> values = List.of(1, 2, 3);

        List<Integer> result = values.stream()
                .<Integer>mapMulti((value, consumer) -> {
                    consumer.accept(value);
                    if (value % 2 == 0) {
                        consumer.accept(value * 10);
                    }
                })
                .toList();

        System.out.println(result);
    }
}
```

**Options:**

A. `[1, 2, 3]`

B. `[1, 2, 20, 3]`

C. `[1, 20, 3]`

D. Compilation error

**Correct answer:** B

**Explanation:**

`mapMulti()` allows a mapper to emit zero or more output elements directly to a downstream consumer.

For each input:

* 1 emits 1.
* 2 emits 2 and 20.
* 3 emits 3.

The resulting list is `[1, 2, 20, 3]`.

***

## Domain 7 – Packaging and Deploying Java Code

### D07-Q01 – Classpath and Package Structure

**Topic:** Compilation and package output

**Difficulty:** Medium

**Question type:** Single-select

A Java source file declares:

```
package com.example.app;

public class Main {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

Which command compiles the class and places generated class files under the `out` directory while preserving the package structure?

**Options:**

A.

```
javac Main.java
```

B.

```
javac -d out Main.java
```

C.

```
java -d out Main.java
```

D.

```
jar -d out Main.java
```

**Correct answer:** B

**Explanation:**

The `-d` option specifies the destination directory for generated class files.

Because the source declares `com.example.app`, the compiler creates the appropriate package directory structure beneath `out`.

***

### D07-Q02 – Runtime Classpath

**Topic:** Classpath and class loading

**Difficulty:** Medium

**Question type:** Single-select

The compiled application is located at:

```
project/
  out/
    com/example/Main.class
```

Which command launches it when the current working directory is `project`?

**Options:**

A.

```
java com.example.Main
```

B.

```
java -cp out com.example.Main
```

C.

```
java -cp com/example/Main.class
```

D.

```
java -jar out/com/example/Main.class
```

**Correct answer:** B

**Explanation:**

The classpath should identify the root of the package hierarchy, not the package directory or individual class file.

Here, `out` is the classpath root, and the fully qualified class name is `com.example.Main`.

***

### D07-Q03 – Exports Versus Opens in JPMS

**Topic:** Java Platform Module System

**Difficulty:** Hard

**Question type:** Single-select

A named module needs to allow normal access to public types in a package and deep reflection into non-public members of that package.

Which module declaration is appropriate?

**Options:**

A.

```
exports com.example.model;
```

B.

```
opens com.example.model;
```

C.

```
exports com.example.model;
opens com.example.model;
```

D.

```
requires com.example.model;
```

**Correct answer:** C

**Explanation:**

`exports` makes public types in a package accessible to other modules through normal language-level access.

`opens` allows deep reflective access to the package at runtime.

They serve different purposes. A package can be exported, opened or both.

***

### D07-Q04 – requires transitive

**Topic:** Module readability

**Difficulty:** Hard

**Question type:** Single-select

Module `A` declares:

```
module A {
    requires transitive B;
}
```

Module `C` declares:

```
module C {
    requires A;
}
```

What is the effect of `requires transitive B`?

**Options:**

A. Module C automatically receives readability to B through A.

B. Module C must always declare `requires B`.

C. Module B becomes part of module A's JAR.

D. Module B is exported to every unnamed module.

**Correct answer:** A

**Explanation:**

`requires transitive` makes a dependency readable to modules that depend on the declaring module.

Because C requires A, it also reads B through A's transitive requirement.

This is useful when a module exposes types from another module in its public API.

***

### D07-Q05 – requires static

**Topic:** Optional module dependencies

**Difficulty:** Hard

**Question type:** Single-select

What does the following directive mean?

```
module application {
    requires static optional.library;
}
```

**Options:**

A. The library is never needed during compilation.

B. The dependency is required at compile time but optional at runtime resolution.

C. The library is included automatically in the application JAR.

D. The dependency is available only to the module's test code.

**Correct answer:** B

**Explanation:**

`requires static` declares a compile-time dependency that is optional during runtime module resolution.

The application still needs to account for the optional dependency when its code executes paths that rely on it.

***

### D07-Q06 – Main-Class Manifest Attribute

**Topic:** JAR packaging and execution

**Difficulty:** Medium

**Question type:** Single-select

Which manifest attribute identifies the main class when launching an executable JAR using `java -jar`?

**Options:**

A. `Main-Class`

B. `Class-Path`

C. `Module-Name`

D. `Entry-Point`

**Correct answer:** A

**Explanation:**

An executable JAR uses the `Main-Class` manifest attribute to identify the class containing the application entry point.

The value should be the fully qualified class name, for example:

```
Main-Class: com.example.Main
```

`Class-Path` can specify additional classpath entries associated with the JAR.

***

### D07-Q07 – java -jar and Classpath Options

**Topic:** Application launching

**Difficulty:** Hard

**Question type:** Single-select

Which statement is correct when launching an executable JAR using:

```
java -jar application.jar
```

**Options:**

A. The class specified by `Main-Class` is ignored.

B. The command uses the JAR's manifest to identify the main class.

C. The launcher automatically adds every JAR in the current directory to the classpath.

D. The `-cp` option always adds additional application classes when combined with `-jar`.

**Correct answer:** B

**Explanation:**

The `-jar` launch mode uses the JAR's manifest to identify the main class.

When `-jar` is used, other user classpath settings are ignored. Additional dependencies may be specified through the manifest's `Class-Path` attribute or packaged/deployed through another supported arrangement.

***

### D07-Q08 – ServiceLoader and Module Declarations

**Topic:** Modular service providers

**Difficulty:** Hard

**Question type:** Single-select

A module provides an implementation of a service interface. Which pair of module directives is used to declare the service contract and provider?

**Options:**

A.

```
uses com.example.spi.PaymentService;
provides com.example.spi.PaymentService
    with com.example.impl.PaymentServiceImpl;
```

B.

```
exports com.example.spi.PaymentService;
opens com.example.impl.PaymentServiceImpl;
```

C.

```
requires com.example.spi.PaymentService;
exports com.example.impl.PaymentServiceImpl;
```

D.

```
imports com.example.spi.PaymentService;
implements com.example.impl.PaymentServiceImpl;
```

**Correct answer:** A

**Explanation:**

A consumer module declares `uses` for a service it discovers through `ServiceLoader`.

A provider module declares `provides ... with ...` to identify its implementation.

The provider class must satisfy the service-provider requirements.

***

### D07-Q09 – jlink

**Topic:** Custom runtime images

**Difficulty:** Hard

**Question type:** Single-select

What is the primary purpose of `jlink`?

**Options:**

A. Compile Java source files into class files.

B. Create a custom runtime image containing selected modules and their dependencies.

C. Package class files into an ordinary JAR.

D. Convert a non-modular application directly into a native executable.

**Correct answer:** B

**Explanation:**

`jlink` assembles a custom runtime image from modules and their required dependencies.

It can produce a smaller runtime distribution containing only the modules needed by an application.

It does not replace `javac`, `jar` or native-image tools.

***

### D07-Q10 – Source-File Launch Mode

**Topic:** Java launcher source-file mode

**Difficulty:** Medium

**Question type:** Single-select

What does the following command do?

```
java Hello.java
```

**Options:**

A. Executes the source file directly without compilation.

B. Compiles the source file in source-file mode and launches the resulting program.

C. Creates a JAR named `Hello.java`.

D. Requires the class to have been compiled previously.

**Correct answer:** B

**Explanation:**

The Java launcher supports source-file mode.

It compiles the supplied source file as part of launching the application, without requiring the user to invoke `javac` separately.

Source-file launch mode also supports multi-file source-code programs, subject to the Java launcher rules and source-file organisation.

***

## Domain 8 – Implementing Multithreading for Concurrent Code Execution

### D08-Q01 – Thread States

**Topic:** Thread lifecycle

**Difficulty:** Hard

**Question type:** Single-select

A thread has been started and is waiting to acquire an intrinsic monitor lock before entering a synchronized method. Which state does `Thread.getState()` report?

**Options:**

A. `NEW`

B. `RUNNABLE`

C. `BLOCKED`

D. `WAITING`

**Correct answer:** C

**Explanation:**

A thread in the `BLOCKED` state is waiting to acquire an intrinsic monitor lock.

`WAITING` is used for indefinite waiting operations such as `Object.wait()` without a timeout or `Thread.join()` without a timeout.

`RUNNABLE` includes threads that are executing or eligible to execute.

***

### D08-Q02 – wait Versus sleep

**Topic:** Inter-thread communication and synchronization

**Difficulty:** Hard

**Question type:** Single-select

Which statement is correct?

**Options:**

A. `Thread.sleep()` releases every monitor held by the current thread.

B. `Object.wait()` releases the monitor on which it is called while waiting.

C. `Object.wait()` can be called without owning the object's monitor.

D. `Thread.sleep()` can only be invoked from a synchronized method.

**Correct answer:** B

**Explanation:**

`Object.wait()` must be called while the current thread owns the object's monitor. It releases that monitor while waiting and reacquires it before returning.

`Thread.sleep()` pauses the current thread but does not release monitors it owns.

***

### D08-Q03 – Volatile and Atomicity

**Topic:** Java Memory Model

**Difficulty:** Hard

**Question type:** Single-select

Consider:

```
class Counter {
    volatile int value = 0;

    void increment() {
        value++;
    }
}
```

Which statement is correct?

**Options:**

A. `value++` is atomic because the field is volatile.

B. `volatile` guarantees visibility but does not make the compound increment operation atomic.

C. `volatile` prevents all race conditions involving the counter.

D. The code cannot be compiled because volatile fields cannot be incremented.

**Correct answer:** B

**Explanation:**

`value++` consists of multiple steps: read, increment and write.

`volatile` provides visibility and ordering guarantees, but it does not make the entire read-modify-write sequence atomic.

Use synchronization or an atomic variable such as `AtomicInteger` when atomic increments are required.

***

### D08-Q04 – Interrupt Handling

**Topic:** Thread interruption

**Difficulty:** Hard

**Question type:** Single-select

What is the correct interpretation of this code?

```
public class Main {
    public static void main(String[] args) {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

**Options:**

A. The interrupt status remains set automatically after `InterruptedException` is thrown.

B. Catching `InterruptedException` clears the interrupt status, so the code restores it.

C. `InterruptedException` cannot be caught.

D. The code terminates the JVM.

**Correct answer:** B

**Explanation:**

Methods such as `sleep()`, `wait()` and `join()` clear the interrupted status when they throw `InterruptedException`.

If the current method cannot propagate the exception, restoring the interrupt status is a common way to preserve the interruption signal for higher-level code.

***

### D08-Q05 – ExecutorService execute Versus submit

**Topic:** Executor framework

**Difficulty:** Hard

**Question type:** Single-select

Which statement is correct?

**Options:**

A. `execute()` returns a `Future`.

B. `submit()` can return a `Future` that captures task failure.

C. `submit()` always blocks until the task completes.

D. `execute()` accepts only `Callable`.

**Correct answer:** B

**Explanation:**

`Executor.execute()` accepts a `Runnable` and returns no result.

`ExecutorService.submit()` accepts a `Runnable` or `Callable` and returns a `Future`.

Exceptions thrown by submitted tasks are captured by the future and can be observed through `Future.get()`, typically wrapped in `ExecutionException`.

***

### D08-Q06 – Executor Shutdown

**Topic:** ExecutorService lifecycle

**Difficulty:** Hard

**Question type:** Single-select

What is the effect of calling `shutdown()` on an `ExecutorService`?

**Options:**

A. It immediately interrupts all running tasks.

B. It rejects new tasks but allows previously submitted tasks to complete.

C. It discards all tasks waiting in the queue.

D. It waits indefinitely for all tasks to complete before returning.

**Correct answer:** B

**Explanation:**

`shutdown()` initiates an orderly shutdown.

Previously submitted tasks are allowed to complete, but new tasks are rejected.

`shutdownNow()` attempts to stop active tasks and returns tasks that were waiting to execute. It does not guarantee that active tasks terminate.

***

### D08-Q07 – ScheduledExecutorService Fixed Rate Versus Fixed Delay

**Topic:** Scheduled execution

**Difficulty:** Hard

**Question type:** Single-select

Which statement correctly distinguishes `scheduleAtFixedRate()` and `scheduleWithFixedDelay()`?

**Options:**

A. Fixed rate measures the delay from the end of one execution to the start of the next.

B. Fixed delay schedules executions according to a fixed target timetable, regardless of execution duration.

C. Fixed rate uses the scheduled start time as the basis for subsequent executions; fixed delay measures the delay after an execution finishes.

D. Both methods have identical scheduling semantics.

**Correct answer:** C

**Explanation:**

`scheduleAtFixedRate()` aims to maintain a fixed schedule based on the initial execution time and the specified period.

`scheduleWithFixedDelay()` waits for the previous execution to finish and then waits the specified delay before starting the next execution.

***

### D08-Q08 – CompletableFuture thenApply Versus thenCompose

**Topic:** CompletableFuture composition

**Difficulty:** Hard

**Question type:** Single-select

A method returns `CompletableFuture<String>`. Which method should be used when the next operation also returns `CompletableFuture<String>` and the desired result is one flattened future?

**Options:**

A. `thenApply()`

B. `thenCompose()`

C. `thenAccept()`

D. `thenRun()`

**Correct answer:** B

**Explanation:**

`thenApply()` transforms a value and wraps the result in a new future. If the transformation returns another future, the result becomes nested.

`thenCompose()` chains asynchronous operations and flattens the resulting future.

This is similar to the difference between `map()` and `flatMap()` in other APIs.

***

### D08-Q09 – CompletableFuture Exception Handling

**Topic:** CompletableFuture exception propagation

**Difficulty:** Hard

**Question type:** Single-select

What is the output?

```
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {
        String result = CompletableFuture
                .supplyAsync(() -> {
                    throw new IllegalArgumentException("Failure");
                })
                .exceptionally(ex -> "Recovered")
                .join();

        System.out.println(result);
    }
}
```

**Options:**

A. `Failure`

B. `Recovered`

C. Throws `IllegalArgumentException` directly.

D. Compilation error

**Correct answer:** B

**Explanation:**

The supplier completes exceptionally.

`exceptionally()` provides a recovery value when the preceding stage fails. The resulting future completes normally with `"Recovered"`.

`join()` therefore returns that value.

***

### D08-Q10 – ConcurrentHashMap Null Restrictions

**Topic:** Concurrent collections

**Difficulty:** Medium

**Question type:** Single-select

Which statement about `ConcurrentHashMap` is correct?

**Options:**

A. It permits one null key but no null values.

B. It permits null values but no null keys.

C. It permits both null keys and null values.

D. It does not permit null keys or null values.

**Correct answer:** D

**Explanation:**

`ConcurrentHashMap` prohibits null keys and null values.

This avoids ambiguity in concurrent retrieval operations, where a null result must be distinguishable from an absent mapping.

***

### D08-Q11 – Deadlock

**Topic:** Thread synchronization and deadlock

**Difficulty:** Hard

**Question type:** Single-select

Which situation is sufficient to create a classic lock-order deadlock?

**Options:**

A. Two threads acquire two locks in the same order.

B. One thread acquires two locks and releases both.

C. Thread A holds lock 1 and waits for lock 2, while Thread B holds lock 2 and waits for lock 1.

D. A thread calls `Thread.sleep()` while not holding any lock.

**Correct answer:** C

**Explanation:**

Each thread holds a resource required by the other thread.

Neither can proceed, resulting in a circular wait condition. Consistent lock ordering is one common way to prevent this type of deadlock.

***

### D08-Q12 – Virtual Threads

**Topic:** Virtual threads

**Difficulty:** Hard

**Question type:** Multiple-select

Which statements about Java virtual threads are correct?

**Options:**

A. Virtual threads are managed by the JVM.

B. Virtual threads are intended to support large numbers of concurrent tasks, particularly blocking workloads.

C. Virtual threads must be manually pooled in a fixed-size thread pool to be effective.

D. Virtual threads are daemon threads.

E. Virtual threads remove the need to consider shared-state synchronization.

**Correct answers:** A, B, D

**Explanation:**

Virtual threads are lightweight threads managed by the JVM and are designed to support large numbers of concurrent tasks.

They are daemon threads. A virtual-thread-per-task executor is often appropriate; placing virtual threads in a traditional fixed-size pool usually defeats their intended use.

Virtual threads do not eliminate data races or the need for synchronization when shared mutable state is accessed concurrently.

***

## Domain 9 – Performing Input and Output Operations Using the Java I/O API

### D09-Q01 – InputStream.read Return Value

**Topic:** Byte stream reading

**Difficulty:** Medium

**Question type:** Single-select

What does `InputStream.read()` return when the end of the stream is reached?

**Options:**

A. `0`

B. `-1`

C. `null`

D. `EOFException` in every case

**Correct answer:** B

**Explanation:**

`InputStream.read()` returns an integer in the range 0 through 255 for a byte value.

It returns `-1` when the end of the stream is reached.

The method returns an `int` rather than a `byte` so that every possible byte value can be represented separately from the end-of-stream marker.

***

### D09-Q02 – Byte Streams Versus Character Streams

**Topic:** Java I/O stream types

**Difficulty:** Medium

**Question type:** Single-select

Which statement is correct?

**Options:**

A. `InputStream` is designed primarily for reading Unicode characters.

B. `Reader` reads characters and performs character decoding when backed by encoded bytes.

C. `OutputStream` always writes UTF-8 text.

D. `Writer` can write only ASCII characters.

**Correct answer:** B

**Explanation:**

Byte streams such as `InputStream` and `OutputStream` operate on bytes.

Character streams such as `Reader` and `Writer` operate on characters. When bytes need to be converted to characters, a charset decoder performs the conversion.

***

### D09-Q03 – Try-With-Resources Close Order

**Topic:** Resource management

**Difficulty:** Medium

**Question type:** Single-select

What is the output?

```
class Resource implements AutoCloseable {
    private final int id;

    Resource(int id) {
        this.id = id;
    }

    public void close() {
        System.out.println(id);
    }
}

public class Main {
    public static void main(String[] args) {
        try (
            Resource first = new Resource(1);
            Resource second = new Resource(2);
            Resource third = new Resource(3)
        ) {
            System.out.println("Body");
        }
    }
}
```

**Options:**

A.

```
Body
1
2
3
```

B.

```
Body
3
2
1
```

C.

```
3
2
1
Body
```

D. Compilation error

**Correct answer:** B

**Explanation:**

Resources are closed in reverse order of initialization.

The body executes first, then resource 3, resource 2 and resource 1 are closed.

***

### D09-Q04 – Files.lines Resource Handling

**Topic:** Files and streams

**Difficulty:** Hard

**Question type:** Single-select

Which statement about `Files.lines(path)` is correct?

**Options:**

A. It always reads the entire file into memory before returning.

B. It returns a stream that should be closed to release its associated resources.

C. It returns a `List<String>`.

D. It cannot be used with try-with-resources.

**Correct answer:** B

**Explanation:**

`Files.lines()` returns a stream that may hold an open file resource.

It should be used with try-with-resources so the underlying resource is closed:

```
try (var lines = Files.lines(path)) {
    lines.forEach(System.out::println);
}
```

***

### D09-Q05 – ByteBuffer flip

**Topic:** NIO buffers

**Difficulty:** Hard

**Question type:** Single-select

What does `flip()` do to a `ByteBuffer` after data has been written into it?

**Options:**

A. Clears all data and sets position to zero.

B. Sets the limit to the current position and then sets position to zero.

C. Sets the position to the capacity.

D. Reverses the bytes in the buffer.

**Correct answer:** B

**Explanation:**

A buffer's state is described by position, limit and capacity.

After writing, `flip()` prepares the buffer for reading:

* The current position becomes the limit.
* The position becomes zero.

The data between position zero and the previous write position can then be read.

***

### D09-Q06 – Serialization and Transient Fields

**Topic:** Object serialization

**Difficulty:** Hard

**Question type:** Single-select

Consider:

```
import java.io.Serializable;

class User implements Serializable {
    String name = "Java";
    transient String password = "secret";
}
```

What happens to the `password` field during ordinary default serialization?

**Options:**

A. The field is serialized because it is an instance field.

B. The field is not serialized.

C. The field is serialized only when it is non-null.

D. Serialization fails because transient fields are prohibited.

**Correct answer:** B

**Explanation:**

The `transient` modifier excludes an instance field from default serialization.

When the object is deserialized, the field receives its default value unless custom serialization logic assigns another value.

For a reference field, that default value is null.

***

### D09-Q07 – Static Fields and Serialization

**Topic:** Object serialization

**Difficulty:** Hard

**Question type:** Single-select

Which statement about static fields and ordinary Java object serialization is correct?

**Options:**

A. Static fields are serialized as part of each object.

B. Static fields are not part of an object's serialized instance state.

C. Static fields are serialized only when declared final.

D. Static fields are serialized only when the class implements Externalizable.

**Correct answer:** B

**Explanation:**

Static fields belong to the class, not to individual object instances.

Ordinary default object serialization serializes the object's non-static, non-transient instance state.

A static field's value is therefore not restored from an individual serialized object.

***

### D09-Q08 – Path.normalize Versus toRealPath

**Topic:** NIO Path operations

**Difficulty:** Hard

**Question type:** Single-select

Which statement is correct?

**Options:**

A. `normalize()` always accesses the filesystem and resolves symbolic links.

B. `toRealPath()` performs only lexical removal of `.` and `..`.

C. `normalize()` performs lexical path normalization, while `toRealPath()` resolves a path against the filesystem.

D. Both methods always return identical results.

**Correct answer:** C

**Explanation:**

`normalize()` removes redundant name elements such as `.` and collapses resolvable `..` components lexically. It does not need to access the filesystem.

`toRealPath()` resolves the path against the filesystem and normally requires the path to exist. It can also resolve symbolic links unless configured otherwise.

***

### D09-Q09 – Files.copy Behaviour

**Topic:** Files API and copy options

**Difficulty:** Medium

**Question type:** Single-select

The destination file already exists. What happens when this code executes?

```
Files.copy(source, destination);
```

**Options:**

A. The destination is automatically overwritten.

B. The existing destination is preserved and no exception is thrown.

C. An exception is thrown because the destination already exists.

D. The source file is deleted after copying.

**Correct answer:** C

**Explanation:**

By default, `Files.copy()` does not replace an existing destination file.

To replace it, provide:

```
Files.copy(
        source,
        destination,
        StandardCopyOption.REPLACE_EXISTING);
```

The source remains in place during an ordinary copy.

***

### D09-Q10 – DataInputStream and DataOutputStream

**Topic:** Binary data I/O

**Difficulty:** Hard

**Question type:** Single-select

Which statement is correct about `DataOutputStream.writeInt()` and `DataInputStream.readInt()`?

**Options:**

A. `writeInt()` writes the integer as decimal text.

B. `readInt()` reads four bytes using the matching binary format.

C. `writeInt()` writes a variable-length integer.

D. `readInt()` reads until the next line terminator.

**Correct answer:** B

**Explanation:**

`DataOutputStream` writes primitive values in a portable binary format. `writeInt()` writes a four-byte integer representation.

`DataInputStream.readInt()` reads the corresponding four-byte representation.

The data must be read using a compatible format and in the same order in which it was written.

***

## Domain 10 – Developing Applications with Localization Support

### D10-Q01 – Locale Language and Country

**Topic:** Locale construction

**Difficulty:** Medium

**Question type:** Single-select

What is the language returned by this code?

```
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        Locale locale = Locale.forLanguageTag("fr-CA");
        System.out.println(locale.getLanguage());
    }
}
```

**Options:**

A. `fr-CA`

B. `CA`

C. `fr`

D. `French`

**Correct answer:** C

**Explanation:**

`Locale.forLanguageTag()` parses a BCP 47 language tag.

For `fr-CA`:

* Language is `fr`.
* Region is `CA`.

`getLanguage()` returns the language code, not the complete language tag or display name.

***

### D10-Q02 – Locale Default Categories

**Topic:** Default locale configuration

**Difficulty:** Hard

**Question type:** Multiple-select

Which statements about locale categories are correct?

**Options:**

A. `Locale.Category.DISPLAY` affects locale-sensitive display operations.

B. `Locale.Category.FORMAT` affects locale-sensitive formatting operations.

C. `Locale.setDefault(Locale.Category.FORMAT, locale)` changes the default locale used for formatting.

D. Changing the default `DISPLAY` locale automatically changes the default `FORMAT` locale.

E. Locale categories are available only for `ResourceBundle`.

**Correct answers:** A, B, C

**Explanation:**

Java distinguishes display and formatting locale categories.

The display category is relevant to user-facing language and display names, while the format category is relevant to formatting numbers, dates and similar values.

Changing one category does not automatically change the other category's separately configured default.

***

### D10-Q03 – ResourceBundle Lookup

**Topic:** ResourceBundle resolution

**Difficulty:** Hard

**Question type:** Single-select

Assume the following resource bundles exist:

```
Messages.properties
Messages_fr.properties
Messages_fr_CA.properties
```

What is the most specific bundle selected by the following call when the requested locale is `fr_CA`?

```
ResourceBundle bundle =
        ResourceBundle.getBundle(
                "Messages",
                Locale.CANADA_FRENCH);
```

**Options:**

A. `Messages.properties`

B. `Messages_fr.properties`

C. `Messages_fr_CA.properties`

D. Compilation error

**Correct answer:** C

**Explanation:**

Resource bundle lookup considers candidate bundles based on the requested locale.

The most specific matching bundle is `Messages_fr_CA.properties`, so it is selected for the requested Canadian French locale.

Fallback can continue through less-specific candidates when a more-specific bundle is unavailable.

***

### D10-Q04 – NumberFormat Locale Behaviour

**Topic:** Number formatting

**Difficulty:** Medium

**Question type:** Single-select

Which method creates a number formatter using the default formatting locale?

**Options:**

A.

```
NumberFormat.getInstance();
```

B.

```
NumberFormat.getInstance(Locale.ROOT);
```

C.

```
NumberFormat.getInstance(Locale.US);
```

D.

```
NumberFormat.getInstance(Locale.ENGLISH);
```

**Correct answer:** A

**Explanation:**

The no-argument `NumberFormat.getInstance()` uses the default formatting locale.

The other methods explicitly specify a locale. Explicit locales are preferable when output must remain consistent regardless of the machine's regional settings.

***

### D10-Q05 – DecimalFormat Pattern Symbols

**Topic:** DecimalFormat patterns

**Difficulty:** Hard

**Question type:** Single-select

What is the key difference between `0` and `#` in a `DecimalFormat` pattern?

**Options:**

A. `0` displays a digit or zero placeholder; `#` displays a digit only when needed.

B. `#` always displays a zero placeholder, while `0` suppresses zeros.

C. Both symbols always display exactly the same output.

D. `0` is used only for grouping, and `#` is used only for decimal separators.

**Correct answer:** A

**Explanation:**

In `DecimalFormat` patterns:

* `0` indicates a required digit position.
* `#` indicates an optional digit position.

For example, `0.00` requires two fractional digits, while `0.##` allows up to two fractional digits without requiring trailing zeros.

***

### D10-Q06 – MessageFormat Apostrophes

**Topic:** MessageFormat pattern syntax

**Difficulty:** Hard

**Question type:** Single-select

Which statement about apostrophes in a `MessageFormat` pattern is correct?

**Options:**

A. Apostrophes always have no special meaning.

B. Apostrophes are used for quoting literal text and special pattern characters.

C. Apostrophes represent parameter indexes.

D. Apostrophes are prohibited in all message patterns.

**Correct answer:** B

**Explanation:**

`MessageFormat` uses apostrophes to quote literal text and characters that would otherwise be interpreted as pattern syntax.

Incorrectly placed apostrophes can change how a pattern is interpreted. Apostrophe escaping is therefore an important detail when constructing localized messages.

***

### D10-Q07 – DateTimeFormatter Localized Styles

**Topic:** Localized date formatting

**Difficulty:** Medium

**Question type:** Single-select

Which method creates a formatter using a localized date style?

**Options:**

A.

```
DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM);
```

B.

```
DateTimeFormatter.ofPattern(FormatStyle.MEDIUM);
```

C.

```
DateTimeFormatter.getLocalizedDate();
```

D.

```
DateTimeFormatter.localized(FormatStyle.MEDIUM);
```

**Correct answer:** A

**Explanation:**

`DateTimeFormatter.ofLocalizedDate()` creates a localized date formatter using the specified `FormatStyle`.

The actual format depends on the formatter's locale. A formatter can be adjusted explicitly with `withLocale()`.

***

### D10-Q08 – Collator Strength

**Topic:** Locale-sensitive string comparison

**Difficulty:** Hard

**Question type:** Single-select

What does setting a `Collator` to `Collator.PRIMARY` generally mean?

**Options:**

A. Comparisons consider every possible character distinction.

B. Comparisons generally ignore differences such as accents and case when those distinctions are secondary or tertiary under the locale's collation rules.

C. Strings are compared only by their Unicode code points.

D. All strings compare as equal.

**Correct answer:** B

**Explanation:**

`Collator` provides locale-sensitive string comparison.

Its strength controls which differences matter:

* `PRIMARY` focuses on base-character differences.
* `SECONDARY` considers additional distinctions such as accents in many locales.
* `TERTIARY` can distinguish further differences, commonly including case.
* `IDENTICAL` uses the strongest comparison level.

Exact collation behaviour depends on the locale and collation rules.

***

### D10-Q09 – Locale-Sensitive Case Conversion

**Topic:** String case conversion

**Difficulty:** Hard

**Question type:** Single-select

Why is `Locale.ROOT` often recommended when converting identifiers or protocol tokens to lowercase?

**Options:**

A. It converts every character to ASCII.

B. It avoids language-specific case mappings associated with the system default locale.

C. It removes all Unicode characters.

D. It guarantees that all strings have the same length after conversion.

**Correct answer:** B

**Explanation:**

Case conversion can be locale-sensitive. Certain characters have language-specific uppercase and lowercase mappings.

For technical identifiers, protocol values and locale-independent keys, `Locale.ROOT` avoids surprising behaviour caused by the machine's default locale.

***

### D10-Q10 – ResourceBundle and Missing Keys

**Topic:** ResourceBundle access

**Difficulty:** Medium

**Question type:** Single-select

What happens when this call is made and the requested key does not exist in the selected bundle or its parent bundles?

```
bundle.getString("missing.key");
```

**Options:**

A. Returns an empty string.

B. Returns null.

C. Throws `MissingResourceException`.

D. Throws `NullPointerException`.

**Correct answer:** C

**Explanation:**

`ResourceBundle.getString()` retrieves a value associated with the requested key.

If the key cannot be found in the selected bundle or its parent bundles, it throws `MissingResourceException`.

Use `containsKey()` or an appropriate fallback strategy when missing keys are expected.

***

## Final Revision Checklist

Before attempting a complete mock examination, ensure you can confidently reason through the following areas:

* Primitive conversion, numeric promotion, overflow, wrapper identity and unboxing.
* String immutability, interning, Unicode handling, regex-based replacement and text APIs.
* BigDecimal precision, equality, comparison and rounding behaviour.
* Math API behaviour and floating-point special values.
* LocalDate, LocalDateTime, Instant, ZonedDateTime, Period, Duration and daylight-saving transitions.
* Traditional switch fall-through, switch expressions, pattern matching, loops, labels and reachability.
* Overloading, overriding, static hiding, polymorphism, constructor chaining and initialization order.
* Interfaces, default-method conflicts, abstract classes, sealed types, records and object contracts.
* Checked and unchecked exceptions, catch ordering, finally, try-with-resources and suppressed exceptions.
* Arrays, generics, wildcards, collections, sorting, searching, comparators and immutable collections.
* Stream laziness, reduction, collection, Optional, lambdas, parallel execution and stream composition.
* Compilation, classpath, JAR packaging, module readability, service loading and runtime images.
* Thread states, synchronization, Java Memory Model, interruption, executors, CompletableFuture and virtual threads.
* Byte and character streams, NIO buffers, paths, file operations and serialization.
* Locale, ResourceBundle, number/date formatting, MessageFormat and collation.

**Practice target:** Aim for consistent performance on hard questions, not just familiarity with the correct answers. Revisit any question where the correct result was reached through guessing rather than understanding the underlying Java rule.
