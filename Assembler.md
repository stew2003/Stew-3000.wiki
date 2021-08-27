The assembler converts programs written in the 3000's assembly language into binaries (raw bytes instead of text) which can then be loaded onto the actual machine.

For example, the following program:
```asm
entry:
  mvi 10, a
  call add_4
  hlt
add_4:
  addi 4, a
  ret
```
assembles to the following bytes (in hexadecimal):
```
7f 0a bc 05 c7 0c 04 bd
```

## Examples

For examples of assembly programs which are written for the 3000, check out the [`programs/asm/`](https://github.com/stew2003/Stew-3000/tree/main/programs/asm) directory.

## Validation

One of the jobs of the assembler is to check the instructions it is given to ensure they are valid instructions that it can generate bytes for. For instance, the instruction `sub a, a` always just sets the A register's value to 0 (equivalent to `mvi 0, a`), so we don't support it (we have a limited amount of instructions we can support, after all).

The assembler also validates immediate values to ensure they are representable with 8-bit integers. For instance, the program `mvi 10000, c` causes the following error:
```
Assembler Error: invalid immediate value: 10000
 --> ./example.s:1
  1 | mvi 10000, c
  2 |
```

## Side by side mode

To help visualize which instructions are converted into which bytes, the assembler has a side-by-side mode (enabled with the `-side-by-side` flag) which prints out the input assembly side by side with the bytes it was assembled into. 

Using the above example:
```
           | entry:
00:  7f 0a | 	mvi 10, a
02:  bc 05 | 	call add_4
04:     c7 | 	hlt
           | add_4:
05:  0c 04 | 	addi 4, a
07:     bd | 	ret
```

The leftmost column of bytes indicate where in the resulting binary each line occurs. From this we can see that the `call add_4` instruction took up two bytes (`bc` and `05`) while the `hlt` instruction only took up one (`c7`). 