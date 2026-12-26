# Markdown Documentation Comments

**JEP:** 467\
**Status:** Final\
**Introduced in:** Java 23\
**Category:** Platform and Tooling

### 1. Overview

Java 23 introduces support for writing Javadoc documentation comments using Markdown syntax.

Traditionally, Java developers write documentation comments using `/** ... */`, combining HTML elements and JavaDoc tags such as `@param`, `@return`, and `@throws`.

With JEP 467, developers can write documentation comments using three forward slashes (`///`) and familiar Markdown syntax.

The standard Javadoc doclet supports CommonMark Markdown, with additional support for JavaDoc tags and links to Java program elements.

This makes API documentation easier to write, read, and maintain directly in Java source files.

### 2. Problem Statement

Traditional JavaDoc comments often require HTML markup for formatting, lists, tables, and code examples.

For example:

```
/**
 * Calculates the total amount.
 *
 * <p>The calculation includes:
 * <ul>
 *   <li>Base amount</li>
 *   <li>Applicable tax</li>
 * </ul>
 *
 * @param amount the base amount
 * @param taxRate the applicable tax rate
 * @return the calculated total
 */
public BigDecimal calculateTotal(BigDecimal amount, BigDecimal taxRate) {
    return amount.add(amount.multiply(taxRate));
}
```

Although this works, HTML-heavy documentation can be harder to read and maintain in source code.

JEP 467 addresses this by allowing developers to use Markdown for common documentation structures without losing JavaDoc functionality.

### 3. What's New in Java 25

Markdown documentation comments were introduced as a final feature in Java 23 through JEP 467.

Java 25 continues to support this feature without requiring preview flags.

The new syntax uses three forward slashes:

```
/// Documentation written using Markdown.
public class PaymentService {
}
```

The standard Javadoc tool recognizes consecutive `///` lines as a documentation comment when they appear immediately before a supported Java declaration.

#### 3.1 Markdown Formatting

CommonMark formatting can be used directly.

```
/// Calculates the total payment amount.
///
/// The calculation includes:
///
/// - Base amount
/// - Applicable tax
/// - Additional charges
///
/// The returned amount is rounded according to the configured
/// currency precision.
public BigDecimal calculateTotal() {
    // Implementation
}
```

Supported Markdown constructs include:

* Headings
* Bold and italic text
* Ordered and unordered lists
* Links
* Inline code
* Fenced code blocks
* Simple tables

#### 3.2 JavaDoc Tags Remain Supported

Existing JavaDoc tags continue to work inside Markdown documentation comments.

For example:

```
/// Calculates the total payment amount.
///
/// @param amount the base amount
/// @param taxRate the applicable tax rate
/// @return the calculated total
/// @throws IllegalArgumentException if the amount is negative
public BigDecimal calculateTotal(
        BigDecimal amount,
        BigDecimal taxRate) {
    // Implementation
}
```

This means developers can combine Markdown formatting with familiar JavaDoc tags.

#### 3.3 Links to Java Program Elements

Java 23 introduces convenient Markdown-style links to Java program elements.

For example:

```
/// Returns the account associated with the specified identifier.
///
/// The returned object is represented by [Account].
///
/// The lookup uses [AccountRepository#findById(Long)].
///
/// @param accountId the account identifier
/// @return the matching account
public Account getAccount(Long accountId) {
    // Implementation
}
```

A reference enclosed in square brackets can link to a Java program element.

Examples:

| Syntax                 | Target                |
| ---------------------- | --------------------- |
| `[Account]`            | Class                 |
| `[java.util.List]`     | Fully qualified class |
| `[Account#status]`     | Field                 |
| `[Account#isActive()]` | Method                |
| `[java.util]`          | Package               |
| `[java.base/]`         | Module                |

Alternative link text is also supported:

```
/// Returns [the account details][Account].
```

This is equivalent to the traditional JavaDoc `{@linkplain ...}` functionality.

#### 3.4 Markdown Tables

Simple tables using GitHub Flavored Markdown table syntax are supported.

```
/// Supported payment channels:
///
/// | Channel | Description |
/// |---------|-------------|
/// | IPS     | Instant payment |
/// | SARIE   | Domestic transfer |
/// | SADAD   | Bill payment |
public class PaymentChannel {
}
```

These tables are useful for documenting supported values, configuration options, and API behavior.

For tables requiring captions or additional accessibility features, HTML tables are still recommended.

### 4. How It Works

Markdown documentation comments are recognized by the standard Javadoc doclet.

The processing flow is:

1. The developer writes consecutive `///` comments immediately before a Java declaration.
2. The Javadoc tool identifies the comment as a Markdown documentation comment.
3. The tool processes its Markdown content and supported JavaDoc tags.
4. Markdown formatting is converted into HTML.
5. The generated documentation is included in the Javadoc output.

The important distinction is that `///` is still Java line-comment syntax. JavaDoc tooling gives a consecutive series of these comments documentation meaning.

#### 4.1 Contiguous Comment Lines

All lines belonging to a Markdown documentation comment must begin with `///`.

A blank line must also begin with `///`.

Correct:

```
/// Retrieves the account.
///
/// Returns the account associated with the identifier.
///
/// @param id account identifier
/// @return matching account
public Account findAccount(Long id) {
    // Implementation
}
```

Incorrect:

```
/// Retrieves the account.

/// Returns the account associated with the identifier.
public Account findAccount(Long id) {
    // Implementation
}
```

In the incorrect example, the completely blank line terminates the first comment. The second comment is treated separately, and the first comment is not part of the documentation for the declaration.

#### 4.2 Mixing Traditional and Markdown Comments

Both documentation styles can coexist in the same Java source file.

```
/**
 * Traditional JavaDoc documentation.
 */
public class Account {
}

/// Markdown documentation for another declaration.
public class Payment {
}
```

There is no requirement to convert an entire project to Markdown.

Developers can adopt the new format gradually.

#### 4.3 Markdown and HTML Together

Markdown comments can also contain HTML when a particular structure is not conveniently represented using Markdown.

For example:

```
/// Supported payment types:
///
/// <ul>
///   <li>Local transfer</li>
///   <li>International transfer</li>
/// </ul>
public class PaymentType {
}
```

Markdown and HTML can be combined where necessary. However, Markdown syntax is not interpreted inside HTML blocks, so use HTML deliberately.

### 5. Practical Backend Examples

#### 5.1 Documenting a Service Method

A backend service method can use Markdown to describe its purpose, behavior, parameters, and return value.

```
/// Processes a payment request.
///
/// The operation performs the following steps:
///
/// 1. Validates the payment request.
/// 2. Checks transaction limits.
/// 3. Executes the payment.
/// 4. Returns the payment result.
///
/// @param request the payment request
/// @return the payment execution result
/// @throws IllegalArgumentException if the request is invalid
public PaymentResult processPayment(PaymentRequest request) {
    // Implementation
}
```

This improves readability while preserving standard JavaDoc metadata.

#### 5.2 Documenting Exceptions and Constraints

Markdown can make complex validation rules easier to understand.

```
/// Validates the requested transfer amount.
///
/// The amount must satisfy the following conditions:
///
/// - It must be greater than zero.
/// - It must not exceed the configured transaction limit.
/// - It must have no more than two fractional digits.
///
/// @param amount requested transfer amount
/// @throws IllegalArgumentException if any validation rule fails
public void validateAmount(BigDecimal amount) {
    // Implementation
}
```

#### 5.3 Documenting Configuration Classes

Markdown is useful for documenting configuration properties and their expected values.

```
/// Configuration for payment processing.
///
/// | Property | Description |
/// |----------|-------------|
/// | `payment.timeout` | External payment timeout |
/// | `payment.retry-count` | Maximum retry attempts |
/// | `payment.enabled` | Enables payment processing |
///
/// Configure these properties in the application configuration file.
@ConfigurationProperties(prefix = "payment")
public class PaymentProperties {
}
```

#### 5.4 Including Code Examples

Fenced code blocks can be used to include configuration examples or usage instructions.

````
/// Configures the payment integration.
///
/// Example configuration:
///
/// ```yaml
/// payment:
///   timeout: 5s
///   retry-count: 3
///   enabled: true
/// ```
///
/// @see PaymentClient
public class PaymentConfiguration {
}
````

For more advanced documentation examples, the existing JavaDoc `{@snippet ...}` tag is also supported.

### 6. Generating Javadoc

No additional Maven dependency or preview flag is required.

Use JDK 23 or later to generate documentation containing Markdown documentation comments.

#### 6.1 Using the Javadoc Command

For a Java source file:

```
javadoc -d target/javadoc \
  -sourcepath src/main/java \
  com.example.payment
```

The generated HTML documentation is placed under `target/javadoc`.

#### 6.2 Using Maven

For Maven projects, the Maven Javadoc Plugin can generate documentation.

Run:

```
mvn javadoc:javadoc
```

A typical plugin configuration is:

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-javadoc-plugin</artifactId>
    <version>3.11.3</version>
    <configuration>
        <source>25</source>
        <failOnError>true</failOnError>
    </configuration>
</plugin>
```

Ensure the Maven Javadoc Plugin uses a Javadoc executable from JDK 23 or later. For reproducible builds, configure the Maven toolchain or Javadoc executable explicitly when Maven itself may run under a different JDK.

The `source` configuration specifies the source language level; it does not upgrade the Javadoc executable.

### 7. Advantages

* **Improved readability:** Documentation is easier to understand directly in Java source files.
* **Less HTML:** Common formatting no longer requires HTML markup.
* **JavaDoc compatibility:** Existing tags such as `@param`, `@return`, and `@throws` remain supported.
* **Better API references:** Markdown-style links provide convenient references to Java classes and methods.
* **Gradual adoption:** Traditional and Markdown documentation comments can coexist.
* **Code examples:** Fenced code blocks and existing JavaDoc snippet functionality are supported.
* **Consistent documentation:** Developers can use familiar Markdown conventions across source documentation and external technical documentation.

### 8. Limitations and Considerations

#### 8.1 Requires JDK 23 or Later for Markdown Processing

Java 21 and Java 22 do not recognize `///` comments as Markdown documentation comments.

Use a JDK 23 or later Javadoc tool to generate documentation using this syntax.

#### 8.2 Existing Triple-Slash Comments

An important migration consideration is that `///` was already valid Java line-comment syntax before Java 23.

For example, a project may contain:

```
/// Internal implementation note.
public void process() {
}
```

Before Java 23, this is an ordinary line comment.

From Java 23 onward, a consecutive series of these comments immediately before a declaration can be interpreted as a documentation comment.

When upgrading an existing project, review triple-slash comments and distinguish actual documentation from implementation notes.

Use `//` for ordinary implementation comments and `///` for Markdown documentation comments.

#### 8.3 Markdown Is Not a Replacement for Every HTML Feature

CommonMark covers common documentation needs, but advanced HTML structures may still require HTML markup.

For example, complex tables with captions and accessibility requirements should use HTML where necessary.

#### 8.4 Documentation Still Needs Validation

Markdown syntax does not guarantee that generated documentation will be meaningful or correct.

Review generated Javadoc output to verify:

* Links resolve correctly.
* JavaDoc tags are valid.
* Code examples are readable.
* Tables and headings render as expected.
* Documentation is attached to the intended declaration.

#### 8.5 Not Every Markdown Convention Is Supported

The standard doclet supports CommonMark with specific extensions, not every feature available in GitHub Flavored Markdown or other Markdown processors.

Check the Javadoc guide when using advanced Markdown features.

### 9. Compatibility and Migration

| Java Version | Availability             |
| ------------ | ------------------------ |
| Java 21      | Not supported by Javadoc |
| Java 22      | Not supported by Javadoc |
| Java 23      | Final feature introduced |
| Java 24      | Supported                |
| Java 25      | Supported                |

#### Migration Recommendations

For projects moving from Java 21 to Java 25:

1. Identify existing `///` comments.
2. Convert ordinary implementation comments to `//`.
3. Use `///` for documentation intended to be processed by Javadoc.
4. Keep existing `/** ... */` comments where they remain appropriate.
5. Update the Javadoc toolchain to JDK 23 or later.
6. Generate Javadoc as part of the build and review the generated output.

There are no application runtime changes associated with this feature.

### 10. Summary

JEP 467 modernizes Java API documentation by introducing Markdown support in Javadoc comments.

Developers can use `///` comments with Markdown formatting, tables, code blocks, links, and existing JavaDoc tags.

For backend projects, this is particularly useful for documenting service contracts, configuration properties, validation rules, exceptions, and API behavior.

The feature is final from Java 23 and works in Java 25 without preview flags or additional runtime dependencies.

### 11. References

* [JEP 467 – Markdown Documentation Comments](https://openjdk.org/jeps/467)
* [Java 25 Javadoc Guide – Markdown in Documentation Comments](https://docs.oracle.com/en/java/javase/25/javadoc/using-markdown-documentation-comments.html)
* [JavaDoc Documentation Comment Specification](https://docs.oracle.com/en/java/javase/25/docs/specs/javadoc/doc-comment-spec.html)
* [Java 25 Javadoc Tool Documentation](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javadoc.html)
* [Java 23 Migration Guide](https://docs.oracle.com/en/java/javase/23/migrate/significant-changes-jdk-23.html)

