# Console Commands
1. `dotnet new` - creates a .NET project based on a template. Using this command will list out the common templates and some examples of how to use the command.
2. `dotnet new list` - lists all the possible templates that can be used to create a project.
3. `dotnet restore` - restores the dependencies and tools of project
4. `dotnet clean` - cleans output directory of the project that was built earlier
5. `dotnet msbuild` - access to [[MsBuild]] CLI to build project and all its dependencies
6. `dotnet publish` - publish .NET core application as framework-dependent or self-contained app
7. `dotnet run` - runs application from source
8. `dotnet test` - executes tests using test runner specified in `project.json`
9. `dotnet pack` - creates [[NuGet]] package of your code
10. `dotnet sln` - allows you to add, remove and list projects in solution file
11. `dotnet nuget delete` - deletes or unlists project from the NuGet server
12. `dotnet nuget locals` - clears or lists local NuGet resources
13. `dotnet nuget push` - pushes NuGet package to server and publishes in NuGet store
# Creating a new console application
## Creating a file with default configuration
1. Open the preferred CLI.
2. Navigate to the folder you wish to create your project in.
3. Use `dotnet new console` command to create a new console application project.

This will create a project file with default configuration in C#.
## Creating a new console application with desired name and language
1. Open your preferred CLI.
2. Navigate to the desired directory.
3. Use `dotnet new console -lang c# -n "DemoProject"` command.

This will create a new folder in the directory named "demoProject". The newly created directory will contain the new console application with the same name as the directory, i.e., "`demoProject.csproj`" in `c#`.

> [!Note]
> The above steps will not create a solution file. 
> To create a new solution file, use the `dotnet new sln` command.

# Creating a dotnet core [[Class library]]
1. Navigate to the root directory.
2. Use the `dotnet new classlib -n "CustomLibrary" -lang C#` command.

This will create a new C# project name `CustomLibrary.csproj` in the newly created directory named CustomLibrary and a C# class file named `Class1.cs`.
# Creating a [[Solution File]]
**Creating the solution file without specifying the name:**
1. Navigate to the root directory.
2. Use the `dotnet new sln` command to create a new solution file.

The above command will create a new solution file with the default name, which is the name of the directory.

**Creating the solution file with the specified name:**
1. Navigate to the root directory.
2. Use the `dotnet new sln -n "Demo Solution"` command to create a new solution file with the specified name.

The above command will create a new solution file in the directory with the specified name, which is "Demo Solution.sln".
## Adding a Project to a solution file
#### Adding a single project to the solution file in the current directory
To add a single project to the solution file use `dotnet sln <SolutionName> add <ProjectName>`. This command will add the project to the solution file.
#### Adding multiple projects to the solution file in the current directory
To add multiple projects to the solution file, use `dotnet sln <SolutionName> add <ProjectName1> <ProjectName2>`. 
#### Adding all the projects available in the solution file of the current directory
To add all the projects available in the current directory to the solution file, use `dotnet sln <SolutionName> add **/**` command.
## Removing projects from a solution file
#### Remove a single file from the solution file
To remove a single file from the solution file, use `dotnet sln <SolutionName> remove <ProjectName>`.
#### Removing multiple projects from the solution file
To remove multiple projects from the solution file, use `dotnet sln <SolutionName> remove <ProjectName1> <ProjectName2>`.
#### Removing all the projects from the solution file
To remove all the projects from a solution file, use `dotnet sln <SolutionName> remove **/**`
# Resolving Dependencies in a DotNet Core Application
To resolve the dependencies of the project, use `dotnet restore` command in the root directory.
* This command will restore the dependencies and tools of the .NET project.
* It is part of the .NET CLI and is used to manage the dependencies of the project by downloading and installing the necessary packages.

**What does `dotnet restore` do?**
1. **Restore dependencies:** The `dotnet restore` command restores the dependencies specified in the project file (`.csproj` or `.vbproj`). It downloads and installs all the necessary packages from NuGet feeds.
2. **Installs tools:** The command also installs project-specific tools that are specified in the project file.
3. **Updates NuGet configuration:** The `dotnet restore` command updates the NuGet configuration file (`nuget.config`) to reflect the restored packages.

**Why do we need to use `dotnet restore`?**
1. **Ensures correct dependencies:** It ensures that the project has the correct dependencies to build and run correctly.
2. **Manages NuGet configuration:** It manages the NuGet configuration file, which is used to specify the package sources and other settings.
3. **Supports CI/CD Pipelines:** It is commonly used in Continuous Integration and Continuous Deployment (CI/CD) pipelines to ensure that the project dependencies are correctly restored before building and deploying the project.

> [!Note]
> Unless the dependencies are resolved, you can not proceed to build or run your  application.

# Building the .NET Project
To build the .NET project, use `dotnet build` to build the project.
If the project is unspecified, the command will build all the projects that are in the solution file.
To build a specific project, you have to specify the name or the path to the project.
**For example,**
```bash
dotnet build "ProjectName"
```
> Building a .NET Core project requires the dependencies to be resolved. Hence, it is recommended to run the `dotnet restore` command at least once before building the project.

The outputs of the build will be generated in the bin folder of the project directories.
## Configuration settings
Using `dotnet build` command, the project is built against the debugging configuration settings by default. 
### Debug and Release Configurations in Visual Studio
* Visual Studio projects have separate debug and release configurations([[Build Configurations]]) for the program.
* You build the debug version for debugging and the release version for final release distribution.
****
**Debug Configuration:** 
In debug configuration, your program compiles with full symbolic debug information and no optimization. Optimization complicates debugging, because the relationship between source code and generated instructions is more complex.
>`dotnet build` command builds the project n debug configuration by default.
****
**Release Configuration:**
The Release configuration of your program has no symbolic debug information and is fully optimized. For managed code and C++ code, debug information can be generated in `.pdb` files, depending on the compiler options that are used.
>Creating `.pdb` files can be useful if you later have to debug your release version.

****
### Configuration Release
To build the project in release mode, the configuration method needs to be specified, such as `dotnet build --configuration Release`.
You can also build a specific project with configuration release option in the following way:
```bash
dotnet build "ProjectName" --configuration Release
```

The `dotnet build --configuarion Release` command builds a dotnet project and its dependencies using the Release configuration.
1. **Build Configuration:** the `--configuration` option specifies the build configuration to use. In this case, it is set to Release, which means the project will be built with optimizations and debugging symbols removed.
2. **Build Process:** The `dotnet build` command uses MSBuild to build the project. It searches for a project or solution file in the current working directory and builds the project according to the specified configuration.
3. **Output Directory:** The build output will be placed in the `bin\Release` directory by default. This means that the compiled assemblies will be in the `bin\Release` directory, and any other files generated during the build process will also be placed there.
4. **Incremental Builds:** The `dotnet build` command supports incremental builds, which means it only rebuilds the parts of the project that have changed since the last build. This can significantly improve build performance for large projects.
5. **MSBuild Options:** The `dotnet build` command accepts various MSBuild options, such as setting properties or defining a logger. For more information about these options, see the MSBuild Command Line Reference.

**Benefits of using Release configuration:**
1. **Optimized code:** The Release configuration optimizes the code for performance, which can result in faster execution time and better performance.
2. **Reduced Debugging Symbols:** The Release configuration removes debugging symbols, which can reduce the size of the compiled assemblies and improve performance.
3. **Improved Build Performance:** The Release configuration can improve build performance by reducing the amount of work MSBuild needs to do during the build process.
4. **Better Code Readability:** The Release configuration can improve code readability by removing unnecessary comments and other debugging information.
5. **Enhanced Security:** The Release configuration can enhance security by removing sensitive information and reducing the attack surface of the compiled assemblies.
## Building for a Different Runtime Environment
**Runtime Environment(RTE):** It is the environment in which a program or application is executed. It's the hardware and software infrastructure that supports the running of a particular codebase in real time.
****
Building for a different runtime in .NET refers to the process of compiling and running a .NET application on a different platform or runtime environment. This can include building for different operating systems, such as Windows, MacOS, or Linux, or for different runtime environments, such as .NET Framework, .NET Core, or .NET 5.
1. **Runtime Environment:** It refers to the environment in which the application runs. This include the Operating system, the framework and other dependencies.
2. **Runtime Identifier:** The RID is the string that identifies the runtime environment. For example, `win-x64` identifies a windows 64-bit runtime environment.
3. **Building for different runtimes:** Building for different runtime environments involves specifying the RID or the runtime environment in the `dotnet build` command. This ensures that the application is compiled and packaged for the specific runtime environment. 
4. **MSBuild Options:** MSBuild options such as `-r | --runtime` and `-f | --framework` can be used to specify the runtime environment and the target framework for the build.
5. **Dotnet CLI Options:** The dotnet CLI provides options such as `--runtime` and `--framework` to specify the runtime environment and the target framework for the build.

**To change the runtime of the build:**
1. Clear the previous build output using the `dotnet clear` command.
2. Use `dotnet restore --runtime linux-x64 <ProjectName>` command to resolve the dependencies.
3. Use `dotnet build --runtime linux-x64 <ProjectName>` to build the project against the specified runtime.

The above command will build the project or the solution against the specified runtime, which in this case is Linux-64 bits OS.
>[!Note]
>Always resolve the dependencies before building the project.
>To build for windows (64-bits), use `win-x64` as the specified runtime.

## File Generation
* The output of the build command will be generated in the bin folder.
* For different build configurations, there will be different folders in the bin folder, such as debug and release.
* All the temporary files related to build get generated in the `obj` folder of the 
# Running a .NET Application
* To run the .NET application, use `dotnet run` command.
* To run the application in a project's context, use `dotnet run --project <ProjectName>` command.
* If you already have a portable application (.dll), you can run it directly by executing the dll by dotnet driver without specifying any command.
**For example,** using `dotnet "path\to\the\dllFile.dll"` will execute the dll application that was generated by the build command.
* You can also run the program using the project name, such as `dotnet run --project <ProjectName>`.
# Publishing a .NET application
After you have built and debugged your program, you need to publish it. The .NET CLI provides the `dotnet publish` command to publish or deploy your .NET application.
**To publish a .NET application in release mode:**
```bash
dotnet publish <ProjectName> -c Release
```
Here, `-c Release` refers to `--conffiguration Release`.
## Types of Deployment for .NET Application
* Framework Dependent Deployment (FDD) - depends on system-wide version of .NET
* Self-contained Deployment (SCD) - does not depend on .NET Core version already installed on system:
	* as it includes entire .NET Core libraries and runtime along with the results and application files.

###  Steps of FDD Deployment
#### Step 1: Move to the desired directory
```bash
C:\Users\sahil>d:
D:\>cd Programming
D:\Programming>cd DOTNET
D:\Programming\DOTNET>
```
With the above steps, we have moved from the default directory to the desired directory, which is DOTNET. To understand the commands refer to [[Windows CMD Commands]].
#### STEP 2: Create a new console application
```bash
dontet new console -lang C# -n "FDD Demo"
```
The above command will create a new directory named FDD Demo inside the DOTNET directory which will initially contain:
* The `obj` folder.
* The `.csproj` file.
* The `.cs` file.
#### Step 3: Create a Solution file
```bash
dotnet new sln -n "FDD Demo"
```
The above command will create a new solution file in the root directory, which is DOTNET.
#### STEP 4: Add the project to the solution file
```bash 
dotnet sln "FDD Demo.sln" add "FDD Demo\FDD Demo.csproj"
dotnet sln "FDD Demo.sln" list
```
The first line adds `FDD Demo.csproj` to the `FDD Demo.sln` solution file.
The second line lists all the project inside the solution file `FDD Demo.sln`. 
#### Step 5: Resolve the dependencies
```bash
dotnet restore
```
The above command resolves the dependencies of the project along with all the tools.
#### Step 6: Build the solution
```bash
dotnet build
```
The above command will build the solution file which contains all the projects.
>If there are more than one solution file in the root directory, we need to specify the name of the solution file we want to build.
>Use `dotnet build <SolutionFile>` .

After the command has executed successfully, it will generate a new folder in the `FDD Demo` folder named as `bin`. The build will be generated using the debug configuration and the `.dll` file will be located in "`DOTNET\FDD Demo\bin\Debug\net8.0\FDD Demo.dll`".
#### Step 7: Run the `.dll` file
```bash
dotnet "FDD Demo\bin\Debug\net8.0\FDD Demo.dll"
```
The above command will run the `.dll` file generated by the `dotnet build` command.
#### Step 8: Create a Release version to publish the application
```bash
dotnet publish "FDD Demo\FDD Demo.csproj" -c Release
```
In the above command, `-c Release` refers to `--configuration Release`. 
This command will create yet another folder in the `bin` folder named as Release. This folder will contain the release version along with the publish version of the application. 
The publish version of the application will only have the necessary application files and hence making the deployment package very small.
### Steps of SCD Deployment
#### Step 1: Move to the desired directory
```bash
C:\Users\sahil>d:
D:\>cd Programming
D:\Programming>cd DOTNET
D:\Programming\DOTNET>
```
With the above steps, we have moved from the default directory to the desired directory, which is DOTNET. To understand the commands refer to [[Windows CMD Commands]].
#### Step 2: Create a new console application
```bash
dotnet new console -lang C# -n "SCD Demo"
```
This command will create a new folder named as "SCD Demo" inside the DOTNET directory which will contain the `obj` folder, `.cs` and `.csproj` files.
#### Step 3: Cerate a new solution file
```bash
dotnet new sln -n "SCD Demo"
```
The above command will create a new solution file in the DOTNET directory named as `SCD Demo.sln`.
#### Step 4: Add the project to the solution file
```bash
dotnet sln "SCD Demo.sln" add "SCD Demo\SCD Demo.csproj"
ditnet sln "SCD Demo.sln" list
```
The first line will add the `SCD Demo.csproj` to the solution file `SCD Demo.sln`.
The second command will list all the projects that are added in the "SCD Demo.sln" solution file.
#### Step 5: Add the Runtime Identifier in the `.csproj`
1. Navigate to `SCD Demo\SCD Demo.csproj`. Open the file in notepad.
2. Inside the file, create a runtime identifier tag in the `<ProppertyGroup>` tag and define the platform your app targets.
**For Example;**
```XML
<Project SDK="microsoft.NET.Sdk">
	<PropertyGroup>
		<!--- Add the following code --->
		<RuntimeIdentifiers>win-x64</RuntimeIdentifiers>
		<!--- Leave the rest as is --->
	</PropertyGroup>
</Project>
```
> [!Note]
> You can add multiple identifiers separated by semicolons.

#### Step 6: Resolve the dependencies
```bash
dotnet restore
```
#### Step 7: Build the solution file
```bash
dotnet build
```
The above command will generate the application in the bin folder.
After the build is successful, you can run the `.dll` file using the following command:
```bash
dotnet "SCD Demo\bin\Debug\net8.0\win-x64\SCD Demo.dll"
```
alternatively, you can also run the `.exe` file directly using the following command:
```bash
"SCD Demo\bin\Debug\net8.0\win-x64\SCD Demo.exe"
```
The above command will successfully run the application.
#### Step 8: Publish the application for release
```bash
dotnet publish -c Release -r win-x64
```
The above command will generate the Release folder inside the bin folder and a publish version of the application in the Release folder.
# Creating different ASP .NET Core Applications
## Creating an ASP .NET Core application
```bash
dotnet new web -n <ProjectName>
```
The above command will create an empty ASP .NET Core application.
## Creating an MVC based .NET Core Application
```bash
dotnet new mvc -n <ProjectName>
```
## Creating an ASP MVC .NET Core Web Application with no authentication
```bash
dotnet new mvc -au None -n <ProjectName>
```
## Creating an ASP .NET web API application
```bash
dotnet new webapi -n <ProjectName>
```
By default, ASP .NET Web APIs use SQLite for data base support. To change it to localdb use:
```bash
dotnet new mvc - <ProjectName> -uld true -au none
```
OR,
```bash
dotnet new mvc -n <ProjectName> --use-local-db true -au none
```
## Creating a Unit Testing Project
To create unit testing projects using dotnet, use the following command:
```bash
dotnet new mstest -n <ProjectName>
```
Alternatively, to create a unit test for xunit, use the following command:
```bash
dotnet new xunit -n <ProjectName>
```
The above command will create a unit test project.
To run the unit test project, use the following command:
```bsh
dotnet test
```
* The Unit Testing frameworks are bundled as NuGet packages and can be restored as ordinary dependencies.