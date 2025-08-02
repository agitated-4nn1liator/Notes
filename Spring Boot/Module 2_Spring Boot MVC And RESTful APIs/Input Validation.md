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

| **Annotation**                                                    | **Description**                                                                                                                                                                                                                                                                                                             |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@NotNull(message = "message")`                                   | Ensures that the annotated field is not null.                                                                                                                                                                                                                                                                               |
| `@NotEmpty`                                                       | Ensures that the annotated field is not null and its length is greater than 0. (For collections, arrays and strings)                                                                                                                                                                                                        |
| `@NotBlank`                                                       | Ensures that the annotated string is not null and its trimmed length (length after removing blank spaces) is greater than 0.                                                                                                                                                                                                |
| `@Size(min = <int>, max = <int>, message = "message")`            | Validates that the annotated element's size falls within the specified range.                                                                                                                                                                                                                                               |
| `@Max(value = <int>, message = "message")`                        | Ensures that the annotated element is a number with a value no greater than the specified maximum.                                                                                                                                                                                                                          |
| `@Min`                                                            | Ensures that the annotated element is a number with a value no lesser than the specified maximum.                                                                                                                                                                                                                           |
| `@Email`                                                          | Validates that the annotated string is a valid email address.                                                                                                                                                                                                                                                               |
| `@Pattern(regexp = "^(ADMIN\|USER)$")`                            | Validates that the annotated string matches the specified regular expression. In this case, either ADMIN or USER.                                                                                                                                                                                                           |
| `@Positive`                                                       | Ensures that the annotated element is a positive number (strictly greater than zero).                                                                                                                                                                                                                                       |
| `@PositiveOrZero`                                                 | Ensures that the annotated element is a positive number or zero.                                                                                                                                                                                                                                                            |
| `@Negative`                                                       | Ensures that the annotated element is a negative number (strictly less than zero).                                                                                                                                                                                                                                          |
| `@NegativeOrZero`                                                 | Ensures that the annotated element is a negative number or zero.                                                                                                                                                                                                                                                            |
| `@Past`                                                           | Ensures that the annotated date or calendar value is in the past.                                                                                                                                                                                                                                                           |
| `@PastOrPresent`                                                  | Ensures that the annotated date or calendar value is in the past or present.                                                                                                                                                                                                                                                |
| `@Future`                                                         | Ensures that the annotated date or calendar value is in the future.                                                                                                                                                                                                                                                         |
| `@FutureOrPresent`                                                | Ensures that the annotated date or calendar value is in the future or present.                                                                                                                                                                                                                                              |
| `@Digits(integer = <int>, fraction = <int>, message = "message")` | Ensures that the annotated field has up to a specified number of integer and fraction digits. Here, the integer parameter defines the maximum number of digits allowed in the integral part of the number and fraction parameter defines the maximum number of digits allowed in the decimal part of the number(inclusive). |
| `@DecimalMin`                                                     | Ensures that the annotated field is a number with a value no less than the specified minimum, allowing for decimal points.                                                                                                                                                                                                  |
| `@DecimalMax`                                                     | Ensures that the annotated field is a number with a value no greater than the specified maximum, allowing for decimal points.                                                                                                                                                                                               |
| `@AssertTrue`                                                     | Ensures that the annotated `boolean` field is true.                                                                                                                                                                                                                                                                         |
| `@AssertFasle`                                                    | Ensures that the annotated `boolean` field is false.                                                                                                                                                                                                                                                                        |
| `@Valid`                                                          | Validates the associated object recursively (applies bean validation to nested objects).                                                                                                                                                                                                                                    |
| `@Null`                                                           | Validates that the annotated element must be null.                                                                                                                                                                                                                                                                          |
| `@length`                                                         | Validates that the value of annotated string is between the specified minimum and maximum (inclusive).                                                                                                                                                                                                                      |
| `@Range`                                                          | Validates that the numeric value lies within the specified minimum and maximum range (inclusive).                                                                                                                                                                                                                           |
| `@CreditCardNumer`                                                | Checks if the specified number is a valid credit card number.                                                                                                                                                                                                                                                               |
| `@URL`                                                            | Validates that the annotated string is a valid URL format.                                                                                                                                                                                                                                                                  |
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
# Custom Annotations For Input Validation
We can create our own custom annotations for input validation. 
The process of creating a custom annotation remains the same as in core java. (See [[Annotations In JAVA]]). But after creating a custom annotation, we need a validator class to perform validation on the fields or methods the annotation is applied to.

**For example;**
The following is a code for custom annotation (`EmployeeRoleValidation`) which uses the `EmployeeRoleValidator` class to perform the validation logic.
```java
package com.module2.springBootWebTutorial.springBootWeb.annotations;  
  
import jakarta.validation.Constraint;  
import jakarta.validation.Payload;  
  
import java.lang.annotation.ElementType;  
import java.lang.annotation.Retention;  
import java.lang.annotation.RetentionPolicy;  
import java.lang.annotation.Target;  
  
@Retention(RetentionPolicy.RUNTIME)  
@Target({ElementType.FIELD, ElementType.PARAMETER})  
@Constraint(validatedBy = {EmployeeRoleValidator.class})  
public @interface EmployeeRoleValidation {  
    String message() default "Role can either be USER or ADMIN";  
  
    Class<?>[] groups() default {};  
    Class<? extends Payload>[] payload() default {};  
}
```

`EmployeeRoleValidator` class contains the following logic:
```java
package com.module2.springBootWebTutorial.springBootWeb.annotations;  
  
import jakarta.validation.ConstraintValidator;  
import jakarta.validation.ConstraintValidatorContext;  
  
import java.util.List;  
  
public class EmployeeRoleValidator implements ConstraintValidator<EmployeeRoleValidation, String> {  
  
    @Override  
    public boolean isValid(String inputRole, ConstraintValidatorContext constraintValidatorContext) {  
        List<String> roles = List.of("USER", "ADMIN");  
        return roles.contains(inputRole);  
    }  
}
```
## Meta Annotations Used For Creating The Custom Annotation
### `@Retention`
- It tells the Java compiler and JVM how long the annotation should be **retained**—that is, whether it should be discarded at compile time, kept in the class file, or be available at runtime.

**Syntax:**
```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
public @interface MyAnnotation {
    // elements
}
```

**Retention Policies:**
The `@Retention` annotation takes one of the constants from the `java.lang.annotation.RetentionPolicy` `enum`:

| **Retention Policy** | **Description**                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------- |
| `SOURCE`             | Annotation is only present in the source code and is discarded in the `.class` file.        |
| `CLASS` (default)    | Annotation is recorded in the `.class` file but is not available at runtime.                |
| `RUNTIME`            | Annotation is retained in the `.class` file and is available at runtime through reflection. |
### `@Target`
- It indicates the contexts in which an annotation interface is applicable.
- It specifies the declaration contexts and type contexts where the annotation interface can be used.
- These contexts are defined by the `enum` constants of `ElementType`.

> The `@Target` annotation is itself a meta-annotation.

**Behavior based on presence:**
- If `@Target` is not present on the annotation interface `T`, then the annotation can be used as a modifier for any declaration.
- If `@Target` is present, then the compiler enforces the usage restrictions indicated by the `ElementType` `enum` constants specified in it.

**Illegal Use:**
- To use a single `ElementType` enumeration more than once within a `@Target` annotation will result in a compile-time error.
- **For example,** `@Target(ElementType.FIELD, ElementType.METHOD, ElementType.FIELD)` would be illegal.
#### `ElementType` Enumeration
- `@Target` takes only a single argument which can contain one or more constants form `ElementType` enumeration.

| **`ElementType`** | **Where the annotation can be used**               |
| ----------------- | -------------------------------------------------- |
| `TYPE`            | Classes, interface, `enums`, or annotations        |
| `FIELD`           | Fields (member variables)                          |
| `METHOD`          | Methods                                            |
| `PARAMETER`       | Parameters of a method or constructor              |
| `CONSTRUCTOR`     | Constructors                                       |
| `LOCAL_VARIABLE`  | Local variables inside methods                     |
| `ANNOTATION_TYPE` | Other annotation types (meta-annotation)           |
| `PACKAGE`         | Package declarations                               |
| `TYPE_USE`        | Anywhere a type is used (advanced, e.g., generics) |
| `MODULE`          | Java 9+ module declarations                        |
**Examples:**
- Applying a single target:
```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
public @interface LogExecution {
}
```
- Applying multiple targets:
```java
@Target({ElementType.METHOD, ElementType.CONSTRUCTOR})
public @interface MyAnnotation {
}
```
### `@Constraint`
- It is also a meta-annotation in java, used specifically in bean validation framework.
- Its primary purpose is to mark another annotation as being a bean validation constraint.
- The logic for how to validate the annotated element is **delegated** to a validator class — specified via the `validatedBy` attribute.
- While creating a custom validation annotation, the annotation must be annotated with `@Constraint` annotation. This signifies to the bean validation framework that the annotated interface is intended to be a validation constraint.

**As a meta-annotation:**
- `@Constraint` itself is annotated with `@Target(ElementType.ANNOTATION_TYPE)` and `@Retention(RetentionPolicy.RUNTIME)`.
- This implies that the `@Constraint` can only be applied to other annotations, making it a meta-annotation.

**Required elements for constraint annotation:**
Any annotation marked with the `@Constraint` annotation must host the following attributes:
1. `String message() default "default message";`
	- This provides the error message that will be used if the validation fails.

2. `Class<?>[] goups() default {};`
	- This allows users to customize the validation groups to which the constraint applies.

3. `Class<? extends Payload>[] payload() default {};`
	- This is for extensibility purposes.
#### `validatedBy` Element
- The `@Constraint` element has a required element named `validatedBy`.
- This element takes an array of `ConstraintValidator` classes which contain the actual logic for validating the constraint.
- `ConstraintValidator` classes referenced in `validatedBy` **must reference distinct target types** for a given `ValidationTarget`. If two `ConstraintValidator`s refer to the same type, an exception will occur.

**For example;**
```java
@Constraint(validatedBy = {Validator.class})
```
## Validator Class
- The validator class contains the logic to perform validation on the custom validation annotations to which they are applied using the `@Constraint` meta-annotation.
- These classes implement `jakarta.validation.ConstraintValidator<A extends Annnotation, T>`
- They need to override the `isValid()` method that holds the actual validation logic.
### `ConstraintValidator` Interface
**Definition:** `public interface ConstraintValidator<A extends Annotation, T>`
- Defines the logic to validate a give constraint A for a given object type T.
#### Method Summary
`void initialize(A constraintAnnotation)`
- Initializes the validator in preparation for `isValid(Object, ConstraintValidatorContext)` calls.
****
`boolean isValid(T value, ConstraintValidatorContext context)`
- Implements the validation logic.
