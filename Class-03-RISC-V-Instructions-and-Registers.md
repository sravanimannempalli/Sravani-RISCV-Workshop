# Class 03 -- RISC-V Instructions, Extensions and Registers

## 1. Integer Instructions

RISC-V provides instructions for arithmetic and logical operations.

  Instruction   Purpose
  ------------- ----------------------------------------------
  `ADD`         Adds the values in two registers
  `ADDI`        Adds an immediate value to a register
  `SUB`         Subtracts one register value from another
  `MUL`         Multiplies two register values (M extension)
  `AND`         Performs a bitwise AND
  `OR`          Performs a bitwise OR
  `XOR`         Performs a bitwise XOR

### Integer addition

``` assembly
add x5, x6, x7
```

Meaning: `x5 = x6 + x7`

### Immediate addition

``` assembly
addi x5, x6, 10
```

Meaning: `x5 = x6 + 10`

## 2. Integer Multiplication and Division

The RISC-V **M extension** adds integer multiplication and division
instructions.

``` assembly
mul a0, a1, a2
div a0, a1, a2
rem a0, a1, a2
```

-   `mul`: Multiplies two register values.
-   `div`: Divides one register value by another.
-   `rem`: Produces the remainder of division.

## 3. RISC-V Instruction Extensions

RISC-V has a modular instruction-set design. The base instruction set
can be combined with optional extensions.

  Extension   Purpose
  ----------- ----------------------------------------------
  `I`         Base integer instruction set
  `M`         Integer multiplication and division
  `F`         Single-precision floating-point instructions
  `D`         Double-precision floating-point instructions

For example, `RV64I` refers to the 64-bit base integer ISA. `RV64M`,
`RV64F` and `RV64D` refer to the corresponding extensions used with the
RV64 base.

## 4. Floating-Point Instructions

Floating-point instructions operate on values that can represent
fractional numbers.

### Single precision -- F extension

The F extension provides 32-bit single-precision floating-point
operations.

``` assembly
fadd.s fa5, fa5, fa4
fsub.s fa5, fa5, fa4
fmul.s fa5, fa5, fa4
fdiv.s fa5, fa5, fa4
```

The `.s` suffix indicates a single-precision operation. For example,
`fadd.s` adds the values in `fa5` and `fa4` and stores the result in
`fa5`.

### Double precision -- D extension

The D extension provides 64-bit double-precision floating-point
operations.

``` assembly
fadd.d fa0, fa1, fa2
fsub.d fa0, fa1, fa2
fmul.d fa0, fa1, fa2
fdiv.d fa0, fa1, fa2
```

The `.d` suffix indicates a double-precision operation.

  Feature              Single precision   Double precision
  -------------------- ------------------ ------------------
  Extension            F                  D
  Width                32 bits            64 bits
  Instruction suffix   `.s`               `.d`
  Example              `fadd.s`           `fadd.d`

## 5. RISC-V Integer Registers

The standard RISC-V integer register set contains 32 registers, named
`x0` through `x31`. Registers also have ABI (Application Binary
Interface) names describing their common software conventions.

  Register    ABI name      Common purpose
  ----------- ------------- --------------------------------------
  `x0`        `zero`        Always reads as zero
  `x1`        `ra`          Return address
  `x2`        `sp`          Stack pointer
  `x3`        `gp`          Global pointer
  `x4`        `tp`          Thread pointer
  `x5–x7`     `t0–t2`       Temporary registers
  `x8`        `s0` / `fp`   Saved register / frame pointer
  `x10–x17`   `a0–a7`       Function arguments and return values

The remaining integer registers are used according to RISC-V ABI
conventions for temporary values, saved values and function arguments.

### Register-based operation example

``` assembly
add x10, x11, x12
```

-   `x11` contains the first operand.
-   `x12` contains the second operand.
-   `x10` receives the result.

## 6. 32-bit and 64-bit Architectures

RISC-V includes both 32-bit and 64-bit base integer architectures.

-   In RV32, the integer registers are 32 bits wide.
-   In RV64, the integer registers are 64 bits wide.

Integer values can be interpreted as signed or unsigned:

-   **Signed integers:** Represent negative and non-negative values.
-   **Unsigned integers:** Represent non-negative values.

## 7. Pseudo-Instructions

Pseudo-instructions are convenient assembly-language forms provided by
an assembler. They are translated into one or more real instructions.

  Pseudo-instruction   Meaning
  -------------------- ---------------------------------------------
  `mv rd, rs`          Copies a value from one register to another
  `li rd, imm`         Loads an immediate value into a register
  `ret`                Returns from a function
  `j label`            Jumps to a label
  `nop`                Performs no operation

### Move

``` assembly
mv a0, a1
```

Copies the value in `a1` into `a0`. A common expansion is:

``` assembly
addi a0, a1, 0
```

### Load immediate

``` assembly
li a0, 10
```

Loads the value `10` into `a0`. Depending on the value, the assembler
may expand this pseudo-instruction into one or more real instructions.

### Return

``` assembly
ret
```

Returns control to the calling function. A common expansion is:

``` assembly
jalr x0, 0(ra)
```

## 8. Other Instructions Shown in the Class Material

  -----------------------------------------------------------------------
  Instruction                         Purpose
  ----------------------------------- -----------------------------------
  `lui`                               Loads an upper immediate value

  `addi`                              Adds an immediate value to a
                                      register

  `sd`                                Stores a doubleword to memory

  `lw`                                Loads a word from memory

  `ld`                                Loads a doubleword from memory

  `auipc`                             Adds an upper immediate value to
                                      the program counter

  `jalr`                              Jump and link register

  `fcvt.d.s`                          Converts a single-precision value
                                      to double precision

  `fmv.x.d`                           Moves the bit representation of a
                                      double-precision value to an
                                      integer register
  -----------------------------------------------------------------------

## 9. Key Takeaways

1.  RISC-V provides integer arithmetic and logical instructions.
2.  The M extension adds integer multiplication and division.
3.  The F extension supports single-precision floating-point operations.
4.  The D extension supports double-precision floating-point operations.
5.  RV64 uses 64-bit integer registers.
6.  RISC-V has 32 general-purpose integer registers.
7.  ABI names describe common register-use conventions.
8.  Pseudo-instructions make assembly programming more convenient and
    are expanded by the assembler.
9.  Instruction suffixes `.s` and `.d` identify single- and
    double-precision floating-point operations.

## 10. What I Learned

In this class, I learned about RISC-V integer instructions,
instruction-set extensions, floating-point operations, integer registers
and pseudo-instructions. I also explored how assembly instructions are
written and how the assembler translates pseudo-instructions into real
instructions.
