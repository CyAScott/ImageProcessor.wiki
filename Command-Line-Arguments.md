# Quick Example
An example of how to use the command line tool is:

`ImageProcessor.exe -Input baboon.pgm -Output baboon.jpg`

The example above will convert baboon.pgm to baboon.jpg. The '-Input' and '-Output' arguments are required for the program to run correctly.

# Some Basics

The order of the arguments does not matter and they are also case insensitive. Some arguments require an additional argument proceeding the argument (i.e. -Input baboon.pgm) while others do not (i.e. -Grayscale).

# Arguments

The following arguments require an additional argument:
* Input (the input file path)
* Output (the output file path)
* Scale (a value >= 0 where 0 is no pixels and 1 is no scaling)
* ThresholdFilter (a value between 0 and 1 where 0 makes the whole image white and 1 makes the whole image black)

The following arguments do not require an additional argument:
* Grayscale

# More Examples

Converts the image to gray scale:<br/>
`ImageProcessor.exe -Input baboon.pgm -Grayscale -Output baboon.jpg`

Scales the image to twice the original size:<br/>
`ImageProcessor.exe -Input baboon.pgm -Scale 2.0 -Output baboon.jpg`

Scales the image to half the original size:<br/>
`ImageProcessor.exe -Input baboon.pgm -Scale 0.5 -Output baboon.jpg`

Makes a black and white image (no gray values) where the 'brightness' of the color is calculated to a value of 0 to 1 and the threshold value will mark the resulting pixel either black or white based on that number:<br/>
`ImageProcessor.exe -Input baboon.pgm -ThresholdFilter 0.5 -Output baboon.jpg`
