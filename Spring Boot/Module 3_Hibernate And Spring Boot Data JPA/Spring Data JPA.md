- Spring Data JPA is a part of the larger Spring Data family.
- It builds on top of JPA, providing a higher-level and more convenient abstraction for data access.
- Spring Data JPA makes it easier to implement JPA-based repositories by providing boilerplate code, custom query methods, and various utilities to reduce the amount of code you need to write.

**Interfaces of Spring Data JPA:**
![[spring-data-jpa-repositories.png | center]]

> All the above repository interfaces are implemented by a concrete class called `SimpleJpaRepository`.
# Key Features Of Spring Data JPA
- **Repository Abstraction:** Provides a repository interface with methods for common data access operations.
- **Custom Query Methods:** Allows defining custom query methods by simply declaring method names.
- **Pagination and Sorting:** Offers built-in support for pagination and sorting.
- **Query Derivation:** Automatically generates queries from method names.
