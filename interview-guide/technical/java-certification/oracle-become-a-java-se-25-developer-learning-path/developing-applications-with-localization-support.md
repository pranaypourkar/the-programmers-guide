# Developing Applications with Localization Support

### 1. Overview

Java provides localization APIs that allow applications to adapt their behaviour and presentation to different languages, countries, regions, and cultural conventions.

Localization is commonly abbreviated as **L10n**.

Internationalization, abbreviated as **I18n**, is the process of designing an application so it can support multiple locales without requiring major code changes.

Localization applies the appropriate language and regional conventions to that application.

Examples include:

* Displaying dates in different regional formats.
* Formatting numbers and currencies.
* Translating application messages.
* Supporting locale-specific text.
* Comparing and sorting strings according to language rules.
* Selecting language-specific resource files.

Important Java APIs include:

* `java.util.Locale`
* `java.util.ResourceBundle`
* `java.text.NumberFormat`
* `java.text.DateFormat`
* `java.text.MessageFormat`
* `java.text.Collator`
* `java.time.format.DateTimeFormatter`

***

### 2. Understanding Locale

A `Locale` represents a specific geographical, political, or cultural region.

It influences how Java formats and interprets text, numbers, currencies, and dates.

A locale can represent:

* A language.
* A language and country.
* A language, country, and variant.
* More detailed locale information, including script and extensions.

Examples:

| Locale  | Meaning                               |
| ------- | ------------------------------------- |
| `en`    | English                               |
| `en_US` | English as used in the United States  |
| `en_GB` | English as used in the United Kingdom |
| `fr_FR` | French as used in France              |
| `de_DE` | German as used in Germany             |
| `ja_JP` | Japanese as used in Japan             |
| `hi_IN` | Hindi as used in India                |

#### 2.1 Creating Locale objects

The modern recommended approach is to use `Locale.Builder` or the predefined constants where available.

```
Locale locale1 = Locale.US;
Locale locale2 = Locale.UK;
Locale locale3 = Locale.FRANCE;

Locale locale4 = Locale.of("en", "IN");
Locale locale5 = Locale.of("fr", "FR");
```

You can also use the builder:

```
Locale locale =
    new Locale.Builder()
        .setLanguage("en")
        .setRegion("IN")
        .build();
```

The builder supports more detailed locale configuration.

#### 2.2 Locale components

```
Locale locale = Locale.of("en", "IN");

System.out.println(locale.getLanguage());
System.out.println(locale.getCountry());
System.out.println(locale.getScript());
System.out.println(locale.getVariant());
```

Important methods:

| Method                 | Purpose                                                  |
| ---------------------- | -------------------------------------------------------- |
| `getLanguage()`        | Returns the language code                                |
| `getCountry()`         | Returns the country or region code                       |
| `getScript()`          | Returns the script code                                  |
| `getVariant()`         | Returns the variant                                      |
| `toLanguageTag()`      | Returns a BCP 47 language tag                            |
| `toString()`           | Returns the locale's string representation               |
| `getDisplayLanguage()` | Returns the language name for the default display locale |
| `getDisplayCountry()`  | Returns the country name for the default display locale  |

Example:

```
Locale locale = Locale.of("fr", "FR");

System.out.println(locale.getLanguage()); // fr
System.out.println(locale.getCountry());  // FR
```

#### 2.3 Language tags

Java supports BCP 47 language tags.

Examples:

```
Locale locale1 = Locale.forLanguageTag("en-US");
Locale locale2 = Locale.forLanguageTag("fr-FR");
Locale locale3 = Locale.forLanguageTag("zh-Hans-CN");
```

A language tag can include:

* Language.
* Script.
* Region.
* Variants.
* Extensions.

Use `toLanguageTag()` to convert a locale into its language-tag representation.

```
Locale locale = Locale.of("en", "IN");

System.out.println(locale.toLanguageTag());
```

#### 2.4 Default locale

Java maintains default locales.

Two particularly important methods are:

```
Locale.getDefault();
Locale.getDefault(Locale.Category.FORMAT);
Locale.getDefault(Locale.Category.DISPLAY);
```

The default locale can influence formatting and display behaviour.

The categories have different purposes:

| Category  | Purpose                                                        |
| --------- | -------------------------------------------------------------- |
| `FORMAT`  | Number, date, time, and currency formatting                    |
| `DISPLAY` | Display names of languages, countries, and similar information |

You can change the default locale:

```
Locale.setDefault(Locale.FRANCE);
```

You can also change a specific category:

```
Locale.setDefault(
    Locale.Category.FORMAT,
    Locale.US);
```

Changing the global default locale can affect other parts of the application. Prefer passing an explicit `Locale` to formatting APIs when predictable behaviour is required.

***

### 3. ResourceBundle

`ResourceBundle` is used to store locale-specific application messages and resources separately from application logic.

It allows an application to select the appropriate resource bundle based on the requested locale.

Typical use cases:

* Translated messages.
* Button labels.
* Error messages.
* Application titles.
* Validation messages.
* Locale-specific configuration values.

#### 3.1 Property resource bundles

Create resource files:

**Messages.properties**

```
welcome=Welcome
goodbye=Goodbye
```

**Messages\_fr.properties**

```
welcome=Bienvenue
goodbye=Au revoir
```

**Messages\_de.properties**

```
welcome=Willkommen
goodbye=Auf Wiedersehen
```

These files should be available on the application's classpath in the appropriate package.

Load a bundle:

```
Locale locale = Locale.FRANCE;

ResourceBundle bundle =
    ResourceBundle.getBundle("Messages", locale);

System.out.println(bundle.getString("welcome"));
```

Output:

```
Bienvenue
```

The base name is `"Messages"`, not `"Messages_fr.properties"`.

#### 3.2 Resource bundle naming convention

A common naming convention is:

```
BaseName_language_country_variant
```

For example:

```
Messages.properties
Messages_en.properties
Messages_en_US.properties
Messages_fr.properties
Messages_fr_FR.properties
```

The base bundle is normally the unqualified file:

```
Messages.properties
```

Java uses the requested locale to search for an appropriate candidate bundle.

#### 3.3 ResourceBundle.getBundle()

Common overloads include:

```
ResourceBundle.getBundle("Messages");

ResourceBundle.getBundle(
    "Messages",
    Locale.FRANCE);

ResourceBundle.getBundle(
    "Messages",
    Locale.US,
    classLoader);
```

The overload with a `Locale` allows the application to explicitly request a locale.

The class-loader overload allows the application to specify where bundles should be loaded from.

#### 3.4 Resource bundle fallback

Suppose these files exist:

```
Messages.properties
Messages_en.properties
Messages_en_US.properties
Messages_fr.properties
```

The application requests:

```
ResourceBundle bundle =
    ResourceBundle.getBundle(
        "Messages",
        Locale.CANADA);
```

Java searches for candidate bundles based on the requested locale and its fallback rules.

The lookup may use:

1. `Messages_en_CA.properties`
2. `Messages_en.properties`
3. `Messages.properties`

If the requested bundle cannot be found, Java can also apply its default-locale fallback process.

The exact lookup sequence depends on the requested locale, the default locale, available candidate bundles, and the resource-bundle implementation.

If no suitable bundle can be found, `MissingResourceException` is thrown.

**Important:** Resource bundle fallback is not simply a rule that always selects the default locale. Candidate lookup and default-locale fallback are separate parts of the process.

#### 3.5 Accessing resource values

```
ResourceBundle bundle =
    ResourceBundle.getBundle(
        "Messages",
        Locale.US);

String welcome = bundle.getString("welcome");

Object value = bundle.getObject("welcome");
```

Useful methods:

| Method             | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| `getString()`      | Retrieves a string value                               |
| `getObject()`      | Retrieves an object value                              |
| `getStringArray()` | Retrieves a string array                               |
| `containsKey()`    | Checks whether a key exists                            |
| `keySet()`         | Returns the available keys                             |
| `getLocale()`      | Returns the locale associated with the selected bundle |

If a requested key is missing, `MissingResourceException` is thrown.

#### 3.6 ListResourceBundle

Resource bundles can also be implemented using Java classes.

```
public class Messages_en extends ListResourceBundle {

    @Override
    protected Object[][] getContents() {

        return new Object[][] {
            {"welcome", "Welcome"},
            {"goodbye", "Goodbye"}
        };
    }
}
```

A localized implementation could be:

```
public class Messages_fr extends ListResourceBundle {

    @Override
    protected Object[][] getContents() {

        return new Object[][] {
            {"welcome", "Bienvenue"},
            {"goodbye", "Au revoir"}
        };
    }
}
```

Load them using:

```
ResourceBundle bundle =
    ResourceBundle.getBundle(
        "Messages",
        Locale.FRANCE);
```

#### 3.7 PropertyResourceBundle

`PropertyResourceBundle` is the standard implementation used for property-based resource bundles.

It can be created from an `InputStream` or a `Reader`.

For predictable character encoding, a `Reader` with an explicit charset is useful.

```
try (Reader reader =
         Files.newBufferedReader(
             Path.of("Messages_fr.properties"),
             StandardCharsets.UTF_8)) {

    ResourceBundle bundle =
        new PropertyResourceBundle(reader);
}
```

Modern Java property resource bundles use UTF-8 as the default encoding, with compatibility behaviour for older encodings where applicable. Using an explicit `Reader` makes the intended encoding clear.

***

### 4. NumberFormat

`NumberFormat` formats and parses numbers according to locale-specific conventions.

Different locales may use different:

* Decimal separators.
* Grouping separators.
* Currency symbols.
* Number patterns.

Example:

```
double amount = 1234567.89;

NumberFormat format =
    NumberFormat.getInstance(Locale.US);

System.out.println(format.format(amount));
```

Typical output:

```
1,234,567.89
```

For Germany:

```
NumberFormat format =
    NumberFormat.getInstance(Locale.GERMANY);

System.out.println(format.format(1234567.89));
```

Typical output:

```
1.234.567,89
```

#### 4.1 Common NumberFormat factories

```
NumberFormat.getInstance(locale);

NumberFormat.getNumberInstance(locale);

NumberFormat.getIntegerInstance(locale);

NumberFormat.getCurrencyInstance(locale);

NumberFormat.getPercentInstance(locale);
```

| Method                  | Purpose                     |
| ----------------------- | --------------------------- |
| `getInstance()`         | General number formatting   |
| `getNumberInstance()`   | Number formatting           |
| `getIntegerInstance()`  | Integer-oriented formatting |
| `getCurrencyInstance()` | Currency formatting         |
| `getPercentInstance()`  | Percentage formatting       |

#### 4.2 Currency formatting

```
NumberFormat currency =
    NumberFormat.getCurrencyInstance(Locale.US);

System.out.println(currency.format(1250.50));
```

Typical output:

```
$1,250.50
```

For India:

```
NumberFormat currency =
    NumberFormat.getCurrencyInstance(
        Locale.of("en", "IN"));

System.out.println(currency.format(1250.50));
```

The result uses the locale's currency conventions.

#### 4.3 Integer formatting

```
NumberFormat integerFormat =
    NumberFormat.getIntegerInstance(Locale.US);

System.out.println(integerFormat.format(12345.67));
```

Integer-oriented formatting rounds the numeric value to an integer for display.

#### 4.4 Percentage formatting

```
NumberFormat percent =
    NumberFormat.getPercentInstance(Locale.US);

System.out.println(percent.format(0.75));
```

Typical output:

```
75%
```

Percentage formatting generally multiplies the value by 100 for presentation.

#### 4.5 Controlling fraction digits

```
NumberFormat format =
    NumberFormat.getNumberInstance(Locale.US);

format.setMinimumFractionDigits(2);
format.setMaximumFractionDigits(2);

System.out.println(format.format(123.4));
```

Output:

```
123.40
```

Useful methods:

```
setMinimumFractionDigits()
setMaximumFractionDigits()
setMinimumIntegerDigits()
setMaximumIntegerDigits()
setGroupingUsed()
setRoundingMode()
```

#### 4.6 Parsing numbers

`NumberFormat` can parse locale-specific numeric strings.

```
NumberFormat format =
    NumberFormat.getInstance(Locale.US);

Number number = format.parse("1,234.56");

System.out.println(number);
```

`parse()` returns a `Number`.

It can throw `ParseException`.

A parsing detail worth remembering: the basic `parse(String)` method can parse a valid prefix and may leave trailing text unconsumed. Use `ParsePosition` when the application must verify how much input was consumed.

***

### 5. DecimalFormat

`DecimalFormat` provides more control over numeric formatting using patterns.

Example:

```
DecimalFormat format =
    new DecimalFormat("#,##0.00");

System.out.println(format.format(1234567.8));
```

Output:

```
1,234,567.80
```

#### 5.1 Common pattern symbols

| Symbol | Meaning                        |
| ------ | ------------------------------ |
| `0`    | Required digit                 |
| `#`    | Optional digit                 |
| `.`    | Decimal separator placeholder  |
| `,`    | Grouping separator placeholder |
| `%`    | Percentage                     |
| `¤`    | Currency sign                  |
| `E`    | Exponent separator             |
| `-`    | Minus sign                     |

Examples:

| Pattern | Example value | Result   |
| ------- | ------------- | -------- |
| `0.00`  | 12.5          | `12.50`  |
| `#.##`  | 12.5          | `12.5`   |
| `0000`  | 25            | `0025`   |
| `#,##0` | 12345         | `12,345` |
| `0%`    | 0.25          | `25%`    |

#### 5.2 Applying a locale

```
DecimalFormatSymbols symbols =
    DecimalFormatSymbols.getInstance(Locale.GERMANY);

DecimalFormat format =
    new DecimalFormat("#,##0.00", symbols);

System.out.println(format.format(12345.67));
```

The decimal and grouping symbols are selected from the locale.

#### 5.3 DecimalFormatSymbols

`DecimalFormatSymbols` allows customization of symbols such as:

* Decimal separator.
* Grouping separator.
* Currency symbol.
* Percent symbol.
* Minus sign.
* Zero digit.

Example:

```
DecimalFormatSymbols symbols =
    DecimalFormatSymbols.getInstance(Locale.US);

symbols.setDecimalSeparator(',');
symbols.setGroupingSeparator('.');

DecimalFormat format =
    new DecimalFormat("#,##0.00", symbols);
```

***

### 6. DateFormat

`DateFormat` provides locale-sensitive formatting and parsing for date and time values.

It works primarily with the legacy `java.util.Date` API.

Common factories:

```
DateFormat.getDateInstance(locale);

DateFormat.getTimeInstance(locale);

DateFormat.getDateTimeInstance(locale);
```

Example:

```
Date date = new Date();

DateFormat format =
    DateFormat.getDateInstance(
        DateFormat.LONG,
        Locale.US);

System.out.println(format.format(date));
```

#### 6.1 Date and time styles

The available style constants are:

| Constant | Description           |
| -------- | --------------------- |
| `FULL`   | Full representation   |
| `LONG`   | Long representation   |
| `MEDIUM` | Medium representation |
| `SHORT`  | Short representation  |

Example:

```
DateFormat format =
    DateFormat.getDateInstance(
        DateFormat.FULL,
        Locale.FRANCE);
```

#### 6.2 Date-time formatting

```
DateFormat format =
    DateFormat.getDateTimeInstance(
        DateFormat.MEDIUM,
        DateFormat.SHORT,
        Locale.US);

System.out.println(format.format(new Date()));
```

#### 6.3 Parsing dates

```
DateFormat format =
    DateFormat.getDateInstance(
        DateFormat.SHORT,
        Locale.US);

Date date = format.parse("12/26/26");
```

`parse()` can throw `ParseException`.

By default, `DateFormat` parsing is lenient.

You can disable lenient parsing:

```
format.setLenient(false);
```

When lenient parsing is disabled, invalid date values are rejected rather than being normalized.

***

### 7. DateTimeFormatter and the Modern Date-Time API

The modern Java Date-Time API is part of `java.time`.

`DateTimeFormatter` supports locale-sensitive formatting and parsing for types such as:

* `LocalDate`
* `LocalTime`
* `LocalDateTime`
* `ZonedDateTime`
* `OffsetDateTime`

Example:

```
LocalDate date =
    LocalDate.of(2026, 12, 26);

DateTimeFormatter formatter =
    DateTimeFormatter.ofLocalizedDate(
        FormatStyle.LONG)
        .withLocale(Locale.FRANCE);

System.out.println(date.format(formatter));
```

#### 7.1 Localized date formatting

```
DateTimeFormatter formatter =
    DateTimeFormatter
        .ofLocalizedDate(FormatStyle.FULL)
        .withLocale(Locale.US);
```

Available styles:

* `FormatStyle.FULL`
* `FormatStyle.LONG`
* `FormatStyle.MEDIUM`
* `FormatStyle.SHORT`

Other factories include:

```
DateTimeFormatter.ofLocalizedTime(FormatStyle.SHORT);

DateTimeFormatter.ofLocalizedDateTime(
    FormatStyle.MEDIUM);
```

#### 7.2 Formatting with a specific pattern

```
DateTimeFormatter formatter =
    DateTimeFormatter.ofPattern(
        "dd MMMM uuuu",
        Locale.US);

LocalDate date =
    LocalDate.of(2026, 12, 26);

System.out.println(date.format(formatter));
```

Output:

```
26 December 2026
```

The locale determines localized text such as month and day names.

#### 7.3 Parsing localized dates

```
DateTimeFormatter formatter =
    DateTimeFormatter
        .ofLocalizedDate(FormatStyle.SHORT)
        .withLocale(Locale.US);

LocalDate date =
    LocalDate.parse("12/26/26", formatter);
```

Localized date patterns can vary by locale. Do not assume the same textual representation works across regions.

#### 7.4 Resolver styles

`DateTimeFormatter` supports different resolver styles.

```
DateTimeFormatter formatter =
    DateTimeFormatter
        .ofPattern("uuuu-MM-dd")
        .withResolverStyle(ResolverStyle.STRICT);
```

| Resolver style | Behaviour                           |
| -------------- | ----------------------------------- |
| `STRICT`       | Requires valid date and time values |
| `SMART`        | Applies reasonable resolution rules |
| `LENIENT`      | Allows more permissive resolution   |

This is different from the legacy `DateFormat.setLenient()` API.

#### 7.5 Important pattern symbols

| Symbol | Meaning              |
| ------ | -------------------- |
| `u`    | Proleptic year       |
| `y`    | Year of era          |
| `Y`    | Week-based year      |
| `M`    | Month                |
| `d`    | Day of month         |
| `D`    | Day of year          |
| `E`    | Day name             |
| `H`    | Hour of day (0–23)   |
| `h`    | Hour in AM/PM (1–12) |
| `m`    | Minute               |
| `s`    | Second               |
| `S`    | Fraction of second   |
| `a`    | AM/PM marker         |
| `z`    | Time-zone name       |
| `V`    | Time-zone ID         |
| `X`    | ISO offset           |

**Important:** `MM` represents a month, while `mm` represents minutes.

Similarly, `HH` is a 24-hour clock representation, while `hh` is a 12-hour representation.

***

### 8. MessageFormat

`MessageFormat` formats messages containing placeholders.

It is useful for localized messages where the sentence structure can change between languages.

Example:

```
String pattern = "Hello {0}, you have {1} messages.";

String result =
    MessageFormat.format(
        pattern,
        "John",
        5);

System.out.println(result);
```

Output:

```
Hello John, you have 5 messages.
```

#### 8.1 Using MessageFormat with a locale

```
MessageFormat format =
    new MessageFormat(
        "Total amount: {0,number,currency}",
        Locale.US);

System.out.println(
    format.format(new Object[] {1250.50}));
```

The locale controls the formatting of the numeric value.

#### 8.2 MessageFormat argument types

Common argument types include:

| Type     | Purpose                                      |
| -------- | -------------------------------------------- |
| `number` | Number formatting                            |
| `date`   | Date formatting                              |
| `time`   | Time formatting                              |
| `choice` | Selects message text based on numeric ranges |

Examples:

```
MessageFormat.format(
    "Amount: {0,number,currency}",
    1000.50);
```

```
MessageFormat.format(
    "Date: {0,date,long}",
    new Date());
```

#### 8.3 ChoiceFormat

`ChoiceFormat` selects text based on a numeric value.

Example:

```
double[] limits = {0, 1, 2};

String[] messages = {
    "No files",
    "One file",
    "Multiple files"
};

ChoiceFormat choice =
    new ChoiceFormat(limits, messages);

System.out.println(choice.format(0));
System.out.println(choice.format(1));
System.out.println(choice.format(5));
```

The result depends on the range selected by the choice limits.

#### 8.4 Escaping special characters

`MessageFormat` uses braces and apostrophes as part of its pattern syntax.

For literal braces, apostrophes, or other special pattern content, the pattern may need quoting.

For example:

```
MessageFormat format =
    new MessageFormat(
        "User '{' {0} '}' logged in.");

System.out.println(format.format(
    new Object[] {"John"}));
```

The apostrophe quoting rules are important when constructing complex message patterns.

***

### 9. Collator

`Collator` performs locale-sensitive string comparison.

Ordinary `String.compareTo()` compares strings based on their Unicode values. It does not apply language-specific collation rules.

`Collator` supports culturally appropriate comparison.

Example:

```
Collator collator =
    Collator.getInstance(Locale.FRENCH);

int result =
    collator.compare("cote", "côte");
```

The comparison follows French collation rules.

#### 9.1 Collation strength

`Collator` provides different comparison strengths.

| Strength    | Description                                   |
| ----------- | --------------------------------------------- |
| `PRIMARY`   | Usually distinguishes base letters            |
| `SECONDARY` | Also distinguishes accent differences         |
| `TERTIARY`  | Also distinguishes case and other differences |
| `IDENTICAL` | Performs the strongest comparison             |

Example:

```
Collator collator =
    Collator.getInstance(Locale.US);

collator.setStrength(Collator.PRIMARY);

System.out.println(
    collator.compare("resume", "résumé"));
```

At primary strength, accent differences are generally ignored.

#### 9.2 Sorting using Collator

```
List<String> names =
    new ArrayList<>(
        List.of("Émile", "Alice", "Zoë"));

Collator collator =
    Collator.getInstance(Locale.FRENCH);

names.sort(collator);
```

The strings are sorted using locale-sensitive collation rules.

#### 9.3 CollationKey

For repeated comparisons, `CollationKey` can improve performance.

```
Collator collator =
    Collator.getInstance(Locale.US);

CollationKey key1 =
    collator.getCollationKey("Apple");

CollationKey key2 =
    collator.getCollationKey("Banana");

System.out.println(key1.compareTo(key2));
```

A collation key represents a string in a form suitable for comparison by the associated collation rules.

***

### 10. Locale-Sensitive Case Conversion

String case conversion can depend on locale.

Example:

```
String value = "i";

System.out.println(
    value.toUpperCase(Locale.US));
```

Use explicit locales when case conversion has language-specific meaning.

For locale-independent identifiers, protocol tokens, and internal keys, use:

```
String normalized =
    value.toLowerCase(Locale.ROOT);
```

`Locale.ROOT` represents the root locale and is useful for language-neutral operations.

Avoid assuming that uppercasing or lowercasing always produces the same result across all locales.

***

### 11. Locale Categories and Locale Providers

Java uses locale data providers to supply locale-specific formatting and related information.

The `Locale` API provides categories such as:

* `FORMAT`
* `DISPLAY`

The runtime can use different locale data sources depending on its configuration.

The `java.locale.providers` system property controls the order of locale data providers.

Common provider names include:

* `CLDR`
* `COMPAT`
* `SPI`
* `HOST`
* `JRE` in older Java configurations

For modern Java applications, CLDR is an important source of locale data.

Provider availability and defaults can vary by Java release and runtime configuration. Avoid assuming that every environment produces identical locale-formatted output.

***

### 12. Resource Bundles and Message Formatting Together

A common application design is to keep message patterns in resource bundles and use `MessageFormat` to insert dynamic values.

**Messages.properties**

```
welcome=Welcome, {0}
order.summary=Order {0} has a total of {1,number,currency}
```

**Messages\_fr.properties**

```
welcome=Bienvenue, {0}
order.summary=La commande {0} a un total de {1,number,currency}
```

Java code:

```
Locale locale = Locale.FRANCE;

ResourceBundle bundle =
    ResourceBundle.getBundle(
        "Messages",
        locale);

String pattern =
    bundle.getString("welcome");

MessageFormat formatter =
    new MessageFormat(pattern, locale);

String message =
    formatter.format(new Object[] {"John"});

System.out.println(message);
```

This separates:

* Application logic.
* Translated message content.
* Locale-specific formatting.

It also allows translators to change sentence structure without modifying Java source code.

***

### 13. Common Certification Traps

#### 13.1 Locale language and country

```
Locale locale = Locale.of("en", "US");
```

* `getLanguage()` returns the language code.
* `getCountry()` returns the country or region code.

The language and country are separate components.

#### 13.2 Locale.getDefault() vs explicit locale

```
NumberFormat.getInstance();
```

Uses the default formatting locale.

```
NumberFormat.getInstance(Locale.US);
```

Uses the specified locale.

Passing an explicit locale makes the result independent of the application's default locale.

#### 13.3 Resource bundle base name

```
ResourceBundle.getBundle(
    "Messages",
    Locale.FRANCE);
```

Use the base name, not the localized filename or its `.properties` extension.

#### 13.4 Missing resource keys

```
bundle.getString("unknown");
```

Throws `MissingResourceException` if the key is unavailable in the selected bundle and its parent bundles.

#### 13.5 Resource bundle fallback

Java searches candidate bundles for the requested locale and applies fallback rules.

Do not assume it always selects a file whose name exactly matches the requested locale.

#### 13.6 NumberFormat returns Number

```
Number number = format.parse("123.45");
```

The return type is `Number`, not necessarily `Double`.

#### 13.7 NumberFormat parsing may accept a prefix

The basic `parse(String)` method does not necessarily require the entire input string to be consumed.

Use `ParsePosition` when complete input validation is necessary.

#### 13.8 Percentage formatting

```
format.format(0.5);
```

With a percentage formatter, the result is normally represented as 50%.

#### 13.9 DecimalFormat symbols are locale-sensitive

The decimal separator and grouping separator can differ by locale.

Do not assume `.` is always the decimal separator.

#### 13.10 DateFormat is lenient by default

Use:

```
format.setLenient(false);
```

when invalid date input must be rejected.

#### 13.11 DateTimeFormatter is immutable

`DateTimeFormatter` is immutable and thread-safe.

This differs from legacy formatter classes such as `DateFormat` and `NumberFormat`, which are generally mutable and not thread-safe.

#### 13.12 Month and minute symbols

```
MM = month
mm = minute
```

A pattern using the wrong case can produce incorrect results.

#### 13.13 Year pattern symbols

* `u` – Proleptic year.
* `y` – Year of era.
* `Y` – Week-based year.

For ordinary calendar dates, `uuuu` is often preferable to `YYYY`.

#### 13.14 String comparison vs Collator

`String.compareTo()` is not equivalent to locale-sensitive comparison.

Use `Collator` when language-specific sorting is required.

#### 13.15 Locale.ROOT

Use `Locale.ROOT` for locale-independent case conversion, such as normalizing internal identifiers.

***

### 14. Practical Development Considerations

#### 14.1 Avoid hardcoded user-facing messages

Store translated messages in resource bundles instead of embedding them throughout Java code.

#### 14.2 Pass explicit locales

Avoid relying on global default locale when formatting data for a specific user.

#### 14.3 Separate storage formats from display formats

For example, store dates and timestamps using appropriate date/time types and format them only when presenting them to users.

Do not store locale-formatted date strings as the application's primary date representation.

#### 14.4 Use modern date-time APIs

Prefer `java.time` and `DateTimeFormatter` for new development.

Legacy `DateFormat` and `Date` APIs remain important for understanding existing code and certification questions.

#### 14.5 Consider pluralization and grammatical differences

Different languages may require more than simple string substitution.

`MessageFormat` supports `ChoiceFormat`, but complex plural rules may require a more specialized localization solution.

#### 14.6 Test using multiple locales

Test at least:

* A locale using a different decimal separator.
* A locale with different date conventions.
* A locale with different currency formatting.
* A language with accented characters.
* A locale with different case-conversion rules.

Do not assume that an application tested only with English and US conventions is correctly localized.

***

### 15. Official Java 25 References

| Topic                    | Reference                                                                                                                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Locale`                 | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html)                                     |
| `ResourceBundle`         | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ResourceBundle.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ResourceBundle.html)                     |
| `ListResourceBundle`     | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListResourceBundle.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ListResourceBundle.html)             |
| `PropertyResourceBundle` | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PropertyResourceBundle.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PropertyResourceBundle.html)     |
| `NumberFormat`           | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/NumberFormat.html)                         |
| `DecimalFormat`          | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/DecimalFormat.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/DecimalFormat.html)                       |
| `DateFormat`             | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/DateFormat.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/DateFormat.html)                             |
| `DateTimeFormatter`      | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html) |
| `MessageFormat`          | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/MessageFormat.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/MessageFormat.html)                       |
| `ChoiceFormat`           | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/ChoiceFormat.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/ChoiceFormat.html)                         |
| `Collator`               | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/Collator.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/Collator.html)                                 |
| `DecimalFormatSymbols`   | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/DecimalFormatSymbols.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/DecimalFormatSymbols.html)         |

***

### 16. Study Checklist

* Understand internationalization and localization.
* Understand `Locale` and its language, country, script, and variant components.
* Know how to create locales using `Locale.of()`, `Locale.Builder`, and language tags.
* Understand default locales and locale categories.
* Understand `ResourceBundle` and property-based resource files.
* Understand `ListResourceBundle` and `PropertyResourceBundle`.
* Understand resource bundle naming and fallback.
* Know how to retrieve values from a resource bundle.
* Understand `NumberFormat` and its factory methods.
* Understand currency, percentage, integer, and number formatting.
* Understand `DecimalFormat` patterns and symbols.
* Understand `DateFormat` and its formatting styles.
* Understand `DateTimeFormatter` and localized date/time formatting.
* Know the difference between `u`, `y`, and `Y` date pattern symbols.
* Understand `MessageFormat` placeholders and argument types.
* Understand `ChoiceFormat`.
* Understand locale-sensitive string comparison using `Collator`.
* Understand collation strength and `CollationKey`.
* Know when to use `Locale.ROOT`.
* Understand thread-safety differences between modern and legacy formatters.
