- Controller is tasked with input validation.
- Before we hand the data to service layer, the data needs to be validated in the controller itself.
- We can use annotations to validate user input.
- `spring-boot-starter-validation` dependency provides the functionality to perform input validation.

To include the validation dependency in the project, include the following dependency in the `pom.xml` file.
```text
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```
- `spring-boot-starter-validation` dependency is a starter that enables JAVA bean validation.
- It primarily uses the Hibernate validator as the implementation of bean validation (JSR 380) specification.
- It enables the use of annotations like `@NotNull`, `@Email`, `@Min`, `@Max`, etc., on JAVA classes (typically DTOs or Entities) to declare validation rules.
- When you annotate controller method parameters with `@Valid` or `@Validated`, Spring automatically validates incoming request bodies or form data against the constraints you defined.
- If validation fails, Spring Boot can automatically return a 400 Bad Request response with details about which fields failed and why.

**Typical Usage Pattern:**
1. **Add the dependency in the `pom.xml` file.**
2. **Add constraints to the DTOs or Entities.**
```java
public class UserDTO {
    @NotBlank(message = "Name is mandatory")
    private String name;

    @Email(message = "Email should be valid")
    private String email;
}
```
3. **Validate in your controller.**
```java
@PostMapping("/users")
public ResponseEntity<?> createUser(@Valid @RequestBody UserDTO user) {
    // If validation fails, Spring will return a 400 Bad Request automatically
    // Otherwise, proceed with your logic
}
```
# Hibernate Validator
- Hibernate validator is the reference implementation of the Bean validation specification (JSR 380 for Bean Validation 2.0).
- It defines and enforces the validation rules.
- `spring-boot-starter-validation` uses this implementation to perform validation on fields in classes (typically DTOs or entities).
- `spring-boot-starter-validation` auto-configures hibernate validator.
# Annotations for validation
- We can use these annotations with the fields inside the DTO classes. This is because controllers access them first in order to perform the logic and further handle the data.
- After that, we can use the `@Valid` annotation with the parameters inside the controller methods to ensure that the data is verified.
- We can also combine multiple annotations for validation.

| **Annotation**                                         | **Description**                                                                                                               |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `@NotNull(message = "message")`                        | Ensures that the annotated field is not null.                                                                                 |
| `@NotEmpty`                                            | Ensures that the annotated field is not null and its length is greater than 0. (For collections, arrays and strings)          |
| `@NotBlank`                                            | Ensures that the annotated string is not null and its trimmed length (length after removing blank spaces) is greater than 0.  |
| `@Size(min = <int>, max = <int>, message = "message")` | Validates that the annotated element's size falls within the specified range.                                                 |
| `@Max(value = <int>, message = "message")`             | Ensures that the annotated element is a number with a value no greater than the specified maximum.                            |
| `@Min`                                                 | Ensures that the annotated element is a number with a value no lesser than the specified maximum.                             |
| `@Email`                                               | Validates that the annotated string is a valid email address.                                                                 |
| `@Pattern(regexp = "^(ADMIN\|USER)$")`                 | Validates that the annotated string matches the specified regular expression. In this case, either ADMIN or USER.             |
| `@Positive`                                            | Ensures that the annotated element is a positive number (strictly greater than zero).                                         |
| `@PositiveOrZero`                                      | Ensures that the annotated element is a positive number or zero.                                                              |
| `@Negative`                                            | Ensures that the annotated element is a negative number (strictly less than zero).                                            |
| `@NegativeOrZero`                                      | Ensures that the annotated element is a negative number or zero.                                                              |
| `@Past`                                                | Ensures that the annotated date or calendar value is in the past.                                                             |
| `@PastOrPresent`                                       | Ensures that the annotated date or calendar value is in the past or present.                                                  |
| `@Future`                                              | Ensures that the annotated date or calendar value is in the future.                                                           |
| `@FutureOrPresent`                                     | Ensures that the annotated date or calendar value is in the future or present.                                                |
| `@Digits`                                              | Ensures that the annotated field has up to a specified number of integer and fraction digits.                                 |
| `@DecimalMin`                                          | Ensures that the annotated field is a number with a value no less than the specified minimum, allowing for decimal points.    |
| `@DecimalMax`                                          | Ensures that the annotated field is a number with a value no greater than the specified maximum, allowing for decimal points. |
# Regular Expressions And Pattern Matching
- Regular expressions are typically used with the `@Pattern` annotation in java bean validation to restrict input values to match the specified pattern generated by the expression.

**An example of regular expression:**
```java
@Pattern(regexp = "^(ADMIN|USER)$", message = "Role must be either ADMIN or USER")
private String role;
```
- `^` - asserts the start of the String.
- `(ADMIN|USER)` - Matches either the exact string ADMIN or USER.
- `$` - asserts the end of the string.

This implies that the input must be exactly "ADMIN" or "USER".
## Rules For Creating Regular Expressions
- To create your own **regular expressions** (regex), you need to follow a set of syntax rules and conventions that define how patterns are constructed and interpreted.
### Literal Characters
- Characters match themselves.

**For example;**
- Regex: `cat`
- Matches: `"cat"` in `"concatenate"` or `"my cat is cute"`.
### Meta-Characters (Special Characters)
Some characters have special meaning in `regex`.
- `.` (dot): Matches any single character except newline.
- `^`: Anchors the match at the start of the string.
- `$`: Anchors the match at the end of the string.
- `*`: Matches zero or more of the preceding element.
- `+`: Matches one or more of the preceding element.
- `?`: Matches zero or one of the preceding element.
- `|`: Acts as a logical OR between expressions.
- `[]`: Denotes a character class (set of characters).
- `()` : Groups expressions or captures matched text.
- `\`: Escapes a special character to treat it as a literal.

**Examples:**
- Regex: `a.c` matches `"abc"`, `"a3c"`, `"a-c"` in `"a-c"`.
- Regex: `^abc$"` matches the exact string `"abc"`.
### Character Classes
- `[abc]` matches any one of "a", "b", or "c".
- `[a-z]` matches any lowercase letter.
- `[^abc]` matches any character except "a", "b", or "c".

**Examples:**
- Regex: `[aeiou]` matches any vowel in `"hello"` (matches `"e"` and `"o"`).
- Regex: `[0-9]` matches any single digit in `[a1b2c3]`.
### Predefined Character Classes
- `\d`: Any digit (0-9).
- `\D`: Any non-digit.
- `\w`: Any word character (letter, digit, or underscore).
- `\W`: Any non-word character.
- `\s`: Any whitespace character.
- `\S`: Any non-whitespace character.

**Examples:**
- Regex: `\d+` matches `123` in `abc123xyz`. The `+` quantifier enables one or more digits to be matched.
- Regex: `\w+` matches `hello` in `hello world`.
- Regex: `\s` matches white space in `a b`. 
### Quantifiers
- `*`: Zero or more times.
- `+`: One or more times.
- `?`: Zero or one time.
- `{n}`: Exactly n times.
- `{n,}`: At least n times.
- `{n,m}`: Between n and m times.

**Examples:**
- Regex: `ab*` matches `"a"`, `"ab"`, `"abb"`, `"abbb"`.
- Regex: `[0-9]+` matches `"123"`, `"456"` in `"abc123xyz456"`.
- Regex: `a[2,4]` matches `"aa"`, `"aaa"`, `"aaaa"`.
### Anchors
- `^`: Start of string.
- `$`: End of string.

**Examples:**
- Regex: `^Hello` matches `"Hello world"` but not `"A Hello world"`.
- Regex: `wolrd$` matches `"Hello world"`.
### Grouping And Capturing
- `(abc)`: Groups `"abc"` as a single unit.
- `(?:abc)`: Non-capturing group (groups but does not capture).

**Examples:**
- Regex: `(cat|dog)` matches `"cat"` or `"dog"` in `"my cat"` or `"my dog"`.
- Regex: `(ab)+` matches `"ab"`, `"abab"`, `"ababab"` in `"ababab"`.
### Alternation (OR)
- `a|b`: Matches either "a" or "b".

**Examples:**
- Regex: `yes|no` matches `"yes"` or `"no"` in `"yes, I agree"` or `"no, I don't"`.
### Escaping Special Characters
- Use `\` before a metacharacter to match it literally.
- **For example,**  `\.` matches a literal dot in `file.txt`.