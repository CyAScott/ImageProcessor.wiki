# Windows with Visual Studio

This project will compile with Visual Studio 2013 or greater. Just follow the normal process for opening and compiling the project using Visual Studio. See this [link](https://msdn.microsoft.com/en-us/library/ms233809.aspx) for more information.

# Using MsBuild

Navigate to the src\ImageProcessor folder in the repository using the console. Then type the following command to compile the project:

`nuget restore ImageProcessor.sln -noninteractive`

Then run:

`C:\Windows\Microsoft.NET\Framework\v4.0.30319\MSBuild.exe ImageProcessor.sln /target:rebuild /p:VisualStudioVersion=12.0 /verbosity:Detailed`

The compiled exe will be locate in src\ImageProcessor\ImageProcessor\bin\Debug.

# Using Mono (xbuild)

Make sure you have the mono tools installed on your machine (see [link](http://www.mono-project.com/docs/getting-started/install/linux/) for install steps). Navigate to the src/ImageProcessor folder in the repository using the console. Then type the following command to compile the project:

`mono nuget restore ImageProcessor.sln -noninteractive`

Then run:

`xbuild ImageProcessor.sln /target:rebuild`

The compiled exe will be locate in src/ImageProcessor/ImageProcessor/bin/Debug.

An example for running the program using mono is below:

`mono ImageProcessor.exe -Input baboon.pgm -Output baboon.jpg`