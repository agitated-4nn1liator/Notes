- Cascading in Spring Data JPA is a mechanism that allows automatic propagation of operation performed on one entity (usually parent) to its related entities (usually the children).
- This ensures data consistency and simplifies entity management by coordinating actions across interconnected entities.
- It is used in parent-child associations, where changes to the parent entity must reflect on the child entity.
- When an operation such as save, update, or delete is performed on the parent entity, the same operation will also be performed on the child entity.
# Types Of Cascading In Spring Data JPA
- `CascadeType.PERSIST` - Saves the child entity automatically when the parent entity is saved.
- `CascadeType.MERGE` - Propagates the merge (update) operation from the parent to child entities.
- `CascadeType.REMOVE` - Deletes the child entity when the parent entity is deleted.
- `CascadeType.REFRESH` - Updates the state of the child entity when the parent entity is refreshed.
- `CascadeType.DETACH` - Detaches the child entities when the parent entity is detached from the persistence context.
- `CascadeType.ALL` - Applies all the above cascade operations.

**For example;**
```java
@Entity
public class Person { // inverse side
    @Id
    private Long id;
    @OneToMany(mappedBy = "person", cascade = CascadeType.ALL)
    private List<Money> moneyDetails = new ArrayList<>();
    @OneToMany(mappedBy = "person", cascade = CascadeType.ALL)
    private List<Health> healthDetails = new ArrayList<>();
}

@Entity
public class Money { // owning side
    @Id
    private Long id;
    @ManyToOne
    @JoinColumn(name = "person_id")
    private Person person;
}

@Entity
public class Health { // owning side
    @Id
    private Long id;
    @ManyToOne
    @JoinColumn(name = "person_id")
    private Person person;
}
```
With this setup, when you save, update, or delete a `Person`, the associated `Money` and `Health` entities will also be saved, updated, or deleted automatically.
