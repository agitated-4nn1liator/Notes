- Anonymous classes in java are a way to make your code more concise by allowing you to declare and instantiate the class at the same time.
- They are similar to local classes but they do not have a name.
- They are ideal for a single use purpose.

**What Are Anonymous Classes?**
- They are expressions, meaning you define an anonymous class as part of another expression, unlike local classes which are class declarations.
- Their syntax is similar to invoking a constructor, but with a class definition contained within a block of code.

**When to Use Them?**
- Use them when you need a local class only once.
- They are **ideal for implementing an interface that contains two or more methods**. If an interface has only one method, a lambda expression can often be used instead.

**Syntax And Declaration:** An anonymous class expression consists of the following:
- The `new` operator.
- The name of the interface to implement or the class to extend.
- Parentheses containing arguments to a constructor, just like a normal class instance creation expression. When you implement an interface, there is no constructor, so you use an empty pair of parentheses.
- A body, which is a class declaration body. **Method declarations are allowed in the body, but statements are not**.
- Since an anonymous class definition is an expression, it must be part of a statement. This explains why there's a semicolon after the closing brace of the anonymous class definition.

**Example implementation:**
```java
public class AnonymousClassExample {
    public static void main(String[] args) {
        // Creating an anonymous class implementing Runnable interface
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                System.out.println("Running in an anonymous class!");
            }
        };

        // Executing the run method
        runnable.run();
    }
}
```
# Accessing Variables And Members
The rules for accessing variables and members of an anonymous class are as follows:
- An **anonymous class has access to the members of its enclosing class**.
- An **anonymous class can only access local variables that are `final` or effectively final**. This is because the variable is copied, not referenced. This avoids potential bugs caused by changes to variables that are no longer in scope.
- Similar to nested classes, declaring a type (like a variable) within an anonymous class will shadow any other declarations with the same name in the enclosing scope.
# Restrictions and capabilities
Anonymous classes have certain restrictions and capabilities regarding their members.
- You **cannot declare static initializers or member interfaces** in an anonymous class.
- An anonymous class can have **static members, provided they are constant variables**.
- You **cannot declare constructors** in an anonymous class.

However, anonymous classes allow the declaration of the following:
- Fields
- Extra methods (even if they don't implement any methods of the super-type)
- Instance initializers
- Local classes
# Use Cases
- Anonymous classes in Java are commonly used in situations where you need to provide a short implementation of an interface or abstract class, usually for **one-time use**. 
- They help you avoid writing a full-blown class when only a quick implementation is needed.
## Event Handling In GUIs
- Used extensively in Java GUI frameworks like **Swing** and **JavaFX** to handle events such as button clicks.

**For example;**
```java
button.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        System.out.println("Button clicked!");
    }
});
```
## Custom Comparator In Sorting
- Use an anonymous class to define custom comparison logic for sorting collections..

**For example;**
```java
List<String> names = Arrays.asList("John", "Alice", "Bob");
Collections.sort(names, new Comparator<String>() {
    public int compare(String a, String b) {
        return b.compareTo(a); // descending order
    }
});
```
## Thread Creation
- Quickly define the behavior of a thread without creating a named class.

**For example;**
```java
Thread t = new Thread(new Runnable() {
    public void run() {
        System.out.println("Thread running!");
    }
});
t.start();
```
## Implementing Abstract Methods
- If a class extends an abstract class (See [[Object Oriented Programming in JAVA#Abstract Class]]), you can use an anonymous class to implement the abstract methods right away.

**For example;**
```java
AbstractList<String> myList = new AbstractList<String>() {
    private String[] data = {"one", "two", "three"};

    public String get(int index) {
        return data[index];
    }

    public int size() {
        return data.length;
    }
};
```
## Callbacks / Functional APIs
- Anonymous classes are handy when using APIs that expect interfaces for **callbacks or plugin-like behavior**.

**For example;**
```java
doSomething(new Callback() {
    public void onSuccess(String result) {
        System.out.println("Success: " + result);
    }

    public void onError(Exception e) {
        e.printStackTrace();
    }
});
```
