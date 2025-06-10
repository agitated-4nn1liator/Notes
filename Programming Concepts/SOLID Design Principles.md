Source article: https://stackify.com/dependency-inversion-principle/

>[!Note:]
>Dependency Inversion Principle is part of the SOLID Design Principles.

They are a set of 5 foundational guidelines aimed at improving the design and maintainability of object-oriented software. 
These principles help developers create software systems that are easier to understand, extend and maintain. 
SOLID is an acronym that encompasses the following concepts:
# **S**ingle Responsibility Principle (SRP)
- This principle states that a class should have one, and only one, reason to change. 
- It means that each class should focus on a single responsibility or functionality, making it easier to understand and modify without affecting other parts of the codebase.

**Frequency of Changes and their Effects:**
- Requirements change over time and the more responsibilities a class has, the more frequent that class will have to be updated with every changing requirement.
- All other classes that are dependent on the changed class will also need to be updated or recompiled even if it was not directly affected by the change. 
- With every change and update, the classes become more complex and the change becomes harder to track.
- Having each class handle a single responsibility avoids the problem of having to update the class more frequently.

**Effects on the Readability of the Code:**
- Having specific classes, microservices or software components handle specific tasks simplifies the code and makes it easier for developers to understand, making it easier to debug the code, and increase the development speed. 
- However, don't oversimplify the code. Taking this principle to its extreme may result in classes that have only one method. This worsens the code readability.
- In the worst case, there will be multiple classes that have only a single method. It will result in an increased number of dependencies in the code and make it confusing and complex beyond reason.

