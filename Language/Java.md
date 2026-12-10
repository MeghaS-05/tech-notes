Java

#### *~ Invented by James Gosling and his team at Sun Microsystem in 1995. Current Owner of java is Oracle Corporation.*

## Part 1 : Introduction

Java is a high-level, objected oriented, class-based programming language which is platform independent and commonly described as “Write Once, Run Anywhere (WORA)”. Java is a Statically Typed language meaning the type of variable is known and checked before the program runs (usually at compile time).

<u>Few Features of Java</u> :

1. Platform Independent : It can run on any operating system with a compatible JVM.
2. Object Oriented : follows OOPs Principle
3. Secure : provides several security like Bytecode verification, class loader, security manager(legacy) etc.
4. Multithreaded : allows multiple threads to execute concurrently, improving application responsiveness and resource utilization.
5. High Performance : java achieve good performance through Just-in-time compilation , JVM optimization, Adaptive runtime optimization

Java continues to be one of the most in-demand programming languages due to its stability, ecosystem, and enterprise adoption

### **Java terms — short definitions**

- **Statically typed language (compile time):** In Java, variable types are checked **before the program runs**, during compilation.
    
    *Example:* **`int age = 20;`**
    
- **JVM Optimization:** The **JVM improves program execution** to make Java code run faster and use resources efficiently.
- **Adaptive Runtime Optimization:** The JVM **observes the program while it runs** and optimizes frequently used code automatically.
- **Performance:** Java can execute programs efficiently using **JIT compilation and JVM optimizations**.
- **Safety:** Java provides features like **type checking, garbage collection, and no direct pointer manipulation**, reducing common programming errors.
- **Portability:** Java follows **“Write Once, Run Anywhere”** — compiled Java bytecode can run on any system with a compatible JVM.
- **Large Ecosystem:** Java has a huge collection of **libraries, frameworks, tools, and community support**.
- **Developer Productivity:** Java provides **automatic memory management, rich libraries, IDE support, and frameworks**, making development easier and faster.
- **JIT Compilation (Just-In-Time):** The JVM **converts frequently executed bytecode into native machine code at runtime**, improving speed.

### **Java Requirements — Short & Simple**

To **write, compile, and run Java programs**, you mainly need the **JDK**.

| **Component** | **What it is** | **Why it is used** |
| --- | --- | --- |
| **JDK** | Java Development Kit | Used to **develop Java programs**. Contains JRE + development tools. |
| **JRE** | Java Runtime Environment | Provides everything needed to **run Java programs**. |
| **JVM** | Java Virtual Machine | **Runs Java bytecode** and makes Java portable across operating systems. |
| **Java Compiler (`javac`)** | Part of JDK | Converts **`.java`** source code → **`.class`** bytecode. |
| **Java (`java`) command** | Part of JDK/JRE | Starts the JVM and **runs the bytecode**. |
| **Java Libraries / API** | Built-in Java classes | Provides ready-made functionality like **`String`**, **`ArrayList`**, **`File`**, etc. |
| **Bytecode** | **`.class`** file | Intermediate code that the **JVM executes**. |

### **How they work together**

```
Your Java Code
     ↓
  .java file
     ↓  javac (JDK)
  Bytecode
     ↓
 .class file
     ↓
   JVM
     ↓
Program runs
```

### **Easy way to remember**

**JDK = For Developers** 🛠️

**JRE = For Running Java** ▶️

**JVM = Actually Executes Java** ⚙️

And:

**JDK → JRE → JVM**

> **Note:** In modern Java (Java 11+), you normally install the **JDK** directly. You don't need to separately install a JRE for normal development.
> 

**Q. Why java needs more line of code?**
A. **Java was designed around the idea that program are collections of classes and objects.** 

**Q. explain about public static void main() line in java?**

`public static void main(String[] args)` is Java's required starting point: it tells the JVM **"this is the method it can access (`public`), run without creating an object (`static`), that returns nothing (`void`), and accepts command-line inputs (`String[] args`) to begin executing the program."**

### <u>**Syntax of Java</u> :**

Ex: 

public class Main {                                                 ←Create Class
   public static void main(String[] args) {          ←Start Exceution
      System.out.println("Hello World");              ←Print Hello World
   }                                                                               ←End Main
}                                                                                  ←End Class

**1. `public class Main {`**

```java
public class Main {
```

- Creates a **class** named **`Main`**.
- **`public`** → accessible from anywhere.
- **`{`** → starts the class body.

**2. `public static void main(String[] args) {`**

```java
public static void main(String[] args) {
```

This is the **starting point** of a traditional Java application.

- **`public`** → JVM can access it.
- **`static`** → JVM can call it without creating a **`Main`** object.
- **`void`** → returns nothing.
- **`main`** → special method where execution starts.
- **`String[] args`** → receives command-line arguments.
- **`{`** → starts the method body.

**3. `System.out.println("Hello World");`**

```java
System.out.println("Hello World");
```

Prints:

```
Hello World
```

- **`System`** → Java's built-in class.
- **`out`** → standard output (console).
- **`println()`** → prints text and moves to the next line.
- **`"Hello World"`** → the text being printed.
- **`;`** → ends the statement.

## Part 2 : Variable & Data Types

### **2.1. Variable**

****A **variable** is a named memory location (can refer as a container) used to store data that can change during the execution of a program. Variable have A name (identifier), A value, A data type.

| Variable Type | Meaning | Syntax |
| --- | --- | --- |
| Local Variable | Declared inside a method, constructor, or block. Accessible only within that scope. | `int age = 25;` |
| Instance Variable | Declared inside a class but outside methods. Each object has its own copy. | `class Student { int age = 20; }` |
| Static Variable (Class Variable) | Declared with the `static` keyword. Shared among all objects of the class. | `static int count = 0;` |

Rules for Java Variables

- Variable names are **case-sensitive**.
- Must begin with a **letter**, **underscore (`_`)**, or **dollar sign (`$`)**.
- Cannot begin with a number.
- Cannot contain spaces.
- Cannot use Java keywords as variable names.
- Local variables must be initialized before use.
- Instance and static variables receive default values if not explicitly initialized.

Valid Examples :

int age;
double salary;
String firstName;
boolean isActive;
int _count;
int $price;

### **2.2. Constants**

A constant is a variable whose value cannot be reassigned after initialization. Java uses the final keyword.

For example:

final double Interest_Rate = 2.5;

**Constant are of 3 types**

**A. Final variable**

```
final int MAX_RETRY = 3;
```

**B. Static final variable**

```
class Bank {

    static final String BANK_NAME = "ABC Bank";
}
```

This is commonly used for class-level constants.

**C. Compile-time constants**

A constant variable of primitive type or **`String`**, initialized with a constant expression.

```
static final int MAX_LIMIT = 100;
```

This can qualify as a compile-time constant.

Note : 

Look at this:

```
final StringBuilder sb = new StringBuilder("Java");

sb.append(" Programming");

System.out.println(sb);
```

Output:

```
Java Programming
```

Why is this allowed?

Because **`final`** prevents reassignment of the reference, not modification of the object it references.

This is an important distinction.

**Remember**

- **`final`** reference cannot point to another object.
- The referenced mutable object can still change.
- **`final`** does not automatically make an object immutable.

### **2.3. Literals**

Literals are fixed values written directly in source code.

int age = 25;

Literals can be of many type like int, double, float, string, boolean,Null

### 2.4. Datatype

| Data Type | Meaning | Java Syntax | Size | Range |
| --- | --- | --- | --- | --- |
| Integer | Stores whole numbers | `int age = 25;` | 4 bytes | -2^31 to -2^31-1 |
| Floating Point | Stores decimal numbers | `double price = 99.99;` | 4 bytes (float), 8 bytes(double) | Approx. 6-7 decimal digits precision(float), approx. 15-16 decimal digits precision(decimal) |
| Boolean | Stores `true` or `false` values | `boolean isActive = true;` | JVM-dependent | true or false |
| Character | Stores a single character | `char grade = 'A';` | 2 bytes | 0 to 65,535 (UTF-16 code unit) |
| String | Stores a sequence of characters | `String name = "John";` |  |  |
| List / Array | Stores multiple values | `int[] arr = {1, 2, 3};` |  |  |
| Tuple | Ordered immutable collection | *Not available* |  |  |
| Set | Stores unique elements | `Set<Integer> nums = Set.of(1,2,3);` |  |  |
| Dictionary / Map | Stores key-value pairs | `Map<String, Integer> map = new HashMap<>();` |  |  |
| Null / None | Represents absence of a value | `null` |  |  |
| Bytes | Stores binary data | `byte data = 10;` / `byte[] bytes = {...};` | 1 bytes | -128 to 127  |
| Short |  |  | 2 bytes | -32,768 tol 32,767 |
| long |  |  | 8 bytes | -2^63 to -2^63-1 |

**Primitive Datatype :**

- Integer types : byte, short, int, long
- Floating types : float, double
- Character : char
- Boolean : boolean

**Non-Primitive Datatype :**

String, Arrays, Classes, Objects, Interfaces, Enums

### **2.5. Type Conversions**

Type Conversion means converting a value from one data types into another. There are two major categories of primitive numeric conversion.

- A. Widening Conversion : converts a type into another type that can represent a wider range. for ex: byte → short/char → int → long → float → double
- B. Narrowing Conversion : converts a types into type with a smaller range or precision. Ex: double → byte

### **2.6. Type Casting**

Type Casting is explicitly converting a value into another compatible type using casting syntax.

Syntax : (dataType) value

**Ex:** 

double price = 99.99;

int amount = (int) price;

### **2.7. Static Variable**

A **static variable** is a variable declared using the **`static`** keyword inside a class. It belongs to the class rather than individual objects.

Only **one copy** of a static variable is created and shared among all objects of that class.

syntax: 

class ClassName {
static dataType variableName;
}

**Important Points to Remember**

1. A static variable is declared using the **`static`** keyword.
2. It belongs to the class, not individual objects.
3. Only one shared copy exists per class.
4. It can be accessed using the class name.
5. Static variables are initialized when the class is initialized.
6. A static variable can be accessed without creating an object.

### **2.8. Optional Variable(Optional <T>)**

**Optional variable** is a variable that holds an **`Optional<T>`** object. It represents a value that may or may not be present.

It helps avoid **`NullPointerException`** by making the absence of a value explicit.

**Example**

```
import java.util.Optional;

public class Main {
    public static void main(String[] args) {

        Optional<String> name = Optional.of("Rahul");

        Optional<String> emptyName = Optional.empty();

        System.out.println(name.get()); // Rahul

        System.out.println(emptyName.orElse("Unknown"));
        // Unknown
    }
}
```

**Important methods**

| **Method** | **Meaning** |
| --- | --- |
| **`Optional.of(value)`** | Creates Optional with a non-null value |
| **`Optional.ofNullable(value)`** | Accepts null or non-null |
| **`Optional.empty()`** | Creates an empty Optional |
| **`isPresent()`** | Checks whether value exists |
| **`orElse(value)`** | Returns value or a default |
| **`ifPresent()`** | Executes code if value exists |

### **2.9. Wrapper Class**

A **Wrapper Class** is a class that converts a primitive data type into an object. Java has 8 primitive data types, and each has a corresponding wrapper class.

**A. Primitive vs Wrapper**

| **Primitive** | **Wrapper class** |
| --- | --- |
| **`int`** | **`Integer`** |
| **`char`** | **`Character`** |
| **`byte`** | **`Byte`** |
| **`short`** | **`Short`** |
| **`long`** | **`Long`** |
| **`float`** | **`Float`** |
| **`double`** | **`Double`** |
| **`boolean`** | **`Boolean`** |

**B. Example**

**Using primitive:**

```
int a = 10;
```

**Using wrapper class:**

```
Integer a = 10;
```

Here, **`Integer`** is an object representing the integer value **`10`**.

**C. Autoboxing and Unboxing**

Java automatically converts between primitives and wrapper objects.

**Autoboxing:** Primitive → Wrapper object

```
int a = 10;
Integer b = a;
```

**Unboxing:** Wrapper object → Primitive

```
Integer x = 20;
int y = x;
```

Java performs these conversions automatically.

**D. Why do we need Wrapper Classes?**

1. Collections like **`ArrayList`** cannot directly store primitive types.

```
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
```

2. Wrapper classes provide useful methods.

```
int n = Integer.parseInt("100");
System.out.println(n + 10); // 110
```

3. Wrapper objects can represent absence using **`null`**.

```
Integer age = null;
```

A primitive **`int`** cannot hold **`null`**.

## **Part 3 : Operators**

| Category | Operator | Name | Example |
| --- | --- | --- | --- |
| Arithmetic | `+` | Addition | `a + b` |
| Arithmetic | `-` | Subtraction | `a - b` |
| Arithmetic | `*` | Multiplication | `a * b` |
| Arithmetic | `/` | Division | `a / b` |
| Arithmetic | `%` | Modulus (Remainder) | `a % b` |
| Unary | `+` | Unary Plus | `+a` |
| Unary | `-` | Unary Minus | `-a` |
| Unary | `++` | Increment | `a++`, `++a` |
| Unary | `--` | Decrement | `a--`, `--a` |
| Relational | `==` | Equal to | `a == b` |
| Relational | `!=` | Not equal to | `a != b` |
| Relational | `>` | Greater than | `a > b` |
| Relational | `<` | Less than | `a < b` |
| Relational | `>=` | Greater than or equal to | `a >= b` |
| Relational | `<=` | Less than or equal to | `a <= b` |
| Logical | `&&` | Logical AND | `a && b` |
| Logical | `\|\|` | Logical OR | `a \|\| b` |
| Logical | `!` | Logical NOT | `!a` |
| Bitwise | `&` | Bitwise AND | `a & b` |
| Bitwise | `\|` | Bitwise OR | `a \| b` |
| Bitwise | `^` | Bitwise XOR | `a ^ b` |
| Bitwise | `~` | Bitwise Complement | `~a` |
| Shift | `<<` | Left Shift | `a << 2` |
| Shift | `>>` | Signed Right Shift | `a >> 2` |
| Shift | `>>>` | Unsigned Right Shift | `a >>> 2` |
| Assignment | `=` | Simple Assignment | `a = b` |
| Assignment | `+=` | Addition Assignment | `a += b` |
| Assignment | `-=` | Subtraction Assignment | `a -= b` |
| Assignment | `*=` | Multiplication Assignment | `a *= b` |
| Assignment | `/=` | Division Assignment | `a /= b` |
| Assignment | `%=` | Modulus Assignment | `a %= b` |
| Assignment | `&=` | Bitwise AND Assignment | `a &= b` |
| Assignment | `\|=` | Bitwise OR Assignment | `a \|= b` |
| Assignment | `^=` | Bitwise XOR Assignment | `a ^= b` |
| Assignment | `<<=` | Left Shift Assignment | `a <<= 2` |
| Assignment | `>>=` | Signed Right Shift Assignment | `a >>= 2` |
| Assignment | `>>>=` | Unsigned Right Shift Assignment | `a >>>= 2` |
| Conditional | `?:` | Ternary Operator | `a > b ? a : b` |
| Type Comparison | `instanceof` | Type Check Operator | `obj instanceof String` |
| Type Casting | `(type)` | Cast Operator | `(int) 10.5` |
| Object Creation | `new` | Object/Array Creation | `new Student()` |
| Member Access | `.` | Member Access | `student.name` |
| Array Access | `[]` | Array Access | `arr[0]` |
| Method Reference | `::` | Method Reference | `System.out::println` |
| Lambda | `->` | Lambda Operator | `x -> x * 2` |

## **Part 4 : Input and Output**

### **4.1. Reading Input**

Reading input means accepting data from the user while a program is running.

Java provides several ways to read input, but the most commonly used beginner-friendly approach is the **`Scanner`** class.

A. Using Scanner class

First, import Scanner:

```
import java.util.Scanner;
```

Create a Scanner object:

```
Scanner sc = new Scanner(System.in);
```

Now you can accept different types of input.

**Important Scanner methods**

| **Method** | **Purpose** | **Example** |
| --- | --- | --- |
| **`nextInt()`** | Reads an integer | **`sc.nextInt()`** |
| **`nextLong()`** | Reads a long integer | **`sc.nextLong()`** |
| **`nextFloat()`** | Reads a float | **`sc.nextFloat()`** |
| **`nextDouble()`** | Reads a double | **`sc.nextDouble()`** |
| **`nextBoolean()`** | Reads a boolean | **`sc.nextBoolean()`** |
| **`next()`** | Reads one word | **`sc.next()`** |
| **`nextLine()`** | Reads an entire line | **`sc.nextLine()`** |
| **`nextShort()`** | Reads a short | **`sc.nextShort()`** |
| **`nextByte()`** | Reads a byte | **`sc.nextByte()`** |

### **4.2. Displaying output**

Java provides three commonly used output methods.

| **Method** | **Description** |
| --- | --- |
| **`System.out.print()`** | Prints without moving to a new line |
| **`System.out.println()`** | Prints and moves to a new line |
| **`System.out.printf()`** | Prints formatted output |

**A. print()**

```
System.out.print("Hello ");
System.out.print("Java");
```

Output:

```
Hello Java
```

**B. println()**

```
System.out.println("Hello");
System.out.println("Java");
```

Output:

```
Hello
Java
```

**C. printf()**

Used when you want control over how values are displayed.

```
int age = 23;
double salary = 45000.5678;

System.out.printf("Age: %d%n", age);
System.out.printf("Salary: %.2f%n", salary);
```

Output:

```
Age: 23
Salary: 45000.57
```

### **4.3. Formatting Output**

Formatting means controlling how information appears when printed.

For example, suppose a bank balance is:

```
double balance = 125678.45678;
```

Instead of displaying:

```
125678.45678
```

You might want:

```
125678.46
```

**Common formatting specifiers**

| **Specifier** | **Meaning** | **Example** |
| --- | --- | --- |
| **`%d`** | Integer | **`%d`** |
| **`%f`** | Decimal number | **`%f`** |
| **`%.2f`** | Two decimal places | **`%.2f`** |
| **`%s`** | String | **`%s`** |
| **`%c`** | Character | **`%c`** |
| **`%b`** | Boolean | **`%b`** |
| **`%n`** | New line | **`%n`** |
| **`%10d`** | Width of 10 characters | **`%10d`** |
| **`%-10s`** | Left-aligned string | **`%-10s`** |
| **`%05d`** | Zero-padded integer | **`%05d`** |
| **`%,d`** | Integer with grouping separators | **`%,d`** |
| **`%,.2f`** | Decimal with grouping and 2 places | **`%,.2f`** |

### **4.4. String Formatting**

String formatting means creating a formatted String using variables and values.

Java provides **`String.format()`** and, in modern Java versions, **`formatted()`**.

**A. Using String.format()**

```
public class Main {
    public static void main(String[] args) {

        String name = "Rahul";
        int age = 23;
        double salary = 55000.567;

        String result = String.format(
            "Name: %s, Age: %d, Salary: %.2f",
            name, age, salary
        );

        System.out.println(result);
    }
}
```

Output:

```
Name: Rahul, Age: 23, Salary: 55000.57
```

**Important:** **`String.format()`** returns a new formatted String. It does not directly print it.

**B. Using formatted()**

```
public class Main {
    public static void main(String[] args) {

        String name = "Rahul";
        double balance = 50000.567;

        String result = "Customer: %s | Balance: %.2f".format(name, balance);

        System.out.println(result);
    }
}
```

Output:

```
Customer: Rahul | Balance: 50000.57
```

## **Part 5 : Control Flow**

### **5.1. If / else-if ladder / nested if / Switch**

A. If

```
int age = 20;

if (age >= 18) {
    System.out.println("Eligible to vote");
}
```

B. If-else

```
int age = 16;

if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

C. Else-if ladder

```
int marks = 75;

if (marks >= 90) {
    System.out.println("Grade A");
} else if (marks >= 75) {
    System.out.println("Grade B");
} else if (marks >= 50) {
    System.out.println("Grade C");
} else {
    System.out.println("Fail");
}
```

D. Nested if

```
int age = 20;
boolean hasLicense = true;

if (age >= 18) {
    if (hasLicense) {
        System.out.println("Can drive");
    } else {
        System.out.println("Need a license");
    }
}
```

**E. Switch**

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

### **5.2. Pattern Matching**

A feature that simplifies checking an object's type and converting it to that type in a single step. I reduces the need for explicit type casting.

## **6. Loops**

### **6.1. for/ do-while / while**

A. For

```
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

B. Do-while

```
int i = 1;
do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

C. While

```
int i = 1;
while (i <= 5) {
    System.out.println(i);
    i++;
}
```

6.2. Break / Continue / Return

A. Break

```
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        break;
    }
    System.out.println(i);
}
```

B. Conitnue

```
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;
    }
    System.out.println(i);
}
```

C. Return

```
static int add() {
    return 10 + 20;
}

public static void main(String[] args) {
    System.out.println(add());
}
```

## **7.Functions / Methods**

### **7.1. Methods**

A method is a block of code that performs a particular task. It helps us reuse code instead of writing the same code again and again. In java, every method must be declared inside a class. A method executes only when it is called.

**Syntax:**

```
accessModifier static returnType methodName(parameters) {
    // statements
}
```

**Example:**

```
static int add(int a, int b) {
    return a + b;
}
```

**Important terms related to methods**

| Term | Meaning |
| --- | --- |
| Method Declaration | Defines the method's name and parameters. |
| Method Definition | Contains the method's complete code and body. |
| Method Calling | Executing a method by using its name. |
| Parameters | Variables written inside the method declaration. |
| Arguments | Actual values passed when calling a method. |
| Return Type | Type of value returned by a method. |

Types of Methods based on Return Type

A. Method with return value

B. Void Method

### **7.2. Variable-Length Arguments (Varargs)**

It allows a method to accept any number of arguments. It is represented using three dots (…).

Inside the method, varargs behaves like an array. Varargs must always be the last parameter in a method.

**Syntax:**

```
static void display(int... numbers) {
    for (int n : numbers) {
        System.out.println(n);
    }
}
```

**Important points:**

- A method can accept zero or more arguments using varargs.
- Only one varargs parameter is allowed in a method.
- It must be placed at the end of the parameter list.

### **7.3. Method Overloading**

Method Overloading means creating multiple methods with the same name but different parameters. It makes programs easier to understand and improves code reusability. The compiler decides which method to execute based on the arguments passed. It is an example of compile-time polymorphism. 

**Example:**

```
class Demo {
    static int add(int a, int b) {
        return a + b;
    }

    static int add(int a, int b, int c) {
        return a + b + c;
    }

    static double add(double a, double b) {
        return a + b;
    }
}
```

**Rules of Method Overloading**

1. Methods must have the same name.
2. Parameters must be different in number, type or order.
3. Changing only the return type does not create overloading.
4. Access modifiers and return types can be different.
5. It is resolved during compile time.

**How Java Selects an Overloaded Method**

Java generally follows these phases:

1. Exact matching of arguments.
2. Widening conversions (such as `int` to `long`).
3. Boxing and unboxing conversions.
4. Variable-length arguments (varargs).

If the compiler cannot choose an appropriate method, it produces an ambiguity error.

### **7.4. Recursion**

Recursion is the process in which a method calls itself. It is used to solve problems that can be divided into smaller similar problems. 

Every recursive method must have a base condition to stop the execution. Without a proper based condition, recursion may continue indefinitely and cause StackOverflowError.

**Important Parts of Recursion**

1. **Base Case:** The condition that stops the recursive calls.
2. **Recursive Case:** The part where the method calls itself.
3. **Stack Frame:** Every method call creates a separate stack frame that stores information about that call.

**Types of Recursion**

| Type | Explanation |
| --- | --- |
| Direct Recursion | A method directly calls itself. |
| Indirect Recursion | One method calls another method, which eventually calls the first method. |
| Tail Recursion | The recursive call is the last operation performed by the method. |
| Non-Tail Recursion | Some operation remains after the recursive call returns. |

**What is StackOverflowError?**

- Every method call requires memory in the call stack.
- Recursive calls keep creating new stack frames.
- If the stack memory becomes full, Java throws `StackOverflowError`.
- It can happen when recursion is too deep or does not have a proper stopping condition.

**Tail Recursion** 

- Tail recursion occurs when the recursive call is the last operation in a method.
- Some programming languages optimize tail recursion to reduce stack usage.
- Java does not guarantee tail-call optimization.
- Therefore, loops are generally preferred when recursion depth may become large.

### **7.5. Scope of Variable**

Scope defines where a variable can be accessed or used in a program. 

Types : Local Variable, Instance Variable, Static Variable, Block Variable

Lexical Scope

Lexical scope means the accessibility of a variable is decided by where it is written in the source code. Java follows lexical scope. A variable declared inside a block cannot normally be accessed outside that block.

Global Scope

Java does not have traditional global variables like C. Static variables can be used as shared class-level variables. Public static variables can be accessed from other classes using the class name, subject to access rules.

Packages are used to organize related classes and interfaces whereas Module is a group of related packages that can define dependencies and accessibility using module-info.java

### **7.6. Lambda Expression**

Lambda expression is a short way of writing a method-like block of code. It helps write cleaner and shorter code. It is mainly used with functional interfaces.

**Syntax:**

```
(parameters) -> expression
```

Functional Interface

An interface that contains exactly one abstract method. IT can have multiple default and static methods. Lambda expression are used to provide an implementation of its abstract method. @FunctionalInterface annotation can be used to identify such interfaces.

**Example:**

```
@FunctionalInterface
interface MyInterface {
    void display();
}
```

**Common Functional Interfaces in Java**

These interfaces are available in the `java.util.function` package, except interfaces such as `Runnable`, `Callable` and `Comparator`, which belong to other packages.

| Interface | Purpose |
| --- | --- |
| Function | Takes input and returns output. |
| BiFunction | Takes two inputs and returns output. |
| Predicate | Takes input and returns true or false. |
| BiPredicate | Takes two inputs and returns true or false. |
| Consumer | Takes input but returns nothing. |
| BiConsumer | Takes two inputs but returns nothing. |
| Supplier | Does not take input but returns a value. |
| UnaryOperator | Takes one input and returns the same type. |
| BinaryOperator | Takes two inputs and returns the same type. |
| Runnable | Performs a task without returning a value. |
| Callable | Performs a task and returns a value. |
| Comparator | Compares two objects. |

**Anonymous Class**

- An anonymous class is a class without a name.
- It is used to create an object and provide an implementation of an interface or extend a class at the same time.
- It is useful when an implementation is needed only once.

**Method Reference**

- A method reference is a shorter way of referring to an existing method.
- It uses the `::` operator.
- It makes lambda expressions more readable.

Common examples:

```
String::length
System.out::println
ArrayList::new
```

**Closure**

- A closure occurs when a lambda expression uses variables from its surrounding scope.
- Variables captured by a lambda must be final or effectively final.
- Effectively final means the variable is not reassigned after initialization.

**Higher-Order Functions**

- A higher-order function is a function that takes another function as an argument or returns a function.
- Java supports this concept using functional interfaces and lambda expressions.
- It is useful for writing flexible and reusable code.

### **7.7. Functional Programming Concept**

Functional programming is a programming approach where functions are treated as important building blocks. It focuses on passing functions as arguments and returning functions.

**Important Concepts**

**1. Function Composition**

- Function composition means combining two or more functions to perform operations together.
- Java provides `andThen()` and `compose()` methods in the Function interface.

**2. Memoization**

- Memoization is an optimization technique used to store previously calculated results.
- When the same input occurs again, the stored result is reused instead of calculating it again.
- It helps improve program performance.

**3. Closure Counter**

- A closure can use variables from its surrounding scope.
- Since captured local variables must be effectively final, mutable objects such as arrays or `AtomicInteger` can be used when a changing value is required.

**4. Primitive Functional Interfaces**

- Java provides special functional interfaces for primitive data types.
- They help avoid unnecessary boxing and unboxing.
- Examples include `IntFunction`, `ToIntFunction`, `IntPredicate` and `IntBinaryOperator`.

Java Support functional programming using Lambda Expressions, Functional Interfaces, and Streams.

A. Streams

A Stream is used to process a collection of data in a functional style without modifying the original collection. Example: list.stream()

B. Map()

`map()` transforms each element of a Stream into another value.

- Used for modifying or converting elements.
- Returns a new Stream.

Example: Convert numbers into their squares.

```
List<Integer> result = numbers.stream()
    .map(n -> n * n)
    .toList();
```

C. Filter()

`filter()` selects elements from a Stream based on a given condition.

- Used to remove unwanted elements.
- Returns only elements that satisfy the condition.

Example: Get even numbers.

```
List<Integer> result = numbers.stream()
    .filter(n -> n % 2
```

D. Reduce()

`reduce()` combines all elements of a Stream into a single result.

- Used for addition, multiplication, finding totals, etc.
- Returns a single value.

Example: Calculate the sum of numbers.

```
int sum = numbers.stream()
    .reduce(0, (a, b) -> a + b);
```

### **7.8. How Methods Calling Works in Java (JVM Internals)**

**Stack Frame**

- Whenever a method is called, the JVM creates a stack frame.
- Each stack frame stores information required for that method's execution.
- It contains local variables, an operand stack and other execution information.
- When the method finishes, its stack frame is removed.

**Method Invocation Types**

| Instruction | Meaning |
| --- | --- |
| invokevirtual | Calls an instance method using runtime method selection. |
| invokestatic | Calls a static method. |
| invokespecial | Used for constructors, private methods and certain superclass calls. |
| invokeinterface | Calls an interface method. |
| invokedynamic | Supports dynamic method linking, including Java lambda implementation. |

**Vtable (Virtual Method Table)**

- A Vtable is a method lookup mechanism commonly used by JVM implementations.
- It helps determine which overridden method should execute for an object.
- It supports runtime polymorphism.

**JIT Compiler**

- JIT stands for Just-In-Time Compiler.
- It converts frequently executed bytecode into native machine code.
- It improves program execution speed.
- It can perform optimizations such as method inlining.

**Method Inlining**

- Method inlining is an optimization where the JIT compiler replaces a method call with the method's actual code.
- It reduces method-calling overhead.
- It is commonly used for frequently executed methods.

## **8.Array**

- An array is a collection of elements of the same data type stored in a single variable.
- Arrays have a fixed size, which is decided when the array is created.
- Array indexing starts from `0`.
- Arrays can store primitive data types as well as objects.
- In Java, arrays are objects and have a built-in `length` property.
- Example : int[] arr = {10, 20, 30, 40};

### **Array Declaration and Initialization Syntax**

| Type | Syntax | Example |
| --- | --- | --- |
| Declaration | `int[] arr;` | Creates array reference. |
| Alternative declaration | `int arr[];` | Also valid Java syntax. |
| Initialization | `arr = new int[5];` | Creates array of size 5. |
| Declaration + initialization | `int[] arr = new int[5];` | Creates array directly. |
| Direct initialization | `int[] arr = {1,2,3,4};` | Creates array with values. |
| Using `new` | `int[] arr = new int[]{1,2,3};` | Initializes using new keyword. |
| Empty array | `int[] arr = {};` | Creates an array of size 0. |

### **Types of Arrays**

**A. One-Dimensional Array (1D)**

- Stores elements in a single row.
- Elements are accessed using one index.

```
int[] arr = {10, 20, 30, 40};
System.out.println(arr[0]); // 10
```

**B. Two-Dimensional Array (2D)**

- Stores elements in rows and columns.
- Elements are accessed using two indices: row and column.
- Useful for matrix-based problems.

```
int[][] arr = {
    {1, 2, 3},
    {4, 5, 6}
};

System.out.println(arr[0][1]); // 2
```

**C. Multidimensional Array**

- An array containing more than two dimensions.
- Elements are accessed using multiple indices.

```
int[][][] arr = new int[2][3][4];
```

**D. Jagged Array**

- A 2D array where each row can have a different number of columns.
- Each row is treated as a separate array.

```
int[][] arr = {
    {1, 2},
    {3, 4, 5},
    {6}
};
```

### **Common Array Operations**

| Operation | Syntax | Meaning |
| --- | --- | --- |
| Access | `arr[i]` | Access element at index i. |
| Update | `arr[i] = 50;` | Change element value. |
| Length | `arr.length` | Get array size. |
| Traverse | `for(int x : arr)` | Visit every element. |
| Search | `arr[i] == target` | Check element. |
| Copy | `arr.clone()` | Create a shallow copy. |
| Compare | `Arrays.equals(a,b)` | Compare array contents. |
| Sort | `Arrays.sort(arr)` | Sort in ascending order. |

### **Built-in Array Methods and Functions**

Java arrays themselves have very few built-in operations. Most useful array utilities are available in the `java.util.Arrays` class.

First import:

```
import java.util.Arrays;
```

| Method | Syntax | Use |
| --- | --- | --- |
| toString() | `Arrays.toString(arr)` | Convert array into readable string. |
| sort() | `Arrays.sort(arr)` | Sort array in ascending order. |
| binarySearch() | `Arrays.binarySearch(arr, 5)` | Search element in sorted array. |
| equals() | `Arrays.equals(a, b)` | Check whether two arrays are equal. |
| fill() | `Arrays.fill(arr, 10)` | Fill all elements with a value. |
| copyOf() | `Arrays.copyOf(arr, 5)` | Copy array with specified length. |
| copyOfRange() | `Arrays.copyOfRange(arr, 1, 4)` | Copy a specific range. |
| deepToString() | `Arrays.deepToString(arr)` | Print multidimensional arrays. |
| deepEquals() | `Arrays.deepEquals(a, b)` | Compare nested arrays. |
| stream() | `Arrays.stream(arr)` | Convert array into a stream. |
| mismatch() | `Arrays.mismatch(a, b)` | Find first differing index. |
| compare() | `Arrays.compare(a, b)` | Lexicographically compare arrays. |

**Important:** `binarySearch()` requires a sorted array for reliable results.

### **Important Array Properties for LeetCode**

| Property / Technique | Syntax | Purpose |
| --- | --- | --- |
| Array size | `arr.length` | Get number of elements. |
| First element | `arr[0]` | Access first element. |
| Last element | `arr[arr.length - 1]` | Access last element. |
| Reverse traversal | `for(int i=n-1; i>=0; i--)` | Traverse backwards. |
| Swap | `int temp=a[i]; a[i]=a[j]; a[j]=temp;` | Exchange two elements. |
| Maximum | `Math.max(a, b)` | Get larger value. |
| Minimum | `Math.min(a, b)` | Get smaller value. |
| Absolute value | `Math.abs(x)` | Get positive magnitude. |
| Sum | `sum += arr[i]` | Calculate total. |
| Convert to list | `Arrays.asList()` | Convert object array to fixed-size list. |

**Important Array Traversal Syntax**

**1. Normal for loop**

```
for(int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

**2. Enhanced for loop (For-each)**

```
for(int x : arr) {
    System.out.println(x);
}
```

**3. Reverse loop**

```
for(int i = arr.length - 1; i >= 0; i--) {
    System.out.println(arr[i]);
}
```

**4. 2D array traversal**

```
for(int i = 0; i < arr.length; i++) {
    for(int j = 0; j < arr[i].length; j++) {
        System.out.println(arr[i][j]);
    }
}
```

## **9.Strings**

- A String is a sequence of characters used to store text.
- In Java, String is a predefined class available in the `java.lang` package.
- Strings are **immutable**, which means their original value cannot be changed after creation.
- Any modification to a String creates a new String object.
- String indexing starts from `0`.

**Example:**

```
String str = "Hello";

System.out.println(str.charAt(0)); // H
System.out.println(str.length());  // 5
```

### **String Declaration and Initialization Syntax**

| Type | Syntax | Example |
| --- | --- | --- |
| Declaration | `String str;` | Declares a String reference. |
| Initialization | `str = "Hello";` | Assigns a value. |
| Declaration + initialization | `String str = "Hello";` | Creates and initializes a String. |
| Using new keyword | `String str = new String("Hello");` | Creates a String object explicitly. |
| Empty String | `String str = "";` | Creates an empty String. |
| Character array | `String str = new String(ch);` | Creates String from a character array. |

### **String Pool**

- Java maintains a special memory area called the String Constant Pool.
- String literals with the same value can share the same pooled object.
- Using `new String()` explicitly creates a new String object.

Example:

```
String a = "Java";
String b = "Java";

System.out.println(a == b); // true

String c = new String("Java");

System.out.println(a == c); // false
```

**Remember:**

- `==` compares object references.
- `.equals()` compares String contents.

### **Types of Strings**

Java mainly provides three ways to work with strings and mutable character sequences.

**A. String**

- Immutable sequence of characters.
- Once created, its value cannot be modified.
- Best for text that does not need frequent modification.

```
String s = "Hello";
s = s + " Java";
```

Here, a new String is created rather than modifying the original String.

**B. StringBuilder**

- Mutable sequence of characters.
- Allows modification without creating a new String object for every operation.
- Faster than StringBuffer in typical single-threaded use.
- Not thread-safe.

```
StringBuilder sb = new StringBuilder("Hello");
sb.append(" Java");
```

**C. StringBuffer**

- Mutable sequence of characters.
- Similar to StringBuilder.
- Its methods are synchronized, making it suitable for certain multithreaded situations.
- Generally slower than StringBuilder due to synchronization overhead.

```
StringBuffer sb = new StringBuffer("Hello");
sb.append(" Java");
```

**Difference Between String, StringBuilder and StringBuffer**

| Feature | String | StringBuilder | StringBuffer |
| --- | --- | --- | --- |
| Mutability | Immutable | Mutable | Mutable |
| Modification | Creates new String | Modifies same object | Modifies same object |
| Thread-safe | Immutable | No | Yes (synchronized methods) |
| Performance | Less efficient for repeated modifications | Generally faster | Generally slower |
| Usage | Fixed text | Frequent modifications | Shared mutable text across threads |

LeetCode tip

```
StringBuilder
```

when constructing or modifying strings repeatedly, especially in problems involving reversing strings or building answers.

### **Built-in String Methods**

Java provides many useful methods through the `String` class.

| Method | Syntax | Use |
| --- | --- | --- |
| length() | `str.length()` | Returns number of characters. |
| charAt() | `str.charAt(0)` | Returns character at an index. |
| substring() | `str.substring(1, 4)` | Extracts part of a String (end index excluded). |
| equals() | `str.equals("Java")` | Compares String contents. |
| equalsIgnoreCase() | `str.equalsIgnoreCase("java")` | Compares ignoring case. |
| compareTo() | `str.compareTo("Java")` | Lexicographically compares strings. |
| contains() | `str.contains("av")` | Checks whether text exists. |
| indexOf() | `str.indexOf('a')` | Finds first occurrence. |
| lastIndexOf() | `str.lastIndexOf('a')` | Finds last occurrence. |
| startsWith() | `str.startsWith("Ja")` | Checks starting characters. |
| endsWith() | `str.endsWith("va")` | Checks ending characters. |
| toUpperCase() | `str.toUpperCase()` | Converts to uppercase. |
| toLowerCase() | `str.toLowerCase()` | Converts to lowercase. |
| trim() | `str.trim()` | Removes leading and trailing basic whitespace. |
| strip() | `str.strip()` | Removes leading and trailing Unicode whitespace (Java 11+). |
| replace() | `str.replace('a','b')` | Replaces characters or literal text. |
| replaceAll() | `str.replaceAll("a","b")` | Replaces text matching a regex. |
| split() | `str.split(" ")` | Splits String into an array. |
| isEmpty() | `str.isEmpty()` | Checks whether length is zero. |
| isBlank() | `str.isBlank()` | Checks whether String is empty or whitespace-only (Java 11+). |
| toCharArray() | `str.toCharArray()` | Converts String into character array. |
| concat() | `str.concat(" Java")` | Joins two strings. |
| repeat() | `str.repeat(3)` | Repeats String (Java 11+). |

### **Important StringBuilder Methods**

First declaration:

```
StringBuilder sb = new StringBuilder("Hello");
```

| Method | Syntax | Use |
| --- | --- | --- |
| append() | `sb.append(" Java")` | Adds text at the end. |
| insert() | `sb.insert(1, "X")` | Inserts text at an index. |
| delete() | `sb.delete(1, 3)` | Deletes characters in a range. |
| deleteCharAt() | `sb.deleteCharAt(0)` | Deletes character at an index. |
| reverse() | `sb.reverse()` | Reverses the String. |
| replace() | `sb.replace(0, 2, "Hi")` | Replaces a range of characters. |
| charAt() | `sb.charAt(0)` | Returns character at an index. |
| setCharAt() | `sb.setCharAt(0, 'A')` | Changes a character. |
| length() | `sb.length()` | Returns current length. |
| capacity() | `sb.capacity()` | Returns current buffer capacity. |
| toString() | `sb.toString()` | Converts to String. |

### **String Conversion Methods**

Converting between String and other data types is very common in LeetCode.

| Conversion | Syntax | Example |
| --- | --- | --- |
| Integer to String | `String.valueOf(n)` | `String.valueOf(123)` |
| Double to String | `String.valueOf(d)` | `String.valueOf(12.5)` |
| String to Integer | `Integer.parseInt(str)` | `Integer.parseInt("123")` |
| String to Double | `Double.parseDouble(str)` | `Double.parseDouble("12.5")` |
| String to Character Array | `str.toCharArray()` | `str.toCharArray()` |
| Character Array to String | `new String(ch)` | `new String(ch)` |
| String to Long | `Long.parseLong(str)` | `Long.parseLong("12345")` |
| Character to String | `String.valueOf(ch)` | `String.valueOf('A')` |

**Important:** `parseInt()` and similar parsing methods throw `NumberFormatException` if the input is not a valid number.

### **Common String Operations**

| Operation | Syntax | Meaning |
| --- | --- | --- |
| Access character | `str.charAt(i)` | Gets character at index. |
| First character | `str.charAt(0)` | Gets first character. |
| Last character | `str.charAt(str.length()-1)` | Gets last character. |
| String length | `str.length()` | Gets number of characters. |
| Compare strings | `str.equals(s2)` | Checks content equality. |
| Reverse | `new StringBuilder(str).reverse()` | Reverses String. |
| Concatenation | `str1 + str2` | Joins two strings. |
| Character frequency | `freq[ch - 'a']++` | Counts lowercase English letters. |
| Check digit | `Character.isDigit(ch)` | Checks whether character is a digit. |
| Check letter | `Character.isLetter(ch)` | Checks whether character is a letter. |
| Check whitespace | `Character.isWhitespace(ch)` | Checks whitespace. |
| Convert case | `Character.toLowerCase(ch)` | Converts character to lowercase. |

### **Character Class Methods**

Java provides the `Character` class for working with individual characters.

| Method | Use |
| --- | --- |
| `Character.isLetter(ch)` | Checks if character is a letter. |
| `Character.isDigit(ch)` | Checks if character is a digit. |
| `Character.isLetterOrDigit(ch)` | Checks if letter or digit. |
| `Character.isUpperCase(ch)` | Checks uppercase character. |
| `Character.isLowerCase(ch)` | Checks lowercase character. |
| `Character.isWhitespace(ch)` | Checks whitespace. |
| `Character.toUpperCase(ch)` | Converts to uppercase. |
| `Character.toLowerCase(ch)` | Converts to lowercase. |

### **Important String Traversal Syntax**

**1. Normal for loop**

```
String str = "Hello";

for(int i = 0; i < str.length(); i++) {
    System.out.println(str.charAt(i));
}
```

**2. Reverse traversal**

```
for(int i = str.length()-1; i >= 0; i--) {
    System.out.println(str.charAt(i));
}
```

**3. Using for-each with character array**

```
for(char ch : str.toCharArray()) {
    System.out.println(ch);
}
```

**4. Using StringBuilder**

```
StringBuilder sb = new StringBuilder(str);

for(int i = 0; i < sb.length(); i++) {
    System.out.println(sb.charAt(i));
}
```

### **Important String Properties for LeetCode**

| Concept | Syntax | Purpose |
| --- | --- | --- |
| String length | `str.length()` | Get number of characters. |
| Character access | `str.charAt(i)` | Access a character. |
| String comparison | `str.equals(s2)` | Compare contents. |
| Character array | `str.toCharArray()` | Convert to array for modifications. |
| Reverse | `new StringBuilder(str).reverse()` | Reverse a String. |
| Substring | `str.substring(start, end)` | Extract part of String. |
| Frequency array | `int[] freq = new int[26]` | Count lowercase English letters. |
| HashMap | `Map<Character,Integer>` | Store character frequencies. |
| HashSet | `Set<Character>` | Store unique characters. |
| Two pointers | `int left=0, right=str.length()-1` | Compare from both ends. |
| Character checking | `Character.isLetter(ch)` | Check character type. |

### **Important Points to Remember**

1. Strings are immutable in Java.
2. String indexing starts from `0`.
3. Use `str.length()` for Strings, but `arr.length` for arrays.
4. Use `.equals()` to compare String contents, not `==`.
5. `substring(start, end)` excludes the ending index.
6. `StringBuilder` is useful for frequent String modifications.
7. `StringBuilder.reverse()` reverses the characters.
8. `split()` returns a String array.
9. `toCharArray()` converts a String into a character array.
10. Always handle empty strings and single-character strings.
11. Be careful with case sensitivity while comparing strings.
12. Java Strings use UTF-16, so a Java `char` represents a UTF-16 code unit, not necessarily a complete Unicode character.

### **Important String Techniques for LeetCode**

These are the techniques you should learn after understanding the Java syntax.

| Technique | Where it is useful |
| --- | --- |
| Two Pointers | Palindrome, reversing strings. |
| Sliding Window | Longest substring, repeated characters. |
| HashMap | Character frequency, anagrams. |
| HashSet | Duplicate and unique character problems. |
| Frequency Array | Counting lowercase/uppercase letters. |
| StringBuilder | Reversing and constructing strings. |
| Sorting | Grouping anagrams and comparing characters. |
| Stack | Valid parentheses, removing adjacent duplicates. |
| Prefix / Suffix | Common prefix and string matching. |
| Binary Search | Searching in sorted strings or answer spaces. |

### **Regular Expression**

- Regular Expression (Regex) is a sequence of characters used to define a search pattern.
- It is used to search, match, validate and replace text.
- In Java, Regex is supported through the `java.util.regex` package.
- It is commonly used for form validation, email validation, phone numbers and password checking.

**Common Regex Symbols**

| Symbol | Meaning | Example |
| --- | --- | --- |
| `^` | Beginning of text | `^A` |
| `$` | End of text | `com$` |
| `[abc]` | Any one character from a, b or c | `[abc]` |
| `[0-9]` | Any digit from 0 to 9 | `[0-9]` |
| `[a-z]` | Lowercase letters | `[a-z]` |
| `[A-Z]` | Uppercase letters | `[A-Z]` |
| `.` | Any single character | `a.b` |
| `*` | Zero or more occurrences | `a*` |
| `+` | One or more occurrences | `a+` |
| `?` | Zero or one occurrence | `a?` |
| `{n}` | Exactly n occurrences | `[0-9]{10}` |
| `{n,m}` | Between n and m occurrences | `[0-9]{2,5}` |
| `\d` | Any digit | `\d` |
| `\w` | Word character | `\w` |
| `\s` | Whitespace | `\s` |

**Regex** 

Java provides two important classes:

| Class | Purpose |
| --- | --- |
| Pattern | Compiles a regular expression into a pattern. |
| Matcher | Checks whether text matches the pattern. |

Common methods:

| Method | Purpose |
| --- | --- |
| `matches()` | Checks whether the entire input matches. |
| `find()` | Searches for a matching part. |
| `replaceAll()` | Replaces matching text. |
| `split()` | Splits text using a pattern. |

**Practical Example: Hospital Patient Registration Form Validation**

Suppose a hospital registration form asks for a patient's name, 10-digit mobile number and email address. We can use Regex to validate the entered information.

```
import java.util.regex.*;

class Hospital {
    public static void main(String[] args) {

        String name = "Rahul";
        String mobile = "9876543210";
        String email = "rahul@gmail.com";

        System.out.println(name.matches("[A-Za-z ]+"));
        System.out.println(mobile.matches("[6-9][0-9]{9}"));
        System.out.println(email.matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$"));
    }
}
```

## 10.Collections / Data Structure

## **11.Object Oriented Programming**

- OOP stands for Object-Oriented Programming.
- It is a programming approach based on classes and objects.
- It helps organize code into reusable and manageable components.
- It provides features such as inheritance, encapsulation, abstraction and polymorphism.
- Java is primarily an object-oriented programming language, although it also supports primitive data types and static members.

**Advantages of OOPs:**

- Code reusability.
- Data security.
- Easy maintenance.
- Code flexibility.
- Better organization of large applications.

### **11.1. Class & Objects and Constructors**

A class is the blueprint or template used to create objects. It defines the properties(variables) and behaviour (methods) of objects. 

An object is an instance of a class. It has state (variables), behaviour (methods) and identity. Objects are generally created using new Keyword.

Example:

```
class Student {
    String name;
    int age;

    void study() {
        System.out.println("Studying");
    }
}

Student s1 = new Student();

s1.name = "Rahul";
s1.age = 21;

s1.study();
```

**Constructors** 

- A constructor is a special member used to initialize an object.
- Its name must be the same as the class name.
- It does not have a return type, not even `void`.
- It is automatically called when an object is created using `new`.
- Constructors can be overloaded.

**Types of Constructors**

| Type | Explanation | Example |
| --- | --- | --- |
| Default constructor | Automatically provided by Java if no constructor is declared. | `Student() {}` |
| No-argument constructor | Constructor declared without parameters. | `Student() { name="Ram"; }` |
| Parameterized constructor | Accepts parameters to initialize an object. | `Student(String n) { name=n; }` |
| Copy-style constructor | User-defined constructor that copies another object's data. | `Student(Student s) { name=s.name; }` |

**Example:**

```
class Student {
    String name;

    Student(String n) {
        name = n;
    }
}
```

### **11.2. Four Pillars of OOPs**

**A. Encapuslation**

- Wrapping data and methods into a single unit (class).
- Protects data from direct unauthorized access.
- Achieved using private variables and public methods.
- Example: Bank account balance.

**B. Abstraction**

- Hiding internal implementation details and showing only essential features.
- Achieved using abstract classes and interfaces.
- Example: Driving a car without knowing its engine's internal working

**C. Inheritance**

- One class acquires properties and methods of another class.
- Promotes code reusability.
- Achieved using `extends` and `implements`.
- Example: Car inherits common properties from Vehicle.

**D. Polymorphism**

- Means one name or interface can have multiple forms.
- Allows the same method call to behave differently.
- Achieved through overloading and overriding.
- Example: Different animals make different sounds.
- Method overloading occurs when multiple methods in the same class have the same name but different parameters (different number, type, or order of parameters). It is an example of **compile-time polymorphism**.
- Method overriding occurs when a child class provides its own implementation of a method already defined in its parent class, using the same method name and compatible parameters. It is an example of **runtime polymorphism**.

Example of OOPs:

```
// 1. ABSTRACTION
abstract class Person {

    // 2. ENCAPSULATION
    private String name;
    private int age;

    // Constructor
    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Getters and Setters
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age > 0) {
            this.age = age;
        }
    }

    // Abstract method
    abstract void showRole();

    // Normal method
    void displayDetails() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}

// 3. INHERITANCE
// Hierarchical inheritance: Doctor and Patient inherit Person

class Doctor extends Person {

    Doctor(String name, int age) {
        super(name, age);
    }

    // 4. POLYMORPHISM: Method overriding
    @Override
    void showRole() {
        System.out.println("Role: Doctor");
    }

    // Method overloading
    void treatPatient(String patientName) {
        System.out.println("Treating: " + patientName);
    }

    void treatPatient(String patientName, String disease) {
        System.out.println("Treating: " + patientName +
                           " for " + disease);
    }
}

class Patient extends Person {

    Patient(String name, int age) {
        super(name, age);
    }

    @Override
    void showRole() {
        System.out.println("Role: Patient");
    }
}

// Main class
public class Hospital {

    public static void main(String[] args) {

        Doctor d = new Doctor("Rahul", 35);
        Patient p = new Patient("Amit", 25);

        // Encapsulation
        d.setAge(36);
        System.out.println("Updated Age: " + d.getAge());

        // Inheritance
        d.displayDetails();
        p.displayDetails();

        // Polymorphism: Method overriding
        Person person1 = new Doctor("Rahul", 35);
        Person person2 = new Patient("Amit", 25);

        person1.showRole();
        person2.showRole();

        // Polymorphism: Method overloading
        d.treatPatient("Amit");
        d.treatPatient("Amit", "Fever");
    }
}
```

### **11.3. Relationship & Designs**

Relationships describe how different classes and objects are connected to each other.

There are five important relationships to understand.

**1. Association (Uses / Connected to)**

Association represents a relationship between two independent classes where one class uses or interacts with another class.

**Example:** A Doctor treats a Patient. Both can exist independently.

```
class Doctor {
    void treat(Patient p) {
        System.out.println("Doctor treats patient");
    }
}

class Patient {
}
```

**2. Aggregation (Has-A – Weak Relationship)**

Aggregation is a weak Has-A relationship where one class contains a reference to another class, but both can exist independently.

**Example:** A Hospital has Doctors. Even if the hospital closes, doctors can still exist.

```
class Doctor {
}

class Hospital {
    Doctor doctor;

    Hospital(Doctor doctor) {
        this.doctor = doctor;
    }
}
```

**3. Composition (Has-A – Strong Relationship)**

Composition is a strong Has-A relationship where one class owns another class, and the contained object's lifecycle depends on the owner.

**Example:** A House has Rooms. In the model, rooms are created as part of the house.

```
class Room {
}

class House {
    private Room room;

    House() {
        room = new Room();
    }
}
```

**4. Inheritance (Is-A Relationship)**

Inheritance represents an Is-A relationship where a child class acquires the properties and methods of a parent class.

**Example:** A Doctor is a Person.

```
class Person {
    void eat() {
        System.out.println("Eating");
    }
}

class Doctor extends Person {
}
```

**5. Dependency (Uses Relationship)**

Dependency occurs when one class temporarily uses another class to perform a particular task. A change in the used class may affect the dependent class.

**Example:** A HospitalReport class uses a Printer to print a report.

```
class Printer {
    void print() {
        System.out.println("Printing report");
    }
}

class HospitalReport {
    void generate(Printer printer) {
        printer.print();
    }
}
```

Design concepts help developers create code that is easy to understand, modify, test, and reuse.

**1. SOLID Principles**

SOLID is a set of five principles used to design maintainable object-oriented software.

| Principle | Full form | Simple meaning |
| --- | --- | --- |
| S – SRP | Single Responsibility Principle | A class should have only one main responsibility. |
| O – OCP | Open/Closed Principle | Code should be open for extension but closed for modification. |
| L – LSP | Liskov Substitution Principle | A child class should be usable wherever its parent class is expected. |
| I – ISP | Interface Segregation Principle | Use small, specific interfaces instead of one large interface. |
| D – DIP | Dependency Inversion Principle | Depend on abstractions rather than concrete classes. |

**Example:**

Suppose we have a Hospital Management System.

- SRP: Patient class handles patient details, not billing.
- OCP: Add new payment methods without modifying existing payment logic.
- LSP: A Doctor object should work wherever a Person object is expected.
- ISP: Separate interfaces for billing, appointments, and reports.
- DIP: Depend on a Payment interface instead of directly depending on a particular payment class.

**2. DRY Principle**

**Full form:** Don't Repeat Yourself.

**Definition:** Avoid writing the same code repeatedly. Instead, create reusable methods or classes.

Example: Create one `calculateBill()` method and reuse it wherever billing is required.

**3. KISS Principle**

**Full form:** Keep It Simple, Stupid.

**Definition:** Keep code simple and easy to understand. Avoid unnecessary complexity.

Example: Use a simple method instead of writing a complicated logic for a basic calculation.

**4. YAGNI Principle**

**Full form:** You Aren't Gonna Need It.

**Definition:** Don't add features or functionality until they are actually required.

Example: Don't build an online payment feature if the current application only requires cash payments.

**5. Coupling**

**Definition:** Coupling refers to the level of dependency between different classes.

| Type | Meaning |
| --- | --- |
| Tight Coupling | Classes are highly dependent on each other. |
| Loose Coupling | Classes have minimum dependency on each other. |

**Remember:** Loose coupling is preferred because changes in one class have less impact on other classes.

**6. Cohesion**

**Definition:** Cohesion refers to how closely related the responsibilities of a class are.

| Type | Meaning |
| --- | --- |
| High Cohesion | A class focuses on one related responsibility. |
| Low Cohesion | A class handles many unrelated responsibilities. |

**Remember:** High cohesion is preferred because code becomes easier to understand and maintain.

Design patterns are reusable solutions to commonly occurring software design problems.

Some important design patterns in Java:

| Pattern | Purpose | Example |
| --- | --- | --- |
| Singleton | Allows only one instance of a class. | Database configuration |
| Factory | Creates objects without exposing the creation logic. | Creating payment objects |
| Builder | Creates complex objects step by step. | Building a patient profile |
| Adapter | Makes incompatible classes work together. | Integrating an external payment API |
| Decorator | Adds extra functionality to an existing object. | Adding features to notifications |
| Observer | Notifies multiple objects when something changes. | Sending appointment updates |
| Strategy | Allows different algorithms to be selected at runtime. | Different payment methods |
| Facade | Provides a simple interface to a complex system. | Hospital booking service |

Design patterns are reusable solutions to commonly occurring software design problems.

Some important design patterns in Java:

| Pattern | Purpose | Example |
| --- | --- | --- |
| Singleton | Allows only one instance of a class. | Database configuration |
| Factory | Creates objects without exposing the creation logic. | Creating payment objects |
| Builder | Creates complex objects step by step. | Building a patient profile |
| Adapter | Makes incompatible classes work together. | Integrating an external payment API |
| Decorator | Adds extra functionality to an existing object. | Adding features to notifications |
| Observer | Notifies multiple objects when something changes. | Sending appointment updates |
| Strategy | Allows different algorithms to be selected at runtime. | Different payment methods |
| Facade | Provides a simple interface to a complex system. | Hospital booking service |

## **12.Exception Handling**

Exception handling is a mechanism in Java used to handle runtime errors so that the normal flow of a program does not terminate unexpectedly.

**A. Types of Exceptions**

| Type | Meaning | Example |
| --- | --- | --- |
| Checked Exception | Checked at compile time; must be handled or declared. | `IOException`, `SQLException` |
| Unchecked Exception | Occurs at runtime; handling is not compulsory. | `ArithmeticException`, `NullPointerException` |
| Error | Serious problem generally not handled by applications. | `OutOfMemoryError`, `StackOverflowError` |

**B. Keywords Used in Exception Handling**

| Keyword | Meaning |
| --- | --- |
| `try` | Contains code that may cause an exception. |
| `catch` | Handles the exception. |
| `finally` | Executes after try-catch, generally used for cleanup. |
| `throw` | Used to explicitly throw an exception. |
| `throws` | Declares exceptions that a method may pass to its caller. |

**C. One Java Example**

```
public class Main {
    public static void main(String[] args) {

        try {
            int result = 10 / 0;
            System.out.println(result);
        }
        catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }
        finally {
            System.out.println("Program completed");
        }
    }
}
```

## **13.File Handling**

File handling in Java is used to create, read, write, update, and delete files stored on a computer.

Java mainly provides file handling through the `java.io` and `java.nio.file` packages.

**A. Important File Handling Classes**

| Class | Purpose |
| --- | --- |
| `File` | Creates, deletes, and gets file information. |
| `FileWriter` | Writes character data into a file. |
| `FileReader` | Reads character data from a file. |
| `BufferedWriter` | Writes data efficiently using buffering. |
| `BufferedReader` | Reads data efficiently line by line. |
| `FileInputStream` | Reads binary data such as images and PDFs. |
| `FileOutputStream` | Writes binary data. |
| `Scanner` | Reads file content easily. |

**B. Basic File Operations**

| Operation | Method / Class |
| --- | --- |
| Create file | `createNewFile()` |
| Write file | `FileWriter` |
| Read file | `FileReader` |
| Delete file | `delete()` |
| Check existence | `exists()` |
| Get file name | `getName()` |
| Get file size | `length()` |
| Check directory | `isDirectory()` |

**C. One Java Example (Create, Write & Read)**

```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {

        // Create file
        File file = new File("demo.txt");
        file.createNewFile();

        // Write into file
        FileWriter writer = new FileWriter(file);
        writer.write("Hello Java File Handling!");
        writer.close();

        // Read from file
        FileReader reader = new FileReader(file);
        int ch;

        while ((ch = reader.read()) != -1) {
            System.out.print((char) ch);
        }

        reader.close();
    }
}
```

**D. Types of File Handling**

| Type | Meaning | Example |
| --- | --- | --- |
| Byte Stream | Handles binary data (8-bit bytes). | Images, PDFs |
| Character Stream | Handles text data (characters). | `.txt`, `.java` |
| Buffered Stream | Uses memory buffer for efficient reading/writing. | `BufferedReader` |
| Object Stream | Reads/writes Java objects. | `ObjectInputStream` |

**E. Important Concepts**

- **File Path:** Location of a file on the computer.
- **Absolute Path:** Complete file location, e.g. `C:/Users/Student/demo.txt`.
- **Relative Path:** File location relative to the current working directory, e.g. `demo.txt`.
- **Append Mode:** Adds new content without deleting existing content.

```
FileWriter writer = new FileWriter("demo.txt", true);
```

- **Try-with-resources:** Automatically closes files after use.

```
try (FileReader reader = new FileReader("demo.txt")) {
    // Read file
}
```

- **Serialization:** Converts an object into a byte stream for storage or transfer.
- **Deserialization:** Converts the stored byte stream back into an object.

**F. File Handling vs NIO**

| `java.io` | `java.nio.file` |
| --- | --- |
| Traditional file handling | Modern file handling |
| Uses `File`, `FileReader`, etc. | Uses `Path`, `Files` |
| Stream-based operations | Supports convenient file operations and better path handling |

## **14.Memory Management**

Memory management in Java is the process of allocating, using, and releasing memory automatically or manually through JVM mechanisms. Java manages memory mainly through the **JVM (Java Virtual Machine)**.

**JVM Memory Areas**

| Memory Area | Purpose |
| --- | --- |
| Heap | Stores objects and instance variables. |
| Stack | Stores method calls, local variables, and references. |
| Method Area | Stores class metadata, method information, and runtime constants. |
| PC Register | Stores the address of the current instruction for each thread. |
| Native Method Stack | Supports execution of native (non-Java) methods. |

Garbage Collection is an automatic process in Java that removes objects that are no longer reachable, freeing heap memory.

Example:

```
Student s = new Student();

s = null;  // Object may become eligible for GC
```

The object may now be collected because no reachable reference points to it.

**Important points:**

- GC is automatically managed by JVM.
- It helps reduce memory leaks.
- We cannot guarantee exactly when GC will run.
- `System.gc()` only requests garbage collection; it does not guarantee execution.

**Types of Garbage Collection Concepts**

| Concept | Meaning |
| --- | --- |
| Young Generation | Stores newly created objects. |
| Old Generation | Stores objects that survive multiple GC cycles. |
| Minor GC | Collects garbage mainly from the young generation. |
| Major GC | Commonly refers to collection involving the old generation. |
| Full GC | Collects across the heap and may involve other JVM memory areas. |

**Memory Management Techniques**

- **Object Allocation:** JVM allocates memory when objects are created using `new`.
- **Garbage Collection:** Automatically removes unreachable objects.
- **Memory Leak:** Occurs when unused objects remain reachable, so GC cannot remove them.
- **Stack Overflow:** Occurs when the stack runs out of space, often due to deep or infinite recursion.
- **OutOfMemoryError:** Occurs when JVM cannot allocate the required memory.
- **Reference Types:** Strong, Soft, Weak, and Phantom references affect how objects are treated by garbage collection.

**Important Java Keywords / Methods**

| Keyword / Method | Purpose |
| --- | --- |
| `new` | Creates objects. |
| `null` | Removes a reference to an object when assigned. |
| `System.gc()` | Requests garbage collection. |
| `finalize()` | Deprecated; should not be used for cleanup. |
| `try-with-resources` | Automatically closes resources like files and streams. |

## **15.Pointers & Reference**

**1. Pointer**

A pointer is a variable that stores the memory address of another variable or object.

- Used in languages like C and C++.
- Supports direct memory manipulation.
- Java does not allow explicit pointer operations.

**2. Reference**

A reference is a variable that refers to an object stored in heap memory.

Example:

```
Student s = new Student();
```

- `new Student()` creates an object in heap memory.
- `s` is a reference to that object.
- We use `s` to access the object's methods and variables.

| Concept | Meaning |
| --- | --- |
| Null Reference | Reference that points to no object. |
| Object Reference | Reference used to access an object. |
| Reference Assignment | Copying one reference into another. |
| Strong Reference | Normal reference that keeps an object reachable. |
| Weak Reference | Does not prevent an object from being garbage collected. |

```
Student s1 = new Student();

Student s2 = s1;

s2.name = "Rahul";

System.out.println(s1.name);
```

## 16.Modules / Packages

A. Packages

A package is a group of related classes, interfaces, and sub-packages.

**Types of Packages:**

| Type | Meaning | Example |
| --- | --- | --- |
| Built-in | Already provided by Java. | `java.util`, `java.io`, `java.sql` |
| User-defined | Created by programmers. | `com.hospital.patient` |

**Creating a Package**

```
package hospital;

public class Patient {
    public void display() {
        System.out.println("Patient Details");
    }
}
```

**Importing a Package**

```
import hospital.Patient;

public class Main {
    public static void main(String[] args) {
        Patient p = new Patient();
        p.display();
    }
}
```

A module is a collection of related packages that groups code and controls which packages are accessible to other modules.

Modules were introduced in **Java 9** as part of the Java Platform Module System (JPMS).

**Important Module Keywords**

| Keyword | Purpose |
| --- | --- |
| `module` | Declares a module. |
| `requires` | Specifies dependency on another module. |
| `exports` | Makes a package accessible to other modules. |
| `opens` | Allows reflective access to a package. |
| `uses` | Declares a service used by a module. |
| `provides` | Declares a service implementation. |

**Example: Module Declaration**

File: `module-info.java`

```
module hospital {
    exports hospital.patient;
}
```

This declares a module named `hospital` and makes its `hospital.patient` package accessible to other modules.

**Important Concepts**

- **Subpackage:** A package inside another package naming hierarchy, e.g. `hospital.patient`.
- **Classpath:** Tells Java where to find classes and JAR files.
- **Module Path:** Tells Java where to find modules.
- **JAR:** Java Archive file used to package classes, resources, and sometimes module information.
- **Access Modifiers:** `public`, `protected`, default, and `private` control visibility.

## **17.Generics / Templates**

Generics allow classes, interfaces, and methods to work with different data types while maintaining type safety.

In simple words, generics let us write reusable code without specifying a fixed data type.

**Note:** Java uses the term *Generics*, whereas C++ uses *Templates*.

**A. Why Generics?**

Without Generics:

```
ArrayList list = new ArrayList();
list.add("Hello");
list.add(10);
```

With Generics:

```
ArrayList<String> list = new ArrayList<>();
list.add("Hello");
```

- Provides type safety.
- Reduces type casting.
- Allows code reusability.
- Detects type errors at compile time.

**B. Types of Generics**

| Type | Meaning |
| --- | --- |
| Generic Class | Class that works with different data types. |
| Generic Method | Method that accepts different data types. |
| Generic Interface | Interface that works with different data types. |

**C. Important Generic Syntax**

| Syntax | Meaning |
| --- | --- |
| `<T>` | Type parameter |
| `<E>` | Element type |
| `<K>` | Key type |
| `<V>` | Value type |
| `<N>` | Number type |
| `<?>` | Unknown type (Wildcard) |

These are naming conventions; you can use other valid names.

**D. Bounded Types**

Bounded types restrict which data types can be passed to a generic class or method.

| Type | Meaning |
| --- | --- |
| Upper Bounded | Accepts a specified type or its subclasses using `extends`. |
| Lower Bounded | Accepts a specified type or its superclasses using `super`. |
| Unbounded | Accepts any reference type using `?`. |

Example syntax:

```
<T extends Number>
```

This accepts types such as `Integer`, `Double`, and `Float`.

**E. Wildcards**

Wildcards (`?`) represent an unknown type in generics.

| Wildcard | Meaning |
| --- | --- |
| `<?>` | Any type |
| `<? extends Number>` | Number or its subclasses |
| `<? super Integer>` | Integer or its parent classes |

**F. Important Concepts**

- **Type Safety:** Prevents inserting an incorrect data type.
- **Type Erasure:** Generic type information is mostly removed during compilation.
- **Primitive Types:** Generics cannot directly use primitives; use wrapper classes like `Integer`, `Double`, and `Character`.
- **Collections:** Generics are commonly used with `ArrayList<T>`, `HashMap<K,V>`, and `HashSet<T>`.

**G. Generics vs C++ Templates**

| Generics (Java) | Templates (C++) |
| --- | --- |
| Used in Java. | Used in C++. |
| Type safety is checked at compile time. | Supports compile-time type checking. |
| Uses type erasure. | Generally uses template instantiation. |
| Cannot directly use primitive types. | Supports primitive types. |
| Example: `ArrayList<Integer>` | Example: `vector<int>` |

## **18.Concurrency**

Concurrency is the ability of a program to execute multiple tasks in overlapping time periods, improving responsiveness and resource utilization.

Java supports concurrency mainly through **Threads and the** `java.util.concurrent` **package**.

**A. Process vs Thread**

| Process | Thread |
| --- | --- |
| Independent program in execution. | Smallest unit of execution within a process. |
| Has its own memory space. | Shares process memory with other threads. |
| More resource-intensive. | Generally lightweight. |

**B. Thread**

A thread is an independent path of execution within a program.

**Two ways to create a thread:**

| Method | Description |
| --- | --- |
| Extending `Thread` | Create a class that extends the Thread class. |
| Implementing `Runnable` | Implement Runnable and pass its object to a Thread. |

**C. Thread Lifecycle**

| State | Meaning |
| --- | --- |
| NEW | Thread is created but not started. |
| RUNNABLE | Thread is ready or running. |
| BLOCKED | Waiting to acquire a lock. |
| WAITING | Waiting indefinitely for another thread. |
| TIMED_WAITING | Waiting for a specified time. |
| TERMINATED | Thread execution is completed. |

**D. Important Thread Methods**

| Method | Purpose |
| --- | --- |
| `start()` | Starts a new thread. |
| `run()` | Contains the thread's task. |
| `sleep()` | Pauses execution for a specified time. |
| `join()` | Waits for another thread to finish. |
| `yield()` | Hints that the current thread is willing to let others execute. |
| `interrupt()` | Requests interruption of a thread. |
| `isAlive()` | Checks whether a thread is still running. |

**E. Synchronization**

**Definition:** Synchronization controls access to shared resources so that multiple threads do not interfere with each other.

- Prevents race conditions.
- Allows controlled access to shared data.
- Uses the `synchronized` keyword.

**Types:**

| Type | Meaning |
| --- | --- |
| Synchronized Method | Locks the object while executing the method. |
| Synchronized Block | Locks only a specific section of code. |
| Static Synchronization | Locks the class object. |

**F. Important Concurrency Problems**

| Problem | Meaning |
| --- | --- |
| Race Condition | Result depends on the unpredictable timing of threads accessing shared data. |
| Deadlock | Threads wait indefinitely for locks held by each other. |
| Starvation | A thread does not get enough resources or execution time. |
| Thread Interference | Multiple threads incorrectly affect shared data. |

**G. Important Java Concurrency Concepts**

| Concept | Meaning |
| --- | --- |
| `volatile` | Ensures visibility of variable updates across threads. |
| `Lock` | Provides explicit locking and unlocking. |
| `ExecutorService` | Manages and executes threads using a thread pool. |
| `Callable` | Represents a task that returns a result. |
| `Future` | Represents the result of an asynchronous task. |
| `AtomicInteger` | Supports atomic integer operations without ordinary locking. |
| `CountDownLatch` | Makes threads wait until a countdown reaches zero. |
| `ConcurrentHashMap` | Thread-safe map for concurrent access. |

**H. Concurrency vs Parallelism**

| Concurrency | Parallelism |
| --- | --- |
| Multiple tasks make progress in overlapping periods. | Multiple tasks execute simultaneously. |
| Can happen on a single CPU core through task switching. | Requires multiple execution resources, such as CPU cores. |
| Focuses on managing multiple tasks. | Focuses on executing multiple tasks at once. |

## **19.Algorithm**

An **algorithm** is a step-by-step procedure used to solve a problem efficiently.

Below are the important algorithm types and techniques to learn for DSA and coding interviews.

**A. Searching Algorithms**

| Algorithm | Purpose | Time Complexity |
| --- | --- | --- |
| Linear Search | Checks elements one by one. | O(n) |
| Binary Search | Searches in sorted data by dividing the search space in half. | O(log n) |
| Binary Search on Answer | Uses binary search to find the minimum or maximum valid answer. | Depends on search range |

**B. Sorting Algorithms**

| Algorithm | Purpose | Average Time |
| --- | --- | --- |
| Bubble Sort | Repeatedly swaps adjacent elements. | O(n²) |
| Selection Sort | Selects the smallest element and places it correctly. | O(n²) |
| Insertion Sort | Inserts each element into its correct position. | O(n²) |
| Merge Sort | Divides the array and merges sorted parts. | O(n log n) |
| Quick Sort | Partitions elements around a pivot. | O(n log n) |
| Heap Sort | Uses a heap to sort elements. | O(n log n) |
| Counting Sort | Sorts using element frequencies. | O(n + k) |

**C. Basic Problem-Solving Techniques**

| Technique | Meaning |
| --- | --- |
| Brute Force | Tries all possible solutions. |
| Recursion | Function calls itself to solve smaller problems. |
| Backtracking | Explores possibilities and reverses choices when they fail. |
| Divide and Conquer | Divides a problem into smaller subproblems, solves them, and combines results. |
| Greedy | Makes the best local choice at each step. |

**D. Important LeetCode Patterns**

| Pattern | Purpose / Use |
| --- | --- |
| Two Pointers | Uses two indexes to solve array/string problems. |
| Sliding Window | Processes continuous subarrays or substrings efficiently. |
| Prefix Sum | Stores cumulative sums for quick range calculations. |
| Hashing | Uses HashMap/HashSet for fast lookup and frequency counting. |
| Fast & Slow Pointers | Detects cycles and finds middle elements in linked lists. |
| Monotonic Stack | Solves next greater/smaller element problems. |
| Binary Search | Efficient searching in sorted or searchable spaces. |
| Kadane's Algorithm | Finds maximum sum of a contiguous subarray. |
| Top K Elements | Uses heaps to find the largest or smallest K elements. |
| Sweep Line | Processes events in sorted order, often for interval problems. |

**E. Graph Algorithms**

| Algorithm | Purpose |
| --- | --- |
| BFS | Explores a graph level by level. |
| DFS | Explores a path deeply before backtracking. |
| Dijkstra's Algorithm | Finds shortest paths with non-negative edge weights. |
| Bellman-Ford | Finds shortest paths and supports negative edge weights. |
| Floyd-Warshall | Finds shortest paths between all pairs of vertices. |
| Topological Sorting | Orders vertices in a directed acyclic graph (DAG). |
| Union-Find (DSU) | Tracks connected components efficiently. |
| Kruskal's Algorithm | Finds a minimum spanning tree using sorted edges. |
| Prim's Algorithm | Builds a minimum spanning tree by expanding from a vertex. |

**F. Dynamic Programming (DP)**

Dynamic Programming solves complex problems by breaking them into overlapping subproblems and storing their results to avoid repeated calculations.

| Concept / Pattern | Purpose |
| --- | --- |
| Memoization | Top-down DP using recursion and caching. |
| Tabulation | Bottom-up DP using iterative tables. |
| 1D DP | Problems based on one changing state. |
| 2D DP | Problems involving two changing states. |
| Knapsack | Selects items under a given capacity constraint. |
| LCS | Finds the longest common subsequence. |
| LIS | Finds the longest increasing subsequence. |
| Grid DP | Solves path and movement problems. |
| Interval DP | Solves problems involving ranges or intervals. |

**G. String Algorithms**

| Algorithm | Purpose |
| --- | --- |
| KMP | Efficient pattern matching in strings. |
| Rabin-Karp | String matching using hashing. |
| Z Algorithm | Finds pattern matches using the Z-array. |
| Trie | Efficient prefix-based searching. |
| Manacher's Algorithm | Finds the longest palindromic substring in linear time. |

**H. Tree Algorithms**

| Algorithm | Purpose |
| --- | --- |
| Inorder Traversal | Left → Root → Right |
| Preorder Traversal | Root → Left → Right |
| Postorder Traversal | Left → Right → Root |
| Level Order Traversal | Visits nodes level by level using BFS. |
| BST Search | Searches in a Binary Search Tree. |
| Lowest Common Ancestor | Finds the lowest common ancestor of two nodes. |
| Tree Diameter | Finds the longest path between two nodes. |

**I. Important Data Structure-Based Techniques**

| Technique | Common Data Structure |
| --- | --- |
| LRU Cache | HashMap + Doubly Linked List |
| Priority Processing | PriorityQueue / Heap |
| Range Queries | Segment Tree / Fenwick Tree |
| Prefix Search | Trie |
| Connectivity | Disjoint Set Union |
| Next Greater Element | Monotonic Stack |

## **20.Standard Libraries**

Standard libraries are pre-written classes, interfaces, and methods provided by Java to perform common operations without writing everything from scratch.

Java provides standard libraries through packages such as `java.lang`, `java.util`, `java.io`, etc.

**A. Important Java Standard Libraries**

| Package | Purpose | Common Classes |
| --- | --- | --- |
| `java.lang` | Basic language functionality. | `String`, `Math`, `Object`, `System`, `Integer` |
| `java.util` | Collections and utilities. | `ArrayList`, `HashMap`, `HashSet`, `Scanner`, `Arrays` |
| `java.io` | File handling and input/output. | `File`, `FileReader`, `FileWriter`, `BufferedReader` |
| `java.nio` | Modern file and data operations. | `Path`, `Files`, `ByteBuffer` |
| `java.time` | Date and time operations. | `LocalDate`, `LocalTime`, `LocalDateTime` |
| `java.net` | Networking operations. | `URL`, `Socket`, `ServerSocket` |
| `java.sql` | Database connectivity. | `Connection`, `Statement`, `ResultSet` |
| `java.math` | Large and precise calculations. | `BigInteger`, `BigDecimal` |
| `java.util.concurrent` | Multithreading and concurrency. | `ExecutorService`, `Future`, `ConcurrentHashMap` |
| `java.util.regex` | Regular expression operations. | `Pattern`, `Matcher` |

**B. Important Classes for LeetCode**

These are particularly useful for coding problems.

| Class | Purpose | Common Methods |
| --- | --- | --- |
| `Arrays` | Array operations. | `sort()`, `binarySearch()`, `equals()`, `fill()` |
| `Collections` | Collection operations. | `sort()`, `reverse()`, `max()`, `min()` |
| `ArrayList` | Dynamic array. | `add()`, `get()`, `remove()`, `size()` |
| `HashMap` | Key-value storage. | `put()`, `get()`, `containsKey()`, `getOrDefault()` |
| `HashSet` | Stores unique elements. | `add()`, `contains()`, `remove()` |
| `PriorityQueue` | Heap-based priority processing. | `offer()`, `poll()`, `peek()` |
| `StringBuilder` | Efficient string modification. | `append()`, `reverse()`, `delete()` |
| `Math` | Mathematical operations. | `max()`, `min()`, `abs()`, `sqrt()` |
| `Character` | Character checking and conversion. | `isDigit()`, `isLetter()`, `toLowerCase()` |

**C. Important Utility Methods**

| Method | Purpose |
| --- | --- |
| `Arrays.sort(arr)` | Sorts an array. |
| `Arrays.toString(arr)` | Converts an array into a printable string. |
| `Collections.reverse(list)` | Reverses a list. |
| `Math.max(a, b)` | Returns the maximum value. |
| `Math.min(a, b)` | Returns the minimum value. |
| `Math.abs(n)` | Returns absolute value. |
| `String.valueOf(n)` | Converts a value into a String. |
| `Integer.parseInt(str)` | Converts a String into an integer. |
| `Integer.toString(n)` | Converts an integer into a String. |

## **21.Database Programming**

Database programming is the process of connecting Java applications with databases to store, retrieve, update, and delete data.

Java commonly uses **JDBC (Java Database Connectivity)** to interact with databases.

**Important Concepts**

| Concept | Meaning |
| --- | --- |
| JDBC | API used to connect Java applications with databases. |
| Driver | Connects Java with a specific database. |
| Connection | Establishes a database connection. |
| Statement | Executes SQL queries. |
| PreparedStatement | Executes parameterized SQL queries safely. |
| ResultSet | Stores data returned by SELECT queries. |
| Transactions | Groups multiple database operations into one logical unit. |
| Connection Pooling | Reuses database connections to improve performance. |

**JDBC Steps**

1. Import JDBC packages.
2. Establish database connection.
3. Create a Statement or PreparedStatement.
4. Execute SQL query.
5. Process the ResultSet.
6. Close database resources.

**Important JDBC Methods**

| Method | Purpose |
| --- | --- |
| `getConnection()` | Establishes connection. |
| `prepareStatement()` | Creates a PreparedStatement. |
| `executeQuery()` | Executes SELECT queries. |
| `executeUpdate()` | Executes INSERT, UPDATE, DELETE queries. |
| `commit()` | Saves transaction changes. |
| `rollback()` | Reverses uncommitted changes. |
| `close()` | Closes resources. |

**JDBC vs ORM**

| JDBC | ORM |
| --- | --- |
| Works directly with SQL queries. | Maps Java objects to database tables. |
| More control over SQL. | Reduces manual SQL and mapping code. |
| Requires more boilerplate. | Simplifies database operations. |
| Example: JDBC API | Example: Hibernate, JPA |

**Important:** Spring Data JPA and Hibernate are commonly used in Java backend development.

## **22.Security**

Java security involves protecting applications, data, and resources from unauthorized access, attacks, and misuse.

**Important Security Concepts**

| Concept | Meaning |
| --- | --- |
| Authentication | Verifies who the user is. |
| Authorization | Determines what the user can access. |
| Encryption | Converts readable data into an unreadable format. |
| Hashing | Converts data into a fixed-length hash value. |
| Digital Signature | Verifies data authenticity and integrity. |
| Access Control | Restricts access based on permissions. |
| Secure Communication | Protects data during transmission using HTTPS/TLS. |

**Important Java Security Tools**

| Tool / Concept | Purpose |
| --- | --- |
| Java Cryptography Architecture (JCA) | Framework for cryptographic operations. |
| Java Cryptography Extension (JCE) | Provides encryption and related cryptographic capabilities. |
| `MessageDigest` | Generates hashes such as SHA-256. |
| `SecureRandom` | Generates cryptographically secure random values. |
| `KeyStore` | Stores cryptographic keys and certificates. |
| Spring Security | Handles authentication and authorization in Spring applications. |
| JWT | Token format commonly used for stateless authentication. |

**Common Security Attacks**

| Attack | Meaning | Prevention |
| --- | --- | --- |
| SQL Injection | Malicious SQL inserted into queries. | PreparedStatement, parameterized queries |
| XSS | Injecting malicious scripts into web pages. | Input handling and output encoding |
| CSRF | Tricking a user into making an unwanted request. | CSRF tokens and appropriate cookie settings |
| Brute Force | Repeatedly guessing passwords. | Rate limiting and account protection |
| Data Leakage | Unauthorized exposure of sensitive information. | Encryption and access control |

## **23.Performance Optimization**

Performance optimization is the process of improving an application's execution speed, memory usage, and resource efficiency.

**Important Optimization Techniques**

| Technique | Meaning |
| --- | --- |
| Efficient Data Structures | Choose suitable structures such as HashMap for fast lookups. |
| Algorithm Optimization | Use efficient algorithms with lower time complexity. |
| Caching | Store frequently accessed data for faster retrieval. |
| Lazy Loading | Load data only when required. |
| Multithreading | Execute multiple tasks concurrently. |
| Connection Pooling | Reuse database connections. |
| Query Optimization | Improve SQL queries and database indexes. |
| Memory Management | Avoid unnecessary object creation and memory leaks. |
| StringBuilder | Efficiently modify strings in repeated operations. |
| Profiling | Identify performance bottlenecks. |

**Time Complexity and Performance**

| Complexity | Performance |
| --- | --- |
| O(1) | Constant |
| O(log n) | Very efficient |
| O(n) | Linear |
| O(n log n) | Efficient for many sorting problems |
| O(n²) | Slower for large inputs |
| O(2ⁿ) | Very expensive for large inputs |

**Important Java Tools**

| Tool | Purpose |
| --- | --- |
| JVM Profiler | Identifies CPU and memory bottlenecks. |
| JVisualVM | Monitors JVM performance and memory. |
| JFR (Java Flight Recorder) | Records JVM performance information. |
| JMH | Measures Java code performance through benchmarks. |
| Garbage Collector Logs | Helps analyze garbage collection behaviour. |

**Common Performance Problems**

- **Memory Leak:** Unused objects remain reachable.
- **High CPU Usage:** Too much processing or inefficient algorithms.
- **Slow Database Queries:** Poor SQL queries or missing indexes.
- **Thread Contention:** Multiple threads compete for shared resources.
- **Excessive Object Creation:** Unnecessary objects increase memory and GC overhead.
