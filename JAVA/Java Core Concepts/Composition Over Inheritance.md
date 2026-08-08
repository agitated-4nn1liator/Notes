In java, composition over inheritance is a design principle that encourages the use of object composition rather than class inheritance to achieve code reuse and flexibility.
> Composition and inheritance are both mechanisms to achieve relationships between objects, they defer in how they represent and reuse functionality.

**Inheritance**
- It is a mechanism in which one class inherits from another class allowing the derived class to reuse the functionality of the parent class. (Not private ones)
- This creates an `is-a` relationships between the classes.
- It creates a tight coupling with classes making the code less flexible and harder to maintain.
- **For example,** a `Car` class can inherit from a class `Vehicle`, in which the `Car` **is** a `Vehicle`.
```java
class Vehicle {
	public void startEngine() {
		System.out.println("Engine started");
	}
}
class Car extends Vehicle {
	public void hon() {
		System.out.println("Car honking");
	}
}
```
**Composition**
- Composition is a design where classes contain references to other classes that contains the required functionality.
- In doing so, we delegate the functionality to other classes.
- This creates a `has-a` relationship instead of `is-a` relationship.
- **For example,** a `Car` might contain the instance of an `Engine` class, which can be interpreted as the `Car` has an `Engine`.
```java
class Engine {
	public void startEngine() {
		System.out.println("Engine started");
	}
}
class Car {
	private Engine engine;
	
	Car(Engine engine) {
		this.engine = engine;
	}

	public void startCar() {
		engine.start();
		System.out.println("Car started");
	}
}
```
# WHY Composition Over Inheritance
- **Flexibility:** Composition allows you to combine the behaviors of different classes without being tied down to a rigid class hierarchy.
> **Favoring Composition for "Has-A" Relationships**: Use inheritance for "is-a" relationships (when the subclass is truly a specialized form of the superclass), but prefer composition for "has-a" relationships (when one class contains another class as part of its state or behavior).

