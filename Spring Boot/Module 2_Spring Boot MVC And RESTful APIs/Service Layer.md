- It acts as a bridge between the Presentation and [[Persistence Layer]].
- It makes the program more modular.
- Just like the controllers provide the logic to deal with clients and persistence layer provides the logic to deal with the database, service layer provide the business logic.
- It is fundamental in following the DRY principle (Don't Repeat Yourself).

**Key roles of service layer:**
- The service layer acts a bridge between the persistence layer (responsible for data access) and presentation layer (handles user interaction).
- It encapsulates the business logic of the application, orchestrates interactions between different components, and provides a clean interface for external clients to interact with the system.
- By abstracting away the complexities of data access and business operations, the service layer promotes modularity, maintainability and scalability.
- It handles the conversion between DTOs and Entities to abstract away the actual structure of the database.

**How the basic flow of data happens between the 3 layers (presentation, service, and persistence layers):**
- The controller receives the request from the URL and calls the appropriate method of the service layer to handle the request. Any necessary information is passed in the form of DTOs as parameters to the method.
- The service layer method performs the necessary operations and if necessary, calls the appropriate method from the repository classes (persistence layer) to perform database queries.
- The repository methods perform the query on the database and return an `Optional<Entity>` to the service layer.
- The service layer then converts these entities into DTOs, typically using libraries like `ModelMapper`, and returns the result back to the controller.
- The `Optional<DTO>` is then wrapped inside a `ResponseEntity` for the HTTP response.
# Conversion Between DTOs And Entities
**Why convert entities to DTOs?**
- **Security:** Prevents exposing sensitive fields (like passwords) directly.
- **Decoupling:** Keeps API contracts stable even if internal models change.
- **Efficiency:** Sends only necessary data to the client, reducing payload size.

There are multiple methods that we can use to convert Entities to DTOs.
## Manual Mapping
- You write code to map each field from the entity to the DTO and vice versa.
- This approach gives you full control but can become verbose for large objects.

**For example;**
```java
public class EmployeeMapper {
    public static EmployeeDTO toDTO(Employee entity) {
        if (entity == null) return null;
        EmployeeDTO dto = new EmployeeDTO();
        dto.setId(entity.getId());
        dto.setName(entity.getName());
        return dto;
    }

    public static Employee toEntity(EmployeeDTO dto) {
        if (dto == null) return null;
        Employee entity = new Employee();
        entity.setId(dto.getId());
        entity.setName(dto.getName());
        return entity;
    }
}
```
## Using Spring's `BeanUtils`
Spring provides `BeanUtils.copyProperties(source, target)` to copy matching fields between objects.
This approach is quick but only works if the field names and types match exactly.

**For example;**
```java
EmployeeDTO dto = new EmployeeDTO();
BeanUtils.copyProperties(employeeEntity, dto);
```

You can also ignore specific fields if needed.
**For example;**
```java
BeanUitls.copyProperties(sourceObj, targetObj, "fieldToIgnore");
```
## Using `ModelMapper` Library
[[Model Mapper]] is a popular library for automatic mapping between objects.

To use Model Mapper, follow the following steps:

1. Add its dependency in your `pom.xml` file.
```text
<dependency>
    <groupId>org.modelmapper</groupId>
    <artifactId>modelmapper</artifactId>
    <version>3.2.0</version>
</dependency>
```
2. Configure `ModelMapper` as a Spring Bean.
```java
@Bean
public ModelMapper modelMapper() {
    return new ModelMapper();
}
```
3. Use in code.
```java
@Autowired
private ModelMapper modelMapper;

// Entity to DTO
PostDto postDto = modelMapper.map(postEntity, PostDto.class);

// DTO to Entity
Post postEntity = modelMapper.map(postDto, Post.class);
```
> This approach reduces boilerplate code and handles nested objects and type conversions automatically.
# Example Of Conversions Between Entities And DTOs
## List Of Entities To List Of DTOs
To convert a list of entities into a list of DTOs, we can use the following approach:
```java
public List<EmployeeDTO> findAll() {
    List<EmployeeEntity> employeeEntities = employeeRepository.findAll();
    return employeeEntities
            .stream()
            .map(employeeEntity -> modelMapper.map(employeeEntity, EmployeeDTO.class))
            .collect(Collectors.toList());
}
```

**Method purpose:**
- This method retrieves **all employee records** from the database and converts them into a list of **`EmployeeDTO`** objects.
- DTOs (Data Transfer Objects) are typically used to expose only necessary data to clients, hiding internal entity details.

**Code Breakdown:**

`List<EmployeeEntity> employeeEntities = employeeRepository.findAll();`
- Calls the `findAll()` method of `employeeRepository` (usually a Spring Data JPA repository).
- This fetches **all `EmployeeEntity` objects** from the database.
- `EmployeeEntity` represents the database entity/model.

****
`employeeEntities.stream()`
- Converts the list of entities into a **Java Stream** to enable functional-style operations.

****
`.map(employeeEntity -> modelMapper.map(employeeEntity, employeeDTO.class))`
- Uses the **map** operation on the stream to transform each `EmployeeEntity` into an `EmployeeDTO`.
- The `modelMapper.map()` method automatically copies matching fields from the entity to the DTO.
- This step converts each database entity into a DTO suitable for API responses or other layers.

****
`.collect(Collectors.toList())`
- Collects the transformed stream elements back into a `List<EmployeeDTO>`.
- This final list is returned by the method.

