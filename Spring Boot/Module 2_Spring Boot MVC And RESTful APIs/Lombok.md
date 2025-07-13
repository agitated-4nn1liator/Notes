- Lombok is a Java library that provides annotations to simplify Java development by automating the generation of boilerplate code at compile time. 
- Key features include automatic generation of getters, setters, equals, `hashCode`, and `toString` methods, as well as a facility for automatic resource management. 
- It aims to reduce the amount of manual coding, thereby streamlining the codebase and reducing potential for errors.

To find the correct dependency for your project, visit [Lombok Maven Repository](https://mvnrepository.com/artifact/org.projectlombok/lombok).
## Useful Annotations Provided By Lombok
`@Getter`
- Automatically generates **getter methods** for all non-static fields.

**For example;**
```java
@Getter
public class Person {
    private String name;
    private int age;
}
```
The above code will automatically generate the following method at compile time.
```java
public String getName() { return name; }
public int getAge() { return age; }
```
****
`@Setter`
- Automatically generates **setter methods** for all non-static fields.

**For example;**
```java
@Setter
public class Person {
    private String name;
    private int age;
}
```
The above code will generate the following methods at compile time:
```java
public void setName(String name) { this.name = name; }
public void setAge(int age) { this.age = age; }
```

> You can also use `@Getter` and `@Setter` on specific fields rather than the whole class.

****
`@AllArgsConstructor`
- Generates a constructor with one parameter for **each field** in the class.

**For example;**
```java
@AllArgsConstructor
public class Person {
    private String name;
    private int age;
}
```
The above code will generate:
```java
public Person(String name, int age) {
    this.name = name;
    this.age = age;
}
```
****
`@NoArgsConstructor`
- Generates a **no-argument constructor**.

**For example;**
```java
@NoArgsConstructor
public class Person {
    private String name;
    private int age;
}
```
This will generate:
```java
public Person() {}
```

**Other useful annotations include:**

|Annotation|Description|
|---|---|
|`@Data`|Combines `@Getter`, `@Setter`, `@ToString`, `@EqualsAndHashCode`, and `@RequiredArgsConstructor` into one.|
|`@Builder`|Implements the **Builder Pattern** for object creation. Often used in DTOs or entity creation.|
|`@Value`|Immutable variant of `@Data`. Makes all fields `private final`, and the class itself is made `final`.|
|`@ToString`|Generates a `toString()` method. Can be customized to include/exclude fields.|
|`@EqualsAndHashCode`|Generates `equals()` and `hashCode()` methods.|
|`@RequiredArgsConstructor`|Generates a constructor with `final` fields or fields marked with `@NonNull`.|
|`@Slf4j`|Generates a `private static final Logger log = LoggerFactory.getLogger(...)` field. Useful for logging.|
|`@Cleanup`|Automatically closes resources (like streams) when they go out of scope.|
|`@SneakyThrows`|Allows you to throw checked exceptions without explicitly declaring them. Use cautiously.|
