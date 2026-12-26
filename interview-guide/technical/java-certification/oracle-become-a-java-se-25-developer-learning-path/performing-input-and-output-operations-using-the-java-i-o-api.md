# Performing Input and Output Operations Using the Java I/O API

### 1. Overview

Java provides two major API families for input and output operations:

* **Java I/O (`java.io`)** – Traditional stream-based APIs for reading and writing bytes, characters, and objects.
* **Java NIO.2 (`java.nio.file`)** – Modern file-system APIs based on `Path`, `Files`, and related interfaces.

The certification objectives require understanding how to read and write data, work with files and directories, manage resources, and handle I/O exceptions.

Important areas include:

* Byte streams and character streams
* Buffered input and output
* Reading and writing files
* `File`, `Path`, and `Files`
* File-system operations
* Try-with-resources
* Serialization
* Standard input and output
* NIO buffers and channels
* Character encodings

***

### 2. Understanding Java I/O Streams

A stream represents a flow of data between a source and a destination.

Java I/O streams are broadly divided into two categories.

| Category          | Purpose                    | Base classes                  |
| ----------------- | -------------------------- | ----------------------------- |
| Byte streams      | Read and write binary data | `InputStream`, `OutputStream` |
| Character streams | Read and write text data   | `Reader`, `Writer`            |

#### 2.1 Byte streams

Byte streams process data as individual bytes.

They are appropriate for:

* Images
* PDF files
* Audio and video
* Binary files
* Any data that should be processed without character decoding

The main abstract classes are:

* `InputStream` – Reads bytes.
* `OutputStream` – Writes bytes.

Example:

```
try (InputStream input =
         new FileInputStream("input.dat");
     OutputStream output =
         new FileOutputStream("output.dat")) {

    int data;

    while ((data = input.read()) != -1) {
        output.write(data);
    }
}
```

Important points:

* `read()` returns an integer between `0` and `255` for a byte.
* It returns `-1` when the end of the stream is reached.
* `write(int)` writes the lowest eight bits of the supplied integer.
* The stream should be closed after use.

#### 2.2 Reading multiple bytes

Reading one byte at a time is often inefficient.

Use an array to read multiple bytes:

```
byte[] buffer = new byte[1024];

try (InputStream input =
         new FileInputStream("input.dat")) {

    int bytesRead;

    while ((bytesRead = input.read(buffer)) != -1) {
        System.out.println("Bytes read: " + bytesRead);
    }
}
```

The `read(byte[])` method:

* Returns the number of bytes actually read.
* Returns `-1` when no more data is available.
* Does not guarantee that the entire array will be filled.

Do not assume one call reads all requested bytes.

Other useful methods include:

```
input.readNBytes(100);
input.readAllBytes();
input.skip(10);
input.available();
```

Important distinctions:

* `readNBytes(n)` reads up to the requested number of bytes.
* `readAllBytes()` reads the remaining stream content into memory.
* `skip(n)` attempts to skip bytes.
* `available()` estimates how many bytes can be read without blocking; it does not reliably represent the total remaining file size.

#### 2.3 Byte stream hierarchy

Important concrete implementations include:

| Class                   | Purpose                          |
| ----------------------- | -------------------------------- |
| `FileInputStream`       | Reads bytes from a file          |
| `FileOutputStream`      | Writes bytes to a file           |
| `BufferedInputStream`   | Buffers byte input               |
| `BufferedOutputStream`  | Buffers byte output              |
| `DataInputStream`       | Reads Java primitive data types  |
| `DataOutputStream`      | Writes Java primitive data types |
| `ObjectInputStream`     | Reads serialized objects         |
| `ObjectOutputStream`    | Writes serialized objects        |
| `ByteArrayInputStream`  | Reads from a byte array          |
| `ByteArrayOutputStream` | Writes to an internal byte array |
| `PipedInputStream`      | Reads from a connected pipe      |
| `PipedOutputStream`     | Writes to a connected pipe       |

***

### 3. Character Streams

Character streams are designed for text data.

They operate on characters rather than raw bytes and use character encodings to translate between bytes and characters.

The main abstract classes are:

* `Reader` – Reads characters.
* `Writer` – Writes characters.

#### 3.1 Reader

Example:

```
try (Reader reader =
         new FileReader("input.txt")) {

    int character;

    while ((character = reader.read()) != -1) {
        System.out.print((char) character);
    }
}
```

`Reader.read()` returns:

* A character value as an integer.
* `-1` when the end of the stream is reached.

#### 3.2 Writer

Example:

```
try (Writer writer =
         new FileWriter("output.txt")) {

    writer.write("Hello Java");
    writer.write('\n');
    writer.write("Java I/O");
}
```

Important methods include:

```
writer.write("Hello");
writer.append(" Java");
writer.flush();
writer.close();
```

`flush()` forces buffered output to be written to the underlying destination.

#### 3.3 Character stream implementations

| Class                | Purpose                             |
| -------------------- | ----------------------------------- |
| `FileReader`         | Reads characters from a file        |
| `FileWriter`         | Writes characters to a file         |
| `BufferedReader`     | Buffers character input             |
| `BufferedWriter`     | Buffers character output            |
| `PrintWriter`        | Writes formatted text               |
| `CharArrayReader`    | Reads from a character array        |
| `CharArrayWriter`    | Writes to a character array         |
| `StringReader`       | Reads from a string                 |
| `StringWriter`       | Writes to an internal string buffer |
| `InputStreamReader`  | Converts bytes into characters      |
| `OutputStreamWriter` | Converts characters into bytes      |

#### 3.4 BufferedReader

`BufferedReader` improves efficiency by buffering character input.

It also provides `readLine()`.

```
try (BufferedReader reader =
         new BufferedReader(
             new FileReader("input.txt"))) {

    String line;

    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

Important points:

* `readLine()` returns a line without its line-termination characters.
* It returns `null` when the end of the stream is reached.
* It is commonly used for line-by-line text processing.

#### 3.5 BufferedWriter

```
try (BufferedWriter writer =
         new BufferedWriter(
             new FileWriter("output.txt"))) {

    writer.write("First line");
    writer.newLine();
    writer.write("Second line");
}
```

`newLine()` writes the platform-specific line separator.

***

### 4. Byte Streams vs Character Streams

Understanding the distinction is important.

| Feature             | Byte streams                           | Character streams                             |
| ------------------- | -------------------------------------- | --------------------------------------------- |
| Data unit           | Byte                                   | Character                                     |
| Base input class    | `InputStream`                          | `Reader`                                      |
| Base output class   | `OutputStream`                         | `Writer`                                      |
| Typical use         | Binary data                            | Text data                                     |
| Encoding conversion | Not performed by the basic byte stream | Performed by character stream implementations |
| Examples            | `FileInputStream`                      | `FileReader`                                  |

A common pattern is to combine byte streams with character conversion.

```
try (BufferedReader reader =
         new BufferedReader(
             new InputStreamReader(
                 new FileInputStream("input.txt")))) {

    System.out.println(reader.readLine());
}
```

Here:

1. `FileInputStream` reads bytes.
2. `InputStreamReader` decodes bytes into characters.
3. `BufferedReader` adds buffering and line-reading support.

***

### 5. Character Encoding and Charset

Character encoding defines how characters are represented as bytes.

Common encodings include:

* UTF-8
* UTF-16
* ISO-8859-1
* US-ASCII

Use `StandardCharsets` to specify a known encoding explicitly.

```
try (Reader reader =
         new InputStreamReader(
             new FileInputStream("input.txt"),
             StandardCharsets.UTF_8)) {

    // Read text
}
```

For output:

```
try (Writer writer =
         new OutputStreamWriter(
             new FileOutputStream("output.txt"),
             StandardCharsets.UTF_8)) {

    writer.write("Hello");
}
```

Useful constants:

```
StandardCharsets.UTF_8
StandardCharsets.UTF_16
StandardCharsets.UTF_16BE
StandardCharsets.UTF_16LE
StandardCharsets.ISO_8859_1
StandardCharsets.US_ASCII
```

#### 5.1 FileReader and FileWriter encoding

Modern Java provides constructors that accept a `Charset`.

```
try (FileReader reader =
         new FileReader(
             "input.txt",
             StandardCharsets.UTF_8)) {

    // Read text
}
```

```
try (FileWriter writer =
         new FileWriter(
             "output.txt",
             StandardCharsets.UTF_8)) {

    writer.write("Hello");
}
```

When an encoding matters, specify it rather than relying on the default charset.

#### 5.2 Charset and encoding considerations

The `Charset` class represents a character encoding.

```
Charset charset = StandardCharsets.UTF_8;

byte[] bytes = "Hello".getBytes(charset);

String text = new String(bytes, charset);
```

Important distinctions:

* A `String` represents text as characters.
* A byte array represents raw bytes.
* Converting between them requires a charset.
* Using different encodings when writing and reading can produce corrupted text.

***

### 6. FileInputStream and FileOutputStream

These classes provide file-based byte input and output.

#### 6.1 FileInputStream

```
try (FileInputStream input =
         new FileInputStream("source.bin")) {

    int value;

    while ((value = input.read()) != -1) {
        System.out.println(value);
    }
}
```

#### 6.2 FileOutputStream

```
try (FileOutputStream output =
         new FileOutputStream("target.bin")) {

    output.write(65);
    output.write(66);
    output.write(67);
}
```

The file contains the bytes corresponding to `A`, `B`, and `C`.

#### 6.3 Append mode

By default, `FileOutputStream` overwrites an existing file.

To append:

```
try (FileOutputStream output =
         new FileOutputStream("target.bin", true)) {

    output.write(65);
}
```

The second argument controls append mode:

* `true` – Append to the existing file.
* `false` – Truncate or create the file.

The same general distinction applies to `FileWriter`.

***

### 7. DataInputStream and DataOutputStream

These classes allow primitive Java values to be read and written using binary representations.

Supported methods include:

* `writeInt()` / `readInt()`
* `writeLong()` / `readLong()`
* `writeDouble()` / `readDouble()`
* `writeBoolean()` / `readBoolean()`
* `writeFloat()` / `readFloat()`
* `writeChar()` / `readChar()`
* `writeShort()` / `readShort()`
* `writeByte()` / `readByte()`
* `writeUTF()` / `readUTF()`

Example:

```
try (DataOutputStream output =
         new DataOutputStream(
             new FileOutputStream("data.bin"))) {

    output.writeInt(100);
    output.writeDouble(25.75);
    output.writeBoolean(true);
    output.writeUTF("Java");
}
```

Reading the data:

```
try (DataInputStream input =
         new DataInputStream(
             new FileInputStream("data.bin"))) {

    int number = input.readInt();
    double price = input.readDouble();
    boolean active = input.readBoolean();
    String language = input.readUTF();

    System.out.println(number);
    System.out.println(price);
    System.out.println(active);
    System.out.println(language);
}
```

Important points:

* Data must be read in the same order and compatible types in which it was written.
* These streams do not automatically store field names or object schemas.
* Reading beyond available data can result in `EOFException`.
* `writeUTF()` uses Java's modified UTF-8 format, not a general-purpose standard UTF-8 encoding for arbitrary text files.

***

### 8. PrintStream and PrintWriter

Java provides convenient classes for writing formatted output.

#### 8.1 PrintStream

`PrintStream` writes output to a byte stream.

Examples include:

```
System.out.println("Hello");
System.err.println("Error occurred");
```

Useful methods:

```
print()
println()
printf()
format()
flush()
checkError()
```

#### 8.2 PrintWriter

`PrintWriter` provides convenient character-based output.

```
try (PrintWriter writer =
         new PrintWriter("output.txt")) {

    writer.println("Java");
    writer.printf("Version: %d%n", 25);
}
```

Important distinction:

`PrintWriter` generally suppresses I/O exceptions during writing. Use `checkError()` to determine whether an error occurred.

```
writer.println("Hello");

if (writer.checkError()) {
    System.out.println("Writing failed");
}
```

This differs from many other I/O classes, which propagate `IOException`.

***

### 9. Standard Input, Output and Error

The `System` class provides three standard streams.

| Stream       | Type          | Purpose         |
| ------------ | ------------- | --------------- |
| `System.in`  | `InputStream` | Standard input  |
| `System.out` | `PrintStream` | Standard output |
| `System.err` | `PrintStream` | Standard error  |

Example:

```
System.out.println("Normal output");

System.err.println("Error output");
```

#### 9.1 Reading from System.in

Using `Scanner`:

```
Scanner scanner = new Scanner(System.in);

System.out.print("Enter your name: ");

String name = scanner.nextLine();

System.out.println("Hello " + name);
```

Using `BufferedReader`:

```
BufferedReader reader =
    new BufferedReader(
        new InputStreamReader(System.in));

String input = reader.readLine();
```

Be careful when closing wrappers around `System.in`: closing the wrapper normally closes the underlying standard input stream too.

#### 9.2 Scanner

`Scanner` can parse primitive values and strings from an input source.

```
Scanner scanner = new Scanner(System.in);

int age = scanner.nextInt();
double salary = scanner.nextDouble();
String name = scanner.next();
```

Useful methods:

| Method           | Purpose                                                   |
| ---------------- | --------------------------------------------------------- |
| `next()`         | Reads the next token                                      |
| `nextLine()`     | Reads the remaining current line                          |
| `nextInt()`      | Parses an integer                                         |
| `nextDouble()`   | Parses a double                                           |
| `hasNext()`      | Checks for another token                                  |
| `hasNextInt()`   | Checks whether the next token can be parsed as an integer |
| `useDelimiter()` | Changes token delimiter                                   |
| `useLocale()`    | Changes locale used for parsing                           |

Important behaviour:

`next()` and `nextInt()` consume tokens, not necessarily the entire line.

Consider:

```
Scanner scanner = new Scanner(System.in);

int age = scanner.nextInt();
String name = scanner.nextLine();
```

If the input is:

```
25
John
```

`nextInt()` consumes `25`, but the line separator remains. The subsequent `nextLine()` may return an empty string.

A common solution:

```
int age = scanner.nextInt();
scanner.nextLine();

String name = scanner.nextLine();
```

#### 9.3 Console

`System.console()` returns a `Console` object when a console is available.

```
Console console = System.console();

if (console != null) {
    String username = console.readLine("Username: ");

    char[] password =
        console.readPassword("Password: ");
}
```

Important points:

* `System.console()` can return `null`, particularly in IDEs or environments without an attached console.
* `readPassword()` reads without echoing the entered characters.
* Passwords are returned as a `char[]`, allowing the caller to clear the array after use.

***

### 10. Try-With-Resources

Try-with-resources automatically closes resources when the try block completes.

A resource must implement `AutoCloseable`.

Example:

```
try (FileInputStream input =
         new FileInputStream("input.txt")) {

    System.out.println(input.read());

}
catch (IOException e) {
    e.printStackTrace();
}
```

The stream is automatically closed.

#### 10.1 Multiple resources

```
try (FileInputStream input =
         new FileInputStream("input.txt");
     FileOutputStream output =
         new FileOutputStream("output.txt")) {

    int value;

    while ((value = input.read()) != -1) {
        output.write(value);
    }
}
```

Resources are closed in reverse order of declaration:

1. `output` is closed first.
2. `input` is closed second.

#### 10.2 AutoCloseable and Closeable

| Interface       | Description                                         |
| --------------- | --------------------------------------------------- |
| `AutoCloseable` | General contract for resources that can be closed   |
| `Closeable`     | Specialization of `AutoCloseable` for I/O resources |

`Closeable.close()` declares `IOException`.

`AutoCloseable.close()` can declare `Exception`.

Many standard I/O classes implement `Closeable`, and therefore also implement `AutoCloseable`.

#### 10.3 Existing effectively final variables

Java allows existing final or effectively final variables to be used as resources.

```
FileInputStream input =
    new FileInputStream("input.txt");

try (input) {
    System.out.println(input.read());
}
```

The resource variable must be final or effectively final.

#### 10.4 Suppressed exceptions

Suppose an exception occurs inside the try block and another exception occurs while closing the resource.

The exception from the try block is the primary exception. The exception from `close()` is suppressed.

Example:

```
class MyResource implements AutoCloseable {

    @Override
    public void close() throws Exception {
        throw new Exception("Close failed");
    }
}

public class Demo {

    public static void main(String[] args) {

        try (MyResource resource = new MyResource()) {
            throw new RuntimeException("Main failure");
        }
        catch (Exception e) {

            System.out.println(e.getMessage());

            for (Throwable suppressed :
                    e.getSuppressed()) {

                System.out.println(
                    suppressed.getMessage());
            }
        }
    }
}
```

The primary exception is:

```
Main failure
```

The suppressed exception is:

```
Close failed
```

Use `getSuppressed()` to retrieve suppressed exceptions.

**Important:** Try-with-resources closes resources even when the try block completes through an exception or a return statement.

***

### 11. File Class

`java.io.File` represents an abstract pathname.

It provides operations for working with file-system paths and metadata.

Example:

```
File file = new File("data.txt");

System.out.println(file.exists());
System.out.println(file.isFile());
System.out.println(file.isDirectory());
System.out.println(file.getName());
System.out.println(file.getAbsolutePath());
```

Common methods:

| Method              | Purpose                                        |
| ------------------- | ---------------------------------------------- |
| `exists()`          | Checks whether the path exists                 |
| `isFile()`          | Checks whether it is a regular file            |
| `isDirectory()`     | Checks whether it is a directory               |
| `getName()`         | Returns the name                               |
| `getPath()`         | Returns the stored pathname                    |
| `getAbsolutePath()` | Returns an absolute pathname                   |
| `getParent()`       | Returns the parent pathname                    |
| `length()`          | Returns file length in bytes                   |
| `mkdir()`           | Creates one directory                          |
| `mkdirs()`          | Creates missing parent directories             |
| `delete()`          | Attempts to delete the file or empty directory |
| `list()`            | Returns directory entry names                  |
| `listFiles()`       | Returns directory entries as `File` objects    |
| `renameTo()`        | Attempts to rename or move the file            |

Example:

```
File directory = new File("reports");

if (!directory.exists()) {
    boolean created = directory.mkdir();
}
```

For nested directories:

```
File directory =
    new File("reports/2026/december");

directory.mkdirs();
```

Important points:

* `mkdir()` creates only the final directory.
* `mkdirs()` also creates missing parent directories.
* Both return a boolean indicating success.
* `delete()` does not recursively delete a non-empty directory.
* `renameTo()` has platform-dependent behaviour and is generally less predictable than `Files.move()`.

The modern NIO.2 API is generally preferred for new file-system code.

***

### 12. Path and Paths

The `java.nio.file` package provides the `Path` interface to represent file-system paths.

A `Path` is not the same as a file's contents. It represents a location in a file system.

Use `Paths.get()` or `Path.of()` to create a path.

```
Path path1 = Paths.get("data", "input.txt");

Path path2 = Path.of("data", "input.txt");
```

Both approaches are valid.

#### 12.1 Path components

```
Path path =
    Path.of("home", "user", "documents", "file.txt");

System.out.println(path.getFileName());
System.out.println(path.getParent());
System.out.println(path.getRoot());
System.out.println(path.getNameCount());
System.out.println(path.getName(0));
```

Common methods:

| Method             | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| `getFileName()`    | Returns the final path component                 |
| `getParent()`      | Returns the parent path                          |
| `getRoot()`        | Returns the root component                       |
| `getNameCount()`   | Returns the number of name components            |
| `getName(index)`   | Returns a name component                         |
| `isAbsolute()`     | Checks whether the path is absolute              |
| `toAbsolutePath()` | Converts the path to an absolute path            |
| `normalize()`      | Removes redundant `.` and `..` components        |
| `resolve()`        | Resolves another path against this path          |
| `resolveSibling()` | Resolves against the parent                      |
| `relativize()`     | Calculates a relative path between paths         |
| `startsWith()`     | Checks whether the path starts with another path |
| `endsWith()`       | Checks whether the path ends with another path   |
| `toFile()`         | Converts to `File` when supported                |

#### 12.2 resolve()

`resolve()` combines paths.

```
Path base = Path.of("reports");

Path result = base.resolve("2026/report.txt");

System.out.println(result);
```

Conceptually:

```
reports/2026/report.txt
```

Important behaviour:

If the supplied path is absolute, `resolve()` returns the supplied absolute path rather than appending it to the original path.

#### 12.3 normalize()

`normalize()` removes redundant path elements.

```
Path path =
    Path.of("reports/2026/../2025/report.txt");

System.out.println(path.normalize());
```

Conceptually:

```
reports/2025/report.txt
```

Important:

`normalize()` performs lexical path normalization. It does not access the file system or verify that the resulting path exists.

#### 12.4 relativize()

```
Path path1 = Path.of("reports/2026");
Path path2 = Path.of("reports/2026/january");

Path relative = path1.relativize(path2);

System.out.println(relative);
```

Result:

```
january
```

`relativize()` calculates a path from one path to another.

The paths must belong to compatible file-system contexts. For example, paths with incompatible roots may cause an `IllegalArgumentException`.

#### 12.5 startsWith() and endsWith()

```
Path path =
    Path.of("reports/2026/january/report.txt");

System.out.println(
    path.startsWith("reports/2026"));

System.out.println(
    path.endsWith("report.txt"));
```

These operations compare path components, not arbitrary string prefixes or suffixes.

***

### 13. Files Class

The `java.nio.file.Files` utility class provides static methods for file and directory operations.

It is one of the most important APIs in modern Java file handling.

#### 13.1 Creating files and directories

```
Path file = Path.of("report.txt");

Files.createFile(file);
```

`createFile()` fails if the file already exists.

Creating directories:

```
Path directory = Path.of("reports/2026");

Files.createDirectories(directory);
```

Important distinction:

| Method                | Behaviour                                |
| --------------------- | ---------------------------------------- |
| `createDirectory()`   | Creates one directory; parent must exist |
| `createDirectories()` | Creates missing parent directories too   |
| `createFile()`        | Creates a new empty file                 |

#### 13.2 Checking file properties

```
Path path = Path.of("report.txt");

System.out.println(Files.exists(path));
System.out.println(Files.notExists(path));
System.out.println(Files.isRegularFile(path));
System.out.println(Files.isDirectory(path));
System.out.println(Files.isReadable(path));
System.out.println(Files.isWritable(path));
System.out.println(Files.isExecutable(path));
System.out.println(Files.isSymbolicLink(path));
```

Important:

`Files.exists()` returning `false` does not always prove that the file does not exist. The file system may be unable to determine its existence.

#### 13.3 File size and attributes

```
Path path = Path.of("report.txt");

long size = Files.size(path);

BasicFileAttributes attributes =
    Files.readAttributes(
        path,
        BasicFileAttributes.class);

System.out.println(attributes.isRegularFile());
System.out.println(attributes.isDirectory());
System.out.println(attributes.creationTime());
System.out.println(attributes.lastModifiedTime());
System.out.println(attributes.size());
```

`BasicFileAttributes` provides common file metadata.

#### 13.4 Deleting files

```
Files.delete(Path.of("report.txt"));
```

`delete()` throws an exception if the target does not exist.

To delete only when present:

```
boolean deleted =
    Files.deleteIfExists(Path.of("report.txt"));
```

The return value indicates whether a file was deleted.

Deleting a non-empty directory normally fails.

#### 13.5 Copying files

```
Path source = Path.of("source.txt");
Path target = Path.of("target.txt");

Files.copy(source, target);
```

Copying options can be supplied:

```
Files.copy(
    source,
    target,
    StandardCopyOption.REPLACE_EXISTING,
    StandardCopyOption.COPY_ATTRIBUTES);
```

Important options:

| Option             | Purpose                           |
| ------------------ | --------------------------------- |
| `REPLACE_EXISTING` | Replaces an existing target       |
| `COPY_ATTRIBUTES`  | Attempts to copy file attributes  |
| `ATOMIC_MOVE`      | Requests an atomic move operation |

By default, copying to an existing target generally fails rather than replacing it.

#### 13.6 Moving files

```
Files.move(
    source,
    target,
    StandardCopyOption.REPLACE_EXISTING);
```

Atomic move:

```
Files.move(
    source,
    target,
    StandardCopyOption.ATOMIC_MOVE);
```

Important points:

* `move()` moves or renames a file.
* `REPLACE_EXISTING` allows replacement of an existing target.
* `ATOMIC_MOVE` requests an atomic operation.
* An atomic move may not be supported by every file system.
* If an atomic move is requested but cannot be performed, `AtomicMoveNotSupportedException` may be thrown.

#### 13.7 Reading a complete text file

```
String content =
    Files.readString(Path.of("input.txt"));

System.out.println(content);
```

The default charset used by this overload is UTF-8.

You can also specify a charset:

```
String content =
    Files.readString(
        Path.of("input.txt"),
        StandardCharsets.UTF_8);
```

#### 13.8 Writing a complete text file

```
Files.writeString(
    Path.of("output.txt"),
    "Hello Java 25");
```

Specify the charset and options when needed:

```
Files.writeString(
    Path.of("output.txt"),
    "Hello Java",
    StandardCharsets.UTF_8,
    StandardOpenOption.CREATE,
    StandardOpenOption.APPEND);
```

Common `StandardOpenOption` values:

| Option              | Purpose                                                |
| ------------------- | ------------------------------------------------------ |
| `READ`              | Opens for reading                                      |
| `WRITE`             | Opens for writing                                      |
| `CREATE`            | Creates the file if it does not exist                  |
| `CREATE_NEW`        | Creates a new file and fails if it exists              |
| `APPEND`            | Writes at the end                                      |
| `TRUNCATE_EXISTING` | Truncates an existing file                             |
| `DELETE_ON_CLOSE`   | Requests deletion when the stream or channel is closed |

#### 13.9 Reading all lines

```
List<String> lines =
    Files.readAllLines(Path.of("input.txt"));
```

This loads all lines into memory.

For large files, consider streaming instead.

#### 13.10 Writing lines

```
List<String> lines =
    List.of("First", "Second", "Third");

Files.write(
    Path.of("output.txt"),
    lines);
```

The `Files.write()` method supports an iterable of character sequences.

***

### 14. Files.list(), Files.walk() and Files.lines()

These methods return streams and are useful for processing file-system content.

#### 14.1 Files.list()

Lists the immediate entries of a directory.

```
try (Stream<Path> paths =
         Files.list(Path.of("reports"))) {

    paths.forEach(System.out::println);
}
```

It does not recursively traverse subdirectories.

#### 14.2 Files.walk()

Traverses a directory tree.

```
try (Stream<Path> paths =
         Files.walk(Path.of("reports"))) {

    paths.forEach(System.out::println);
}
```

To filter regular files:

```
try (Stream<Path> paths =
         Files.walk(Path.of("reports"))) {

    paths.filter(Files::isRegularFile)
         .forEach(System.out::println);
}
```

By default, `Files.walk()` does not follow symbolic links.

#### 14.3 Files.lines()

Reads a file as a stream of lines.

```
try (Stream<String> lines =
         Files.lines(Path.of("input.txt"))) {

    lines.filter(line -> line.contains("Java"))
         .forEach(System.out::println);
}
```

Important:

* `Files.lines()` returns a lazy stream.
* It does not load the entire file into memory immediately.
* The returned stream must be closed.
* Use try-with-resources.
* I/O failures occurring during stream processing can be reported as `UncheckedIOException`.

**Certification point:** Streams returned by `Files.list()`, `Files.walk()`, and `Files.lines()` are resources that should be closed.

***

### 15. DirectoryStream and FileVisitor

NIO.2 also provides APIs for directory traversal.

#### 15.1 DirectoryStream

`DirectoryStream` allows iteration over entries in a directory.

```
try (DirectoryStream<Path> stream =
         Files.newDirectoryStream(
             Path.of("reports"))) {

    for (Path entry : stream) {
        System.out.println(entry);
    }
}
```

It supports filtering:

```
try (DirectoryStream<Path> stream =
         Files.newDirectoryStream(
             Path.of("reports"),
             "*.txt")) {

    for (Path entry : stream) {
        System.out.println(entry);
    }
}
```

#### 15.2 FileVisitor

`Files.walkFileTree()` supports custom directory traversal logic.

A visitor can handle:

* Files
* Directories before visiting their contents
* Directories after visiting their contents
* Failed visits

Example:

```
Files.walkFileTree(
    Path.of("reports"),
    new SimpleFileVisitor<>() {

        @Override
        public FileVisitResult visitFile(
                Path file,
                BasicFileAttributes attrs) {

            System.out.println(file);

            return FileVisitResult.CONTINUE;
        }
    });
```

`FileVisitResult` includes:

* `CONTINUE` – Continue traversal.
* `TERMINATE` – Stop traversal.
* `SKIP_SUBTREE` – Skip a directory subtree.
* `SKIP_SIBLINGS` – Skip remaining siblings.

***

### 16. Symbolic Links

A symbolic link is a file-system entry that points to another file or directory.

Java provides:

```
Files.isSymbolicLink(path);
Files.createSymbolicLink(link, target);
Files.readSymbolicLink(link);
```

Example:

```
Path link = Path.of("report-link");
Path target = Path.of("reports/report.txt");

Files.createSymbolicLink(link, target);
```

Important:

* A symbolic link is distinct from its target.
* Some file operations follow symbolic links by default.
* `LinkOption.NOFOLLOW_LINKS` can be used for operations that support it.
* Symbolic-link creation may fail because of file-system restrictions or insufficient permissions.

Example:

```
boolean isDirectory =
    Files.isDirectory(
        link,
        LinkOption.NOFOLLOW_LINKS);
```

This checks whether the link itself is a directory rather than following it to its target.

***

### 17. FileChannel and NIO Buffers

Java NIO provides channels and buffers for more flexible I/O.

#### 17.1 Channel

A channel represents a connection to an I/O source or destination.

Examples:

* `FileChannel`
* `SocketChannel`
* `ServerSocketChannel`
* `DatagramChannel`

`FileChannel` supports file reading, writing, positioning, and transfer operations.

Example:

```
try (FileChannel channel =
         FileChannel.open(
             Path.of("data.txt"),
             StandardOpenOption.READ)) {

    ByteBuffer buffer = ByteBuffer.allocate(1024);

    int bytesRead = channel.read(buffer);
}
```

#### 17.2 ByteBuffer

A buffer is a container for data.

A `ByteBuffer` has three important properties:

| Property | Description                                                  |
| -------- | ------------------------------------------------------------ |
| Capacity | Maximum number of elements                                   |
| Position | Index of the next element to read or write                   |
| Limit    | Boundary beyond which elements should not be read or written |

Example:

```
ByteBuffer buffer = ByteBuffer.allocate(10);

buffer.put((byte) 65);
buffer.put((byte) 66);

buffer.flip();

while (buffer.hasRemaining()) {
    System.out.println(buffer.get());
}
```

#### 17.3 Buffer state transitions

The following methods are especially important.

**put()**

Writes data into the buffer and advances the position.

**get()**

Reads data from the buffer and advances the position.

**flip()**

Prepares a buffer for reading after writing.

It sets the limit to the current position and resets the position to zero.

**clear()**

Prepares the buffer for writing again.

It resets the position to zero and sets the limit to capacity. It does not erase the underlying data.

**rewind()**

Resets the position to zero without changing the limit.

**compact()**

Preserves unread data and moves it to the beginning of the buffer, preparing the remaining space for writing.

Typical sequence:

```
ByteBuffer buffer = ByteBuffer.allocate(100);

// Write
buffer.put("Java".getBytes(StandardCharsets.UTF_8));

// Switch to reading
buffer.flip();

// Read
while (buffer.hasRemaining()) {
    System.out.print((char) buffer.get());
}

// Prepare for writing again
buffer.clear();
```

#### 17.4 FileChannel transfer operations

`FileChannel` provides methods such as:

```
transferTo()
transferFrom()
```

These can transfer data directly between channels.

Example:

```
try (FileChannel source =
         FileChannel.open(
             Path.of("source.txt"),
             StandardOpenOption.READ);

     FileChannel target =
         FileChannel.open(
             Path.of("target.txt"),
             StandardOpenOption.CREATE,
             StandardOpenOption.WRITE,
             StandardOpenOption.TRUNCATE_EXISTING)) {

    source.transferTo(
        0,
        source.size(),
        target);
}
```

***

### 18. RandomAccessFile

`RandomAccessFile` supports reading and writing at arbitrary positions in a file.

Unlike sequential stream processing, it allows the file pointer to be moved.

Example:

```
try (RandomAccessFile file =
         new RandomAccessFile("data.bin", "rw")) {

    file.writeInt(100);

    file.seek(0);

    int value = file.readInt();

    System.out.println(value);
}
```

Common methods:

| Method             | Purpose                     |
| ------------------ | --------------------------- |
| `seek(long)`       | Moves the file pointer      |
| `getFilePointer()` | Returns the current pointer |
| `length()`         | Returns file length         |
| `setLength(long)`  | Changes file length         |
| `readInt()`        | Reads an integer            |
| `writeInt(int)`    | Writes an integer           |

Modes:

* `"r"` – Read-only.
* `"rw"` – Read and write.
* `"rws"` – Read and write with synchronous content and metadata updates.
* `"rwd"` – Read and write with synchronous content updates.

`RandomAccessFile` is useful when an application needs to access different sections of a file without reading it sequentially.

***

### 19. Object Serialization

Serialization converts an object into a byte representation so it can be stored or transferred.

Deserialization reconstructs an object from that representation.

Java provides:

* `Serializable`
* `ObjectOutputStream`
* `ObjectInputStream`

#### 19.1 Serializable

A class must implement `Serializable` to participate in standard Java object serialization.

```
class Employee implements Serializable {

    private static final long serialVersionUID = 1L;

    private int id;
    private String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

`Serializable` is a marker interface. It does not define serialization methods.

#### 19.2 ObjectOutputStream

```
Employee employee =
    new Employee(101, "John");

try (ObjectOutputStream output =
         new ObjectOutputStream(
             new FileOutputStream("employee.dat"))) {

    output.writeObject(employee);
}
```

#### 19.3 ObjectInputStream

```
try (ObjectInputStream input =
         new ObjectInputStream(
             new FileInputStream("employee.dat"))) {

    Employee employee =
        (Employee) input.readObject();

    System.out.println(employee);
}
```

`readObject()` returns an `Object`, so a cast may be required.

It can throw `ClassNotFoundException` when the class needed to reconstruct an object cannot be found.

#### 19.4 serialVersionUID

`serialVersionUID` identifies the version of a serializable class.

```
private static final long serialVersionUID = 1L;
```

It helps determine whether a serialized object is compatible with the class definition used during deserialization.

A mismatch can result in `InvalidClassException`.

#### 19.5 transient fields

A field marked `transient` is excluded from default serialization.

```
class User implements Serializable {

    private String username;

    private transient String password;
}
```

When deserialized using default serialization, the transient field receives its default value.

For example:

* Reference fields become `null`.
* Numeric fields become `0`.
* Boolean fields become `false`.

#### 19.6 Static fields

Static fields belong to the class, not to an individual object.

They are not part of the serialized object's default instance state.

#### 19.7 Object graph serialization

When an object is serialized, its reachable serializable object graph is processed as well.

If a non-transient referenced object does not support serialization, serialization can fail with `NotSerializableException`.

#### 19.8 Externalizable

`Externalizable` extends `Serializable` and allows a class to control its own serialization format.

It requires implementation of:

```
writeExternal(ObjectOutput out)
readExternal(ObjectInput in)
```

Unlike default serialization, the class explicitly defines what is written and restored.

An `Externalizable` class must provide a public no-argument constructor for reconstruction.

#### 19.9 Serialization security

Deserializing untrusted data can be dangerous.

Java object deserialization can invoke class-specific deserialization behaviour and interact with complex object graphs.

Important development practices:

* Avoid deserializing untrusted data.
* Apply serialization filters where appropriate.
* Validate data after deserialization.
* Prefer safer, explicit data formats for external interfaces.

***

### 20. I/O Exception Hierarchy

Most traditional I/O operations can throw checked exceptions.

The base exception is:

```
IOException
```

Common subclasses include:

| Exception                  | Meaning                                         |
| -------------------------- | ----------------------------------------------- |
| `IOException`              | General I/O failure                             |
| `FileNotFoundException`    | File cannot be opened                           |
| `EOFException`             | Unexpected end of input                         |
| `ObjectStreamException`    | Object serialization or deserialization failure |
| `InvalidClassException`    | Serialized class incompatibility                |
| `NotSerializableException` | Object cannot be serialized                     |
| `UTFDataFormatException`   | Invalid modified UTF data                       |
| `CharacterCodingException` | Character encoding or decoding failure          |

Example:

```
try {
    Files.readString(Path.of("missing.txt"));
}
catch (IOException e) {
    System.out.println("Unable to read file");
}
```

#### 20.1 Checked vs unchecked I/O exceptions

`IOException` is checked.

The compiler requires it to be caught or declared when a method can throw it.

`UncheckedIOException` is an unchecked wrapper around an `IOException`.

It is commonly encountered in APIs that expose stream-processing operations but cannot declare checked exceptions in their functional interfaces.

Example:

```
try (Stream<String> lines =
         Files.lines(Path.of("input.txt"))) {

    lines.forEach(System.out::println);
}
catch (UncheckedIOException e) {
    System.out.println(e.getCause());
}
catch (IOException e) {
    System.out.println("Unable to open file");
}
```

***

### 21. Important File and Directory Options

The following enums and constants are useful when working with NIO.2.

#### 21.1 StandardCopyOption

```
StandardCopyOption.REPLACE_EXISTING
StandardCopyOption.COPY_ATTRIBUTES
StandardCopyOption.ATOMIC_MOVE
```

#### 21.2 StandardOpenOption

```
StandardOpenOption.READ
StandardOpenOption.WRITE
StandardOpenOption.APPEND
StandardOpenOption.CREATE
StandardOpenOption.CREATE_NEW
StandardOpenOption.TRUNCATE_EXISTING
StandardOpenOption.DELETE_ON_CLOSE
```

#### 21.3 LinkOption

```
LinkOption.NOFOLLOW_LINKS
```

It controls whether symbolic links are followed by operations that accept this option.

#### 21.4 FileVisitOption

```
FileVisitOption.FOLLOW_LINKS
```

It can be passed to file-tree traversal APIs to request following symbolic links.

***

### 22. Temporary Files and Directories

Java provides methods to create temporary files and directories.

```
Path tempFile =
    Files.createTempFile("report-", ".tmp");

Path tempDirectory =
    Files.createTempDirectory("processing-");
```

These methods create temporary entries using the default temporary-file location unless another directory is supplied.

A temporary file can be deleted explicitly:

```
Files.deleteIfExists(tempFile);
```

You can also use `StandardOpenOption.DELETE_ON_CLOSE` when opening a file, where supported, to request deletion when the resource is closed.

Do not assume temporary files are automatically deleted merely because their names indicate that they are temporary.

***

### 23. Comparing File, Path and Files

These three types serve different purposes.

| Type    | Package         | Responsibility                                                      |
| ------- | --------------- | ------------------------------------------------------------------- |
| `File`  | `java.io`       | Represents an abstract pathname and provides legacy file operations |
| `Path`  | `java.nio.file` | Represents a file-system path                                       |
| `Files` | `java.nio.file` | Provides static methods for file-system operations                  |

Example:

```
Path path = Path.of("reports/report.txt");

File file = path.toFile();

boolean exists = Files.exists(path);
```

Use `Path` and `Files` for modern file-system operations.

***

### 24. Common Certification Traps

The following distinctions are especially important when analysing code and API behaviour.

#### 24.1 read() return value

```
int value = input.read();
```

* Returns a byte value in the range `0` to `255`.
* Returns `-1` at end of stream.
* It does not return a signed Java `byte`.

#### 24.2 readLine() behaviour

```
String line = reader.readLine();
```

* Returns a line without the line separator.
* Returns `null` at end of stream.

#### 24.3 read(byte\[]) may return fewer bytes

A single read is not guaranteed to fill the entire buffer.

Always use the returned number of bytes.

#### 24.4 FileOutputStream overwrites by default

```
new FileOutputStream("data.txt");
```

This truncates an existing file.

To append:

```
new FileOutputStream("data.txt", true);
```

#### 24.5 Files.createFile() fails if the file exists

```
Files.createFile(path);
```

This does not silently reuse an existing file.

#### 24.6 mkdir() vs mkdirs()

* `mkdir()` creates one directory.
* `mkdirs()` creates missing parent directories too.

#### 24.7 Files.copy() does not replace by default

Use `REPLACE_EXISTING` when replacement is intended.

#### 24.8 Files.walk() is not recursive by default with symbolic links

It traverses directory trees but does not follow symbolic links unless configured to do so.

#### 24.9 Files.lines() must be closed

The returned stream holds a file resource.

Use try-with-resources.

#### 24.10 normalize() does not access the file system

It removes redundant path components lexically. It does not verify whether the path exists.

#### 24.11 Path.resolve() with an absolute path

If the argument is absolute, it is returned instead of being appended to the original path.

#### 24.12 ByteBuffer.flip() vs clear()

* `flip()` prepares the buffer for reading.
* `clear()` prepares the buffer for writing.
* `clear()` does not erase the underlying data.

#### 24.13 transient vs static

* `transient` excludes an instance field from default serialization.
* Static fields are not serialized as part of the object's default instance state.

#### 24.14 Try-with-resources closes in reverse order

Resources are closed in the opposite order from their declaration.

#### 24.15 Suppressed exceptions

An exception thrown during resource closing is suppressed when another exception is already propagating from the try block.

Use `getSuppressed()` to inspect it.

#### 24.16 PrintWriter exception handling

`PrintWriter` generally suppresses I/O exceptions during writing. Use `checkError()` to check its error state.

#### 24.17 Scanner next() vs nextLine()

* `next()` reads a token.
* `nextLine()` reads the remaining line.
* Mixing token-reading methods and `nextLine()` can produce an unexpected empty string.

#### 24.18 File.exists() vs Files.exists()

Both check for existence, but neither should be treated as a guarantee that a subsequent operation will succeed. File-system state and permissions can change between checks and operations.

***

### 25. Practical Development Considerations

Beyond the certification objectives, these practices are useful in production Java applications.

#### 25.1 Prefer NIO.2 for modern file handling

Use `Path` and `Files` for new file-system code.

They provide more comprehensive operations and better integration with modern Java APIs.

#### 25.2 Always specify character encoding

Prefer:

```
Files.readString(path, StandardCharsets.UTF_8);
```

over relying on an environment-dependent default.

#### 25.3 Avoid loading large files entirely into memory

For large files, prefer buffered or streaming approaches:

```
try (Stream<String> lines = Files.lines(path)) {
    lines.forEach(this::processLine);
}
```

#### 25.4 Use try-with-resources

Use it for files, streams, channels, directory streams, and other closeable resources.

#### 25.5 Validate paths

When paths originate from external input, validate that the resolved path stays within the intended directory.

For example, blindly resolving an untrusted path can allow traversal outside the intended directory.

#### 25.6 Avoid unsafe deserialization

Do not deserialize untrusted Java object streams. Prefer explicit data formats and validate input.

***

### 26. Official Java 25 References

Use the official documentation to verify API contracts and method behaviour.

| Topic                            | Reference                                                                                                                                                                                          |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Java I/O package                 | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/package-summary.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/package-summary.html)             |
| NIO file package                 | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/package-summary.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/package-summary.html) |
| `Files`                          | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html)                     |
| `Path`                           | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html)                       |
| `InputStream`                    | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html)                     |
| `Reader`                         | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Reader.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Reader.html)                               |
| `Charset`                        | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/Charset.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/Charset.html)           |
| `ByteBuffer`                     | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/ByteBuffer.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/ByteBuffer.html)                     |
| `FileChannel`                    | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/FileChannel.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/FileChannel.html) |
| `ObjectInputStream`              | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectInputStream.html)         |
| `ObjectOutputStream`             | [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectOutputStream.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/ObjectOutputStream.html)       |
| Try-with-resources specification | [https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20.3)                                           |

***

### 27. Study Checklist

Use this checklist to assess whether the domain has been covered.

* Understand byte streams and character streams.
* Understand `InputStream`, `OutputStream`, `Reader`, and `Writer`.
* Know common stream implementations and their purposes.
* Understand buffering and the use of `BufferedReader`.
* Understand character encodings and `StandardCharsets`.
* Know how `Scanner`, `Console`, and standard streams work.
* Understand `DataInputStream` and `DataOutputStream`.
* Understand `PrintStream` and `PrintWriter`.
* Understand try-with-resources and `AutoCloseable`.
* Understand suppressed exceptions.
* Know the difference between `File`, `Path`, and `Files`.
* Understand path operations such as `resolve()`, `normalize()`, and `relativize()`.
* Know file creation, deletion, copying, and moving operations.
* Understand `Files.list()`, `Files.walk()`, and `Files.lines()`.
* Understand symbolic links and file attributes.
* Understand `ByteBuffer` state transitions.
* Know the purpose of `FileChannel`.
* Understand `RandomAccessFile`.
* Understand serialization, `transient`, and `serialVersionUID`.
* Recognize common I/O exceptions and their causes.
* Be able to identify API behaviour and resource-management mistakes in code.
