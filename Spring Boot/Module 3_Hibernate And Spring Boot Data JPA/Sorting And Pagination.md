# Sorting
## Sorting With Method Queries Using `OrderBy`
- We can use `OrderBy` to sort the result of the query in a query method of the repository.
- This method uses the Spring Data's method derivation, where the query is generated from the method name and signature.
- To sort the data, all we need to do is include the `OrderBy` keyword in the method name, along with the property name and the direction (`Asc`, or `Desc`) by which we want to sort.
- If direction is not specified, it defaults to Ascending.

```java
@Repository
public interface EmployeeRepository() extends JpaRepository<Employee, Long> {
	List<Employee> findByOrderByNameAsc();
	List<Employee> findByOrderByNameDesc();
}
```
If we do not provide the `Asc/Desc`, the sorting will be done ascending by default.
**For example;** `List<Employee> findByOrderByName();` will sort the result in ascending order.
## Sorting With Sort Parameter
- To sort the query result, we can pass the sort parameter in the query methods.
- This technique is more flexible than using the `OrderBy` in method queries.
- The Sort object defines the fields to sort by and the direction (ascending or descending).

```java
@Repository
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
	List<Employee> findByDepartment(String department, Sort sort);
}
```

We can use the sort class in multiple ways. This means there are multiple ways to create a Sort object. **For example:**
- `Sort sort = Sort.by(Sort.Direction.ASC, sortField);`
- `Sort sort = Sort.by(Sort.Order.asc(sortField), Sort.Order.desc(sortField))`

In the above examples, `sortField` is a string which represents the field of entity on the basis of which the sorting is performed.

**Usage example;**
```java
@RestController
@RequestMapping("/products")
public class ProductController {
	private final ProductRepository productRepository;

	ProductController(ProductRepository productRepository) {
		this.productRepository = productRepository;
	}

	@GetMapping
	public List<ProductEntity> getAllProductsByPrice(@RequestParam(defaultValue = "id") String sortBy) {
		return productRepository.findBy(Sort.by(Sort.by(Sort.Direction.DESC, sortBy, "price"))
	}
}
```
As seen in the above example, we can chain multiple fields to perform sorting.
# Pagination
- It refers to the process of dividing a large dataset into smaller chunks of data in forms of pages.
- It allows the users to navigate through the subsets of the data rather than loading all data at once, which can be inefficient and slow.
## Key Concepts Of Pagination
**Page:**
- A single chunk of data that contains a subset of the total dataset.
- It is an interface representing a a page of data, including information about the total number of pages, total number of elements, and the current page's data.

**Pageable:**
- It is an interface that provides pagination information such as page number, page size, and sorting options.

**`PageRequest`:**
- It is a concrete implementation of Pageable interface that provides methods to create pagination and sorting information.
## Using Pageable
We can pass the Pageable instance directly to the repository methods and they will return the query results in a paginated manner.

```java
public interface UserRepository extends JpaRepository<User, Long> {
	Page<User> findAll(Pageable pageable);
	Page<User> findByLastName(String lastName, Pageable pageable);
}
```

**Creating a Pageable instance:**
We can create a Pageable instance in the following way:
```java
Pageable pageable = PageRequest.of(pageNumber, PAGE_SIZE, Sort.by(sortBy).ascending());
```
