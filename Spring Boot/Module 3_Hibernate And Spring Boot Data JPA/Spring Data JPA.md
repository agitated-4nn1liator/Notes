- Spring Data JPA is a part of the larger Spring Data family.
- It builds on top of JPA, providing a higher-level and more convenient abstraction for data access.
- Spring Data JPA makes it easier to implement JPA-based repositories by providing boilerplate code, custom query methods, and various utilities to reduce the amount of code you need to write.
- It is a powerful framework within the Spring ecosystem that simplifies database access in Java applications.
- It helps developers interact with relational databases using ORM without writing any complex SQL queries.

**Key features:**
- It builds on top of JPA, which is a specification for managing relational data in Java applications. JPA itself defines interfaces and rules but does not provide implementation, which is usually done by providers like Hibernate. Spring Data JPA adds an extra abstraction layer over these JPA providers for easier use.
- It offers automatic generation of database queries from method names in repository interfaces, supports JPQL (Java Persistence Query Language), and simplifies CRUD (Create, Read, Update, Delete) operations by offering ready-to-use repository interfaces like `JpaRepository`.
- Spring Data JPA manages entities (Java classes mapped to database tables) and repositories (data access layers), so developers can focus on business logic rather than data access plumbing.

![[spring-data-jpa.png]]

**Interfaces of Spring Data JPA:**
![[spring-data-jpa-repositories.png | center]]

> All the above repository interfaces are implemented by a concrete class called `SimpleJpaRepository`.
# Key Features Of Spring Data JPA
- **Repository Abstraction:** Provides a repository interface with methods for common data access operations.
- **Custom Query Methods:** Allows defining custom query methods by simply declaring method names.
- **Pagination and Sorting:** Offers built-in support for pagination and sorting.
- **Query Derivation:** Automatically generates queries from method names.
# Rules For Creating Custom Query Methods
![[custom-query-methods.png | center]]

**Query Subject:** It is the part of the method name that indicates the overall operation. It usually starts with keywords like `find`, `read`, `get`, `query`, `count`, `delete`, or `exists`.

**Query Predicate:** It follows the subject and defines the conditions or filters applied to the query. It specifies which entity property to filter by and how. Predicates use keyword like `And`, `Or`, `Between`, `LessThan`, `GreaterThan`, `Like`, `IsNull`, etc. combined with property name to build the `WHERE` clause of the query.
## Rules For Method Names
1. The name of our query method must start with one of the following prefixes: `findBy`, `readBy`, `queryBy`, `getBy`. We can also use `count` as well. For example, `findByName`, `readByName`, `queryByName`, `getByName`. These queries are used to retrieve data from the repository.
2. If we want to limit the number of returned query results, we can add the `First` or the `Top` keyword. For example, `findFirstByName`, `readFirst2ByName`, `findTop10ByName`.
3. If we want to select unique results, we have to add the `Distinct` keyword. For example, `findDistinctByName` or `findNameDistinctBy`.
4. We can also combine property expression with AND and OR. For example, `findByNameOrDescription`, `findByNameAndDescription`.

[Official Doc for query keywords](https://docs.spring.io/spring-data/jpa/reference/repositories/query-keywords-reference.html)

> [!Note]
> The names should follow the Camel case naming convention.
> In this convention multiple words are combined into a single word, with the first letter of each word capitalized, except for the first word, which may be either uppercase or lowercase.
> **For example:** `camelCaseConvention`.
## Creating Custom Queries Using Hibernate 
Let's say we want to create a custom query where the query should return a list of entries whose quantity field is greater than and the price field is less than their specified values.
```java
// ProductRepository interface
@Repository  
public interface ProductRepository extends JpaRepository<ProductEntity, Long> {  
    List<ProductEntity> findByQuantityGreaterThanAndPriceLessThan(int quantity, BigDecimal price);  
}

// Repository method implementation
void findByQuantityAndPrice() {  
    List<ProductEntity> productEntities = productRepository.findByQuantityGreaterThanAndPriceLessThan(3, BigDecimal.valueOf(16.4));  
  
    if( productEntities.isEmpty()) {  
       System.out.println("No Products Found");  
       return;  
    }  
  
    productEntities.forEach(System.out::println);  
}
```
This approach lets us perform operations on the database without writing any SQL queries. Spring Data JPA provides the implementation for the custom queries if proper rules for method declaration is followed.
## Writing Your Own Custom JPQL
- JPQL stands for Java Persistence Query Language.
- It is a platform-independent, object-oriented query language defined as part of the JPA specifications.
- It is used to query entities stored in the database, but unlike SQL, it operates on entity objects and their attributes rather than directly on database tables and columns.
- Therefore, while writing JPQL, we have to use the names defined in the Entity classes regardless of how they are stored in the database.
- JPQL allows us to write more complex queries.

**For example;** we can define a method in the Repository which performs a specific query on the database.
```java
@Query("select e from ProductEntity e where e.title=?1 and e.price=?2")  
Optional<ProductEntity> findByTitleAndPrice(String title, BigDecimal price);
```
The above query will return a `ProductEntity` whose title and price match the specified values.
An alternate way to pass the parameters to the query could be:
```java
@Query("select e from ProductEntity e where e.title=:title and e.price=:price")  
Optional<ProductEntity> findByTitleAndPrice(String title, BigDecimal price); 
```
### `@Query` Annotation
- This annotation is part of the Spring Data JPA specification which is used to define custom database queries directly on repository methods.
- It can contain JPQL or native SQL queries.
- The default is JPQL. 
- To use native SQL, set the attribute `nativeQuery = true`.
- You can bind method parameters to query parameters using the `@Param` annotation.
- It can be used on methods in repository interfaces to execute SELECT, and with `@Modifying` additionally for UPDATE and DELETE queries.

**Example with JPQL:**
```java
@Query("SELECT u FROM User u WHERE u.status = 1")
Collection<User> findAllActiveUsers();
```

**Example with native SQL:**
```java
@Query(value = "SELECT * FROM USERS u WHERE u.status = 1", nativeQuery = true)
Collection<User> findAllActiveUsersNative();
```

The `@Query` annotation takes precedence over named queries defined elsewhere, and it keeps the query definition close to the repository method making it easier to maintain.
