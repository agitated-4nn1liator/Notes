**Transaction**
- A transaction is a sequence of operations performed as a single logical unit of work that must complete entirely or have no effect at all.
- The key properties of a transaction are encapsulated in the ACID properties - Atomicity, Consistency, Isolation, and Durability.
	- *Atomicity* - **All or nothing**. A transaction must either complete entirely or have no effect at all. If any part of the transaction fails, the whole transaction is rolled back.
	- *Consistency* - **The database must remain valid**. A transaction must bring the database from one valid state to another valid state, maintaining all valid rules.
	- *Isolation* - **Transactions don't interfere with each other**. Multiple transactions can run at the same time, but they must not affect each other. Intermediate steps of a transaction must not be visible to others until the transaction is committed.
	- *Durability* - **Once committed, it stays committed**. After a transaction is completed and committed, its results are permanently saved even if the system crashes afterwards.
# Transactional Context
- The transactional context refers to the environment in which these operations run.
- It is managed by Spring's transaction management infrastructure.
- Within this context, Spring controls the lifecycle of the transaction, including when it starts, commits, or rolls back.
- Spring handles transactions declaratively using the `@Transactional` annotation.
- When a metho is annotated with the `@Transactional`, Spring wraps the method execution in a transactional boundary.
- The transaction begins before the method executes and commits after the method successfully completes.
- If any error or `RuntimeException` occurs, the transaction is rolled back.
- The transactional context includes all the database operations within the annotated method call, ensuring they are part of the same transaction lifecycle.
- Spring uses proxies to manage transactional behavior, wrapping your service or repository  methods.

The transactional context provides various customization options:
- `propagation` - How transactional methods participate in the existing transactions or create new ones.
- `readOnly` - Optimizes transaction management for read-only data access.
- `rollbackFor` and `noRollbackFor` - Define specific exception types that trigger transaction rollback or not.
# `@Transactional`
- It is used for declarative transaction management, allowing you to define the boundaries of database transactions directly in Java code at either the class or method level, without requiring manual transaction code.
- Spring Boot typically auto-configures transaction management if you use JPA, so there is no need to manually enable it.
- In non-Boot apps, you may need to add `@EnableTransactionManagement` and a `PlatformTransactionManager` bean.
## How `@Transactional` Works
**Transaction Demarcation:**
- When a method marked with `@Transactional` is called, Spring starts a new transaction or joins an existing one, depending on configuration settings like propagation.
- All database operations within the method are executed inside the transactional context.

**Commit and Rollback:**
- If the method completes successfully (with no exception), then the transaction is committed and all changes are saved to the database.
- If a runtime exception, or an unchecked exception is thrown, Spring rolls back the transaction, so all changes within the transaction are discarded and the database state remains consistent.

**Consistency and ACID Compliance:**
- Ensures that all operations within the transaction either fully succeed or leave the system in its original state, upholding ACID principles (Atomicity, Consistency, Isolation, Durability).

**Proxy-Based AOP:**
- Spring manages transactions using proxies and Aspect-Oriented Programming(AOP).
- The annotated method is executed inside a proxy that handles transaction lifecycle events like start, commit or rollback.

**Propagation and Isolation:**
- The annotation supports advanced settings such as propagation behavior (how transactions interact with existing ones) and isolation levels (how transaction visibility is managed regarding concurrent transactions).

**Example Usage:**
```java
@Service
public class UserService {
    @Transactional
    public void registerUser(User user) {
        // All DB operations here are wrapped in a transaction
    }
}
```
