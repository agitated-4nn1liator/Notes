- Annotations in Java are a form of metadata that can be added to source code elements like classes, methods, fields, parameters, and packages. 
- They provide additional information about the program to the compiler, development tools, or the runtime environment without directly affecting the execution logic of the program itself.
# Defining A Custom Annotation
We can define a custom annotation using the `@inteface` keyword:
- The `@interface` keyword is used to define custom annotations which are a form of metadata that can be added to the Java code.

**Basic syntax of an Annotation:**
```java
public @interface MyAnnotation {
	// define elements
	String value() default "default";
	int number() default 1;
}
```
- Inside the annotations, you can define methods (called elements) that can accept values when the annotation is applied.
- These methods can have default values, and if not provided during usage, the default values apply.
# Pre-defined Annotations In Java
- `@Override`: Used to indicate that a method overrides a method of the super-class.
- `@Deprecated`: Marks a method or class as outdated.
- `@SuppressWarnings`: Instructs the compiler to suppress specific warnings.
# Retention Policies
Annotations can have different retention policies, deciding whether they are retained at runtime or just at compile-time.
- `@Retention(RetentionPolicy.SOURCE)`: The annotation is only present in the source code and is discarded in the `.class` file. Used mainly for compiler tools.
- `@Retention(RetentionPolicy.Class)`: The annotation is retained in the compiled `.class` file but is not available at runtime.
- `@Retention(RetentionPolicy.RUNTIME)`: The annotation is retained in the `.class` file and is available at runtime via reflection. (See [[Reflection API]])

**Example of a runtime annotation:**
```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
public @interface MyRuntimeAnnotation {
    String description();
}

public class MyClass {

    @MyRuntimeAnnotation(description = "This is a custom annotation")
    public void myMethod() {
        // method code
    }
}
```

**Using reflection, we can retrieve the annotation at runtime:**
```java
import java.lang.annotation.Annotation;
import java.lang.reflect.Method;

public class Test {
    public static void main(String[] args) throws Exception {
        Method method = MyClass.class.getMethod("myMethod");
        if (method.isAnnotationPresent(MyRuntimeAnnotation.class)) {
            MyRuntimeAnnotation annotation = method.getAnnotation(MyRuntimeAnnotation.class);
            System.out.println("Description: " + annotation.description());
        }
    }
}
```
# Meta Annotations
- These are annotations that apply to other annotations and not on program elements like classes or methods. 
- They are used to provide additional information about how an annotation should be used.

**Common Meta annotations:**
- `@Target`: Specifies the element types(such as class, method, or field) where the annotated annotation can be used.
- `@Retention`: Defines the annotations visibility (SOURCE, CLASS, or RUNTIME).
- `@Inherited`: Indicates whether the annotation should be inherited by subclasses of the annotated class.
- `@Documented`: Specifies that the annotation should be included in the Javadoc documentation.

