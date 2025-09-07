**Projection**
- Spring Data query methods usually return one or multiple instances of the entity managed by the repository.
- Projection allows you to retrieve only specific fields of the entity rather than fetching entire entity and its attributes at the same time.
- It also provides type-safe interfaces or DTOs representing partial views of the entities, hence, exposing only required fields, not sensitive data.
# Types Of Projections
## Interface-Based Projections
- You need to define an interface with getter methods for the entity fields you want.
- Spring Data JPA will return dynamic proxy instances implementing these interfaces, each proxy holding only the required attribute.

**For example:**
- Interface defining the getter methods for specific fields of an entity.
```java
public interface UserSummary {
    String getFirstName();
    String getEmail();
}
```
- A repository query is used to find all users in the database which returns the proxy objects of the interface defined above (`UserSummary`).
```java
// Repository Query
List<UserSummary> findAll();
```
> The above interface is defined in the `dto` directory.

If we ae using our custom queries, we need to pass the names of the parameters as well, since proxy objects will be created.
```java
@Query("select u.firstName as firstName, u.email as email from User u")
List<UserSummary> findAllUsers();
```
> Using interfaces for projection has a drawback since we can not modify the results.

**Advantages:**
- Easier and quicker to set up (just define an interface).
- Supports dynamic projections—you can specify the projection type at runtime.
- Can use open projections and `SpEL` for computed properties.

**Disadvantages:**
- Only allows getter logic, cannot add complex methods.
- No direct control over object creation.

**Best Use Cases:**
- Simple data views (lists and summaries).
- Dynamic projection needs.
- When minimal or computed data is required.
## Class-Based Projections (DTO Projections)
- You need to define a class with a constructor matching the fields you want to fetch.
- Spring Data JPA uses JPQL constructor expressions to instantiate the DTO.

**For example:**
- A concrete class with specific fields and constructor.
```java
public class UserDTO {
    private String name;
    private String email;

    public UserDTO(String name, String email) {
        this.name = name;
        this.email = email;
    }
}
```
- A query in the repository.
```java
@Query("SELECT new com.example.UserDTO(u.name, u.email) FROM User u")
List<UserDTO> fetchUserDTOs();
```
> In the select statement we need to create an object of the class using the `new` keyword to call the class constructor. 
> We also need to pass the path reference to the class to call the constructor.

**Advantages:**
- Full flexibility: you can add custom methods, business logic, etc.
- DTOs can map complex types, provide formatted output, or wrap nested objects.

**Disadvantages:**
- Requires explicit constructor and property mappings.
- Can not be used for dynamic projections (must specify at compile-time).
- Can be more verbose for simpler projections.

**Best Use Cases:**
- DTOs for API responses.
- Complex aggregation or transformation logic.
- Nested properties or custom formatting.
## Open Projections
- It is a special interface based projection technique which uses `SpEL` (Spring Expression Language) and `@Value` annotation.
- It allows you to define derived or computed properties.

**For example:**
```java
public interface UserProjection {
    String getFirstName();
    String getLastName();

    @Value("#{target.firstName + ' ' + target.lastName}")
    String getFullName();
}
```

**Another example** could be let's say we wish to retrieve the count of patients from the database table named `patient`. But the table doesn't have a column named count, it is a computed property. To get the results of the count, we can use the following method:

- `BloodGroupStat` class which defines the constructor and fields. `BloodGroupType` is an `enum` here containing the possible blood groups as Strings.
```java
// Using projection to retrieve Count (which is not persisted in the database)  
@Data  
public class BloodGroupStats {  
    private final BloodGroupType bloodGroup;  
    private final Long count;  
}
```

- Repository method that defines a custom query.
```java
// Using projection to retrieve the count field which does not exist in the Database  
@Query("select new com.JPATutorial.hospitalManagementSystem.dto.BloodGroupStats(p.bloodGroup, COUNT(p)) from PatientEntity p group by p.bloodGroup order by COUNT(p) desc")  
List<BloodGroupStats> getBloodGroupStats();
```

- Custom unit test to test the query.
```java
// Using projection to retrieve the count field which does not exist in the database (BloodGroupStats)  
@Test  
public void getBloodGroupStats() {
	List<BloodGroupStats> bloodGroupStats = patientRepository.getBloodGroupStats();
	for(BloodGroupStats stats : bloodGroupStats) {
		System.out.println(stats);
	}
}
```
# Differences Between Class-Based And Interface-Based Projection
| **Aspect**        | **Interface-Based Projection**                                | **Class-Based Projection (DTOs)**   |
| ----------------- | ------------------------------------------------------------- | ----------------------------------- |
| **Structure**     | Simple interface with getters for fields you want to retrieve | Concrete class with constructor     |
| **Query Syntax**  | Standard method name or interface                             | Requires `SELECT new ...` syntax    |
| **Instantiation** | Proxy object                                                  | Actual object via constructor       |
| **Custom Logic**  | Limited, only getter logic                                    | Full methods (custom logic allowed) |
# How Projection Works Internally
- For interface-based projections, Sprig Data JPA creates a dynamic proxy and only fetches the necessary fields from the database.
- For class-based projections, in uses a JPQL constructor expression (e.g., SELECT new ...) to create DTO instance directly.
- For open projections, computed properties are evaluated at runtime using `SpEL`.
# Issue With Modifications Using Projection
- In Spring Data, projections are primarily used for read-only queries to fetch partial view of the entity data.
- Projections can not be used to directly perform modification queries like `UPDATE` or `DELETE`.

Instead, for modifications, you need to:
- Use `@Modifying` annotation along with `@Query` to define explicit JPQL or native update/delete statements.
- Ensure that method is executed in transactional context (using `@Transactional`).
- These modifying queries allow you to modify data without needing to load the entire entity, or projection into the memory.

**Why Not Projections**
- Projections in Spring Data JPA are optimized for reading specific fields of an entity.
- They provide a read-only view and do not support directly modifying or saving changes.
## `@Modifying` Annotation
- Spring Data JPA repository methods are by default considered read-only and are optimized for SELECT queries.
- To execute modifying queries (UPDATE, DELETE, INSERT or DDL), you need to annotate the method with `@Modifying` alongside `@Query` to indicate that this query changes data.
- This annotation enables the query to be executed as a modifying operation rather than a select.
- It also provides features like automatic flushing and clearing of persistence context after the query execution to avoid stale entity state issues.
## `@Transactional` Annotation For Modifications

- Modifying queries must execute in a transactional context to insure data integrity and consistency.
- Without a transaction, executing modifying JPA queries (UPDATE / DELETE) will throw `javax.persistence.TransactionRequiredException`.
- The `@Transactional` ensures that the query participates in a transaction, so changes are either fully applied or rolled back in case of an error.
- You can put @Transactional either on the service method calling the repository or directly on the repository method with @Modifying, but at least one transactional context must be active during query execution.
