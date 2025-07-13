- H2 is a lightweight high-performance database management system written in JAVA.
- It offers both in-memory and disk-based tables.
- In-memory database refers to a database that only persists for as long as the application is running (present in memory). After the application shuts down, all the data will be gone.
- Disk-based database gives a more persistent way to store data in the disk. It stores the data locally in a file, which makes the data available even if the application shuts down.

>It works as an emulator for database.
>To get the latest version from the Maven central, visit [H2 Database Engine](https://mvnrepository.com/artifact/com.h2database/h2)

**Features of H2 database:**
- Very fast, open-source, JDBC API.
- Embedded and server modes; disk-based or, in-memory databases.
- Transaction support, multi-version concurrency.
- Browser based console application.
- Encrypted database.
- Small footprint, around 2.5 MB JAR file size.
- ODBC (Open Database Connectivity) driver.
## Connecting To H2 Database
- You can connect to H2 database using JDBC.
- Typically, a JDBC URL would be used in the format `jdbc:h2:~/test` for embedded databases.
- For server mode, you would use `jdbc:h2:tcp://localhost/~/test`.

**Breakdown of the server mode URL:**
- It is used to connect to an H2 database using the TCP server mode.
- `jdbc` - standard prefix for all JDBC URLs.
- `h2` - specifies the H2 database drivers.
- `tcp://localhost` - connects to an H2 server running locally (on `localhost`).
- `~/test` - Specifies the database path. Here, `~` represents the home directory of the user running the application.

For example:
- On Linux/macOS: `/home/username/test.mv.db`
- On Windows: `C:\Users\username\test.mv.db`
## Embedding The Database In Spring Boot Application
There are 2 ways we can use H2 in Spring Boot applications.
### In-memory Database
To use an in-memory database, include the following dependency in the `pom.xml` file.
```text
#pom.xml

<!-- https://mvnrepository.com/artifact/com.h2database/h2 -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.3.232</version>
    <scope>test</scope>
</dependency>
```

> [!Note]
> Check if version of the H2 database is already defined in the `spring-boot-starter-parent` -> `spring-boot-dependencies` file.
> If the version of H2 database is already defined in the file, omit the version and scope from the `pom.xml` file.
> The version will be defined inside the `<h2.version>` tag in `spring-boot-dependencies` file.
### Disk-Based Database (In-Disk)
To define a disk-based H2 database that persists beyond the runtime of the application, include the following properties in `application.properties`.

```text
# application.properties

spring.h2.console.enabled=true  
spring.datasource.url=jdbc:h2:file:~/path/to/db/relative-to-home-dir  
spring.datasource.username=user  
spring.datasource.password=user123
spring.jpa.hibernate.ddl-auto=<value(auto/create/update)> 
```

**Breakdown of each property:**

`spring.h2.console.enabled=true`
- It enables the H2 web console, which is a browser based UI to interact with the H2 database.
- Once enabled, it is accessible at `http://localhost:8080/h2-console`.
- It is useful for debugging and inspecting database contents during development.
- It should only be enables in development, not in production.
****
`spring.datasource.url=jdbc:h2:file:~/path/to/db/relative-to-home-dir`
- It defines the JDBC connection URL for the H2 database.
- `jdbc:h2:file` - tells Spring to use H2 in file-based mode (persists data to disk).
- Instead of `file`, if we use `mem` in the above property, this will tell Spring to use H2 as in-memory database. **For example,** `jdbc:h2:mem:testdb`.
- `~/path/to/db/relative-to-home-dir` means the database file is located at a path **relative to the user’s home directory**.
****
`spring.datasource.username=user`
- Specifies the user name used to connect to the database.
- H2 allows you to define users, if not specified, `sa` is the default user.
****
`spring.datasource.password=user123`
- Specifies the password for the database user.
- If you're using the default setup without access control, you can leave it blank or use the default `sa` user with no password.
****
`spring.jpa.hibernate.ddl-auto=<value(auto/create/update)>` 
- It tells hibernate how to handle database schema generation.

**Possible values:**
- `none` - do nothing with the schema.
- `validate` - validate schema matches entities but do not change the schema.
- `update` - automatically updates the schema to match the entities.
- `create` - drops and recreates the schema on every start-up. Possible data loss.
- `create-drop` - like `create` but also drops the schema on application shutdown.

**Example setup for development:**
```text
# application.properties

spring.h2.console.enabled=true
spring.datasource.url=jdbc:h2:file:~/db/devdb
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```