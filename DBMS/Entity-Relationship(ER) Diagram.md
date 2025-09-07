**Database**
- A database is an organized collection of structured data.
- A database can be visualized as interconnected entities, attributes and the relationships that collectively describe the complete structure and logic of the data system.

**Entities**
- An entity is a definable real-world object about which the data is stored in the database.
- In ER diagrams, entities are usually depicted as rectangles.
- Each entity translates to a table in the database.
- Each row in the table represents a specific instance of that entity.
- Entities can be categorized as:
	- strong - exist independently
	- weak - depend on another entity
	- associative - act as a bridge between entities.

**Attributes(Columns)**
- Attributes describe the properties or characteristics of an entity.
- Each attribute provides information about one aspect of the entity. **For example,** for an entity `Student`, `StudentName`, `StudentId` and `DateOfBirth` are its attributes.
- Attributes are drawn as eclipses linked to their entity rectangle in ER diagrams.

**Relationships**
- Relationships illustrate how entities interact with each other.
- A relationship is an association among two or more entities.
- Relationships can also have attributes.

**Cardinalities**
- Cardinalities quantify the relationships between entities.
- They specify the number of instances of one entity that can or must be associated with each instance of another entity.
- Expressed as "one-to-one," "one-to-many," "many-to-one," and "many-to-many."
	- **One-to-one:** Each instance in Entity A is related to a single instance in Entity B.
	- **One-to-many:** A single instance in Entity A can be associated with multiple instances in Entity B, but not vice versa.
	- **Many-to-one:** Opposite of one-to-many.
	- **Many-to-many:** Multiple instances in Entity A can be associated with multiple instances in Entity B.
- ER diagrams often indicate minimum (optional, mandatory) and maximum (upper limit) cardinalities to more precisely define the relationship.

![[cardinalities.png | center | 500]]

![[cardinalities_example.png | center | 500]]
# Primary Key
- It is an attribute or field that uniquely identifies every record(row) within a certain table.
- It guarantees uniqueness for each record.

**Rules for Primary Keys:**
- A primary key has to be unique and identify with only one record in the table.
- It needs to be never changing.
- It can never be null.
# Composite Primary Key
- They are used when two or more attributes are necessary to uniquely identify every record in a table.

**Rules for Composite Primary Keys:**
- Use the fewest number of attributes as possible to form a composite primary key.
- Don't use attributes that are apt to change.
# Foreign Key
- The same as a primary key, it's just locate in a foreign place.
- It is an attribute (or a set of attributes) in an entity that refers to the primary key of another entity in the database.
- It is used to establish relationships between the entities.
- The value of a foreign key must match an existing primary key value or be null.

**Rules for Foreign Keys:**
- Unlike a primary key, a foreign key does not need to be unique. It can be repeated inside a table.
- It's also possible to have multiple foreign keys inside one entity.
# Bridge Tables
- It is also called a junction or associative table.
- It  is used to manage many-to-many relationships between tow entities.
- It contains foreign keys referencing the primary keys of two or more entities it connects.
- Often times, the combination of these foreign keys serve as the composite primary key of the bridge table.
- **For example,** in a course registration system, a bridge table `StudentCourse` would have foreign keys for both `StudentID` and `CourseID`, allowing each student to enroll in multiple courses and each course to have multiple students.

![[ERD_example.png]]

In the above example, the `Order` table serves as the bridge table between the `Customer` and `Product` tables.
