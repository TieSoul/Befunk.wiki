As mentioned before, Befunk uses .PNG  image files as programs.
It accomplishes this with a few simple steps:

First, it reads the RGB value of every pixel in the .PNG file.
Then, it makes a two-dimensional array that contains the Funk value (R%10\*100 + G%10\*10 + B%10) of every pixel.

Every Befunk instruction is mapped to one of those Funk values. 
This makes it possible to hide a Befunk program inside a photograph or illustration, with barely any noticable difference.

To find out what all the instructions do, go here:

[Documentation Part 3: Instruction List](https://github.com/TieSoul/Befunk/wiki/Documentation-Pt.-3:-Instruction-List)