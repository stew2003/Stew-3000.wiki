This wiki houses most of the documentation for the Stew-3000, an 8-bit breadboard computer!

[[/images/rooftop-stew-3000.jpg|The 3000 in golden hour glory]]

## Guide

Check out the various pages on the side menu to browse at your leisure.

Or, if you're looking for:

- how the physical computer is designed ([[Architecture]])
- an in-depth example of how programs get to run on the 3000 ([[From C to Electricity|From-C-to-Electricity]])
- interesting programs that can run on the 3000 ([[Library of Programs|Library-of-Programs]])
- how C becomes assembly ([[Compiler]])
- how assembly becomes bytes ([[Assembler]])
- how we test/debug assembly programs before running them on the hardware ([[Emulator]])

## Contributors

The computer itself was built and debugged by [Stewart Morris](https://github.com/stew2003). He also provided the low-level software that interacts with the machine directly, and wrote the microcode which implements the machine's instruction set.

The higher-level infrastructure (compiler/assembler/emulator) was authored by both Stewart and [Thomas Castleman](https://github.com/thomascastleman).

## Acknowledgements 

The hardware design of the computer itself was inspired heavily by [Ben Eater](https://eater.net/)'s 8-bit CPU project. Some of his software was also adapted for use in this project.