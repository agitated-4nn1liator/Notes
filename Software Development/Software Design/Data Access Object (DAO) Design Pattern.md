- It is a structural pattern that allows us to isolate the application / business layer from the persistence layer using an abstract API. (See [[Software Design Patterns - Overview#Structural Patterns]])
- The API abstracts all the complexity of performing CRUD operations in the underlying storage mechanism.
- It provides an abstract interface to a database (typically a relational database), allowing application code to interact with the data without knowing how it is stored or retrieved.
- This abstraction allows for easy switching of storage mechanisms with minimal changes to the application logic.
# Key Components
- **Business Object:** It represents business entities (classes) in the application.
- **Data Access Object:** It encapsulates all database-related operations for a particular entity and provides a standardized interface for CRUD operations.
- **Data Source:** Manages database connections and connection pooling, abstracting away database URL or credentials.
- **Transfer Object:** It is used to carry data between layers.

**How it works:**
- The business layer interacts with the DAO layer, which performs the actual database operations.
- The DAO receives and returns Transfer Objects bundling multiple fields of data when passing between layers.
- The rest of the application remains unaware of the underlying data source (whether it is SQL, NoSQL, XML, or in-memory database).
# Implementation In Spring Boot
**Core implementation steps:**
- Define a model/entity class with JPA annotations (`@Entity`), representing a table in the database.
- Create a DAO interface that declares standard CRUD operations.
- Implement the DAO interface in a DAO class using Spring Data JPA repositories or JDBC.
- Inject the DAO into service classes, keeping data persistence logic separate from the business logic.
## Example Structure
**1. Entity Class:** Defines the data structure.
```java
@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    // getters and setters
}
```

**2. DAO Interface:** Declares operations.
```java
public interface EmployeeDAO {
    List<Employee> findAll();
    Employee findById(Long id);
    void save(Employee employee);
    void delete(Long id);
}
```
> Serves the purpose of a controller in the MVC architecture.

**3. DAO Implementation:** Uses Spring Data JPA.
```java
@Repository
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    // CRUD methods automatically provided
}
```

**4. Service Layer:** Uses DAO for business logic.
```java
@Service
public class EmployeeService {
    @Autowired
    private EmployeeRepository employeeRepository;
    // Business logic and repo calls
}
```
