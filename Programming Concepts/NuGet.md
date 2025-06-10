In development, packages contain compiled code (such as DLLs) along with other content needed in the projects that consume these packages. 
They are an essential tool for any modern development platform. They are mechanisms through which developers can create, share, and consume useful code.
* For .NET(including .NET Core), the Microsoft supported mechanism for sharing code is **NuGet**, which defines how packages for .NET are created, hosted, and consumed, and provides the tools for each of those roles.
* A NuGet package is a single ZIP file with `.nupkg` extension that contains compiled code (DLLs), other files related to that code, and a descriptive manifest that includes information like the package's version number.
* In short, a NuGet package is a sharable unit of code, but does not require nor imply any particular means of sharing.
# NuGet Server
NuGet server is a light-weight, standalone package repository that allows you to host and mange your own NuGet packages. 
## Key features:
* **Hosting NuGet packages:** NuGet server allows you to host your own NuGet packages on a local server or network file share. This means that packages can be manages internally without relying on any external services.
* **OData Feed:** NuGet server provides an OData feed that allow clients to discover and download packages. This feed is accessible via HTTP(S) and can be used by various tools and applications.
* **Package Management:** NuGet server includes tools for managing packages such as adding, deleting, and updating packages. It also supports package dependencies and versioning.
* **Customization:** NuGet server can be customized to fit your specific needs. For example, you can change the default package folder or configure the server to use a different port.
## Setting Up NuGet server
1. **Create a new project:** Create a new ASP.NET Empty Web Application Project in Visual Studio.
2. **Install NuGet server package:** Install NuGet server package using NuGet package manger or the Package Manager console.
3. **Configure the server:** Configure the server by setting the 'packagesPath' in the 'web.config' file to specify the location of your packages.
4. **Add packages:** Add your NuGet packages to the specified package folder.
5. **Run the server:** Run the server by hitting F5 or using the IIS Express.
## Using NuGet server
1. **Add the server as a Package source:** Add the NuGet Server as a package source in your Visual Studio project or in the NuGet Package Manager.
2. **Discover and download packages:** Use the OData feed to discover and download packages from the server.
