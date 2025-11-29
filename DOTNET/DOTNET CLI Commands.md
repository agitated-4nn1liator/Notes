**Source Article:** https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet?source=recommendations
# `dotnet`
The `dotnet` command has two functions:
* It provides commands for working with .NET projects.
	* ***For example,** `dotnet build` builds a project.
	* Each command defines its own options and arguments.
	* All commands support the `--help` option for printing out brief documentation about how to use the command.
* It runs .NET applications.
	* You specify the path to an application `.dll` file to run the application.
	* To run the application means to find and execute the entry point, which in the case of console app is the `Main` method.
# Options
Different options are available for:
* Displaying information about the environment.
* Running a command.
* Running an application.
## Options for displaying environment information and available commands
Options that are available when `dotnet` is used by itself, without specifying a command or an application to run.
* `--info`
Prints out detailed information about a .NET installation and the machine environment, such as the current operating system.
* `--version`
Prints out the version of the .NET SDK used by the `dotnet` commands, which may be affected by the `global.json` file.
* `--list-runtimes`
Prints out the list of the installed .NET runtimes. An x86 version of the SDK lists only x86 runtimes, and an x64 version of the SDK lists only x64 runtimes.
* `--list-sdks`
Prints out the list of the installed .NET SDKs.
* `-? | -h | --help`
Prints out the list of available commands.
## Options for running a command
The following options are for `dotnet` with a command. 
**For example,** `dotnet build --help` or `dotnet build --verbosity diagnostics`.
* `-d | --diagnostics`
Enables diagnostic output.
* `-v | --verbosity <LEVEL>`
	* Sets the verbosity level of the command. 
	* Allowed values are `q[uiet]`, `m[inimal]`, `n[ormal]`, `d[etailed]`, `diag[nostic]`. 
	* Not supported in every command.
* `-? | -h | --help`
Prints out documentation for a given command.
**For example,** `dotnet build --help` displays help for the `build` command.
* `command options`
Each command defines options specific to that command. See specific command page for a list of available options.