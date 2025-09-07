# `@JsonIgnore`
- This annotation is part of the Jackson library (for serialization and de-serialization of JSON data).
- It is used on fields or method in a Java object mark them to be ignored during JSON serialization and deserialization.
- When a field is annotated with `@JsonIgnore`, it will not be included in the JSON output when converting a Java object to JSON, an also Jackson will ignore the field during JASON parsing into java objects.
- This is useful in hiding sensitive information, avoid serialization of irrelevant fields, or **prevent infinite recursion in bidirectional relationships**.
- Typical usage is on entity fields in Spring Boot applications that you want excluded from REST API JSON responses.
# `@ToString.Exclude`
- It is a part of the Lombok library.
- Lombok generates a `toString()` method for classes annotated with `@ToString` or `@Data`.
- `@ToString.Exclude` is used on specific fields to exclude them from the generated `toString()` output.
- This prevents including certain fields in the string representation, which is helpful if those fields contain sensitive data, large objects, or cause cyclic references leading to stack overflow.
