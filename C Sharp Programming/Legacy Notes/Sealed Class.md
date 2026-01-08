* Classes can be declared as sealed by using the `sealed` keyword.
* A sealed class can not be used as a base class.
* And hence, it can't be an abstract class.
* Because they can never be used as a base class, some runtime optimizations can make calling sealed class members slightly faster.
**For example:**
```C#
public sealed class demoClass
{
	//Class members
	public virtual void demoMethod()
	{
		//original implementation
	}
}
```
A method, indexer, property or event, on a derived class that is overriding a virtual member of the base class can declare that member as sealed. 
This negates the virtual aspect oof the member for any further derived class.
This can be achieved by putting the `sealed` keyword before the `override` keyword in the class member declaration of the derived class.
**For example:**
```C#
public class demoChild : demoClass
{
	public sealed override void demoMethood()
	{
		//new implementation	
	}
}
```