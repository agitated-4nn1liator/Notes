- A hibernate entity can be described as a java object mapped to a database row.
- The hibernate entity lifecycle describes the difference states that an entity can be in while interacting with the Hibernate or the database.

There are 4 primary states in the Hibernate entity lifecycle:
**1. Transient State**
- In this state, the entity is newly created, for e.g., via `new`.
- It is not assigned with any hibernate session and does not exist in the database.
- Any changes made to the object in this state are not reflected in the database.
- **For example,** `Employee employee = new Employee();` - `employee` is not yet persisted in the database.

**2. Persistent (Managed) State**
- In this state, the entity is associated with a Hibernate session and is mapped to a database row.
- Changes to the entity are tracked by Hibernate, and updates are synchronized with the database upon flushing or committing.
- The entity enters this state via methods like `session.save()` or `session.persist()`, or by being loaded through Hibernate.
- **For example,** calling `session.save(employee)` will save the `employee` entity to the database.

**3. Detached State**
- Entities in this state are those entities that were persisted, but the `Session` they were associated with is now closed or cleared.
- These entities are no longer tracked by Hibernate, so changes to the entities will no longer be propagated to the database unless it is re-attached to a new session using methods like `update()` or `merge()`.
- **For example,** using `session.close()` will result in a detached `employee` entity.

**4. Removed State**
- In this state, entities are scheduled to be deleted from the database.
- It happens when `session.delete(entity)` is called.
- The entity will be removed from the database upon flushing the session, but the object can still exist in memory.

![[hibernate-entity-lifecycle.png]]
# Persistence Context
- A persistence context in JPA is a set of entity instances managed by the JPA provider (such as Hibernate) within a particular session or scope.
- The persistence context is associated with an `EntityManager` and plays a central role in how entities interact with the underlying database.

**Key Features of Persistence Context**
- *Managed Entities:* When an entity instance is persisted, it becomes a managed entity within the persistence context.
- *First-Level Cache:* The persistent context acts as a first-level cache. All entity lookups will check this context first before querying the database, reducing unnecessary data access.
- *Tracking Changes:* Changes made to the managed entities are automatically tracked. At the end of a transaction, the persistence context flushes these changes to the database, ensuring data is synchronized.
- *Lifecycle Management:* The persistence context manages the lifecycle states of entities: new, managed(persistent), detached, and removed.

There are 2 main types of persistence context:
- **Transaction-scoped:** Lasts for the duration of the transaction. When the transaction closes, the entities are flushed and context is cleared.
- **Extended-scoped:** Can span multiple transactions, often used in stateful sessions. Entities stay managed across the transactional boundaries until the context is closed or cleared.

**Example Usage:**
When using Spring and JPA, you typically interact with the persistence context using the `EntityManager`. (See [[JPA#`EntityManager`]])

```java
@PersistenceContext
private EntityManager entityManager;

// Managed within persistence context:
User user = entityManager.find(User.class, userId); 
```

![[persistence-context.png]]

**Consider the following example:**
```java 
@Service  
@Data  
public class PatientService {  
    private final PatientRepository patientRepository;  
  
    public void testPatientTransaction() {  
        PatientEntity patient1 = patientRepository.findById(1L).orElseThrow();  
        PatientEntity patient2 = patientRepository.findById(1L).orElseThrow();  
  
        System.out.println(patient1 + " " + patient2);  
        System.out.println(patient1 == patient2);  
    }  
}
```
The above is a code snippet from the `PatientService` class which finds the Patient by same id and stores them in different reference variables. To run the test cases, we are using the following code in the `PatientServiceTest` class.
```java
@SpringBootTest  
public class PatientServiceTest {  
    @Autowired  
    private PatientService patientService;  
 
    @Test  
    public void testPatientTransaction() {  
        patientService.testPatientTransaction();  
    }  
}
```
Now, the above code will make 2 different database queries upon running and the output of the `pateint1 == patient2` will be `false`. This is because the database queries are not persistent and hence, not referring to the same object.

Now, To make the queries persistent and query the database only once, we can use `@Transactional` annotation:
```java
@Service  
@Data  
public class PatientService {  
    private final PatientRepository patientRepository;  

	@Transactional
    public void testPatientTransaction() {  
        PatientEntity patient1 = patientRepository.findById(1L).orElseThrow();  
        PatientEntity patient2 = patientRepository.findById(1L).orElseThrow();  
  
        System.out.println(patient1 + " " + patient2);  
        System.out.println(patient1 == patient2);  
    }  
}
```
Now, upon the running the same test case, we'll get the output `true` and the database will be queried only once.
- When we didn't use `@Transactional` both queries had their own separate persistence context.
- Using the `@Transactional` annotation makes both queries share the same persistence context.

> While in the persistence context (using `@Transactional`), we change some data, the change will be persisted to the database even if we do not make any calls to the update query. All changes will be automatically saved to the database.

