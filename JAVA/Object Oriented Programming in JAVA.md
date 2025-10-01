- OOP is a programming paradigm that organizes software design around data, or objects rather than function or logic.
- This approach allows developers to model real-world entities and their interactions through classes and objects, promoting code reusability, scalability, and maintainability.
- The 4 main concepts of OOP are - Abstraction, Encapsulation, Inheritance and Polymorphism.

**Benefits of OOP:**
- **Modularity:** A large code can be divided into separate modules or classes, making it easier to manage.
- **Reusability:** Classes can be reused across different programs or projects.
- **Flexibility:** Changes in one part of the code can be reflected throughout the application without any major rewrites.
- **Maintainability:** Code is easier to maintain and update due to its organized structure.
# Classes
- A class is a blueprint for creating objects.
- It defines properties(attributes) and methods(functions) that the created objects will have.
- There are pre-defined classes as well as user-defined classes.
- In JAVA, classes can be public or default. However, they can not be private or protected.

|                  | **private** | **protected** | **public** | **default** |
| ---------------- | ----------- | ------------- | ---------- | ----------- |
| **Class**        | No          | No            | Yes        | Yes         |
| **Nested Class** | Yes         | Yes           | Yes        | Yes         |
| **Constructor**  | Yes         | Yes           | Yes        | Yes         |
| **Method**       | Yes         | Yes           | Yes        | Yes         |
| **Field**        | Yes         | Yes           | Yes        | Yes         |

**Example of classes in java:**
```java
public class Car {
	// Attributes
	private String color;
	private String model;
	private int year;

	// Constructor
	public Car(String color, String model, int year) {
		this.color = color;
		this.model = model;
		this.year = year;
	}

	// Method to display the car details
	public void displayDetails() {
		System.out.println("Car color: " + color);
		System.out.println("Car model: " + model);
		System.out.println("Car year: " + year);
	}
}
```

> In java, by convention, the names of classes start with a capital letter. For example, `Car`, `Class`, `Student`, etc.
> It is also a good practice to declare all classes after the `public class` in the program that contains the main method.
# Objects
- An object is an instance of a class.
- It encapsulates both attributes and behavior(methods).
- When a class is defined, no space is allocated in the memory until an object is created.
- Each object has its own states(values of its attributes) and behavior.

**Example of an Object in java:**
```java
public class Main {
	public static void main(String[] args) {
		Car car = new Car("Red", "Camry", 2020);
		car.displayDetails();
	}
}
```

> In java, by convention, the names of objects start with small letters. For example, `car`, `object`, `student`, etc.
> In java, objects are created on the heap.

## Referencing a parent class using a child object
In java, we can reference the parent class using the child object.
Consider the following scenario:
```text
Vehicle -> Parent class
Car     -> Child class of Vehicle
```

```java
Vehicle v = new Car();  // Correct
Car c = new Vehicle(); // Incorrect
```
In the above case, `v` is an object of Car but is referenced by the `Vehicle` class. As such, it can access only the properties and methods available to the Vehicle class. The members of the child class will not be accessed, if they are declared only in the child class. Along with that, it also can not access the private members.
>[!Note]
>In java, if a child class is referenced by a parent class variable, it can access the methods and properties of the child class only if those methods and properties are inherited from the parent class or are declared within the parent class itself.
>We can not access the variables or methods declared in the child class itself.
# Encapsulation
- Encapsulation is defined as the **wrapping of data and methods under a single unit**, typically a class.
- It enhances data security and also promotes modularity and maintainability in software design.
- It also implements data hiding.
## Bundling of Data and Methods
- Encapsulation combines both data and methods that operate on that data within a single cohesive unit called a class.
- This encapsulation of data and its methods allows the class to control how that data is accessed and modified.
- It ensures that internal state of the object remains consistent and valid.
## Data Hiding
- Data hiding is one of the primary benefits of encapsulation.
- By controlling the access to the data members of the class, encapsulation prevents unauthorized parties from directly accessing and modifying the data members of the class.
- This is primarily done by declaring the data members as private which makes them accessible only within the class itself.
## Data Hiding And Abstraction
**Abstraction**
- It is the process of simplifying complex reality by modelling classes based on essential features while hiding unnecessary details.
- It focusses on exposing only the necessary details to the user, allowing them to interact with the system without needing them to understand the internal workings or the implementation details of the system.
- In java, abstraction can be achieved through abstract classes and interfaces.

**Data Hiding:**
- It is technique used to restrict the access to certain details of an object's state.
- It involves encapsulating the data within a class and restricting its access using certain access modifiers like `private`, or `protected`.
- This ensures that data is hidden from any unauthorized access or modifications.

**Key Differences:**

| **Feature**        | **Abstraction**                                                               | **Data Hiding**                                                 |
| ------------------ | ----------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Purpose**        | To hide complex implementation details and expose only the essential details. | To protect data from unauthorized access and modifications.     |
| **Focus**          | Observable behavior of an object, what an object does.                        | Internal state of an object, how data is stored and accessed.   |
| **Implementation** | Achieved using abstract classes and interfaces.                               | Achieved using access modifiers like `private` and `protected`. |
| **Visibililty**    | Provides a simplified view of the system's functionality.                     | Restricts direct access to data members of the class.           |
| **Use Case**       | Used when designing user-defined data types that model real-world entities.   | Used to ensure data integrity and security within a class.      |
# Access Modifiers / Specifiers
- Access modifiers are keywords that define the visibility and accessibility of classes, methods, variables, and constructors within an application.
- They play a crucial role in encapsulation of data by controlling the visibility and accessibility of data in the program.
- Java provides 4 primary access modifiers - `default`, `public`, `protected`and `private`.
## Public Access Modifier
- The `public` access modifier allows the class, method, or variable to be accessible from any other class in the program regardless of the package.
- It is used for methods and variables that need to be accessed universally in the program.
## Private Access Modifier
- The `private` access modifier restricts the access to the members of the class to within the class only.
- This means that the class members can be accessed within the class only and no other class can access these members directly.
- It is commonly used to protect sensitive data from being accessed or modified outside the class.
## Protected Access Modifier
- It restricts access to the class members within the package and by the subclasses regardless of the package.
- This modifier is useful when you want to allow subclasses to inherit and use certain methods and properties while still restricting the access from other classes outside the package.
## Default (Package-Private) Access Modifier
- If no access modifier is explicitly specified, default modifier is automatically applied to the class members.
- It restricts the access to the class members within classes of the same package.
- This means that the data members will not be accessible by classes outside the package.

| **Access Modifier** | **within class** | **within package** | **outside package by subclass only** | **outside package** |
| ------------------- | ---------------- | ------------------ | ------------------------------------ | ------------------- |
| **Private**         | Yes              | No                 | No                                   | No                  |
| **Default**         | Yes              | Yes                | No                                   | No                  |
| **Protected**       | Yes              | Yes                | Yes                                  | No                  |
| **Public**          | Yes              | Yes                | Yes                                  | Yes                 |
# Getters and Setters
**Get:** to return/fetch the value
**Set:** to modify/specify the value
`this` - this keyword is used to refer to the current object

**Getters:**
- It is also known as an accessor method.
- It retrieves the value of a private instance variable.
- By convention, getter methods should start with the prefix `get`. For example, `getValue()`.

**Getter example:**
```java
public class Vehicle {
	private String color;

	//Getter method
	public getColor() {
		return color;
	}
}
```
**Setters:**
- It is also known as a mutator function.
- It sets or updates the value of a private instance variable.
- By convention, setter methods should start with a prefix `set`. For example, `setColor()`.

**Setter example:**
```java
public class Vehicle {
	private String color;

	// Setter method
	public setColor(String color) {
		this.color = color;
	}
}
```
# Constructors
Constructor is a special method which is invoked automatically at the time of object instantiation.
It's primary role is to initialize the newly created object, setting initial values for its attributes.
- Constructors have the same name as class or structure.
- They do not have a return type.
- They are only called once at the time of object instantiation.
- Memory allocation for the object happens when the constructor for that class is called.
- You can also define multiple constructors in a class with different parameters. This is known as constructor overloading, which is a type of polymorphism.
## Types Of Constructors
### Default Constructor
- A default constructor is a constructor that does not take any parameters.
- If there are no explicit constructors defined in the class, java automatically provides a default constructor at the time of object instantiation which initializes all the attributes to their default values, for example `0` for integers and `null` for objects.

> [!Note]
> If you have an explicit constructor in the class which is not default, then java won't provide any default constructor.
> If you wish to also have a default constructor along with the defined constructor, you will also have to specify a default constructor in the class as well.

**For example:**
```java
class DemoClass {
	DemoClass() {
		System.out.println("This is a default constructor")
	}
}
```
### Parameterized Constructor
- A parameterized constructor allows you to pass parameters at time of object creation.

**For example:**
```java
public class Car {
    String model;

    // Parameterized constructor
    public Car(String model) {
        this.model = model;
    }
}

// Usage
Car myCar = new Car("Toyota");
```
### Copy Constructor
- A copy constructor creates a new object as a copy of an existing object.
- It takes an instance of the same class as an argument and initializes the new object's attributes with the values from the provided object.

**For example:**
```java
public class Car {
    String model;
    // Copy constructor
    public Car(Car car) {
        this.model = car.model;
    }
}

// Usage
Car originalCar = new Car("Honda");
Car copiedCar = new Car(originalCar);
```
#### Shallow And Deep Copy
**Consider the following scenario:**
```java
public class Main {
	public static void main(String[] args) {
		Student s1 = new Student();
		s1.marks[0] = 100;
		s1.marks[1] = 90;
		s1.marks[2] = 80;

		// Calling a copy constructor
		Student s2 = new Student(s1);

		// Changing the value of s1.marks[2] after it has been copied to s2
		s1.marks[2] = 100;
		// Printing the value of s2
		for(int i = 0; i < 3; i++) {
			System.out.println(s2.marks[i]);
		}
	}
}

class Student {
	int[] marks;
	Student() {
		marks = new int[3];
	}
	// Shallow constructor
	Student(Student s1) {
		marks = new int[3];
		this.marks = s1.marks;
	}
	//Deep Constructor
	// Student(Student s1) {
		// marks = new int[3];
		// for(int i = 0; i < 3; i++) {
		// this.marks[i] = s1.marks[i];
		// }
	// }
}
```
The output of the above code will be:
```shell
100
90
100
```
However, since we changed the value of `s1.marks[2]` after its assignment to s2, the value should not have changed in s2.
But this is not true, since we copied the reference of the values of array elements in the copy constructor. 
So, when the value of `s1` changed, value of `s2` did as well.
![[shallowCopy.png | center | 500]]
##### Shallow Copy
- A shallow copy creates a new object but does not create copies of objects referenced by the original object.
- Instead, the references to those objects are copied.
- This means changes to one object's parameters reflect on the copied object.
##### Deep Copy
- A deep copy creates a new object and recursively copies all object referenced by the original object.
- This ensures that changes to the copied object do not affect the original.
##### Lazy Copy
- It is also known as lazy initialization or lazy loading.
- It refers to delaying the copying of an object or its data until it is actually needed.
- This approach can optimize performance by avoiding unnecessary copying operations until they are required.
- It can be defined as a combination of both shallow and deep copy.

**Working:**
- At initial state, shallow copy technique is used.
- A counter is also used to keep a track on how many objects share the data.
- When the program wants to modify the original object, it checks whether the object is shared or not.
- If the object is shared, then the deep copy mechanism is initiated.
## Constructor Overloading
- Constructor overloading allows a class to have multiple constructors with different parameter lists at the same time.
- This enables flexibility in initializing objects with different sets of data.

**For example:**
```java
public class Rectangle {
    int length;
    int width;

    // Default constructor
    public Rectangle() {
        length = 1;
        width = 1;
    }

    // Parameterized constructor
    public Rectangle(int l, int w) {
        length = l;
        width = w;
    }
}

// Usage
Rectangle rect1 = new Rectangle(); // Calls default constructor
Rectangle rect2 = new Rectangle(5, 10); // Calls parameterized constructor

```
# Destructors And Garbage Collector
- Destructor is a special method that is invoked automatically when an object goes out of scope or is explicitly destroyed.
- JAVA has garbage collector that performs clean up operations instead of a destructor.
- Like destructor, garbage collector is also invoked automatically when it is needed.
## Garbage Collection Mechanism
**Automatic Memory Management:**
Java's garbage collector runs as a separate thread and periodically checks for objects that are no longer referenced.
After said objects are found they are destroyed and the memory is freed.
**Finalization:**
Although java doesn't have destructors, it does have `finalize()` method that can be overridden to include the cleanup code.
However, the invocation of `finalize()` is not guaranteed, making it less reliable than destructors in other languages.
## Garbage Collector's Characteristics
**Non-Deterministic:** The timing of garbage collector and finalization is not predictable, unlike destructors in other languages where they are called immediately after the object goes out of scope.
**Resource Management:** Developers are encouraged to use try-with-resources constructors for managing resources. They ensure that resources are released timely without relying on finalization.
# Inheritance
Inheritance is when properties and methods of a base class are derived on to a derived class.
![[inheritance-in-java.png | center]]
- Base classes are also known as parent class or superclass.
- Derived classes are also known as child class or subclass.

**Syntax:**
In java, inheritance is implemented using the `extends` keyword. The subclass inherits all non-private members of the superclass.

**Example of inheritance in java:**
```java
public class _02_inheritanceBasics {
  public static void main(String[] args) {
    Monkey monkey = new Monkey();
    monkey.breathes(); // inherited methods
    monkey.eats(); // inherited methods
    monkey.climbs();
  }
}

class Animal {
  public void breathes() {
    System.out.println("Breathes");
  }
  public void eats() {
    System.out.println("Eats");
  }
}

class Monkey extends Animal {
  public void climbs() {
    System.out.println("Climbs");
  }
}
```
The output of the above code will be:
```shell
Breathes
Eats
Climbs
```
> When we instantiate a child class, the constructor of parent class is called first and after that the constructor of the child class is called.
## Types of Inheritance
### Single Level Inheritance
In single level inheritance, one base class inherits from a single super class.
![[inheritance-in-java.png | center]]
**For example:**
```java
class Animal{}
class Dog extends Animal {}
```
### Multilevel Inheritance
In multilevel inheritance, a subclass acts as a superclass for another subclass.
![[multilevel-inheritance.png | center]]
**For example:**
```java
class Animal {}
class Dog extends Animal {}
class Labrador extends Dog {}
```
### Hierarchical Inheritance
Multiple subclasses derive from the same superclass.
![[hierarchical-inheritance.png | center]]
```java
class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}
```
### Hybrid Inheritance
In hybrid inheritance, multiple types of inheritance are followed together.
![[hybrid-inheritance.png | center]]
### Multiple Inheritance
In multiple inheritance, a single derived class can inherit properties and methods from multiple parent classes.
![[multiple-inheritance.png | center | 500]]
#### Problems with Multiple Inheritance
**Diamond Problem:**
- It happens when a class inherits from multiple classes that have a common ancestor.
- This results in the parent of the derived class having the copies of the same methods and/or properties.
- It gives rise to ambiguity in the code.
![[diamond-problem.png | center | 400]]
**Complexity:**
Using multiple inheritance makes the code more complex and gives rise to a more complex class hierarchy.
**Java Doesn't support multiple inheritance to avoid complexity and ambiguity.**
- *Design Philosophy:* To avoid any unnecessary complexity, java disapproves of multiple inheritance. This makes the class hierarchy simpler.
- *Diamond Problem:* Not supporting multiple inheritance avoids the diamond problem to ever arise.
> [!Note]
> **Multiple Inheritance**
> - Multiple inheritance allows a single subclass to be derived from more than one parent class.
> - Java does not support multiple inheritance through classes to avoid ambiguity.
> - However, it can be achieved through implementing interfaces.

#### Alternatives for Multiple Inheritance
**Interfaces:**
- We can implement interfaces in java to achieve a similar result as that of multiple inheritance.
- However, it doesn't create the problems that multiple inheritance does.
- In java, we a class can implement multiple interfaces at once in the following way: 
`class MyClass implements Interface1, Interface2 {}`

**[[Composition Over Inheritance]]:**
- Java encourages the use of compositions instead of relying on complex inheritance and class hierarchies.
- This approach enables developers to implement complex relationships using simpler objects rather than relying on a complex inheritance hierarchy.
# Polymorphism
- It means many forms.
- It allows a specific routine to use variables of different types at different times allowing a data to be processed in multiple forms.
## Types of Polymorphism
There are mainly 2 types of polymorphism:
## Compile-Time Polymorphism
- It is also referred to as static binding.
- The method to be executed is determined at compile time.
- It is achieved by method overloading.

**Method Overloading:**
- Multiple functions with same name but differ in the number, types and order of parameters.
- The return type of the method doesn't affect the overloading, it can remain same or different.

For example,
```java
public class _04_methodOverloading {
  public static void main(String[] args) {
    Calculator calculator = new Calculator();
    int num1 = 10;
    int num2 = 20;
    int num3 = 30;
    float num4 = 22.1f;
    float num5 = 10.1f;

    System.out.println(calculator.sum(num1, num2));
    System.out.println(calculator.sum(num1, num2, num3));
    System.out.println(calculator.sum(num4, num5));
  }
}

class Calculator {
  int sum(int num1, int num2) {
    return num1 + num2;
  }
  int sum(int num1, int num2, int num3) {
    return num1 + num2 + num3;
  }
  float sum (float num1, float num2) {
    return num1 + num2;
  }
}
```
The output of the above code will be:
```Shell
30
60
32.2
```
## Run-Time Polymorphism
- It is also referred to as dynamic binding.
- The method to be executed is determined at runtime.
- It is achieved by Method Overriding, in which the subclass provides a different implementation of a method already defined in the superclass.

**Method Overriding:**
- Parent and child classes contain methods with same signature but they have different implementation.
- It allows the child class to modify the behavior of a method defined by the superclass.
- The access level of the overriding method in the child class can remain same or more permissive than the method in the superclass.
- Private methods can not be overridden as they are not accessible outside the class.
- Although not mandatory, it is a good practice to include `@override` annotation before overriding the method. This helps compiler check if the method is indeed being overridden and can catch errors if the method signature doesn't match.
- Static methods can not be overridden as they are associated with the class instead of the object. However, they can be hidden.
- If a method is declared final in the superclass, it can not be overridden in the subclass.

For example,
```java
public class _05_methodOverriding {
  public static void main(String[] args) {
    AnimalDemo2 animalDemo2 = new AnimalDemo2();
    animalDemo2.eat();

    Deer deer = new Deer();
    deer.eat();
  }
}

class AnimalDemo2 {
  public void eat() {
    System.out.println("Animal eats");
  }
}

class Deer extends AnimalDemo2 {
  @Override
  public void eat() {
    System.out.println("Deer eats grass");
  }
}
```
The output of the above code will be:
```Shell
Animal eats
Deer eats grass
```
# Packages in JAVA
Packages are a group of similar types of classes, interfaces and sub-packages.
**Use of Packages:**
- It helps prevent naming conflicts by allowing classes of same name to exist in different packages. For example, `college.staff.cse.Employee` and `college.staff.ee.Employee` are different classes with similar names that exist in different packages.
- They also provide controlled access to protected members that are accessible within the same package and by subclasses.
- They also provide the same for default members.

**Working of JAVA packages:**
- *Directory Structure:* Package names resemble directory structures. For example, the package `college.staff.cse` contain a package `cse` inside another package `staff` which is inside the package `college`.
- *Naming Conventions:* Package names are written in reverse order of domain names. For example, `college.tech.cse`.

**Accessing classes inside a package:**
To access a class within the package, we need to import that class or classes using the `import` keyword. There are two methods to import classes from a package.
- *Import a specific class:* `import java.util.Vector` imports only the Vector class from the `java.util` package.
- *Import all classes from a package:* `import java.util.*` imports all the classes that the `java.util` package contains. This imports all classes from the specified package but doesn't import the classes from its sub-packages. 
## Types of Packages
There are two types of packages in java:
1. Built-in packages
2. User-defined packages
### Built-in Packages
These packages consist a wide variety of classes that are a part of JAVA API. For example,
- `java.lang`: It contains language support classes that define primitive data types, math operations and so on. This package is imported automatically.
- `java.io`: It contains classes that support input and output operations.
- `java.util`: It contains utility classes that implement data structures such as linked list, dictionary and support for date/time operations.
- `java.applet`: It contains classes for creating applets.
- `java.awt`: `awt` stands for Abstract Window Toolkit. It contains classes for implementing components for GUI.
- `java.net`: It contains classes for supporting networking operations.
### User-defined Packages
These are the packages that are defined by the user.
**Process of defining user-defined packages:**
1. Create a directory for your package at your desired location. The name of the directory must be the same as that of the package.
2. The name of the directory should follow java naming convention (usually lowercase). For example, in order to create a package named `com.example.myapp`, the following directory structure should be present:
```text
com/
   example/
          myapp/
```
3. Crete a new java file inside the package directory, which in the above example would be inside the `myapp` directory.
4. At the top of the file, define the package using the package keyword. For example `package com.example.myapp;`
5. Implement the desired functionality within the file.
6. Compile the java file using the `javac` command.
7. In order to import the package in another java file, use the `import` keyword similarly when we import any built-in packages.
# Abstraction
- It refers to the process of hiding all the unnecessary details and showing only the important parts to the user.
- Data abstraction is also defined as the process of identifying the important characteristics of an object while ignoring the irrelevant details.
- We can achieve abstraction in java by using abstract classes or interfaces.
## Abstract Class
- Abstract classes are declared with an `abstract` keyword.
- It serves as a blueprint for other classes.
- Abstract classes are useful when you want to define a common interface for a group of related classes while allowing subclasses to provide their specific implementations.

**Properties of an abstract class:**
- Cannot create an instance of abstract classes.
- Can have both abstract and non-abstract methods. The classes that extend abstract class must implement all the abstract methods of the parent class.
- Can also have properties and constructors.

**Abstract Methods:**
- Abstract methods can be declared in abstract classes.
- Methods within an interface are abstract by default, unless they are static or default.
- Abstract methods do not specify a body and thus don't provide an implementation.
- They are intended to be overridden.
- Abstract methods are declared using the `abstract` keyword and can only be declared in an abstract class or an interface.
- They end with semi-colons instead of curly braces.
- Any concrete subclass(class that is not abstract) that extends the abstract class must also implement all the abstract methods declared within its abstract parent class, otherwise, it must also be declared as abstract.

> [!Note]
> **Concrete Methods:** An abstract class can also contain concrete methods that have a body. The subclass can directly call these methods.
> **Static Methods:** Static methods can be defined in the abstract class but they can not be abstract. They must contain a body.
> **Final Methods:** We can declare final methods in an abstract class but they can not be abstract. Final methods can not be overridden in subclasses.

Below example illustrates how abstract classes can be implemented in java:
```java
public class _06_abstractClass {
  public static void main(String[] args) {
    Horse horse = new Horse();
    horse.breathe();
    horse.move();
  }
}

abstract class AnimalDemo3 {
  public void breathe() {
    System.out.println("Breathes");
  }
  public abstract void move();
}

class Horse extends AnimalDemo3 {
  public void move() {
    System.out.println("Horse Runs");
  }
}
```
The output of the above code will be:
```Shell
Breathes
Horse Runs
```
# Interface
- Interface is a blueprint of a class.
- We can use interfaces in java to achieve some of the functionality of the multiple inheritance without any complications that arise with using multiple inheritance.
- It is also used to achieve total abstraction. In abstract classes, total abstraction is not achieved since abstract classes contain both abstract and non-abstract methods.
- In java, an interface is a reference type that defines a contract for the classes to implement.

**Properties:**
- Interface is defined with the `interface` keyword and is implemented by a class.
- A class can implement multiple interfaces at once in the following manner:
`class MyClass impplements Interface1, Interface2 {}`
- All methods within the interface are public and abstract by default, unless they are static or default (we can declare static and default methods in java from JAVA8).
- We can also declare constants within the interface. They are final, public and static.
- **No instance fields:** Interfaces can not have any instance variables or fields. They can only contain method signature and constants.

**Benefits of using interfaces:**
1. **Abstraction:** We can achieve total abstraction using interfaces as they allow us to define behaviors without specifying their implementation.
2. **Multiple Inheritance:** We can implement multiple inheritance using interface by making a class implement multiple interfaces at once with a comma separated list. For example, `class demoClass implements interface1, interface2, .... {}`

**Different methods in interfaces:**
1. **Abstract methods:** All methods in interfaces are implicitly abstract unless specified otherwise. Since java8, we can declare static and default method within an interface.
2. **Default methods:** Since java8, we can declare default methods within an interface to provide a default implementation. These methods are not abstract.
3. **Static methods:** Interfaces can also have static methods that must contain a body. They too can not be abstract.

**Example of using interfaces in java:**
```java
public class _07_interfaces {
  public static void main(String[] args) {
    Queen queen = new Queen();
    queen.moves();

    Rook rook = new Rook();
    rook.moves();

    King king = new King();
    king.moves();
  }
}

interface ChessPlayer {
  void moves();
}

class Queen implements ChessPlayer {
  public void moves() {
    System.out.println("up, down, left, right, diagonal(in all 4 directions)");
  }
}

class Rook implements ChessPlayer {
  public void moves() {
    System.out.println("up, down, left, right");
  }
}

class King implements ChessPlayer {
  public void moves() {
    System.out.println("up, down, left, right, diagonal(by 1 step)");
  }
}
```
The output of the above code will be:
```Shell
up, down, left, right, diagonal(in all 4 directions)
up, down, left, right
up, down, left, right, diagonal(by 1 step)
```
# Differences Between Interface and Abstract Class
| **Abstract Class**                                                                           | **Interface**                                                                                     |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| A class that can not be instantiated and may contain both abstract and non-abstract methods. | A reference type that defines a contract with only abstract methods, constants, and nested types. |
| Can have both abstract and non-abstract methods.                                             | Primarily contain abstract methods. Since java8, can also contain static and default methods.     |
| A class can extend only one abstract class at once.                                          | A class can implement more that one interface at once.                                            |
| Methods and properties can have any access modifier (public, private, protected or default). | All methods are implicitly public, can not have private or protected methods.                     |
| Can have final, non-final, static and non-static member variables.                           | Can only have constants that are implicitly public, static and final.                             |
| Can have constructors to initialize the variables when a subclass in instantiated.           | Can not have constructors.                                                                        |
**Need for Abstract Classes and Interfaces:**

| **Abstract Class**                                             | **Interface**                                                                                       |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Can have method bodies.                                        | Primarily, methods did not have bodies but after Java 8, static and default methods can be defined. |
| Can have constructors.                                         | Can not have constructors.                                                                          |
| Can contain final, non-final, static and non-static variables. | Can have only `public static final` variables, essentially constants.                               |
| Members can be private or protected as well.                   | Members  must be public.                                                                            |
| Doesn't support multiple inheritance.                          | Supports multiple inheritance.                                                                      |
# Static Keyword
- Static keyword in java is used to share the same variable or method of a given class among all the instances of that particular class.
- Properties, Methods, blocks and nested classes can be made static.
- It is used to indicate that a particular member(method, variable, block or nested class) belongs to the class itself rather than an instance of the said class.
- Memory for the static members is allocated only once during the execution of the program which is shared by all the instances of the class.
- Static members can be directly accessed using the class name rather than any instance of the class. 
- Static methods can not access any non-static members directly as they are not tied to any specific instance of the class.
- Static methods can be overloaded but they can not be overridden.
# Final Keyword
- It is used to restrict any modification of variables, methods and classes.
- It helps ensure immutability and maintain integrity of certain elements within the program.

**Final Variable:**
- Final variables can only be assigned a value once throughout the execution of the program, effectively making them a constant.
- After initialization, the value of the final variables can not be changed.
- Final variables must be initialized either at the time of declaration or within a constructor if they are instance variables. Otherwise, it will result in a compile-time error.

**Final Methods:**
- Declaring a method as final prevents it from being overridden by subclasses.
- This ensures that the original functionality of the method remains unchanged.

**Final Classes:** 
- Final classes can not be inherited. This means, there can not be a subclass of a final class.
- It helps in creating immutable classes or utility classes that can not be extended.
# Super Keyword
- Super keyword in java is a reference variable used to refer to the immediate parent class of a subclass.
- It is used to access parent's properties, methods and constructors as well.

**For example,**
```java
public class _09_superKeyword {
  public static void main(String[] args) {
    SubClass subClass = new SubClass();
    System.out.println(subClass.color);
  }
}

class SuperClass {
  public String color;
  SuperClass() {
    System.out.println("Superclass constructor called");
  }
}

class SubClass extends SuperClass {
  SubClass() {
    super();
    super.color = "Brown";
    System.out.println("Subclass constructor called");
  }
}
```
The output of the above code will be:
```Shell
Superclass constructor called
Subclass constructor called
Brown
```
**Code explanation:**
In the above code, when the subclass is instantiated, the constructor of the superclass is called first, indicating by the `super()` in the subclass constructor.
After that constructor of the subclass is called.
However, the use of `super()` in the constructor of subclass is redundant. 
If it is not specified explicitly, the constructor of the superclass is called automatically.
**Key uses of the super keyword:**
1. **Accessing parent class variable:** When a subclass has a field with the same name as that in its parent class, the subclass hides the parent's field. We can access the parent's field using the super keyword.
**For example:**
```java
public class demo {
  public static void main(String[] args) {
    SubClass subClass = new SubClass();
    subClass.printSuperVar();
    subClass.printSubVar();
  }
}
  
class SuperClass {
  int var = 20;
}

class SubClass extends SuperClass {
  int var = 10;
  void printSuperVar() {
    System.out.println("Var in superclass: " + super.var);
  }
  void printSubVar() {
    System.out.println("Var in subclass: " + var);
  }
}
```
The output of the above code will be:
```Shell
Var in superclass: 20
Var in subclass: 10
```
2. **Invoking parent class methods:** If a subclass overrides a method from the parent class, it can still call the method from the parent class using the super keyword.
**For example:**
```java
class Person {
    void message() {
        System.out.println("This is the person class.");
    }
}

class Student extends Person {
    void message() {
        System.out.println("This is the student class.");
    }

    void display() {
        super.message(); // Calls Person's message method
        message(); // Calls Student's message method
    }
}

public class Test {
    public static void main(String[] args) {
        Student s = new Student();
        s.display();
        // Outputs:
        // This is the person class.
        // This is the student class.
    }
}
```
3. **Calling parent class constructor:** We can also use `super()` in the subclass constructor to invoke the parent class constructor explicitly. Although this operation is managed automatically in java.

**Characteristics of the super keyword:**
- **First statement in the constructor:** While calling the parent class constructor int he subclass, the `super()` statement must be the very first statement in the subclass constructor.
- **Cannot be used in static contexts:** Super keyword cannot be used in any static method or static variable initializers because it refers to instance members.
- **Not mandatory for non-overridden methods:** If a method from the parent class is not overridden in the subclass, it can be called directly using the subclass object.

