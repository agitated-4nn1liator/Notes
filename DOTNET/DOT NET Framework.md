# Framework
* The framework is a reusable design platform for software systems, which provides support for code libraries and various scripting languages.
* It makes core programming easy.
## .NET Framework
* It is a software development platform for building and running Windows applications.
* It includes developer tools, programming languages, and libraries that are used to develop desktop and web applications.
* It is also used to build websites, web services and games.
* In the year 2002, the initial version of the dot net framework was launched.
# `C#`
* C# is independent from the .NET Framework.
* It is a complied language, which means it is generally compiled into an intermediate form called [[Intermediate Language]], which is then executed by .NET runtime.

Since C# is a compiled language, which requires the source code to be translated into an intermediate code, it needs to eliminate the speed penalties, otherwise it would be too slow.
To achieve this, it uses Just-in-time compiler. The intermediate code is translated to machine code immediately before or during the program's execution.
>[!Just-In-Time Compilation]
>It is the compilation of program during the execution of the program rather than before execution.
>This may consist of source code translation but is more commonly bytecode translation to machine code which is then executed directly.

![[C Sharp Source Code Execution.png | center]]

>[!Note]
>F# -> Functional
>C# -> Object Oriented
# Confusion Between .NET Core, .NET and .NET Standard
## .NET Framework
* The .NET Framework takes a multitude of different languages and utilizes them in different environments. 
* This is made possible with the help of Microsoft Intermediate Language(MSIL) or Common Language Infrastructure(CLI).
* This makes it easier to transform any language into CPU-independent instructions and native code.

> It is not particularly associated with C#. It is different.

* Individual platform.
* Different languages can be used to build upon the existing framework.
* Examples of such languages include VB(Visual Basic), C#, F#, etc.
* Language agnostic tier.

>[!note]
>**Language Agnostic Tier/Scripting:**
>* Also called language neutral, language independent, or cross language.
>* A software paradigm in which no particular language is promoted.
>* Focusses on teaching principles rather than language features.

### Problem to address
.NET Framework was introduced in 2002, which is now over 20 years old.
With newer versions, maintaining backwards compatibility makes the execution slower.
>[!Backwards Compatibility]
>* The ability of a system or a software to work with the older versions or previous iterations.
>* Newer versions are designed to be compatible with older ones, ensuring that they can communicate and function seamlessly.

## .NET Core
To address the reduction in speed with the backwards compatibility of the .NET framework, .NET Core was introduced.
* CLR(Common Language Runtime) -> Core CLR.
* It also dropped a lot of backwards compatibility that was not needed anymore.
![[source code vs IL.png | center]]

.NET Framework was replaced by .NET core which provided a newer abstraction layer that made the framework even faster.
## Key Differences

| .NET Core                                                                                                                                                        | .NET Framework                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| It is defined as the platform on which frameworks like ASP.NET Core and the Universal Windows Platform rely and extend the .NET Core platform's functionalities. | .NET Framework is a full-fledged development framework. The framework provides all the basic requirements for the development of applications such as UI, DB connectivity, services, APIs, etc. |
| .NET Core is an open-source platform.                                                                                                                            | .NET Framework includes certain open-source components.                                                                                                                                         |
| It is cross-platform and is compatible with Windows, Linux, and macOS.                                                                                           | .NET Framework is only compatible with Windows.                                                                                                                                                 |
| The application model of .NET Core includes ASP.NET and Windows Universal Apps.                                                                                  | The application model of .NET Framework includes WinForms, ASP.NET, and WPF (Windows Presentation Foundation).                                                                                  |
| Since .NET Core is cross-platform, it needs to be installed separately.                                                                                          | .NET Framework has a single packaged installation and runtime environment for Windows.                                                                                                          |
| .NET Core has support for microservices.                                                                                                                         | .NET Framework does not allow the development and deployment of microservices in multiple languages.                                                                                            |
| .NET Core has no support for WCF (Windows Communication Foundation) services. You would always need to cerate a REST API.                                        | .NET Framework supports WCF services and also works with RESTful services.                                                                                                                      |
| Features such as Code Access Security is not present in .NET Core.                                                                                               | .NET Framework has the Code Access Security and hence it is more secure. CAS provides a more granular security model as compared to the default security model in .NET Core.                    |
| .NET Core is shipped as a collection of Nuggets packages.                                                                                                        | All the libraries of the .NET Framework are packed and shipped together.                                                                                                                        |
## .NET Standard
It bridged the gap between different abstraction layers (i.e., .NET framework and .NET Core).
This meant that programs written in C# or any other supported languages can be compiled down to any of the frameworks.
# Version Naming Convention
![[dotnet ver naming convention.png | center | 400]]
# Conclusion
Choosing one or the other depends on what the project demands. Choose the technology if:

**.NET Core:**
* The project demands cross-platform integration.
* The project requires the development of microservices.
* The project relies heavily on CLI (Command Line Interface) as .NET Core is suitable for CLI.

**.NET Framework:**
* Applications are already running on .NET Framework.
* The applications require technologies like workflow, webforms, or WCF (Windows Communication Foundation) that are not present in .NET Core.
* Applications are built on Windows only.

# .NET Framework Architecture
* .NET Framework is a software development platform developed by Microsoft for building and running Windows applications.
* It consists of developer tools, programming languages, and libraries to build desktop and web applications.
* The **.NET Framework Architecture** is a programming model for the .NET platform that provides an execution environment and integration with various programming languages for simple development and deployment for various Windows and desktop applications.
* It consists of class libraries and reusable components.

The basic architecture of the .NET framework is:
![[DOTNET Framework Architecture.png | center | 500]]
## Components
The .NET Framework consists of the following components:
### 1. Common Language Runtime
The [[Common Language Infrastructure]] or CLI is a platform in .NET architecture on which the .NET programs are executed.
The CLI has the following key features:
* **Exception Handling:** Exceptions are errors which occur when the program is executed.
Examples of exceptions are:
1. If an application tries to open a file on the local machine, but the file is not present.
2. If an application tries to fetch some records from a database, but the connection tot he database is not valid.
* **Garbage Collection:** It is the process of removing unwanted resources when they are no longer required.
Example of garbage collection are:
1. A file handle which is no longer required. If the application has finished all the operation on the file, then the file handle may no longer be required.
2. The database connection is no longer required. If the application has finished all operations on a database, then the database connection may no longer be required.

**Working with various programming languages:**
1. **Language:** The level is the programming language itself, the most common ones are VB.NET and C#.
2. **Compiler:** there is a compiler which will be separate for each programming language.
So, underlying the VB.NET language, there will be a separate VB.NET compiler.
Similarly, for C#, there will be a C# compiler.
3. **Common Language Interpreter:** This is the final layer in .NET which would be used to run a .NET program developed in nay programming language. So, the subsequent compiler will send the program to the CLI layer to run the .NET application.
### 2. Class Library
* The .NET Framework includes a set of standard class libraries.
* A [[Class library]] is a collection of methods and functions that can be used for the core purpose.
**For example,** there is a class library with methods to handle all file-level operations. So there is a method which can be used to read the text from a file and a method to write text to a file.
* Most of the methods are split into `System.*` or `Microsoft.*` namespaces.
* A namespace is the logical separation of methods.
### 3. Languages
The types of applications that can be built in the .NET Framework is broadly classified into following categories:
**Winforms:** This is used for developing Forms based applications, which would run on an end user machine.
**ASP.NET:** This is used for developing web-based applications, which are made to run on any browser.
* The web application would be processed on a server, which would have **Internet Information Services(IIS)** installed.
* Internet Information Services(IIS) is a Microsoft Component which is used to execute an ASP.NET application.
* The result of the execution is then sent to the client machines, and the output is shown on the browser.

**ADO.NET:** This technology is used to develop applications to interact with Database such as Oracle or Microsoft SQL server.
# .NET Framework Design Principle
1. **Interoperability:** The .NET Framework support a lot of backward support. Microsoft ensures the backwards compatibility of the Framework with every new release. This means that if an application was built on an older version of the framework and the machine has the newer version of the framework, the application would still run.
2. **Portability:** Applications built on the .NET framework can be made to run on any platforms, Windows, iOS, Linux.
3. **Security:** The inbuilt security mechanism helps in both validation and verification of applications. Every application can explicitly define their security mechanism. Each security mechanism is used to grant the user access to the code or to the running program.
4. **Memory management:** The common language runtime does memory management. The .NET framework can identify the resources that are not being used and then release them accordingly. This is done via a program called the "garbage collector(GC)" which runs as part of the .NET framework. The GC runs at regular intervals and keeps on checking which system resources are not utilized, and fees them accordingly.
5. **Simplified deployment:** The .NET framework has tools to package applications built on the .NET framework. These packages can be distributed to the client machine. The packages would then automatically install the application.