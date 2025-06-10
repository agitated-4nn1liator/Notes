Microsoft Build, or Microsoft Build Engine, is a set of free and open-source build tools for managed code under the Common Language Infrastructure as well as native C and C++ code.
It was developed by Microsoft.
It is used to automate the process of building software products, including compiling source code, packaging, testing, deployment, and creating documentation.
* It provides an XML based project file format that controls how the build platform processes and builds software.
* MSBuild can be run independently from Visual Studio IDE, allowing builds to be orchestrated on machines without Visual Studio installed.
* It is a functional replacement for the older nmake utility and is comparable to build tools like Apache, Ant or NAnt.
* MSBuild supports "multitargeting", which allows the project to be built against different versions of the .NET framework.
* MSBuild was first released in 2003 as part of .NET Framework 2.0, and has been bundled with Visual Studio since 2013.
* It is written in C#.
* It is cross-platform, able to run on Windows, MacOS, and Linux with .NET Core.

MSBuild is a powerful and flexible build automation tool that is tightly integrated with the Microsoft development ecosystem, but can also be used independently to build software projects.
# MSBuild
* The Microsoft Build Engine is a platform for building application.
* It provides an XML schema for a project file that controls how the build platform processes and builds software.
* Visual Studio uses MSBuild but MSBuild doesn't depend on Visual Studio.
* By invoking `msbuild.exe` or `dotnet build` on your project or solution file, you can orchestrate and build products in environments where Visual Studio isn't installed.

**Source Article:** https://learn.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2022