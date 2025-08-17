- **Hibernate annotations** are a way to provide metadata for mapping Java classes to database tables using the **Java Persistence API (JPA)** and Hibernate's own extensions. 
- These annotations eliminate the need for XML-based configuration files like `hibernate.cfg.xml` or `*.hbm.xml`.
# `@Entity`
- This annotation marks a class as a JPA entity, meaning it maps the class to a table in the database.
- It is a class-level annotation which indicates that the object of the class should be persisted to a database table.
- It takes in an optional parameter `name`, which indicates the name of the entity and defaults to the name of the class if not specified.

**For example:**
```java
@Entity(name = user)
public class User {
	// properties and methods
}
```
# `@Table`
- It specifies the database table details to which the entity will be mapped.
- This annotation is optional, if not specified the table name defaults to the name of the entity.

It takes following parameters:
- `name`: The name of the table.
- `schema`: The schema of the table.
- `catalog`: The catalog of the table.
- `indexes`: Index definitions.

**For example:**
```java
@Table (
	name = "employees", 
	catalog = "employee_catalog", 
	schema = "hr",
	uniqueConstraints = {
		@UniqueConstraint(columnNames = {"email"})
	},
	indexes = {
		@Index(name = "idx_name", columnList = "name"),
		@Index(name = "idx_department", columnList = "department"),
	}
)
```
**Code breakdown:**
`name = "employees"`
- Maps the entity to a database table named `employees`. 
- If `@Table` were omitted, it would default to the entity class name.
****
`catalog = "employee_catalog"`
- Specifies the catalog (often the database name or a logical grouping of tables) where the `employees` table resides. Useful if your database environment uses catalogs.
- In database systems, a catalog is a collection of metadata about the database itself, such as tables, columns, views, indexes, users, and their permissions.
****
`schema = "hr"`
- Specifies the database schema under the catalog. 
- The schema is a namespace for tables, often used to organize tables logically.
****
`uniqueConstraints`
- Defines one or more constraints to enforce uniqueness for column(s) at the database level. 
- In this case, it ensures the `email` column values are unique, so no two employees can have the same email address.
****
`indexes` (See [[Database Index]])
Defines database indexes on specified columns to speed up queries involving these columns.
- `@Index(name = "idx_name", columnList = "name")`: An index on the `name` column to optimize lookups or sorting by employee name.
- `@Index(name = "idx_department", columnList = "department")`: An index on the `department` column to optimize queries filtering or sorting by department.
# `@Id`
- It specifies the primary key field of the entity.
- It is mandatory for entity classes to have an `@Id` field.
- It doesn't take any parameter.

**For example:**
```java
@Entity
public class User {
	@Id
	private Long id;
}
```
# `@GeneratedValue`
- It defines the primary key generation strategy.
- It takes in one parameter, `strategy`, which decides how primary key values are generated.

The values for the strategy parameter are:
- `GenerationType.AUTO`: default, persistence provider picks an appropriate strategy.
- `GenerationType.IDENTITY`: Uses an identity column in the database that auto-increments (e.g., MySQL `AUTO_INCREMENT`). The database generates the value.
- `GenerationType.SEQUENCE`: Uses a database sequence object. Common in Oracle databases.
- `GenerationType.TABLE`: Uses a table to generate unique Ids. Less common, more portable.

**For example:**
```java
@Entity
public class User {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
}
```
**Summary of strategy types:**
- `AUTO` – Let Hibernate choose
- `IDENTITY` – Auto-increment field
- `SEQUENCE` – Use database sequence
- `TABLE` – Use a table to simulate sequence
# `@Column`
- It defines the mapping of a field to a column in the database table with specific attributes.

**Parameters:**
- `name`: Column name in the database.
- `nullable`: Whether the column can contain null values.
- `length`: The column length for string-based fields.
- Other parameters include `unique`, `insertable`, `updatable`, `precision`, `scaale` for numeric fields.

**For example:**
```java
@Entity
public class User {
	@Column(name = "name", nullable = false, length = 50)
	private String name;
}
```
This maps the field `name` to a non-nullable column "name" of length 50 in the database.
# `@CreationTimestamp` And `@UpdateTimestamp`
- These are Hibernate specific annotations used on fields to automatically populate date/time values.
- `@CreationTimestamp` automatically sets the annotated field with the timestamp when the entity is first persisted (creation time).
- `@UpdateTimestamp` automatically updates the timestamp whenever the entity is updated.
- These annotations typically apply to fields of types like `java.util.Date`, `java.time.LocalDateTime`, or `java.sql.Timestamp`.

**For example:**
```java
@CreationTimestamp
private LocalDateTime createdAt;

@UpdateTimestamp
private LocalDateTime updatedAt;
```
# `@Transient`
- This tells hibernate to ignore the field (not persisted).

**For example:**
```java
@Transient
private int tempDate;
```

> Hibernate also provides annotations to define relationships like One-to-One, One-To-Many, Many-To-One, Many-To-Many. (See [[Hibernate And JPA#Relationships In Hibernate]])
# `@Lob`
- This makes a field as a large object (e.g., `Clob` or `Blob`).

**For example:**
```java
@Lob
private String description;
```
# `@Temporal`
- It specifies how date/time should be stored (`DATE`, `TIME`, `TIMESTAMP`).

**For example:**
```java
// To use Date, immport the following package.
import java.util.Date;

// The annotation can be applied to the field within the Entity
@Temporal(TemporalType.TIMESTAMP)
private Date createdAt;
```
# `@Enumerated`
- Stores `enums` as strings or ordinals. (See [[Enum Types]])
- It specifies how `enum` values are mapped to the database.
- By default, JPA does not know how to persist `enum` types. Therefore, this annotation is used to guide the framework on how to store these types.

**Parameters of `@Enumerated`:**
The annotation takes a single parameter, `value`, which is of type `EnumTye`. The `EnumType` `enum` has 2 constants:

| **Parameter Value** | **Description**                                                                        |
| ------------------- | -------------------------------------------------------------------------------------- |
| `EnumType.STRING`   | Stores the `enum` constant name as a String in the database.                           |
| `EnumType.ORDINAL`  | Stores the ordinal (int value) of the `enum` constant based on the `enum` declaration. |

**For example:**
```java
@Enumerated(value = EnumType.STRING)
private Status status;
```
Here, `Status` is an `enum` which stores some constants.
In this example, since the annotation takes only a single parameter, we can also omit the name of the parameter. **For example:**
```java
@Enumerated(EnumType.STRING)
private Status status;
```

**Recommendation:**
- **`EnumType.STRING`** is preferred for most cases because it's more readable and is not affected by changes in the order of the `enum` constants.
- **`EnumType.ORDINAL`** can save storage but is fragile—changing the order or adding new `enums` can corrupt existing data.

