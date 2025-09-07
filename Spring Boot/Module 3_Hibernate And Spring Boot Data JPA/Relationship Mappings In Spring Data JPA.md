- Using mappings, we can define relationships between multiple tables in a relational database management system.

**Bidirectional Relationship:** In this relationship, two entities (or classes) have a mutual connection where each entity "knows" about the other and can access information about it. Essentially, it's a two-way link where changes in one entity are reflected in the other.

*How Bidirectional relationship works:*
- *Owning side* - This is the entity that owns the foreign key in the database. This means only changes made to the owning side are recognized when persisting or updating the relationship in the database.
- *Inverse side* - It is also called non-owning or referencing side. This side exists mainly for navigating or reading the relationship in java code. It is mapped using the `mappedBy` attribute and is not responsible for managing the foreign key.

**Key Points:**
- The owning side dictates the foreign key updates.
- Updates to the mapped field on the inverse side can not update the foreign key.
- Parent controls the lifecycle of the inverse side, if the parent is deleted, the child also needs to be removed.

> The entity that contains the foreign key will own the relationship and the other entity will be called as inverse side.

| Field        | Type     | Key      | Notes          |
|--------------|----------|----------|----------------|
| id           | BigInt   | PK       | Primary Key    |
| name         | String   |          |                |
| gender       | String   |          |                |
| birthDate    | Date     |          |                |
| email        | String   |          |                |
| bloodGroup   | String   |          |                |
| createdAt    | DateTime |          |                |
| insurance_id | BigInt   | FK       | Foreign Key    |
The above table represents the `Patient` entity which owns the relationship for `Insurance` entity, where `Insurance` is the inverse side.

> The inverse side can exist independently of the owning side but owning side can not.

![[owning_side_and_inverse_side.png]]

*Why inverse side can exist independently of the owning side:*
- Inverse side of the relationship is defined in the object model simply for convenience (for e.g., to enable navigation from parent to children).
- The ORM ignores any changes made to the inverse side.
- The inverse side is not required for the underlying relationship to be tracked or updated in the database.
- You may have an owning side only (unidirectional relationship), instead of a bidirectional relationship.

*Why owning side can not exist independently of inverse side:*
- For a proper bidirectional relationship, the owning side must always be present.
- The ORM only checks the state of the owning side for association updates and foreign key management.
- If the owning side is removed, the relationship can not function properly in terms of persistence, even if the inverse side exists.

**For example:**
```java
// Owning side
@Entity
public class Order {
    @ManyToOne
    private Customer customer; // 'Order' owns the relationship
}

// Inverse side
@Entity
public class Customer {
    @OneToMany(mappedBy = "customer")
    private List<Order> orders; // 'Customer' is the inverse side
}
```
- If you only keep the `Order.customer` field, the relationship can still be persisted, and foreign keys managed.
- If you only have the `Customer.orders` collection, but not the `Order.customer`, ORM can't manage the relationship, and foreign key updates won't happen.
# Relationships In Hibernate (Association Annotations)
Hibernate supports various types of relationships: One-to-One, One-to-Many, Many-to-One, and Many-to-Many.

Hibernate provides the following **association annotations:**
## One-To-One Relationship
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
## One-To-Many Relationship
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
## Many-To-One Relationship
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
## Attributes Of Association Annotations
`mappedBy`
- Specifies the field in the other entity that owns the relationship. 
- It's used for bidirectional associations to define the inverse side.
- **For example,** `@OneToMany(mappedBy = "parent")`
****
`cascade`
- Defines the set of cascade operations to be applied to the related entity. 
- Common values include `CascadeType.PERSIST`, `MERGE`, `REMOVE`, etc.  
- **Example**: `@OneToMany(cascade = CascadeType.ALL)`
****
`fetch` - Determines the fetch strategy for the association.
- `FetchType.LAZY` - Default for `@OneToMany` and `@ManyToMany`. Association is fetched lazily (until it is needed).
- `FetchType.EAGER` - Default for `@ManyToOne` and `@OneToOne`. Association is fetched immediately. It will fetch the child associations as well when the call to fetch the parent is made by executing a join query.
- **Example:** `@OneToMany(fetch = FetchType.LAZY)`

**Default values:**

| **Annotations** | `FetchType` |
| --------------- | ----------- |
| `OneToOne`      | EAGER       |
| `OneToMany`     | LAZY        |
| `ManyToOne`     | EAGER       |
| `ManyToMany`    | LAZY        |
****
`optional`
- Only in `@ManyToOne` and `@OneToOne`.
- Defines whether the association is optional, meaning the foreign key can be null.
- Default is `true`.
****
`orphanRemoval`
- Orphan entities are ones who were associated with a parent but has been removed from that association, meaning it no longer has a reference from the owner entity.
- However, by default, the orphan entity sill exists in the database (`orphanRemoval = false`).
- When set to `true`, associated entities that are removed from the relationship are automatically deleted from the database.

**When it triggers:**
- `@OneToMany` - When an entity is removed from the collection (e.g., `List.remove()`, `clear()`, or reassigning a new collection).
- `@OneToOne` - When the reference is set to null, or replaced with a new entity.

**Automatic Deletion:**
- Orphaned entities are deleted automatically during the JPA flush or commit operation, without needing explicit calls to `entity.remove()`.

**Difference From `CascadeType.REMOVE`:**
- `CascadeType.REMOVE` removes child entity only when the parent entity is removed.
- `orphandRemoval = true` deletes child entity when they are no longer referenced by the parent, even if the parent remains in the database.

**Use Cases:**
- Ideal for relationships where child entity has no meaning without the parent.
****
`targetEntity`
- Specifies the class of the associated entity explicitly if it cannot be inferred.
# `mappedBy` Attribute
- The `mappedBy` attribute is used with the association annotation to define the inverse side of a bidirectional relationship between two entities.
- It tells the ORM which field or property int he other entity owns the relationship and hence, which entity in the database controls the foreign key column.

**How `mappedBy` works**
- *Bidirectional Mapping* - When you want two entities to see each other, `mappedBy` is used to link the two sides and avoid redundant keys or join tables.
- *Indicates Inverse Side* - The side with the `mappedBy` attribute is called the inverse side. The field `mappedBy` should match the name of the property on the owning side that actually manages the foreign side.

**For example:**
```java
// Owning side (controls the relationship)
@Entity
public class Employee {
    @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;
}

// Inverse side (references owning side using mappedBy)
@Entity
public class Department {
    @OneToMany(mappedBy = "department")
    private List<Employee> employees;
}
```

**Why use `mappedBy`**
- *Avoids redundancy* - Without `mappedBy`, two separate relationships would be created (and potentially join tables), leading to data inconsistency.
- *Clarifies ownership* - It makes clear which side updates or maintains the foreign key in the database.
- *Synchronization* - Ensures that the changes in the relationship are synchronized between both sides and persisted correctly.

**What happens if `mappedBy` is not specified**
- If `mappedBy` is not specified in a bidirectional relationship in JPA, both sides of the relationship are treated as the owning sides.
- This causes bot entities to be mapped independently.
- This results in the creation of two separate database relationships rather than one unified association.
# Join Columns
- Join columns are columns used to combine rows from tow or more tables in a database based on a related column between them.
- When you perform a join operation (like INNER JOIN, LEFT JOIN, etc.), the database uses these join columns to match rows from each table.
## `@JoinColumn`
- It is a JPA-specific annotation which is used to specify the column that acts as a foreign key linking two columns in a database relationship.
- It is typically applied on the owning side of the relationship to define the details of the Join Column.
- It is used to specify the foreign key column name in the table of the owning entity.

**Common attributes of the `@JoinColumn`**
- `name` - The name of the foreign key column in the table of the owning entity.
- `referencedColumnName` - The primary key column in the referenced table (often defaults to the referenced entity's ID).
- `nullable` - Whether the foreign key column can be null (default `true`).
- `unique` - Whether the foreign key column should have a unique constraint.
- `insertable` and `updatable` - Controls whether the column should be included in SQL INSERT or UPDATE statements.
- `foreignKey` - Defines the foreign key constraint details.

**For example;**
```java
@Entity
public class Employee {
  
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "department_id", nullable = false) // Owning side defines FK column
    private Department department;
}

@Entity
public class Department {
  
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToMany(mappedBy = "department") // Inverse side references owning side
    private List<Employee> employees;
}
```
# Handling Many-To-Many Relationships
- In Many-To-Many relationships in JPA, a join table is required to manage the associations between the two entities.
- The join table holds the foreign keys referencing the primary keys of both the related entities, creating a link between them.

> `@JoinColumn` won't work on Many-To-Many relationships.

**Why `@JoinColumn` alone won't work on the Many-To-Many relationship**
- `@JoinColumn` specifies a single foreign key column that belongs to one entity's table, which works well for one-to-one or many-to-one relationships where only one foreign key is needed.
- In contrast, a Many-To-Many relationship require two foreign keys because each entity can relate to multiple instances of the other entity.
- Instead, a Join Table is required to hold both foreign key columns for both entities.
## `@JoinTable`
- To handle Many-To-Many relationships, JPA provides `@JoinTable` annotation, which defines the join table and its foreign keys.

**Attributes of `@JoinTable`:**
- `name` - the join table name.
- `JoinColumns` - the foreign key columns, referencing the the owning entity.
- `inverseJoinColumns` - the foreign key columns referencing the other (inverse) entity.

**Example Usage:**
```java
@Entity
public class Student {
    @Id
    private Long id;

    @ManyToMany
    @JoinTable(
        name = "student_course", 
        joinColumns = @JoinColumn(name = "student_id"),        // Owning side FK
        inverseJoinColumns = @JoinColumn(name = "course_id")   // Other side FK
    )
    private Set<Course> courses = new HashSet<>();
}

@Entity
public class Course {
    @Id
    private Long id;

    @ManyToMany(mappedBy = "courses") // Inverse side
    private Set<Student> students = new HashSet<>();
}
```

**ER Diagram example to illustrate the relationship between different entities:**
![[er_diagram.png]]
In the above diagram, `DOCTOR_DEPARTMENT` is the join table for handling the Many-To-Many relationship between `DEPARTMENT` and `DOCTOR`.
