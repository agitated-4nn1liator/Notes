# Hibernate
Refer [[Persistence Layer#Hibernate]]
- Hibernate is a powerful, high-performance Object-Relational Mapping (ORM) framework that is widely used with JAVA.
- It provides a framework for mapping an object-oriented domain model to a relational database.
- Hibernate is one of the implementations of the JAVA Persistence API (JPA), which is a standard specification for ORM in java.

![[hibernate_orm_mapping.png | center]]

![[hibernate_framework.png | center]]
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
# Common Hibernate Configurations
- `spring.jpa.hibernate.ddl-auto=update/create/validate/createdrop/none`
- `spring.jpa.show-sql=true` (useful during development)
- `spring.jpa.properties.hibernate.format_sql=true`
- `spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL 5Dialect` (Optional) - Spring Data JPA can auto-detect the dialect according to the class path.

> These configurations are defined in the `application.properties`
# SQL Connection Configurations
```text
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/test?useSSL=false
spring.datasource.username=root
spring.datasource.password=sahil123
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
