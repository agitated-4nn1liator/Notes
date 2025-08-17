For more advanced query operations, refer to [Medium's article on Hibernate](https://medium.com/@pratik.941/understanding-hibernate-a-comprehensive-guide-with-examples-d988df74e940)
# Hibernate
Refer [[Persistence Layer#Hibernate]]
- Hibernate is a powerful, high-performance Object-Relational Mapping (ORM) framework that is widely used with JAVA.
- It provides a framework for mapping an object-oriented domain model to a relational database.
- Hibernate is one of the implementations of the JAVA Persistence API (JPA), which is a standard specification for ORM in java.
- IT abstracts the underlying SQL code and allows developers to interact with the database using Java objects.

**Features:**
- Automatic table creation
- Data query and retrieval
- Data manipulation and transaction management
- Caching and performance optimization
## Hibernate Architecture
Hibernate architecture includes several key components:  
- Configuration: Loads the hibernate.cfg.xml file and creates a `SessionFactory`.  
- `SessionFactory`: A thread-safe factory for creating Session objects.  
- Session: A single-threaded object that represents a conversation with the database.  
- Transaction: Manages transaction boundaries.  
- Query: Allows retrieval of data using HQL or Criteria API.
![[hibernate-architecture.png | 350]]

![[hibernate_orm_mapping.png | center]]

![[hibernate_framework.png | center]]
## Setting Up Hibernate
To use Hibernate, include the following dependency in the `pom.xml` file.
```xml
<dependencies>

<!--Hibernate-->
    <dependency>
	    <groupId>org.springframework.boot</groupId>  
		<artifactId>spring-boot-starter-data-jpa</artifactId>  
    </dependency>    

<!--MySQL JDBC Driver-->
    <dependency>       
	    <groupId>com.mysql</groupId>  
		<artifactId>mysql-connector-j</artifactId>  
		<scope>runtime</scope>  
    </dependency>      

</dependencies>
```
## Relationships In Hibernate
Hibernate supports various types of relationships: One-to-One, One-to-Many, Many-to-One, and Many-to-Many.
### One-To-One Relationship
- Means: Each entity instance is associated with exactly one instance of another entity. For example, each `Student` has one `EducationDetail`.
- Annotation: `@OneToOne`
- Usage: Add `@OneToOne` on the reference field. The owning side typically uses `@JoinColumn` to define the foreign key. If bidirectional, the non-owning side uses `mappedBy`.

**Example:**
```java
@Entity
public class Student {
    @Id @GeneratedValue private long id;
    @OneToOne(mappedBy = "student")
    private Education education;
}

@Entity
public class Education {
    @Id @GeneratedValue private long id;
    @OneToOne
    @JoinColumn(name = "student_id")
    private Student student;
}
```

> The owner of the foreign key column (here, Education) uses `@JoinColumn`.
### One-To-Many Relationship
- Means: One entity instance is related to many instances of another entity. For example, one Department has many Employees.
- Annotation: `@OneToMany`
- Usage: Placed on the collection (like List) on the "one" side, with `mappedBy` to indicate the relationship owner.

**For example:**
```java
@Entity
public class Department {
    @Id @GeneratedValue private long id;
    @OneToMany(mappedBy = "department")
    private List<Employee> empList;
}
```

 > The "many" side (Employee) typically holds the foreign key and uses `@ManyToOne` (see below).
### Many-To-One Relationship
- Means: Many instances relate to a single instance of another entity, e.g., many Employees are in one Department.
- Annotation: `@ManyToOne`
- Usage: On the "many" side, typically referencing the "one" entity.

**For example:**
```java
@Entity
public class Employee {
    @Id @GeneratedValue private long id;
    @ManyToOne
    private Department department;
}
```

> In practice, `@ManyToOne` is the owner, and the foreign key is in the Employee table.
### Many-To-Many Relationship
- Means: Many of one entity can relate to many of another. For example, students and courses: each student can take many courses, each course can have many students.
- Annotation: `@ManyToMany`
- Usage: Placed on a collection in both entities. Join Table is used to link them.

**For example:**
```java
@Entity
public class Student {
    @Id @GeneratedValue private long id;
    @ManyToMany
    @JoinTable(
      name = "student_course",
      joinColumns = @JoinColumn(name = "student_id"),
      inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private List<Course> courses;
}

@Entity
public class Course {
    @Id @GeneratedValue private long id;
    @ManyToMany(mappedBy = "courses")
    private List<Student> students;
}
```
# Data Access Object (DAO)
Also See [[Data Access Object (DAO) Design Pattern]]
- The Data Access Object (DAO) is basically an object or an interface that provides access to the underlying database or any other persistence storage.
- The role of the DAO is to act as an abstraction layer between the application's business logic and the database.
- It encapsulates all the code related to accessing and manipulating the data, such as performing CRUD operations on database entities.

In Hibernate the DAO manages:
- Opening and managing sessions with the database.
- Using Hibernate APIs (like `Session` and `Transaction`) to execute queries and persist objects.
- Mapping domain entities to database tables through Hibernate ORM.
- Managing transactional boundaries and ensuring proper resource cleanup.
- Simplifying data retrieval and manipulation by providing a standard interface for common operations.

**Example:**
Let's say we have an entity called `Employee`:
```java
public class Employee {

    private int id;
    private String name;


    public int getId() {
        return id;
    }
    public void setId(int id) {
        this.id = id;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
}
```

The employee entities will be persisted into a corresponding **`Employee`** table in a database. A simple DAO interface to handle the database operation required to manipulate an employee entity will be like:
```java
interface EmployeeDAO {
    List<Employee> findAll();
    List<Employee> findById();
    List<Employee> findByName();
    boolean insertEmployee(Employee employee);
    boolean updateEmployee(Employee employee);
    boolean deleteEmployee(Employee employee);
}
```
# Java Persistence API (JPA)
- JPA is a specification for object-relational mapping (ORM) in java.
- It defines a set of interfaces and annotations for mapping Java objects to database tables and vice versa.
- JPA itself is just a set of guidelines and does not provide any implementations.
- The implementation of JPA is provided by ORM frameworks such as Hibernate, `EclipseLink`, and `OpenJPA`.
- JPA provides an standard for ORM in java applications, ensuring that developers can switch between JPA providers without changing the code.
- Hibernate is a one such JPA implementation and a powerful framework on its own.
- It offers additional features and optimizations beyond the JPA specification, making it a popular choice for ORM in Java applications.
## Key Features Of JPA
- **Entity Management:** Defines how entities (Java objects) are persisted to the database.
- **Query Language:** Provides JPQL (Java Persistence Query Language) for querying entities.
- **Transactions:** Manages transactions, making it easier to handle database operations within a transactional context.
- **Entity Relationships:** Supports defining relationships between entities (e.g., One-to-One, One-to-Many, Many-to-One, Many-to-Many).
## Key Differences Between JPA, Hibernate And `EclipseLink`
**JPA:**
- It is a **specification** or standard defined by Java EE (now Jakarta EE) which defines how Java objects should be persisted to relational databases.
- JPA provides a set of interfaces and annotations such as `@Entity`, `@OneToMany`, `EntityManager`, etc., which define the contract for persistence behavior.
- JPA itself does **not provide an implementation**; it only defines the API and guidelines. Developers use a JPA provider/implementation to actually handle persistence based on this specification.

**Hibernate:**
- Hibernate is a **popular JPA implementation**—a fully featured ORM (Object-Relational Mapping) framework built by Red Hat.
- It implements JPA interfaces and adds extra features beyond the JPA spec, like its own additional annotations, caching strategies, and query language extensions.
- Hibernate is known for its maturity, large community, extensive documentation, and performance optimizations. It also supports legacy configurations and non-JPA features.
- It abstracts database interactions and converts Java classes into database tables with a wide array of mapping capabilities.

**`EclipseLink:`**
- `EclipseLink` is the **reference implementation of the JPA specification** provided by the Eclipse Foundation.
- It implements the JPA standard fully and also offers proprietary extensions, such as support for XML/JSON binding (JAXB), multi-tenancy, and composite persistence units.
- `EclipseLink` emphasizes standards compliance and integration with enterprise Java (Jakarta EE) environments.
- It may sometimes be slower than Hibernate in benchmarks but provides solid stability and is flexible in data source configurations.

|Aspect|JPA|Hibernate|EclipseLink|
|---|---|---|---|
|Type|Specification (API)|JPA Implementation + ORM|JPA Reference Implementation|
|Provided by|Java/Jakarta EE|Red Hat|Eclipse Foundation|
|Features|Standardized persistence API|Implements JPA + extra features (caching, query language extensions)|Implements JPA + XML/JSON binding, multi-tenancy|
|Performance|N/A|Mature, optimized|Solid but slightly behind Hibernate in some benchmarks|
|Community Support|N/A|Large, active community|Smaller but stable community|
|Usage Focus|API design|Widely used ORM framework|Enterprise Java compliance and advanced features|
# Common Hibernate Configurations
- `spring.jpa.hibernate.ddl-auto=update/create/validate/create-drop/none`
- `spring.jpa.show-sql=true` (useful during development)
- `spring.jpa.properties.hibernate.format_sql=true`
- `spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect` (Optional) - Spring Data JPA can auto-detect the dialect according to the class path.

> These configurations are defined in the `application.properties`
## Details On The Above Configurations
`spring.jpa.hibernate.ddl-auto=<update/create/validate/create-drop/none>`
- This property handles how Hibernate handles schema (table) management at application startup.

We can set the property to accept one of the following values:
- `update`: Hibernate inspects entity model changes and updates the existing schema accordingly, preserving data. Useful in development but not recommended for production—may not handle all schema evolution scenarios.
- `create`: Drops existing tables and then creates new ones based on entity classes on every startup. Data is lost after restart. Recommended only for initial development.
- `validate`: Compares the schema to entity mappings but makes no changes. If mismatches occur (e.g., missing columns), throws an error. Useful for ensuring mapping correctness in production.
- `create-drop`: Drops and recreates the schema on startup, and drops it again when the application shuts down. Ensures a clean start/end; commonly used for integration tests.
- `none`: Disables automatic schema management—Hibernate does not perform any DDL actions. Use if you’re managing the schema manually (e.g., with `Flyway`/`Liquibase`).
****
`spring.jpa.show.sql=<true/false>`
- When enabled, Hibernate prints all SQL statements executed to the console/logs.
- This is very helpful during development to debug and analyze generated SQL queries, but can be noisy in production environments.
****
`spring.jpa.properties.hibernate.format_sql=true`
- Formats printed SQL to be more readable (e.g., line breaks, indentation).
- Best used with `show-sql=true` to improve clarity when inspecting SQL output.
****
`spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect`
- Tells Hibernate which SQL dialect to use for database-specific SQL generation (e.g., MySQL, PostgreSQL, Oracle).
- Spring Boot can auto-detect this dialect based on your `DataSource` or driver in most cases, so setting it explicitly is optional unless you want to override the default.
# SQL Connection Configurations
```text
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/test?useSSL=false
spring.datasource.username=root
spring.datasource.password=sahil123
```

**Explanation for MySQL URL:**
`spring.datasource.url=jdbc:mysql://localhost:3306/test?useSSL=false`
- It specifies the JDBC URL for connecting to MySQL database.
- `jdbc:mysql//` is the protocol and MySQL driver.
- `localhost:3306` is the hostname or IP address where the MySQL server is running and 3306 is the port number on which MySQL listens (default MySQL port).
- `/test` is the name of the database/schema to which you are trying to connect.
- `?useSSL=false` disables the SSL connection. It is often set to false in local dev to avoid SSL configuration errors (Secure Sockets Layer, a security protocol that encrypts the transferred data between client and server).
## Environment Variables
We don't want to share the critical details such as the password or username of the database, so we can use an `.env` file to store the variables for the application.
In the `.gitignore` file, we can include the `.env` file such that it doesn't get committed to the repository and will remain available locally only.
To define variables in the `.env` file, we can use the following syntax:
```text
DB_USERNAME=root  
DB_PASSWORD=sahil123  
DB_URL=jdbc:mysql://localhost:3306/test?useSSL=false
```

After defining the variables, we have to import them in `application.properties`.
```text
# application.properties
spring.config.import=optional:file:.env[.properties]
```

Now, when we wish to use these variables in our application, we can refer to them using the following syntax:
```text
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```
# Initializing the Database with a custom SQL file
To initialize the database with custom SQL command at startup, we can define our own SQL commands in a file, for e.g., `data.sql`, and place it under the resources directory.

**For example;** let's say we want to run the following command whenever the system starts. Include the command in the `data.sql` file.
```sql
insert into test.product_table (price, quantity, sku, title_x)  
values  
    (12.4, 4, 'parle734', 'Parle Biscuit'),  
    (14.4, 1, 'pepsi123', 'Pepsi'),  
    (34.4, 10, 'coke124', 'Coca Cola'),  
    (16.4, 3, 'pepsi156', 'Maaza');
```

After that we need to include the following configurations in the `application.properties`:
```text
#application.properties

spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
spring.sql.init.data-locations=classpath:data.sql
```

**Configuration breakdown:**
`spring.jpa.defer-datasource-initialization=true`
- It tells Spring Boot to delay (defer) running SQL initialization scripts (such as `data.sql`) until after JPA/Hibernate has finished its schema generation process.
- It is useful when you are using both `ddl-auto` feature to create or update schema and SQL scripts to insert initial data.
- Without this property, the SQL script (`data.sql`) might run before the schema is created by Hibernate, causing errors.
- Setting this to `true` ensures that the schema generation happens first, and then the SQL scripts may run.
****
`spring.sql.init.mode=always`
- Controls whether Spring Boot attempts to initialize the database using SQL scripts at startup.
- Default is usually `embedded`, meaning Spring Boot runs initialization scripts automatically for embedded databases like H2, HSQL, or Derby.
- Setting it to `always` forces Spring Boot to run the database initialization scripts regardless of the database type (embedded or external).
- It is useful when using external database and you want to load your SQL schema/data scripts on startup without relying solely on Hibernate DDL generation.
****
`spring.sql.init.data-locations=classpath:data.sql`
- It specifies the locations of the SQL data scripts that Spring Boot should execute for initializing the database.
- Here, it points to the file `data.sql` on the `classpath` which is usually at `src/main/resources`. Here the class path points to the `resources` folder.
- It is possible to specify multiple paths if needed, but it is advised to use a single data script to initialize and populate the schema.
