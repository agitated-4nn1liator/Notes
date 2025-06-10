**Source Article:** https://learn.microsoft.com/en-us/dotnet/core/deploying/
* Since Visual Studio(VS) 2017, it had made it easy to publish .NET Core Applications.
* CLI commands need to be performed one by one to publish.
* In VS, you can publish applications in both FDD(Framework Dependent Deployment) and SCD(Self-contained Deployment) models.
# Publishing a Console App from Visual Studio in FDD Deployment mode
* Open the project folder in Visual Studio.
* Right click on the project folder in the Solution Explorer and select "Publish" option.
* Select where to publish your application. 
	* If you are publishing a web application, you can publish it to Azure App Service.
	* Alternatively, you can publish the application on your locally specified folder.
* Select the location of the folder you want to publish your application to.
* Close the dialog box after you have configured the folder location.
* On the Publish tab, you can review the configuration. By clicking on the Show all settings in the Publish tab.
![[publish_configuration01.png ]]
* It will open another dialog box which will show you the configuration options.
![[publish_configuration02.png]]
> [!Note]
> You can't change the Deployment Mode.
* Click on publish and the application will be published. A local folder will be generated in the bin folder as Release which will contain the publish version of the application.
# Publishing a Console App from Visual Studio in SCD Deployment mode
* Open the folder in visual studio.
* Right click on the project in solution explorer.
* Select the "Edit Project file" option.

It will open the `.csproj` file of the project.
* In the file, modify it by entering the following line:
```XML
<Project Sdk="Microsoft.NET.Sdk">
	<PropertyGroup>
		<!--- Add the following line --->
		<RuntimeIdentifiers>win-x64;linux-x64</RuntimeIdentifiers>
		<!--- Leave everything as is --->
	</PropertyGroup>
</Project>
```
* Save the file.
* Build the solution by going to the "Build" tab or pressing "Ctrl+Shift+B".

After the project is successfully built. The steps to publish the application begins:
* Right click on the main project in the solution explorer and select "Publish".
* Perform the necessary configurations such as file location, etc.
* Click on "Show all settings" in "Publish" tab.
* From there you can change the Configuration options(i.e., Debug or Release), Deployment mode(i.e., FDD or SCD), Target runtime(if you have set the RID, Runtime Identifiers, in the `.csproj` file) and target location.
* After you have reviewed all the settings, click on Save and then click on Publish.

This will successfully create the publish version of the application with the specified configuration in the respective folder.
# Creating and Publishing ASP .NET Core WebApp to Microsoft Azure
## Creating ASP .NET Core Web App
* Create a New Project (Ctrl + Shift + N).
* Select the desired template from the browsing options. For basic web app. choose ASP .NET Core Web App (Razor Pages).
* Select the name for the project.
* Configure the framework and authentication type.
* Click on create once you are done.
## Publishing the web app
* Right click on the project folder in the solution explorer and select "Publish".
* Select the publishing platform, which in this case is Azure, however, you can choose Docker Container Registry, a local folder, FTP/FTPS Server, Web Server(IIS), etc.
* After selecting Azure, choose a specific target such as Azure App Service(Windows).

After you have configured all the necessary settings, you will have to be logged in to your Azure account and have a subscription to host your web app on a public server. Choose the hosting options and select "Publish".
