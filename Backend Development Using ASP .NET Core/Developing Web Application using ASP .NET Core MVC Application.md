# Razor View Engine
- Razor view engine is a markup syntax which helps us to write HTML and server-siide code in web pages using C# or VB .NET.
- It is a server-side markup language, not a progragraming language.
- Razor is a templating engine.
- ASP .NET MVC has implemented a view engine which allows us to use Razor inside of the MVC application to produce HTML.
- However, Razor does not have any ties with ASP .NET MVC.

Some of the Razor Syntax rules are as folows:
- It must be alwaysenclosed in `@{...}`.
- Semicolons (;) must be used to end the statements.
- Files have `.cshtml` extension.
- Variables are declared with `var`keyword.
- Inline expressions (ariables and functions) start with `@`.
- C# code is case sensitive.

## Variables:
```cshtml
// Using var keyword
var demoString = "demoString";
var demoInt = 10;
var demoDay = DateTime.Today;

//Using Data types
string demoString = "demoString";
int demoInt = 10;
DateTime demoDay = DateTime.Today;
```
In the above example, variables are decared using the `var` keyword as well as their respective data types.
Any of the declarations can be used.
## Conditions
### If Statement
- It starts with code block and the condition is writen within parenthesis.
- The statement is written within the braces.

**For example:**
```cshtml
@{var dempInt = 60;}
<html>
	<body>
		@if (dmeoInt > 50)
		{
			<p>demoInt value > 50.</p>
		}
	</body>
</html>
```
### If-Else Statement
It follows the same syntax as that of the if-statement.However the if-statement is folowed by an else-statement.
**For example:**
```cshtml
@{var dempInt = 60;}
<html>
	<body>
		@if (dmeoInt > 50)
		{
			<p>demoInt value > 50.</p>
		}
		else 
		{
			<p>demoInt value < 50.</>p>		
		}
	</body>
</html>
```
