Spring is an open-source Java framework used to develop enterprise-level applications. It simplifies Java application development by providing features such as:

- Dependency Injection (DI)
- Inversion of Control (IoC)
- Database integration
- Transaction management
- REST API development
- Security
- Application configuration

Without Spring, developers need to manually manage many application objects, their dependencies, configurations and interactions. 

Spring provides a structured way to manage these responsibilities. Example : Without Spring vs With Spring

 Imagine you are developing an e-commerce application. You need:

- User Service
- Order Service
- Payment Service
- Product Service
- Database connection

Without Spring, you manually create and connect theses objects. With Spring, the framework can create, configure and connect the required objects for you. This makes applications easier to maintain, test and scale.

A framework is a pre-built structure that provides reusable tools, libraries and rules to develop applications. Instead of writing everything from scratch, developers use the framework’s existing functionality.

#### **Library vs Framework**

A library is a collection of pre-written code that developers use whenever needed. The developer controls the application flow and calls the library functions. Example: Gson.

A Framework provides a structure for building applications. It controls the application flow and calls our code when needed. Example: Spring. 

The main difference is **Inversion of Code (IoC)**: With a library, we call the code; with a framework, the framework calls our code.

An e-commerce application as an example.

- **Framework (Spring Boot):** Helps us build the complete e-commerce application, such as user registration, product management, order management, and payment processing. It provides the overall structure of the application.
- **Library:** Provides specific functionality whenever needed. For example, when a customer makes a purchase, we can use a payment gateway library (such as Razorpay SDK) to connect to the payment service and process the payment.

#### **Spring Framework vs Spring Ecosystem**

Spring Framework is the core foundation that provides IoC, DI, beans, application context, transaction management and other fundamental capabilities. 

Spring Ecosystem is the larger collection of projects built around Spring to solve different application-development problems.

**Important components of the Spring ecosystem**

| Technology | What it does |
| --- | --- |
| Spring Framework | Core IoC and DI functionality |
| Spring Boot | Simplifies Spring application setup |
| Spring MVC | Develops web applications and REST APIs |
| Spring Data | Simplifies database operations |
| Spring Security | Authentication and authorization |
| Spring Cloud | Supports distributed systems and microservices |
| Spring Batch | Handles batch processing |
| Spring AOP | Handles cross-cutting concerns |

**Important:** Spring Boot is not a replacement for Spring Framework. It builds on Spring Framework and makes application development easier through auto-configuration and sensible defaults.

**Why do companies use Spring?**

Spring is widely used in enterprise backend development because it offers:

1. **Loose coupling:** Components are less dependent on concrete implementations.
2. **Dependency Injection:** Dependencies can be provided automatically.
3. **Modularity:** Applications can be divided into manageable modules.
4. **Testability:** Components can be tested independently.
5. **Database integration:** Supports JDBC, JPA and other data technologies.
6. **Security:** Provides authentication and authorization features.
7. **Scalability:** Supports applications ranging from small services to large enterprise systems.

#### **Spring Architecture**

At a high level, Spring applications contain different components that communicate with each other.

Spring Architecture is a layered architecture that helps developers build java applications by dividing responsibilities into different modules. Spring has several modules, and each module performs a specific task.

image.png

**1. Core Container**

- It is the heart of the Spring Framework.
- It manages Java objects (Beans).
- It provides **IoC (Inversion of Control)** and **Dependency Injection (DI)**.
- It creates and manages objects instead of us creating them manually.

**2. AOP (Aspect-Oriented Programming)**

- Helps handle common tasks separately from business logic.
- Examples: Logging, security and transaction management.

**3. Data Access Layer**

- Helps applications communicate with databases.
- Provides JDBC, ORM and transaction management support.
- Examples: Hibernate and JDBC integration.

**4. Web Layer**

- Used to develop web applications and REST APIs.
- Handles HTTP requests and responses.
- Spring MVC is part of this layer.

**5. Test Module**

- Helps developers test Spring applications.
- Supports unit testing and integration testing.

#### **Spring Framework vs Spring Boot**

| Spring Framework | Spring Boot |
| --- | --- |
| Core framework | Built on Spring Framework |
| Provides IoC and DI | Uses IoC and DI |
| More manual configuration | Auto-configuration |
| Requires configuration of infrastructure | Provides embedded servers and sensible defaults |
| Foundation of the ecosystem | Simplifies application development |

### **Maven**

Apache Maven is a build automation and dependency management tool used mainly for Java projects. 

Suppose your Spring application needs:

- Spring Boot
- Spring Web
- Spring Data JPA
- MySQL driver

You could download all these libraries manually, but that would be difficult to manage. Maven automate this process.

Maven do:

1. Downloads required dependencies.
2. Manages library versions.
3. Compiles Java code.
4. Runs tests.
5. Packages applications into JAR files.
6. Maintains a standard project structure.

#### **Important Maven terminology**

| Term | Meaning |
| --- | --- |
| Dependency | External library required by your application |
| pom.xml | Project Object Model configuration file |
| Group ID | Identifies the organization or project group |
| Artifact ID | Identifies the project |
| Version | Project/dependency version |
| Repository | Location where Maven libraries are stored |
| Lifecycle | Sequence of build phases |

Now, pom.xml is the most important Maven configuration file.

Example:

```
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>order-service</artifactId>
    <version>1.0.0</version>

    <dependencies>
        <!-- External libraries go here -->
    </dependencies>
</project>
```

Think of `pom.xml` as the instruction file that tells Maven how to build your Java application.

#### **Important Maven commands**

| Command | Purpose |
| --- | --- |
| `mvn clean` | Removes previous build files |
| `mvn compile` | Compiles source code |
| `mvn test` | Runs tests |
| `mvn package` | Creates JAR/WAR package |
| `mvn install` | Installs package in local repository |
| `mvn clean install` | Cleans, builds, tests and installs |

**Industry tip:** Spring Initializr-generated projects normally include Maven Wrapper (`mvnw` and `mvnw.cmd`). This lets you run Maven without separately installing it, provided Java is installed.

### **Creating a Spring Project in VS Code**

We'll use **Spring Boot with Maven** for our first application.

Why?

Because Spring's own documentation recommends starting with a Spring Boot-based application when learning Spring.

**Step 1 – Check Java installation**

Open your VS Code terminal or PowerShell.

```
java -version
```

You need Java 17 or higher for current Spring Boot versions. For our learning, Java 21 is a good choice.

Also check:

```
javac -version
```

If these commands don't work, we need to install/configure a JDK first.

**Step 2 – Install VS Code extensions**

Open VS Code → Extensions (`Ctrl + Shift + X`).

Install: 

- **Extension Pack for Java**
- **Spring Boot Extension Pack**

The Java pack provides Java language support, debugging and Maven integration. The Spring pack provides Spring-specific development support.

**Step 3 – Generate a Spring Boot project**

Open:

Spring Initializr – Official Project Generator

Choose these settings:

| Setting | Value |
| --- | --- |
| Project | Maven |
| Language | Java |
| Spring Boot | Latest stable version |
| Group | `com.example` |
| Artifact | `order-service` |
| Name | `order-service` |
| Packaging | Jar |
| Java | 21 |

For dependencies, select:

- Spring Web

We will add other dependencies when needed.

Click **Generate**, extract the ZIP file, and open the extracted folder in VS Code.

**Step 4 – Understand the project structure**

Your generated project should look approximately like this:

```
order-service/
│
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/orderservice/
│   │   │       └── OrderServiceApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
└── pom.xml
```

What each folder means:

| Folder/File | Purpose |
| --- | --- |
| `src/main/java` | Your Java application code |
| `src/main/resources` | Configuration and resource files |
| `src/test/java` | Test code |
| `pom.xml` | Maven dependencies and configuration |
| `application.properties` | Application settings |
| `mvnw.cmd` | Maven Wrapper for Windows |
| `OrderServiceApplication.java` | Main application entry point |

**Step 5 – Run the application**

Open the terminal in the project root.

For Windows PowerShell:

```
.\mvnw.cmd spring-boot:run
```

Or open `OrderServiceApplication.java` and click Run above the `main()` method.

Your application should start successfully.

**Important:** We are not building a complete REST API yet. Today, our main goal is understanding how Spring manages objects.
