The compiler translates from the higher-level source language to the lower-level assembly language that the machine actually implements. The main goal of the compiler, when doing so, is to generate assembly programs that are as small as possible (due to the size constraints on programs that can be actually loaded onto the Stew 3000). To meet this end, the compiler applies a few optimizations for shrinking code size.

## Source Language

The source language supported by the compiler could be described as a subset of C (dubbed "3000 C"), supporting basic features:

- signed/unsigned integers, ASCII characters, and pointer types (all 8 bits in size)
- arrays and strings
- basic arithmetic / logical operators: add, subtract, multiply, divide, modulus, and, or, not, and bitwise operators
- control flow with conditionals and loops
- functions
- a simple preprocessor for replacing names with expressions

For examples of programs in 3000 C, checking out the [`programs/source/`](https://github.com/stew2003/Stew-3000/tree/main/programs/source) directory.

## Runtime

The runtime for 3000 C contains implementations of functionality that is commonly needed, but big enough to keep one copy of (and not emit for each usage of that feature). For instance, the hardware does not support multiplication or division natively, so these operators are provided through runtime implementations.

However, including the entire runtime for every program (even those that do not even use the provided features) would be very wasteful. Instead, the compiler conditionally includes only the parts of the runtime that are actually depended upon by the program being compiled, and thus you incur no cost for not using these features.

If you want to check out the implementations for runtime functionality, check out the [`lang/compiler/runtime/`](https://github.com/stew2003/Stew-3000/tree/main/lang/compiler/runtime) directory. 

## Compiler Optimizations

Currently, the compiler applies the following optimizations to shrink the size of compiled binaries.

### Constant folding

Constant folding processes the AST before it is handed off to the compiler. It takes expressions made up of constants in the source program and evaluates them at compile time. As a simple example, the program
```c
void main() {
  print(1 + 2);
}
```
might be compiled to
```asm
  mvi 2, a
  addi 1, a
  out a
  hlt
```

With constant folding applied, the arithmetic happens at compile time, and the constant `3` is baked into the generated assembly:
```asm
  mvi 3, a
  out a
  hlt
```

### Peephole optimizations

After the compiler has generated assembly code, several "peephole" optimizations are applied to eliminate useless instructions (such as adding or subtracting 0) or to simplify certain patterns that might have been produced by the compiler.

Also, the peephole optimization stage replaces any instructions that have equivalents that take up less space. For instance, the instruction `addi 1, b` takes up two bytes and can be replaced with `inr b` which takes up only 1 byte.