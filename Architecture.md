[[/images/full_diagram.jpeg|A full diagram of all the parts of the 3000]]

## A, B, C Registers

These general-purpose registers are used to temporarily store and transfer data during a program's runtime. Each register can either read data from the bus and store it or output its data onto the bus for other parts of the computer to use.

## Zero Register

In addition to the above registers, there is a special register, dubbed the "zero register". Its value is always 0 and it cannot be written to, as it is not implemented as an actual register.

The zero register serves mainly the purpose of reducing program size. See [this section](https://github.com/stew2003/Stew-3000/wiki/Compiler#peephole-optimizations) on compiler optimizations for more info.

## Clock Module

The clock module produces a pulsing signal that keeps all the other modules on the computer in sync with one another. Actions are performed in the computer whenever the clock pulses high. The clock can run automatically at various speeds (as determined by a potentiometer) or can be pulsed manually with a button.

## Program Loader

The program loader is an Arduino Uno that is programmed to take an assembled program from a laptop or PC and load it byte by byte into the Stew-3000's RAM. The Arduino does not aid in running the program in any way, it simply loads it onto the 3000.

## Program Counter

This register is used to denote what position in instruction memory the next instruction is located.

## Memory Address Register (MAR)

This register stores the address that the memory is currently accessing.

## RAM Module

This module is mostly built around a large RAM chip. This module handles two different modes: **Program Mode** and **Run Mode**. In Program Mode, the address and data information into the RAM chip comes from either the two sets of DIP switches nearby or the program loader. In Run Mode, the address comes from the MAR and data can either be written from the bus onto the RAM chip or the RAM chip can output its data onto the bus. A control line fed into the module decides whether instruction memory or stack memory is being addressed at the given moment.

## Reset Button

When clicked, this button resets all registers to contain all 0s.

## Instruction Register

This register contains the opcode for which instruction is being currently run.

## Step Counter

This counter represents what step of the instruction the 3000 is currently running. Each instruction is implemented by microcode that takes several steps to actually perform the functionality of the instruction (how many depends on the complexity of the instruction). See [the microcode](https://github.com/stew2003/Stew-3000/blob/main/microcode/microcode/microcode.ino) for more info.

## Control Logic EEPROMs

These four EEPROMs (Eraseable Electronic Programmable Read-Only Memory) chips take in the instruction opcode held in the instruction register, the step of the instruction, and information on whether a conditional jump is required (see Conditional Logic) and use that information to output the correct control signals needed for the 3000 to perform the action required for the instruction.

## Conditional Logic EEPROM

This EEPROM takes in the instruction opcode held in the instruction register along with the flags from the flag register and determines whether or not a jump should be taken.

## Control Signals

These signals (activated by the Control Logic EEPROMs) go to all the different modules and let them know how to behave on the next clock pulse. For example, the A register has two control signals specific to it: one to tell it that it should output its value onto the bus, and one that says it should read the value from the bus.

All instructions in the 3000's instruction set are implemented in microcode, which is basically a sequence of which control signals should be active at each step of the instruction's execution.

## LCD Display

This 1602A LCD Display is used to display ASCII characters.

## Decimal Display

This display can display a single base-ten number. It has two modes and can either display the number as unsigned (0 through 255) or signed (-128 through 127).

## Temp Register

This register is used to temporarily store data. This register cannot be accessed in the assembly language and is only used internally by the computer. The register is also directly connected to the ALU.

## Arithmetic and Logic Unit (ALU)

The ALU is the brains of the computer. It takes in the data on the bus and the data in the temp register and can perform one of many operations on the two bytes, ultimately storing the result in the sum register (E). These operations include, adding the two bytes, subtracting the bytes, and several bitwise operations. After each computation the flags register is updated.

## Flags Register

The flags register stores 4 bits of important information about the previous ALU operation. These include a Zero Flag that indicates whether the last result was 0, a Sign Flag that indicates whether the last result was negative, an Overflow Flag that indicates if there was a signed overflow, and a Carry Flag that indicates whether there was an unsigned overflow. Combined, these flags are used to determine when conditional jumps should be taken.
