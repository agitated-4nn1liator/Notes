- `@Entity`
- `@Table`
- `@Id`
- `@GeneratedValue(strategy = GenereationType.IDENTITY)`
- `@Column(name = "name", nullable = false, length = 50)`
- `@CreationTimestamp` and `@UpdateTimestamp`
# Table Annotation - `@Table`
```java
@Table(
	name = "employees",
	catalog = "employee_catalog",
	schema = "hr",
	uniqueConstraints = {
		@UniqueConstraint(columnNames = {"email"})
	},
	indexes = {
		@Index(name = "idx_name", columnList = "name"),
		@Index(name = "idx_department", columnList = "department")
	}
)
```
