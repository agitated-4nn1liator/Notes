# Introduction to .NET Core
* Open source
* Cross Platform - runs on Windows, MacOS and Linux
* Subset of a larger .NET Framework
* Introduced by Microsoft in 2016 as a successor to the .NET Framework
* Witten from scratch that makes it modular, light-weight and fast
* Includes rich set of APIs and frameworks such as ASP .NET Core for building web applications
## WHY .NET
**Cross Platform**
* Easier for developers to create application that can be used on multiple OSes.
* Currently supports 3 major platforms: Windows, Linux, and MAC OS

**Performance**
* High Performance

**Cloud ready**
* Designed to work well in cloud environments

**Modern Development**
* Provides developers for modern development tools and techniques like support for [[Asynchronous Programming]] and the ability to use lightweight editors such as VS Code.
* In C#, the Task-Based Asynchronous Pattern(TAP) uses the async and await keywords to simplify asynchronous programming. 
* This pattern allows the developers to write the code that appears linear and sequential but actually executes asynchronously, enabling efficient use of system resources and improved application scalability.
## Features of .NET Core
* It is free and open-source, managed computer software framework for windows, Linux, and MacOS operating systems.
* .NET fully supports C# and F#(and C++/CLI as of 3.1; only enabled in windows) and also supports Visual Basic .NET
![[Dot Net Core Features.png | center]]

## .NET Core Version History
At the time of writing this doc, the current supported versions of .NET Core are:
**.NET 7**
* Original Release Date: November 8, 2022
* Latest Patch Version: 7.0.4
* Patch Release Date: March 14, 2023
* Release Type: STS
* Support Phase: Active
* End of Support: May 14, 2024

**.NET 6**
* Original Release Date: November 8, 2021
* Latest Patch Version: 6.0.15
* Patch Release Date: March 14, 2023
* Release Type: LTS
* Support Phase: Active
* End of Support: Nov 12, 2024
> [!info]
> First Version of .NET Core (.NET Core 1.0) was released on June 27, 2016.
> Last Version of .NET Core (.NET 5) was released on November 10, 2020.

There are two kinds of support releases:
**LTS**
* Stands for Long term support
* Supported for 3 years after the initial release

**STS**
* Stands for Standard term support
* Supported for 6 months after the release of a subsequent LTS or STS
* The releases happen every 12 months, therefore the support period of the release is 18 months
## Differences between .NET Framework and .NET Core
| **Based on**       | .NET Core                                       | .NET Framework                        |
| ------------------ | ----------------------------------------------- | ------------------------------------- |
| **Open Source**    | .NET Core is open-soucre                        | Certain components are open source    |
| Cross-Platform     | Compatible with Windows, Linux, and MAC OS      | Compatible with only Windows OS       |
| Application Models | Does not support desktop application            | Supports desktop and web applications |
| Performance        | Offers high performance and scalability         | Less effective in comparison to .NET  |
| Security           | Doesn't have features like Code Access Security | Code Access Security is present       |
**More Differences:**

| .NET Core                                                        | .NET Framework                                           |
| ---------------------------------------------------------------- | -------------------------------------------------------- |
| Runs on Linux, macOS, and Windows.                               | Only runs on Windows.                                    |
| Open-source and accepts contributions from the community.        | Source code available but does not accept contributions. |
| Supports more application types and delivers higher performance. | Security and reliability bug fixes only.                 |
| Not shipped with operating system.                               | Included in windows and updated by windows updates.      |
| **Recommended for new development.**                             |                                                          |
| Versions above 5.0                                               | Versions below 4.8.1                                     |

## Setting Up DOT NET Environment
.NET Core provides a CLI Environment. With the help of Command Prompt in Windows we can check whether .NET is installed on the machine or not. Its commands are as follows:
* `dotnet`: displays whether DOT NET is installed or not.
* `dotnet --version`: displays the installed version of the DOT NET.
* `dotnet new`: Creates a new project, configuration file, or solution based on the specified template.
* `dotnet new list`:  lists available templates to use with `dotnet new`.
### Creating a new console application project
**CLI command:**
`dotnet new console -n <projectName>`
> Don't generate the files in the default drive. Change the drive before generating the project. The steps to do so is specified in [[Windows CMD Commands]]

The above command will create a new directory with the name `<projectName>`.
After successfully creating the project directory use the `cd <projectName>` command to move the project directory and use `code .` command to open the directory in Visual Studio Code.
### Running a .NET Project written in `C#`
**Visual Studio Code**
To run the project, first we need to build it. `dotnet build` command in the VS Code terminal will build the `C#` project. 
After the build is successful, a bin folder will be generated with the build properties, .dll, .exe, and the .[[json]] files.
After building the project, `dotnet run` command is used to run the project in Visual Studio Code.
# What is .NET?
* It is a free and open-source application platform supported by Microsoft.
* It is secure, reliable and high-performance application platform.
* It is cross-platform, meaning it is supported on Android, MAC OS, Linux and Windows.
* It is also available in several Linux distributions, like Red Hat Enterprise and Ubuntu.
* It includes standard set of libraries and APIs, ranging from collections, to networking, to machine learning.
> [!Note]
> NuGet is the package manager for .NET and contains over 300,000 packages.

**Application Models:**
Different types of apps can be built using .NET. To help build apps faster, app models are built on top of the base libraries.
Different application models supported by .NET include:
1. Web Apps
2. Mobile Apps
3. Desktop Apps
4. Microservices
5. Cloud Apps
6. Machine Learning
7. Game Development
8. Internet of Things (IoT)

For more info: https://dotnet.microsoft.com/en-us/learn/dotnet/what-is-dotnet
## C# and DOTNET
* C# is one of the programming languages for .NET.
* It is strongly-typed and type-safe. (refer [[Type Systems]])
* It has integrated concurrency.
> [!Integrated Concurrency]
> Handling concurrent access to shared resources, such as data in database, by integrating different methods. 
> In integrated concurrency control, different techniques such as pessimistic (two-phase locking) and optimistic (using certification) approaches can be used adaptively to ensure that concurrent transactions do not interfere with each other.
> The benefits of integrated concurrency control include:
> * **Enhanced [[Concurrency]]:** By eliminating interference between transactions, integrated concurrency control can increase the number of concurrent transactions that can be executed without conflicts.
> * **Improved Recovery:** The ability to keep before-images of data objects at the page(block) level allows for efficient recovery in case of failures, ensuring that the database can be restored to a consistent state.
> * **Flexibility:** Integrated Concurrency Control can adapt to different scenarios and requirements by selecting the best approach based on the context, providing a more robust and flexible solution.
* It supports automatic memory management.
* It is object-oriented programming language.
# Introduction to .NET
* It is a free, cross-platform and open source development platform for building a multitude of applications.
* It can run programs written in different languages with C# being the most popular.
* .Net Platform provides automatic memory management via a garbage collector (GC).
* It is also type-safe and memory-safe, as it uses a GC and strict language compilers.
* It also offers concurrency via `async`/`await` and `Task` primitives. 
* It has a large set of libraries that have broad functionalities and have been optimized for multiple operating systems and different chip architectures.
### .NET Components
.Net includes the following components:
* **Runtime:** executes application code.
* **Libraries:** provides utility functionality like JSON parsing.
> [!JSON Parsing]
> In the context of .NET, JSON parsing refers to converting the JSON (JavaScript Object Notation) data into .NET objects that can be easily accessed and manipulated.
> This process, known as deserialization, can be done through several ways including using libraries like `Newtonsoft.Json` and thee built-in `System.Text.Json` namespace.

* **Compiler:** compiles C# and other languages source code into (runtime) executable code.
* **SDK and other tools:** enable building and monitoring apps with modern workflows.
* **App stacks:** like ASP .NET Core and Windows Forms, that enable writing apps.
### .NET Ecosystem
There are multiple variants of .NET, each supporting a different type of app. 
The various .NET implementations are:
* **.NET Framework:** The original .NET. It provides access to the broad capabilities of Windows and Windows server. It is actively supported, in maintainance.
* **Mono:** The original ]community and open-source .NET. A cross platform implementation of .NET Framework. Actively supported for Android, iOS and WebAssembly.
* **.NET Core:** Modern .NET. A cross platform and open-source implementation of .NET, redesigned for the cloud while remaining significantly compatible with .NET Framework. Actively supported for Linux, macOS, Windows.

**Reference Article:** https://devblogs.microsoft.com/dotnet/why-dotnet/
# Microsoft .NET language strategy
Microsoft offers 3 languages on the .NET platform: C#, F# and Visual Basic.
## `C#`
* It is a cross-platform general purpose language.
> [!General Purpose Language]
> A general purpose programming language is a programming language for building software in a wide variety of application domains.
> Conversely, a domain-specific programming language is used within a specific area.
* It is object oriented.
* C# has the broader support in the ecosystem and all .NET workloads.
* Low-level features support high-efficiency scenarios without writing unsafe code.
* Most of the .NET runtime and libraries are written in C#, and advances in C# often benefits all .NET developers.
## `F#`
* It is a functional programming language.
* F# offers the full power of .NET and works well with C# for mixed language solutions. 
* The community also makes significant contributions to the compiler and runtime, as well as a broad array of F# tools and frameworks.
* It is also a general purpose, high-level, strongly typed, multi-paradigm programming language.
* It encompasses functional, imperative and object-oriented programming.
## Visual Basic
* Visual basic, sometimes also referred to as Classic Visual Basic, is a GUI based development tool that offers a faster RAD(Rapid Application Development) than most other programming languages.
* It is object-oriented.
* It has evolved from the earlier BASIC programming language and is considered to be event-driven and object-oriented.
* Some of the .NET workloads are not supported in VB, and its common for VB developers to use C# for those scenarios.
* VB is commonly used to develop Windows applications, web applications, and database applications that run on the .NET framework.
* It is also used to automate tasks in Microsoft Office applications through Visual Basic for Applications (VBA).

**Key features of VB include:**
* Syntax that is more straight-forward than other languages.
* A visual environment that is easy to understand.
* High database connectivity.
* Ability to write executable files.
* Capability to create programs that can be used as a front-end to databases.
# .NET Core Architecture and .NET CLI
**Introduction to .NET CLI:**
* .NET CLI is a new cross-platform tool.
* CLI(Command Line Interface) tool is used for creating, restoring packages, building and publishing .NET applications.
* It supports installation of packages.
* Visual Studio also uses these commands to perform tasks related to .NET.
* It supports various commands that can be used to create, build and run .NET Core Projects.
* It can also be used to manage dependencies, including adding, removing and updating packages.
* It can be easily automated and integrated  into build and deployment pipelines.

**.NET CLI command structure:**
>[! ] .NET CLI Command Structure
>`dotnet <command> <argument> <option>`

* All the commands start with driver named `dotnet`.
* The driver starts the execution of the specified command.
* After `dotnet`, we can supply command to perform a specific task or action, such as new.
* Each command can be followed by arguments and options.

**For example;**
```bash
dotnet new console -n "ProjectName"
```
Here,
* `dotnet` is the driver.
* `new console` is the command.
* `-n "ProjectName"` is the option and argument provided to the `new console` command.

### Driver 
The driver is named `dotnet` and has two responsibilities:
* running a framework-dependent app.
* executing a command.

When you supply a command to the driver, `dotnet.exe` starts the CLI starts the execution process.
**For example;** `dotnet build`
* First, the driver determines the version of SDK to use. If there's no `global.json` file, the latest version of the SDK available is used.
* After the SDK version is determined, it executes the command.
### Command
The command performs an action.
**For example;** 
* `dotnet build` builds the solution file of the  project.
* `dotnet publish` publishes the project.
### Arguments
The arguments that are passed on the command line are the arguments to the command invoked or to options specified with the command.
**For example;** when you execute `dotnet publish my_app.csproj`, the `my_app.csproj` argument indicates the project to publish and is passed to the publish command.
### Options
The options you pass on the command line are the options to the command invoked.
**For example;**
* when you execute `dotnet publish --output /build output`, the `--output` option and its value provided by the `/build output` argument are passed to the `publish` command.

The .NET command line interface (CLI) is a cross-platform toolchain for developing, building, running, and publishing .NET applications.
* The .NEET Core CLI is installed with the .NET Core SDK.
## [[DOTNET CLI Commands]]
**Basic Commands:**

| **Command** | **Description**                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------ |
| **new**     | Initialize .NET projects.                                                                        |
| **restore** | Restore dependencies specified in the .NET projects.                                             |
| **build**   | Builds a .NET project.                                                                           |
| **publish** | Publishes the .NET project for deployment(including the runtime).                                |
| **run**     | Compiles and immediately executes a .NET project.                                                |
| **test**    | Runs unit tests using the test runner specified in the project.                                  |
| **clean**   | Clean build output(s).                                                                           |
| **sln**     | Modify solution (SLN) files.                                                                     |
| help        | Shows command line help, e.g., `dotnet new --help` will list out the functions of `new` command. |
**Project Modification Commands:**

| **Command** | **Description**                |
| ----------- | ------------------------------ |
| **add**     | Add items to the project.      |
| **remove**  | Remove items from the project. |
| **list**    | List items in the project.     |
**Advanced Commands:**

| **Command** | **Description**                                  |
| ----------- | ------------------------------------------------ |
| **nuget**   | Provides additional NuGet commands.              |
| **msbuild** | Runs Microsoft Build Engine (MSBuild).           |
| **vstest**  | Runs Microsoft Test Execution Command Line Tool. |
## .NET Core Platform
### .NET Core Platform Composition:
The .NET Core Platform is composed of the following parts:
* **CLI Tools:** A set of tooling for development and deployment.
* **Roslyn:** Language compiler for C# and Visual Basic.
* **CoreFX:** Set of framework libraries, common to all supporting languages.
* **CoreCLR:** A JIT(Just-In-Time) based CLR(Common Language Runtime), provides memory management along with understanding managed and unmanaged code, security and authentication.

![[DOTNET Core Architecture.png | center | 200]]
### .NET Core Language Compilers
* The compilers included in .NET Core are responsible for translating code.
* Translates codes written in C#, F#, and Visual Basic into [[Intermediate Language]] (IL) code.
* IL is a low-level language that can be executed by the .NET runtime.
* Roslyn language compiler is used for C# and Visual Basic.
* F# Compiler (fsc.exe) is used to compile F# code.
### .NET Core CLR
* CoreCLR is the .NET runtime(i.e., the execution engine) used in .NET Core.
* It is responsible for compiling and executing .NET Core applications.
* Provides features like garbage collection, Just-in-time (JIT) compilation, memory management, exception handling, etc.
* One of the benefits of the CoreCLR is its performance.
* It is optimized for modern hardware.
* It is lightweight and modular, it uses less resources than the full .NET Framework.
### .NET CoreFX
* CoreFX is foundational set of libraries that provides functionality to .NET Core application.
* It provides a wide range of libraries.
* Those libraries provide functionality such as file I/O, networking, and collections.
* It is modular so developers can choose libraries that are need for the application.

