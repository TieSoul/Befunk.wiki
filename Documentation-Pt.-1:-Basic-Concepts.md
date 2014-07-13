The documentation assumes you already know about Befunge-98.

This language is heavily based off Befunge-98, and thus, it has a lot of similarities:

- A stack of stacks called the stack stack functions as the main form of memory.
- The top stack of the stack stack can be manipulated at any time.
- Transfering elements from the top stack to the second stack, and vice versa, is possible.
- The IP (instruction pointer) can move in any two-dimensional direction, including non-cardinal.
- The language is self-modifying, i.e. it changes itself while it runs.
- Every instruction either modifies the stack stack, two-dimensional space, or the IP's position or direction in space.

Now, there are also some points where Befunk differs from Befunge-98:

- Befunk is not textual, which means the executed program does not consist of a text file, but rather of an image file. Every pixel of the image file is an instruction.
- Befunk does not have comments, unlike Befunge-98.
- Fingerprints, which are extensions of the Befunge-98 language, are not implemented in Befunk.


To read more about Befunk, go here:

[Documentation Part 2: Image File Reading](https://github.com/TieSoul/Befunk/wiki/Documentation-Pt.-2:-Image-File-Reading)