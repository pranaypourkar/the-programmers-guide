# Implementing Program Flow Control Using Decision and Looping Constructs

### 1. Overview

Java provides decision-making and looping constructs to control the order in which statements execute.

The main constructs include:

* Conditional statements: `if`, `if-else`, nested `if`.
* Selection statements: `switch`.
* Looping statements: `for`, enhanced `for`, `while`, `do-while`.
* Branching statements: `break`, `continue`, `return`.
* Conditional operator: `?:`.
* Pattern matching in conditional and switch constructs.

For the Java SE 25 Developer certification, focus on:

* Syntax and compile-time rules.
* Execution order and branch selection.
* Scope of variables declared in control structures.
* Switch statement versus switch expression behavior.
* Pattern matching and guarded patterns.
* Loop termination and iteration behavior.
* Labeled `break` and `continue`.
* Common compilation errors and runtime traps.

### 2. Conditional Statements

#### 2.1 if Statement

The `if` statement executes a block when its boolean expression evaluates to `true`.

```
int age = 25;

if (age >= 18) {
    System.out.println("Eligible");
}
```

The condition must evaluate to a `boolean` value.

Java does not allow numeric values to be used directly as conditions.

```
int value = 10;

// Compilation error
// if (value) {
//     System.out.println("Valid");
// }
```

#### 2.2 if-else Statement

The `else` block executes when the condition is `false`.

```
int age = 16;

if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

Only one branch executes.

#### 2.3 else-if Ladder

Multiple conditions can be checked sequentially.

```
int marks = 85;

if (marks >= 90) {
    System.out.println("A");
} else if (marks >= 75) {
    System.out.println("B");
} else if (marks >= 50) {
    System.out.println("C");
} else {
    System.out.println("Fail");
}
```

Conditions are evaluated from top to bottom. Once a condition evaluates to `true`, its corresponding block executes and the remaining branches are skipped.

#### 2.4 Nested if Statements

An `if` statement can contain another `if` statement.

```
int age = 25;
boolean verified = true;

if (age >= 18) {
    if (verified) {
        System.out.println("Access granted");
    }
}
```

Nested conditions are useful when one condition should be evaluated only after another condition succeeds.

#### 2.5 Dangling else

An `else` is associated with the nearest preceding unmatched `if`.

```
int first = 10;
int second = 20;

if (first > 5)
    if (second > 30)
        System.out.println("A");
    else
        System.out.println("B");
```

The `else` belongs to the inner `if`, not the outer one.

Use braces to avoid ambiguity.

### 3. Conditional Operator

The conditional operator `?:` is a compact alternative to a simple `if-else` expression.

Syntax:

```
condition ? expression1 : expression2
```

Example:

```
int age = 20;

String result = age >= 18 ? "Adult" : "Minor";

System.out.println(result);
```

Only one of the two result expressions is evaluated.

#### 3.1 Nested Conditional Operator

Conditional expressions can be nested.

```
int marks = 85;

String grade = marks >= 90 ? "A"
             : marks >= 75 ? "B"
             : marks >= 50 ? "C"
             : "Fail";
```

The conditional operator is right-associative. Parentheses can improve readability and make grouping explicit.

#### 3.2 Conditional Expression Types

The two result expressions must have compatible types under Java's conditional-expression typing rules.

```
int value = true ? 10 : 20;
```

A conditional expression can also involve numeric promotion or reference-type conversions.

```
double result = true ? 10 : 20.5;
```

The result is a `double`.

Do not assume the result type is always exactly the type of either branch. Apply the conditional-expression typing rules, including numeric promotion and boxing where applicable.

### 4. Switch Statements

A `switch` statement selects one execution path based on a selector expression.

Traditional switch statements support integral types, their corresponding wrapper types, `char`, `String`, and enum types. The selector cannot be a `long`, `float`, `double` or `boolean`.

#### 4.1 Traditional Switch Syntax

```
int day = 2;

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
        System.out.println("Invalid day");
}
```

The matching case executes.

The `break` statement exits the switch. Without it, execution may continue into subsequent case groups.

#### 4.2 Fall-Through Behavior

Traditional colon-style switch labels allow fall-through.

```
int value = 1;

switch (value) {
    case 1:
        System.out.println("One");

    case 2:
        System.out.println("Two");

    case 3:
        System.out.println("Three");
        break;

    default:
        System.out.println("Other");
}
```

Output:

```
One
Two
Three
```

Because there is no `break` after the first or second case, execution continues through the following statements.

This behavior is sometimes intentional, but accidental fall-through is a common source of bugs.

#### 4.3 Multiple Case Labels

Multiple labels can share the same execution block.

```
int day = 6;

switch (day) {
    case 6:
    case 7:
        System.out.println("Weekend");
        break;

    default:
        System.out.println("Weekday");
}
```

This is a common way to group cases in traditional switch statements.

#### 4.4 Switch with String

Java supports `String` as a switch selector.

```
String role = "ADMIN";

switch (role) {
    case "ADMIN":
        System.out.println("Administrator");
        break;

    case "USER":
        System.out.println("Regular user");
        break;

    default:
        System.out.println("Unknown role");
}
```

String matching is case-sensitive.

```
String role = "admin";

// Does not match "ADMIN"
```

A null selector in a traditional switch causes `NullPointerException`.

#### 4.5 Switch with Enum

Enums can be used directly in switch statements.

```
enum Status {
    NEW, PROCESSING, COMPLETED
}

Status status = Status.PROCESSING;

switch (status) {
    case NEW:
        System.out.println("New");
        break;

    case PROCESSING:
        System.out.println("Processing");
        break;

    case COMPLETED:
        System.out.println("Completed");
        break;
}
```

Inside a switch over an enum, use the enum constants directly rather than qualifying them with the enum type.

### 5. Switch Expressions

Switch expressions were finalized in Java 14. They allow a switch construct to produce a value.

#### 5.1 Arrow Syntax

```
int day = 2;

String result = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    default -> "Other";
};

System.out.println(result);
```

Unlike traditional colon-style switch statements, arrow-style rules do not fall through.

Only the matching rule executes.

#### 5.2 Multiple Labels in Switch Expressions

Multiple labels can share a result.

```
int day = 6;

String result = switch (day) {
    case 1, 2, 3, 4, 5 -> "Weekday";
    case 6, 7 -> "Weekend";
    default -> "Invalid";
};
```

#### 5.3 Block Rules and yield

When a switch expression needs multiple statements, use a block and `yield` to provide its result.

```
int value = 2;

String result = switch (value) {
    case 1 -> "One";

    case 2 -> {
        System.out.println("Processing");
        yield "Two";
    }

    default -> "Other";
};
```

`yield` returns a value from the switch expression.

It is different from `break`:

* `break` exits a switch statement or loop.
* `yield` supplies the result of a switch expression.

#### 5.4 Exhaustiveness

A switch expression must be exhaustive: every possible selector value must be covered.

For an integer selector, a `default` case is normally required.

```
int value = 10;

String result = switch (value) {
    case 1 -> "One";
    case 2 -> "Two";
    default -> "Other";
};
```

For enum switches, the compiler can determine whether all enum constants are covered.

```
enum Status {
    NEW, PROCESSING, COMPLETED
}

Status status = Status.NEW;

String result = switch (status) {
    case NEW -> "New";
    case PROCESSING -> "Processing";
    case COMPLETED -> "Completed";
};
```

If an enum constant is later added, recompilation can reveal that the switch expression is no longer exhaustive.

#### 5.5 Switch Statement vs Switch Expression

| Feature                        | Switch Statement | Switch Expression              |
| ------------------------------ | ---------------- | ------------------------------ |
| Produces a value               | No               | Yes                            |
| Arrow labels                   | Supported        | Supported                      |
| Colon labels                   | Supported        | Supported                      |
| Fall-through with colon labels | Possible         | Restricted by expression rules |
| Requires exhaustive coverage   | No, generally    | Yes                            |
| Uses `yield`                   | No               | Yes, for block results         |

A switch expression is useful when selecting a value. A switch statement is useful when selecting an action.

### 6. Pattern Matching with instanceof

Pattern matching for `instanceof` became a permanent feature in Java 16.

It combines a type check with a variable declaration.

#### 6.1 Traditional instanceof

```
Object value = "Java";

if (value instanceof String) {
    String text = (String) value;
    System.out.println(text.length());
}
```

This requires an explicit cast after checking the type.

#### 6.2 Pattern Matching instanceof

```
Object value = "Java";

if (value instanceof String text) {
    System.out.println(text.length());
}
```

The pattern variable `text` is declared and initialized only when the pattern matches.

This avoids a separate cast.

#### 6.3 Pattern Variable Scope

Pattern variables are available only where the compiler can prove that the pattern matched.

```
Object value = "Java";

if (value instanceof String text) {
    System.out.println(text);
}
```

The variable `text` is available inside the `if` block.

It is not available after the block.

#### 6.4 Pattern Matching with Logical Operators

Pattern variables can be used with boolean operators when their scope is definitely established.

```
Object value = "Java";

if (value instanceof String text && text.length() > 3) {
    System.out.println(text);
}
```

This works because `&&` evaluates the right operand only when the left operand is true.

The following is invalid:

```
Object value = "Java";

// Compilation error
// if (value instanceof String text || text.length() > 3) {
// }
```

With `||`, the right operand can be evaluated when the pattern did not match. Therefore, `text` is not definitely in scope there.

#### 6.5 Pattern Variables and Negation

Pattern variables can be available after a conditional statement when the condition guarantees that the pattern matched on the continuing path.

```
Object value = "Java";

if (!(value instanceof String text)) {
    return;
}

System.out.println(text.length());
```

If execution reaches the final statement, the condition must have been false, meaning `value` matched the `String` pattern.

This is an important example of flow scoping.

### 7. Pattern Matching for switch

Pattern matching for switch was finalized in Java 21.

It allows switch constructs to match values based on their types and patterns.

#### 7.1 Type Patterns

```
static String describe(Object value) {
    return switch (value) {
        case String text -> "String: " + text;
        case Integer number -> "Integer: " + number;
        case Double number -> "Double: " + number;
        default -> "Other";
    };
}
```

The switch selects a branch based on the runtime type of the value.

#### 7.2 Guarded Patterns

A guarded pattern adds a boolean condition using `when`.

```
static String describe(Object value) {
    return switch (value) {
        case String text when text.length() > 5 ->
            "Long string";

        case String text ->
            "Short string";

        default ->
            "Other";
    };
}
```

The first branch matches only when:

1. The value is a `String`.
2. The guard condition evaluates to `true`.

If the guard is false, the switch continues checking subsequent applicable labels.

#### 7.3 Handling null

A traditional switch with a null selector throws `NullPointerException`.

Pattern matching switch supports an explicit `case null` label.

```
static String describe(Object value) {
    return switch (value) {
        case null -> "Null value";
        case String text -> "String";
        default -> "Other";
    };
}
```

Do not assume that a `default` label automatically handles null. Use `case null` when null must be handled explicitly.

#### 7.4 Pattern Dominance

A pattern can dominate another pattern when the earlier pattern already covers every value that the later pattern could match.

```
static String describe(Object value) {
    return switch (value) {
        case Object object -> "Object";

        // Compilation error: this pattern is dominated
        // case String text -> "String";
    };
}
```

Every `String` is also an `Object`, so the first pattern makes the second unreachable.

Put more specific patterns before more general patterns.

#### 7.5 Exhaustiveness in Pattern Switch

Pattern switches must satisfy exhaustiveness requirements when used as expressions.

```
static String describe(Object value) {
    return switch (value) {
        case String text -> "Text";
        case Integer number -> "Number";
        default -> "Other";
    };
}
```

The `default` branch covers values not matched by the other patterns.

The compiler also supports exhaustiveness analysis for suitable sealed hierarchies.

### 8. Loops

Java supports four main looping constructs:

* `for`
* Enhanced `for`
* `while`
* `do-while`

Use a loop when a block of code must execute repeatedly.

### 9. for Loop

A traditional `for` loop contains initialization, condition and update expressions.

Syntax:

```
for (initialization; condition; update) {
    // statements
}
```

Example:

```
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}
```

Execution order:

1. Initialization executes once.
2. Condition is evaluated.
3. If true, the loop body executes.
4. Update expression executes.
5. Condition is evaluated again.
6. The process continues until the condition is false.

#### 9.1 Multiple Initialization and Update Expressions

A `for` loop can contain multiple initialization and update expressions.

```
for (int i = 0, j = 5; i < j; i++, j--) {
    System.out.println(i + ":" + j);
}
```

Variables declared in the initialization section have scope limited to the loop.

#### 9.2 Infinite for Loop

A `for` loop can omit its condition.

```
for (;;) {
    System.out.println("Running");
}
```

An omitted condition is treated as true.

The loop continues indefinitely unless it exits through a branching statement or another control mechanism.

#### 9.3 Variables Declared in for Loops

A variable declared in the initialization section is scoped to the loop.

```
for (int i = 0; i < 3; i++) {
    System.out.println(i);
}

// Compilation error: i is out of scope
// System.out.println(i);
```

### 10. Enhanced for Loop

The enhanced `for` loop iterates over arrays and objects implementing `Iterable`.

```
int[] numbers = {10, 20, 30};

for (int number : numbers) {
    System.out.println(number);
}
```

It is also called the for-each loop.

#### 10.1 Iterating Over Collections

```
List<String> names = List.of("Java", "Spring", "Maven");

for (String name : names) {
    System.out.println(name);
}
```

#### 10.2 Enhanced for Loop Limitations

The enhanced `for` loop does not directly expose the index.

```
int[] numbers = {10, 20, 30};

for (int number : numbers) {
    System.out.println(number);
}
```

If the index is required, use a traditional `for` loop.

For an array of primitive values, assigning the loop variable does not modify the array element.

```
int[] numbers = {1, 2, 3};

for (int number : numbers) {
    number = number * 2;
}

System.out.println(Arrays.toString(numbers)); // [1, 2, 3]
```

For arrays of object references, the loop variable receives a copy of each reference. Mutating the referenced object may affect the original object, but assigning a new reference to the loop variable does not replace the array element.

```
StringBuilder[] values = {
    new StringBuilder("Java")
};

for (StringBuilder value : values) {
    value.append(" SE");
}

System.out.println(values[0]); // Java SE
```

### 11. while Loop

A `while` loop checks its condition before executing the body.

```
int count = 0;

while (count < 3) {
    System.out.println(count);
    count++;
}
```

If the condition is false initially, the body does not execute.

```
int count = 10;

while (count < 5) {
    System.out.println(count);
}
```

No output is produced.

Use `while` when the number of iterations is not necessarily known in advance.

### 12. do-while Loop

A `do-while` loop executes the body before checking the condition.

```
int count = 0;

do {
    System.out.println(count);
    count++;
} while (count < 3);
```

The body executes at least once.

Even if the condition is initially false, the body executes once.

```
int count = 10;

do {
    System.out.println(count);
} while (count < 5);
```

Output:

```
10
```

Notice the semicolon after the `while` condition.

### 13. Loop Comparison

| Loop           | Condition Checked     | Minimum Executions |
| -------------- | --------------------- | ------------------ |
| `for`          | Before each iteration | 0                  |
| Enhanced `for` | During iteration      | 0                  |
| `while`        | Before each iteration | 0                  |
| `do-while`     | After each iteration  | 1                  |

Choose the loop based on the iteration requirements and whether the index or collection element is needed.

### 14. break Statement

The `break` statement terminates the nearest enclosing loop or switch statement.

```
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;
    }

    System.out.println(i);
}
```

Output:

```
0
1
2
3
4
```

Execution continues with the first statement after the loop.

A `break` without a label cannot directly exit multiple nested loops.

### 15. continue Statement

The `continue` statement skips the remaining statements in the current loop iteration.

```
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;
    }

    System.out.println(i);
}
```

Output:

```
1
2
4
5
```

In a traditional `for` loop, the update expression executes after `continue`, before the next condition check.

In a `while` loop, execution returns to the condition check.

### 16. Labeled Statements

Java allows statements to be labeled. Labels are useful when controlling nested loops.

#### 16.1 Labeled break

A labeled `break` exits the statement associated with the label.

```
outer:
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
        if (i == 2 && j == 2) {
            break outer;
        }

        System.out.println(i + ":" + j);
    }
}
```

When `break outer` executes, both loops are exited.

#### 16.2 Labeled continue

A labeled `continue` skips to the next iteration of the labeled loop.

```
outer:
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
        if (j == 2) {
            continue outer;
        }

        System.out.println(i + ":" + j);
    }
}
```

The execution continues with the next iteration of the outer loop.

#### 16.3 Important Rules

* A label identifies a statement, not a variable.
* A labeled `break` can exit the labeled statement.
* A labeled `continue` must target a loop statement.
* An unlabeled `break` or `continue` applies to the nearest enclosing eligible construct.
* Labels are useful for nested loops but should be used sparingly for readability.

### 17. return Statement

The `return` statement exits the current method.

```
static int calculate(int value) {
    if (value < 0) {
        return 0;
    }

    return value * 2;
}
```

For a method with a non-void return type, a compatible value must be returned on every path that completes normally.

A `void` method can use `return;` to exit early.

```
static void process(int value) {
    if (value < 0) {
        return;
    }

    System.out.println(value);
}
```

A `return` inside a loop exits the method, not just the loop.

### 18. Variable Scope in Control Structures

Understanding scope is important for determining whether code compiles.

#### 18.1 Variables Declared Inside a Block

```
if (true) {
    int value = 10;
    System.out.println(value);
}

// Compilation error: value is out of scope
// System.out.println(value);
```

The variable exists only within the block in which it is declared.

#### 18.2 Variables in Switch Blocks

Traditional colon-style switch cases share the switch block's scope. Declaring the same local variable in multiple case groups can therefore cause a compilation error.

```
int value = 1;

switch (value) {
    case 1:
        int result = 10;
        break;

    case 2:
        // Compilation error if declared again in the same switch block
        // int result = 20;
        break;
}
```

Use separate blocks to create independent scopes.

```
switch (value) {
    case 1: {
        int result = 10;
        break;
    }

    case 2: {
        int result = 20;
        break;
    }

    default:
        break;
}
```

#### 18.3 Pattern Variable Scope

Pattern variables are available only where the compiler can establish that the pattern matched.

This is called flow scoping.

```
Object value = "Java";

if (value instanceof String text && !text.isEmpty()) {
    System.out.println(text);
}
```

The scope depends on the flow of control, not merely on the braces surrounding the expression.

### 19. Reachability and Unreachable Statements

Java has compile-time rules governing whether statements are reachable.

For example:

```
return;

// Compilation error: unreachable statement
// System.out.println("After return");
```

A statement following an unconditional `return` is unreachable.

However, Java's reachability rules are not simply general-purpose constant-expression evaluation.

For example:

```
if (false) {
    System.out.println("Never executed");
}
```

This is permitted by Java's reachability rules for conditional statements.

But the following is a compile-time error:

```
while (false) {
    System.out.println("Never executed");
}
```

The body of a `while` statement with a constant-false condition is unreachable.

Be careful when reasoning about unreachable code: Java defines specific compile-time rules rather than relying on every possible runtime inference.

### 20. Common Certification Traps

Pay particular attention to these rules:

1. Conditions in `if`, `while` and `for` must evaluate to `boolean`.
2. Java does not implicitly convert numeric values to boolean.
3. An `else` belongs to the nearest unmatched `if`.
4. The conditional operator evaluates only one of its two result expressions.
5. Traditional switch statements can fall through when `break` is omitted.
6. Arrow-style switch rules do not fall through.
7. A switch expression must be exhaustive.
8. `yield` supplies the result of a switch expression.
9. A traditional switch with a null selector throws `NullPointerException`.
10. Pattern matching switch can handle null using `case null`.
11. A general pattern can dominate a more specific pattern.
12. Pattern variables are available only where their match is established.
13. `&&` can establish pattern-variable scope for its right operand.
14. A `for` loop's update expression executes after a `continue`.
15. A `do-while` loop executes at least once.
16. Enhanced `for` loops work with arrays and `Iterable` objects.
17. Assigning to an enhanced-for variable does not replace the original array or collection element.
18. An unlabeled `break` exits only the nearest eligible construct.
19. A labeled `break` can exit an outer loop.
20. A labeled `continue` starts the next iteration of the labeled loop.
21. `return` exits the current method.
22. Variables declared inside a block are not available outside that block.
23. Traditional switch case labels share the switch block's local-variable scope unless separate blocks are introduced.
24. Java's unreachable-statement rules are compile-time rules, not simply predictions about runtime execution.

### 21. Practical Development Considerations

#### Conditional logic

* Prefer clear conditions over deeply nested `if` statements.
* Use guard clauses to handle invalid or exceptional conditions early.
* Use switch expressions when selecting a value from a finite set of alternatives.
* Use pattern matching to avoid repetitive type checks and casts.

#### Loops

* Ensure loop conditions eventually become false unless an intentional infinite loop is required.
* Avoid modifying a collection while iterating over it unless the iteration mechanism supports that operation.
* Use enhanced `for` loops when the index is unnecessary.
* Use traditional `for` loops when index-based access or controlled iteration is needed.

#### Pattern matching

* Order more specific patterns before general patterns.
* Include explicit null handling when null is a valid input.
* Use guarded patterns for additional conditions.
* Keep pattern-switch branches readable and exhaustive.

### 22. Official References

* [Java SE 25 Documentation](https://docs.oracle.com/en/java/javase/25/)
* [Java Language Specification, Java SE 25](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)
* [JLS Chapter 14: Blocks, Statements, and Patterns](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
* [JLS Chapter 15: Expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
* [JLS Chapter 6: Names, Scope, and Declarations](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html)
* [Java SE 25 API Specification](https://docs.oracle.com/en/java/javase/25/docs/api/)

***

### 23. Study Checklist

* Understand `if`, `if-else`, nested `if` and `else-if`.
* Understand dangling-else behavior.
* Understand the conditional operator and its typing rules.
* Understand traditional switch statements and fall-through.
* Understand switch with `String` and enum values.
* Understand switch expressions and arrow labels.
* Understand `yield` and switch exhaustiveness.
* Understand pattern matching with `instanceof`.
* Understand pattern-variable flow scoping.
* Understand pattern matching for switch.
* Understand guarded patterns, null handling and pattern dominance.
* Understand `for`, enhanced `for`, `while` and `do-while`.
* Understand initialization, condition and update execution order.
* Understand `break`, `continue` and `return`.
* Understand labeled statements and nested-loop behavior.
* Understand variable scope in loops, blocks and switch statements.
* Understand reachability and unreachable-statement compile-time rules.

**Completion goal:** Be able to analyze any Java control-flow snippet, determine whether it compiles, trace its execution step by step, and identify the exact output or runtime behavior.
