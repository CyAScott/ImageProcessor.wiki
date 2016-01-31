# Before Attempting to Compile
Make sure that you have cloned this repository to your machine and you have navigated to the root folder for this repository.
# Windows with Visual Studio

This project will compile with Visual Studio 2013 or greater. Just follow the normal process for opening and compiling the project using Visual Studio. See this [link](https://msdn.microsoft.com/en-us/library/ms233809.aspx) for more information.

# Using MsBuild

A script was made that will compile the solution for you. Simply run:

`ms.build.bat`

# Using Mono (xbuild)

## Prerequisites

You must have the mono complete package installed on your machine. You can do this by running this command:

`sudo apt-get install mono-complete`

If you do not have apt-get you can follow [these instructions](http://www.mono-project.com/docs/getting-started/install/linux/) to install mono. After mono is installed there is a shell script in the root of the repository called 'mono.build.sh' that will compile the solution. Make sure the execute this script.

# After Compiling
The compiled program is located at: src/ImageProcessor/ImageProcessor/bin/Release/ImageProcessor.exe. If you are using mono, make run the program like:

`mono src/ImageProcessor/ImageProcessor/bin/Release/ImageProcessor.exe -input input.jpg -output output.jpg`
