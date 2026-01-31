- Enums in C# are value types that define a group of named constants, typically used to represent a fixed set of related values like days of the week or status codes. 
- They improve code readability by replacing magic numbers with meaningful names, and they are strongly typed, requiring explicit casting to convert to or from integers.

**Declaration**
- Declare an `enum` using the `enum` keyword, followed by the name and a comma-separated list of members. 
- By default, the underlying type is `int`, starting at 0 and incrementing by 1 for each member.
```C#
enum Days { 
	Monday, 
	Tuesday, 
	Wednesday 
}  
// Monday=0, Tuesday=1, Wednesday=2
```

Assign and use `enum` values with dot notation. Switch statements work seamlessly with `enums` for exhaustive handling
**For example:**
```C#
Days today = Days.Monday;
switch (today)
{
    case Days.Monday: Console.WriteLine("Start of week"); break;
}
```

Convert between `enums` and integers explicitly: `int value = (int)Days.Monday; // 0`
# Iterating Over `enums`
We can use `foreach` loop to iterate over `enums`:
```C#
private enum TutorialStage {
	Stage_1,
	Stage_2,
	Stage_3,
	Stage_4
}

private void Start() {
	foreach(TutorialStage tutorialStage in Enum.GetValues(typeof(TutorialStage))) {
		Debug.Log(tutorialStage);
	}
}
```
