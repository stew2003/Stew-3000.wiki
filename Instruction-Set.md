
## Instruction Set

The following table contains all the distinct instructions that are supported by the machine.

> Note: Where names like `$r1` are used, we are referring to registers (such as `a`, `b`, `c`,etc). 

For more detailed coverage of every individual instruction that is implemented by the 3000 (as well as how these instructions are implemented), check out the [microcode README](https://github.com/stew2003/Stew-3000/blob/main/microcode/README.md).

| Instruction                   | Description |
| ----------------------------- | ------------- |
| `add $r1, $r2`                | $r2 = $r2 + $r1 |
| `addi byte, $r1`              | $r1 = $r1 + byte |
| `addc $r1, $r2`               | $r2 = $r2 + $r1 + CF (add with carry) |
| `addci byte, $r1`             | $r1 = $r1 + byte + CF |
| `sub $r1, $r2`                | $r2 = $r2 - $r1 |
| `subi byte, $r1`              | $r1 = $r1 - byte |
| `subb $r1, $r2`               | $r2 = $r2 - $r1 - CF (sub with borrow) |
| `subbi byte, $r1`             | $r1 = $r1 - byte - CF|
| `and $r1, $r2`                | $r2 = $r2 & $r1 (bitwise and) |
| `ani byte, $r1`               | $r1 = $r1 & byte |
| `or $r1, $r2`                 | $r2 = $r2 \| $r1 (bitwise or) |
| `ori byte, $r1`               | $r1 = $r1 \| byte |
| `xor $r1, $r2`                | $r2 = $r2 ^ $r1 (bitwise xor) |
| `xri byte, $r1`               | $r1 = $r1 ^ byte |
| `not $r1`                     | $r1 = ~$r1 (bitwise not) |
| `neg $r1`                     | $r1 = ~$r1 + 1 (two's complement negation) |
| `inr $r1`                     | $r1 = $r1 + 1 |
| `inr2 $r1`                    | $r1 = $r1 + 2 |
| `inr3 $r1`                    | $r1 = $r1 + 3 |
| `dcr $r1`                     | $r1 = $r1 - 1 |
| `dcr2 $r1`                    | $r1 = $r1 - 2 |
| `dcr3 $r1`                    | $r1 = $r1 - 3 |
| `mov $r1, $r2`                | $r2 = $r1 |
| `mvi byte, $r1`               | $r1 = byte |
| `ld $r1, $r2`                 | $r2 = RAM[$r1] |
| `st $r1, $r2`                 | RAM[$r2] = $r1 |
| `lds byte, $r1`               | $r1 = RAM[sp + byte] |
| `sts $r1, byte`               | RAM[sp + byte] = $r1 |
| `stsi byte_1, byte_2`         | RAM [sp + byte_2] = byte_1
| `cmp $r1, $r2`                | Perform $r1 - $r2 and set flags |
| `cmpi byte/$r1, $r1/byte`     | Perform byte/$r1 - $r1/byte and set flags |
| `jmp byte`                    | PC = byte |
| `je byte`                     | Jump if equal |
| `jne byte`                    | Jump if not equal |
| `jg byte`                     | Jump if greater than |
| `jge byte`                    | Jump if greater than or equal |
| `jl byte`                     | Jump if less than |
| `jle byte`                    | Jump if less than or equal |
| `ja byte`                     | Jump if above (unsigned) |
| `jae byte`                    | Jump if above or equal (unsigned) |
| `jb byte`                     | Jump if below (unsigned) |
| `jbe byte`                    | Jump if below or equal (unsigned) |
| `call byte`                   | Call subroutine |
| `ret`                         | Return from subroutine |
| `out $r1`                     | Send $r1 to decimal display |
| `outi byte`                   | Send byte to decimal display
| `dic byte`                    | Send command byte to LCD display |
| `did byte`                    | Send data byte to LCD display |
| `dd $r1`                      | Send $r1 to LCD display |
| `hlt`                         | Halt |
| `nop`                         | No operation |
