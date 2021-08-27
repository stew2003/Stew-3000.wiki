The emulator provides a software implementation of the hardware, to a degree of accuracy that is sufficient for checking the result of running a program. That is, the emulator only simulates the assembly programmer-visible state of the machine: the parts of the machine which are accessible through the assembly language of the 3000. This consists of:

- the registers A, B, C, and SP
- the flags
- the stack
- the decimal display
- the LCD display

The emulator also internally keeps track of an emulated program counter register and a flag indicating whether or not the machine has halted via `hlt` yet.

Primarily, the purpose of the emulator is to test the correctness of assembly programs in software, without having to run them on the actual hardware (which is a rather involved process). This is nice for developing programs in assembly, but is particularly useful when writing automated tests for the compiler.

## 3db

In addition to being able to run assembly programs, the emulator has a built-in interactive step mode known as 3db (as in, gdb for the 3000). 3db allows you to step through an assembly program and inspect the full emulated state of the machine as you do so. It implements the following commands:
```
              print <reg>	print register contents
             print <flag>	print flag's state
      print stack[<addr>]	print stack contents at address
               print regs	print all register contents
              print flags	print all flag info
                print dec	print decimal display history
                print lcd	print LCD display history
              print stack	print full stack
            print machine	print full machine state
                print ins	print instruction about to be executed
             print halted	print whether machine has halted
          set <reg> <imm>	set a register's contents
        set <flag> <bool>	set/unset a flag
  set stack[<addr>] <imm>	set stack at address
        set halted <bool>	set the machine's halted state
                     next	execute current instruction and move to next
                 continue	execute the rest of the program without stopping for commands
                    clear	clears the screen
                     help	print this message
```