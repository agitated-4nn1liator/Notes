# Value types
* They directly store the data in the memory.
* They are allocated on the stack and are passed by value.
* While passing the value of a value type variable to another method or assigning it to another variable, a copy of the value is created.
* Modifying the copy doesn't affect the original value.

**Examples of value types in C# include:**
* Primitive types (`int`, `double`, `char`, `bool`)
* Enumerations (`enum`)
* Structs
* [[Nullable Types]]
## Passing A Value Type
- When a value type is passed into a method, the value is considered local to the method. 
- Anything done inside the method will not change the original variable.

**For example:**
```c#
class ReferenceTypeExample { 
	static void Enroll(bool enrollmentStatus) { 
		// This will not change any value outside the method. 
		enrollmentStatus = true; 
	} 
	
	static void Main() { 
		var student = new Student { 
			Name = "Susan", 
			Enrolled = false 
		}; 
		
		Enroll(student.Enrolled); 
		// student.Enrolled still equals false. 
	} 
} 

public class Student { 
	public string Name {get;set;} 
	public bool Enrolled {get;set;} 
}
```
# Reference Types
* They store a reference(pointer) to the actual data in the memory.
* They are allocated on the heap and passed by reference.
* When a reference type is assigned to another variable or passed to a method, both variables point to the same location in the memory.
* Modifying the object through one variable affects the other variable as well.

**Examples of reference types in C# include:**
* Classes
* Interfaces
* Delegates
* Arrays
* Strings
## Passing A Reference Type
- By default, passing a reference type variable to a method passes a copy of the reference, not the actual data.
- If you change a value inside the reference type, this will also change the value outside the method as well, since it's pointing at the same reference location in memory. 
- A caveat occurs when you try to assign the variable to a new object inside the method. 
- This will make the variable no longer point at the reference object in memory. 
- Any changes thereafter will not be reflected in the original referenced object.

**For example:**
```c#
class ReferenceTypeExample { 
	static void Enroll(Student student) { 
		student.Enrolled = true; 
		// This changes the student variable that was passed in outside of the method. 
		student = new Student(); 
		// This does not change the student variable outside of the method but creates a new reference. Since student now points to a new reference, the student variable outside of the method is no longer affected after this line. 
		
		student.Enrolled = false; 
		// This changes the local student inside the method. 
	} 
	
	static void Main() { 
		var student = new Student { 
			Name = "Susan", 
			Enrolled = false 
		}; 
		
		Enroll(student); 
		
		// student.Name is still Susan 
		// student.Enrolled is now true 
	} 
} 

public class Student { 
	public string Name {get;set;} 
	public bool Enrolled {get;set;} 
}
```
