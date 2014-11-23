Chromaria depends on a few third party components that may, in some cases, be architecture-specific. These instructions will help you install these components such that Chromaria can find them without you having to modify any system path variables. 

It is possible that some of these components may already be installed on your system. Still, we recommend that you follow each step in order and verify that each component is, in fact, installed as you expect and that you can locate the .DLLs if needed.

# List of Dependencies

* [Microsoft .NET](http://www.microsoft.com/net) 4.0
* [Mono](http://www.mono-project.com/) 3.2+
* [MonoGame](http://www.monogame.net/) 3.2

# Instructions

1. Install [.NET 4.0](http://www.microsoft.com/en-us/download/details.aspx?id=17851)

2. Install Mono using the [Windows Installer](http://www.mono-project.com/download/#download-win) (includes GTK# and other dependencies)

3. Install the binaries for MonoGame:
	- Download the [NuGet](http://nuget.org/nuget.exe) command-line utility
	- Open a command line terminal
	- Navigate to the directory containing nuget.exe (probably Downloads)
	- Type 'nuget install MonoGame.Binaries -Version 3.2.0'
	- Wait for the installer to finish - it may look like it isn't doing anything for a minute
	- There will now be a new folder called MonoGame.Binaries.3.2.0 in the same folder as nuget.exe
	- Copy the contents of MonoGame.Binaries.3.2.0/build/net40 into the Chromaria project's lib folder

# Troubleshooting
Need help getting set up? Email Lisa: lsoros at cs.ucf.edu.
