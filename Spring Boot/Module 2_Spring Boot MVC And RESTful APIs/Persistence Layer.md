# JAVA Persistence API (JPA)
- It is a JAVA specification that standardizes the way JAVA applications interact with relational databases ([[DBMS - Database Management Systems#1. Relational Database]]).
- It acts as a bridge between the object-oriented JAVA code and the relational database tables.
- It enables developers to persist (store), retrieve, update, and delete java objects in the database without writing extensive SQL queries.
- It uses drivers to connect with different databases. 
- For example, it uses `Connector/J` driver for `MySQL` and `PostgreSql` driver for `PostgreSQL`.
## Key Features And Concepts
**Object Relational Mapping (ORM)**
- JPA allows mapping JAVA classes (entities) to database tables using annotations or XML.
- It makes it easier to work with data as objects in java and store them as rows in a database.

**Specification, Not Implementation**
- JPA itself is a set of interfaces and annotations.
- To actually use JPA, you need an implementation such as Hibernate, `EclipseLink`, or `OpenJPA`.
- Hibernate is the most used JPA implementation because it does the ORM mapping automatically.

**`EntityManager`:**
- It is the core API provided by JPA to manage the lifecycle of entities (JAVA objects mapped to database tables).
- It handles operations like persisting, retrieving, updating, and deleting objects.

**JPQL (Java Persistence Query Language)**
- JPA provides its own query language, similar to SQL.
- However, JPQL operates on JAVA objects and their relationships, not directly on database tables.

**CRUD Operations**
- JPA simplifies Create, Read, Update, and Delete operations by allowing developers to work with Java objects instead of writing raw SQL queries.
## How JPA Works
1. **Define Entities:** Annotate Java classes with `@Entity` and other JPA annotations to specify how they map to database tables and columns.
2. **Configure Persistence:** Use a configuration file (like `persistence.xml`) or Spring Boot properties to define database connection details and the JPA implementation.
3. **Use `EntityManager`:** Obtain an `EntityManager` to perform database operations on entities.
4. **Query with JPQL:** Use JPQL or criteria queries to retrieve and manipulate data in an object-oriented way.

![[JPA.png | center]]
> Hibernate is the JPA provider (implementation of JPA).
# Spring Data JPA
- Spring Data JPA is a framework that simplifies data access in Spring applications by providing an abstraction layer over the Java Persistence API.
## Key aspects of Spring Data JPA
**Repository Abstraction:**
- It introduces the concept of repositories, which are interfaces that extend the Spring Data's `Repository` interface, or its sub-interfaces like `CrudRepository` or `JpaRepository`.
- These interfaces define the methods for data access, and Spring Data JPA automatically generates the implementation at runtime.
****
**Reduces Boilerplate:**
- By extending these interfaces, developers gain access to a wide range of methods for common database operations (CRUD) without writing any implementation code.
****
**Derived Query Methods:**
- Spring Data JPA allows defining custom query methods by simply declaring method signatures in the repository interfaces.
- **For example,** `findByLastName(String lastName)` would automatically generate a method to a query to find entities by their last name.
****
**Integration With JPA Providers:**
- It works on top of a JPA provider (like `Hibernate`, `EclipseLink`, etc.), abstracting away the specifics of the underlying implementation.
****
**Features:**
- It offers features such as pagination, sorting, auditing, and support for custom queries using the `@Query` annotation.
## `@Query`
- It is used to define a custom JPQL (Java Persistence Query Language) or native SQL queries directly on a repository method, rather than relying on method name parsing (like `findByUsername`).

**For example;** (JPQL query)
```java
@Query("SELECT u FROM User WHERE u.username = :username")
User findByUsername(@Param("username") String username);
```

> In the above method, the `@Param` annotation is used to bind the method parameter to the named parameter in the `@Query` annotation.
> It ensures that the values passed to the repository methods are correctly injected into the query string.

**Key Features:**
- The query inside the `@Query` annotation is JPQL by default. This means it operates on entities, not tables.
- You can also use native SQL by setting `nativeQuery = true`.
- **Parameter binding:** 
	- *Named parameter* - `:paramName`
	- *Positional parameters - * `?1`, `?2`, etc.

**For example;** (Native SQL query)
```java
@Query(value = "SELECT * FROM users WHERE email = :email", nativeQuery = true)
User findByEmailNative(@Param("email") String email);
```

**Taking multiple parameters:**
```java
@Query("SELECT u FROM User u WHERE u.firstName = :firstName AND u.lastName = :lastName")
List<User> findByFullName(@Param("firstName") String firstName, @Param("lastName") String lastName);
```
# Hibernate
- Hibernate is an open-source object relational mapping(ORM) tool and an implementation of JPA.
- It provides a framework to map object-oriented domain models to relational databases for web-applications.
- It maps the Java objects (POJOs) to database tables and also provides data queries and eliminates the need for complex SQL queries.
- It provides features like automatic transaction management and caching, simplifying and optimizing database operations.
## ORM Tool
- Stands for Object Relational Mapping.
- It simplifies the data creation, data manipulation and data access.
- It is a tool which maps the object to the data stored in the database.
- It internally uses the JDBC API to interact with the database.

![[ORM.png | center]]
**Key Features Of ORM:**
- *Automatic mapping:* Java classes and their fields are mapped to database tables and columns, either through XML configuration or annotations in the code.
- *Database independence:* ORM frameworks, like Hibernate, allow you to switch between databases with minimal code changes, as SQL generation is handled internally.
- *Focus on objects:* Developers have to work on Java objects instead of SQL queries, making the code more readable and maintainable.
- *Additional features:* ORM frameworks often provide caching, lazy loading, transaction management and query optimization.

>**Lazy loading** is a technique used to improve web performance by delaying the loading of non-essential elements (like images, videos, or `JavaScript`) until they are needed by the user.
## JDBC
- Stands for Java Database Connectivity.
- It provides a set of Java APIs to access the relational databases from Java programs.
- These APIs enable the Java program to execute SQL statements and interact with SQL database.
- It provides a flexible architecture to write a database-independent web application that can execute on different platforms and interact with different [[DBMS - Database Management Systems]] without any change.
### Key Features
- **Direct SQL execution:** Developers write SQL queries directly in Java code to perform database operations.
- **Database driver:** JDBC requires a specific driver for each database (for e.g., `MySQL`, `Oracle`, `PostgreSQL`).
- **Manual Mapping:** Developers manually map database results (`ResultSet`) to Java objects and vice versa, which can be error-prone and tedious for large applications.
- **Explicit Resource Management:** Handling connections, statements, and result sets must be done explicitly, increasing boilerplate code.
## ODBC
- Stands for Open Database Connectivity.
- - Standard API developed by Microsoft for accessing database management systems.
- It is language-independent and primarily used in non-java environments, though it can be accessed from Java via JDBC-ODBC bridge.
### Key Features
- **Language agnostic:** It works with various programming languages (language-independent).
- **Driver-based:** Like JDBC, ODBC requires specific drivers for each database.
- **JDBC-ODBC bridge:** Java used to provide a JDB-ODBC bridge driver to allow JDBC code to access ODBC data sources, but it is now largely deprecated (since JAVA 8) in favor of pure JDBC drivers.
## Differences Between JDBC And ODBC
| Feature             | JDBC                           | ODBC                                  |
| ------------------- | ------------------------------ | ------------------------------------- |
| Language            | Java-specific                  | Language-independent (C, C++, etc.)   |
| Platform            | Platform-independent (Java)    | Primarily Windows, but cross-platform |
| Usage               | Java applications              | Various programming environments      |
| Bridge Availability | JDBC-ODBC bridge (deprecated)  | Native ODBC                           |
| Driver Type         | Database-specific JDBC drivers | Database-specific ODBC drivers        |
# Adding JPA Dependency To Project
To add the Spring Boot Data JPA dependency, include the following code in the configuration file (`pom.xml`) inside dependencies.
```text
<dependency>  
    <groupId>org.springframework.boot</groupId>  
    <artifactId>spring-boot-starter-data-jpa</artifactId>  
</dependency>
```
# Entities
- An entity is a java class that represents a table in a relational database.
- These classes are plain Java objects (POJOs) annotated with `@Entity`.
- Each entity instance corresponds to a particular row in a database table.
- Fields in the entity class map to the columns in the table.
- These entities are used by the persistence layer to perform CRUD operations automatically, without writing SQL queries.
- Each entity needs to have a primary key.
- To define a primary key, we can use `@Id` annotation. 
## `@Entity`
- It is used to marks a java class as a JPA entity.
- It represents the table in a relational database.
- It is a fundamental part of the ORM (Object Relational Model) paradigm, where java objects are mapped to database tables.
- By default, the class name is used as the table name, which can be customized using `@Table` annotation.

**Key points of `@Entity`:**
- Class-level annotation
- Must define a primary key using `@Id` annotation.
- Automatic table mapping
### `@Id`
- It is used to mark a field in the entity as the primary key.
- Every JPA entity must have a primary key (required by the JPA specification).
- The field or property marked with `@Id` must have a **unique** and **non-null** value.
- It can be used in combination with `@GeneratedValue` for auto-generated primary keys.
### `@GeneratedValue`
**Auto-incrementing values:**
In order to auto-increment the value every time a new row is inserted in the table, we can define the property that needs to be auto-incremented with the `@GeneratedValue` annotation.
The annotation will take a `strategy` attribute with the following values:
- `@GeneratedValue(strategy = GenerationType.SEQUENCE)` - for `PostgreSQL`
- `@GeneratedValue(strategy = GenerationType.IDENTITY)` - for `MySQL`
- `@GeneratedValue(strategy = GenerationType.AUTO)` - Automatically chooses between `SEQUENCE` AND `IDENTITY`.

**Example of an entity:**
```java
@Entity
public class Author {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @OneToMany(mappedBy = "author", cascade = CascadeType.ALL)
    private List<Book> books;
}
```
- `@Entity` marks the class as a JPA entity.
- `@Id` identifies the primary key field.
- `@Column` customizes column mapping.
- Relationships like `@OneToMany`, `@ManyToOne`, and `@ManyToMany` define how entities relate to each other in the database.
## `@Table`
- It is used to customize the mapping between a Java entity class and a database table.
- It is used alongside the `@Entity` and provides more control over the table name and its properties.
- It is used to specify the name of the table in the database that the entity maps to.
- It can also be used to define schema, catalog, and unique constraints.

**For example;**
```java
import javax.persistence.Entity;
import javax.persistence.Table;

@Entity
@Table(name = "users")
public class User {
	//fields and methods
}
```
### Common Attributes

| **Attribute**       | **Description**                                                |
| ------------------- | -------------------------------------------------------------- |
| `name`              | Name of the table, defaults to the class name if not specified |
| `schema`            | Name of the schema (optional)                                  |
| `catalog`           | Name of the catalog (optional)                                 |
| `uniqueConstraints` | Array of unique constraints on one or more columns             |
**Example with more attributes:**
```java
@Entity
@Table(
    name = "users",
    schema = "public",
    uniqueConstraints = {
        @UniqueConstraint(columnNames = {"email"})
    }
)
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String email;
    // Getters and setters
}
```
In this example:
- The entity is mapped to the `public.users` table.
- The `email` field must be unique in the table.
## Entities Vs Models
### Entities
**Purpose:**
- They represent data that is persistent in a database.
- They are typically mapped directly to database tables using Object-Relational Mapping (ORM) frameworks like JPA (Java Persistence API) and Hibernate.

**Characteristics:**
- Annotated with `@Entity` in JPA.
- Contain fields that correspond to columns in a database table.
- Often include `@Id` for primary keys and other JPA annotations for mapping details.
- Primarily focused on data storage and retrieval.
### Models
**Purpose:**
- In MVC pattern, the Model component acts as a container for data that needs to be displayed in the View.
- It prepares and holds the data that Controller will pass to the View.

**Characteristics:**
- Can be any Java object that holds data relevant to the view.
- May be a simple POJO (Plain Old Java Object) or a more complex object that aggregates data from multiple sources.
- Can include data derived from entities, but may also contain data not directly stored in the database (e.g., calculated values, display-specific formatting).
- Often used to create "View Models" or "DTOs (Data Transfer Objects)" which are specifically tailored to the needs of a particular view or API endpoint, potentially differing in structure or content from the underlying entities.

| **Aspect**         | **Entities**                                              | **Models**                                                            |
| ------------------ | --------------------------------------------------------- | --------------------------------------------------------------------- |
| **Persistence**    | Tied to database persistence                              | Primarily for data representation in the view                         |
| **Scope**          | Represent the core domain data                            | Specific to a particular view or data transfer scenario               |
| **Annotations**    | Use JPA annotations like `@Entity`, `@Id`, `@Table`, etc. | If not also entities, they don't use persistence specific annotations |
## Entity Relationships
Entities can have relationships that reflect foreign keys and join tables in the database:
- **One-to-One**: Each instance of an entity is associated with one instance of another entity.
- **One-to-Many / Many-to-One**: One entity instance is related to multiple instances of another, and vice versa.
- **Many-to-Many**: Multiple instances of one entity are related to multiple instances of another entity.

**Example of relationships:**
```java
@Entity
public class Book {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "author_id")
    private Author author;

    @ManyToMany
    @JoinTable(
        name = "book_category",
        joinColumns = @JoinColumn(name = "book_id"),
        inverseJoinColumns = @JoinColumn(name = "category_id"))
    private Set<Category> categories;
}
```
This maps the `Book` entity to both `Author` (many-to-one) and `Category` (many-to-many) entities.
## Difference Between DTO And Entities
- Validation and request-response entity is defined under DTO.
- Constraints on the table and how data is stored in the database should be defined under entities.

| Feature              | DTO (Data Transfer Object)                                                          | Entity                                                                             |
| -------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Purpose**          | Used to transfer data between layers or between client and server                   | Represents a table in the database; defines the business model                     |
| **Database Mapping** | Not mapped to a database; simple POJO without JPA annotations                       | Mapped directly to a database table using JPA annotations (`@Entity`, `@Id`, etc.) |
| **Persistence**      | Not persistent; exists only for the duration of a request or operation.             | Persistent; reflects and manages the state of the database                         |
| **Content**          | Contains only the fields needed for a specific operation or view; no business logic | Can contain all fields of a table, relationships, and sometimes business logic     |
| **Scope**            | Used for communication between layers, especially for API requests/responses        | Used in the persistence layer and may be passed within the service layer           |
| **Security**         | Can be designed to expose only safe, relevant fields to clients                     | May expose sensitive or internal data if sent directly to clients                  |
| **Performance**      | Can be optimized to include only necessary data, reducing payload size              | May include unnecessary data when sent over the network                            |
| **Relationships**    | Usually does not directly handle relationships                                      | Supports JPA relationships (`@OneToMany`, `@ManyToOne`, etc.)                      |
| **Annotations**      | May use [[Lombok]] or no annotations at all                                         | Uses JPA annotations (`@Entity`, `@Id`, etc.)                                      |

**Example of an entity:**
```java
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private double price;
    // Getters and setters
}
```
**Example of a DTO:**
```java
public class ProductDTO {
    private Long id;
    private String name;
    // Getters and setters
}
```
# Repositories
- We can not directly perform operations on entities.
- For that we need repositories which will provide the CRUD operations that can be performed on the entities.
- It should be noted that although we can inject the repositories in the controllers, but it is not a recommended practice.
- There needs to be a separate layer (service layer) that handles the interaction with the repositories.

![[spring-boot-web-project-structure.png | center]]
- It is a component that provides the mechanisms for storage, retrieval, update, delete, and search operations on objects—typically entities that represent database tables.
- Repositories abstract away the details of how data is stored and retrieved, offering a clean interface for the service layer to interact with the database.
- They are often implemented using Spring Data (such as `JpaRepository`), which can automatically generate many common data access methods, reducing boilerplate code.
- Repositories are usually defined as interfaces that extend Spring Data interfaces like `CrudRepository`, `JpaRepository`, or `PagingAndSortingRepository`. 
- Spring automatically provides the implementation at runtime.

**Why do we need repositories?**
- They isolate the data access logic from business logic making the code cleaner.
- By using Spring Data repositories (interfaces like `JpaRepository`, etc.), developers can avoid writing repetitive CRUD code.
- Data access code can be tested independently from the business logic.
- They provide a consistent way to access data, regardless of the underlying data source.
## Entities Vs Repositories
| Aspect             | Entity                                           | Repository                                            |
| ------------------ | ------------------------------------------------ | ----------------------------------------------------- |
| **Purpose**        | Represents a table in the database (data model)  | Provides data access operations (CRUD, queries)       |
| **Role**           | Part of the persistence/model layer              | Part of the data access layer                         |
| **Annotation**     | Annotated with `@Entity`                         | Typically annotated with `@Repository`                |
| **Persistence**    | Persisted; each instance corresponds to a DB row | Not persisted; acts as a mediator for data operations |
| **Contents**       | Contains fields mapped to database columns       | Contains methods for database interaction             |
| **Usage**          | Used to represent and transfer data              | Used by service layer to access/manipulate data       |
| **Implementation** | Plain Java class with JPA annotations            | Usually an interface extending Spring Data interfaces |
## Creating Repositories
- Before Hibernate and Spring Data JPA, we had to define our own implementations for any queries we wanted to perform (for e.g., to get data by any id, etc.).
- All basic CRUD operation implementation is handled by `SimpleJpaRepository` class which implements `JpaRepository`.

To create a repository, we need to create an interface that extends `JpaRepository` interface.
**For example;**
```java
@Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
    // Custom query methods can be defined here
}
```
## `Repository<T, ID>`

**Definition:** `Interface Repository<T, ID>`
- T - the domain type the repository manages
- ID - the type of the id of the entity that the repository manages
****
- The `Repository` interface is the **core marker interface** in Spring Data. 
- It does **not declare any methods** itself but serves as a parent for all other repository interfaces.
- By extending `Repository<T, ID>`, you inform Spring Data that your interface is a repository bean. 
- This enables Spring Data to generate implementations for your custom interfaces using proxy mechanisms.

**For example;**
```java
public interface MyRepository extends Repository<MyEntity, Long> {}
```
## `CrudRepository`

**Definition:** `Interface CrudRepository<T,ID>`
**Super interface:** `Repository<T, ID>`
**Sub-interface:** `ListCrudRepository<T, ID>`
****
- `CrudRepository` extends `Repository` and provides **CRUD (Create, Read, Update, Delete)** operations for a specific entity type.
- Use `CrudRepository` when you need basic CRUD functionality for your entities

**Key methods:**
- `save(S entity)`
- `findById(ID id)`
- `findAll()`
- `deleteById(ID id)`
## `ListCrudRepository`

**Definition:** `Interface CrudRepository<T,ID>`
**Super interfaces:** `Repository<T, ID>`, `CrudRepository<T, ID>`
****
- Interface for generic CRUD operations on a repository for a specific type. 
- This an extension to `CrudRepository` returning `List` instead of `Iterable` where applicable.

**Key methods:**
- `List<T> findAll()` - returns a list of all instances of the type.
- `List<T> findAllById(Iterable<ID> ids)` - returns all instances of type `T` with the given IDs.
- `<S extends T> List<S> saveAll(Iterable<S> entities)` - saves all given entities.
## `JpaRepository` interface

**Definition:** `Interface JpaRepository<T, ID>`

```java
import org.springframework.data.jpa.repository.JpaRepository;
```

- The `JpaRepository` interface in Spring Data JPA provides a set of CRUD (CREATE, READ, UPDATE, DELETE) operations and query methods for interacting with the database.
- It provides all CRUD methods plus **JPA-related operations** such as batch deletes, pagination, and sorting.

**Key points of `CrudRepository`:**
- It is a generic interface.
- Contains predefined methods.
- We can also define our custom queries.
