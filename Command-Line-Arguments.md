# Quick Example
An example of how to use the command line tool is:

`ImageProcessor.exe -Input baboon.pgm -Output baboon.jpg`

The example above will convert baboon.pgm to baboon.jpg. The '-Input' and '-Output' arguments are required for the program to run correctly.

# Some Basics

The general format for arguments is:

`-Input <input file path> ... {pipe line arguments and parameters} ... -Output <output file path>`

Where <input file path> is the relative path to the input file, {pipe line arguments and parameters} is a series of arguments with parameters which tells the program what effects to apply to the image, and <output file path> is the relative path to save the rendered file. The order of the {pipe line arguments and parameters} does matter. Some arguments require additional parameters proceeding the argument (i.e. -Input baboon.pgm) while others do not (i.e. -Help).

## Pipe Line Arguments and Parameters (Effects)

You can apply as many effects on an image as you want. The order in which those effects are applied to the image depends on the order the argument plus its parameters was given to the program. For example:

This applies the median filter first, then the threshold filter:<br/>
`ImageProcessor.exe -Input baboon.pgm -Median -ThresholdFilter -Output baboon.jpg`

This applies the threshold filter first, then the median filter:<br/>
`ImageProcessor.exe -Input baboon.pgm -Median -ThresholdFilter -Output baboon.jpg`

# Examples
Converts the image to gray scale:<br/>
`ImageProcessor.exe -Input baboon.pgm -Grayscale -Output baboon.jpg`

Scales the image to twice the original size:<br/>
`ImageProcessor.exe -Input baboon.pgm -Scale 2.0 -Output baboon.jpg`

Scales the image to half the original size:<br/>
`ImageProcessor.exe -Input baboon.pgm -Scale 0.5 -Output baboon.jpg`

Makes a black and white image (no gray values) where the 'brightness' of the color is calculated to a value of 0 to 1 and the threshold value will mark the resulting pixel either black or white based on that number:<br/>
`ImageProcessor.exe -Input baboon.pgm -ThresholdFilter 0.5 -Output baboon.jpg`
