Keep in mind, all coordinates and vectors are displayed in `[y, x]` format.

### Numbers

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|   000-015   | Pushes the number represented by the Funk Value onto the stack |0-f|

### Instructions 50 - 60: Delta manipulation

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|     050     | Sets the IP's delta to `[0, 1]`: the cardinal east.  |>|
|     051     | Sets the IP's delta to `[-1, 0]`: the cardinal north.|^|
|     052     | Sets the IP's delta to `[1, 0]`: the cardinal south. |v|
|     053     | Sets the IP's delta to `[0, -1]`: the cardinal west. |<|
|     054     | Pops a value `a` from the stack; sets the IP's delta to west if `a == 0` and east otherwise.|_
|     055     | Pops a value `a` from the stack; sets the IP's delta to south if `a == 0` and north otherwise.| &#124;
|     056     | Turns the IP's delta 90 degrees to the left.       | [
|     057     | Turns the IP's delta 90 degrees to the right.      | ]
|     058     | Pops two values `a` and `b`; sets the IP's delta to `[a, b]`| x
|059| Pops two values `a` and `b`; acts like instruction 056 if `a < b`, acts like instruction 057 if `a > b`, and does nothing if `a == b`| w
|060| Sets the IP's delta to a random cardinal value | ?

### Instructions 100 - 103: I/O

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|100|Pops a value `a` from the stack and outputs the ASCII character of `a % 256` to stdio|,
|101|Pops a value `a` from the stack and outputs `a` to stdio|.
|102|Gets an integer as input from stdio and pushes it to the stack. If it gets no input it tries again.|&
|103|Gets ASCII characters from stdio and pushes the ASCII values to the stack. If it gets no input it pushes `10`|~

### Instructions 150 - 154: Arithmetic

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|150|Pops two values `a` and `b` from the stack and pushes `a + b`|+
|151|Pops two values `a` and `b` from the stack and pushes `b - a`|-
|152|Pops two values `a` and `b` from the stack and pushes `a * b`|\*
|153|Pops two values `a` and `b` from the stack and pushes `a // b`|/
|154|Pops two values `a` and `b` from the stack and pushes `a % b`|%

### Instructions 175 and 176: Stack Manipulation

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|175|Pops a value `a` from the stack and pushes `a` back into the stack twice, duplicating it.|:
|176|Pops two values `a` and `b` from the stack and pushes `b`, then `a`, swapping the two.|\\

### Instructions 200 - 202: IP Manipulation

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|200|Moves the IP `delta` forwards in space. This makes it skip an instruction|#
|201|Pops a value `a` from the stack and moves the IP `a * delta` forwards in space, making it skip `a` instructions|j
|202|Pops a value `a` from the stack and executes the instruction at `location + delta` in space `a` times. If this is executed with a negative `a` value, it acts like instruction 200.|k

### Instruction 256: Push Mode Toggle

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|256|Toggles Push Mode, a mode in which any Funk value encountered by the IP is not executed, but instead `value % 256` is pushed to the stack until it reaches another Funk value of 256|" (Note: This is very much different from Befunge's ".)

### Instructions 300 - 303: Space Modification

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|300|Pops two values `a` and `b` off the stack; pushes the Funk value of the cell at coordinates `[a, b] + storage offset` in space to the stack.|g
|301|Pops three values `a`, `b` and `c` off the stack; sets the Funk value of the cell at coordinates `[a, b] + storage offset` in space to `c`.|p
|302|Pushes the Funk value of the cell at coordinates `location + delta` to the stack|'
|303|Pops a value `a` off the stack; sets the Funk value of the cell at coordinates `location + delta` to `a`|s

### Instructions 350 and 351: Logic

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|350|Pops a value `a` from the stack; pushes `not a`|!
|351|Pops two values `a` and `b` from the stack; pushes `a < b`|\`

### Instructions 400 - 402: Stack Stack Manipulation

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|400|Pops a value `a`. Then pushes an empty stack onto the stack stack. Then it transfers `a` values from the old stack to the new stack, retaining their order. If `a < 0`, <code>&#124;a&#124;</code> zeroes get pushed onto the old stack. If `a == 0`, nothing gets transferred. Then, it pushes the storage offset to the old stack in order `x, y`, and then sets the storage offset to `location + delta`.|{
|401|Pops a value `a` from the top stack, then pops two values `b` and `c` from the second stack. It sets the storage offset to `[c,b]`, then transfers `a` values from the top stack to the second stack, retaining their order. If `a < 0`, <code>&#124;a&#124;</code> values get popped off the second stack. If `a == 0`, nothing gets transferred. Then it pops the top stack off the stack stack.|}
|402|Pops a value `a`, then transfers `a` values from the second stack to the top stack, reversing their order. If `a < 0`, <code>&#124;a&#124;</code> values get transferred from the top stack to the second stack, reversing their order. If `a == 0`, nothing happens.|u

### Instructions 500 and 501: Miscellaneous

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|500|Clears the stack|n
|501|Pops a value from the stack|$

### Instructions 554 and 555: Nops

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|554|Does nothing, and takes up a tick|z
|555|Does nothing, and doesn't take up a tick|(space)

### Instructions 998 and 999: Exit Instructions

| Instruction |                      Explanation                   | Befunge-98 Equivalent |
|:-----------:|:--------------------------------------------------:|:---------------------:|
|998|Pops a value `a`, then exits with exit value `a`|q
|999|Exits with exit value 0|@