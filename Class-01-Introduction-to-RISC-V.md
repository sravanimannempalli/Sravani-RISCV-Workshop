# Class 01 -- Introduction to RISC-V Architecture

## 1. What is RISC-V?

RISC-V is an **open-standard Instruction Set Architecture (ISA)** based
on Reduced Instruction Set Computer (RISC) principles.

An ISA defines the instructions that a processor understands and
executes. It acts as an interface between software and hardware.

## 2. Language of Computers

Computers ultimately execute instructions represented in binary form (0s
and 1s).

### General execution process

1.  A programmer writes a program using a high-level programming
    language.
2.  The program is translated into lower-level instructions.
3.  The instructions are encoded as binary machine code.
4.  The processor fetches and executes the instructions.
5.  The execution produces the required result.

**Basic flow:**
`Program → Compiler/Assembler → Machine Code → Processor → Output`

## 3. RISC-V Architecture

RISC-V specifies the instruction set that software can use to
communicate with a compatible processor. The ISA defines:

-   Instructions supported by the processor.
-   Programmer-visible registers.
-   Arithmetic, logical and control-flow operations.
-   Load and store operations used to access memory.
-   Expected instruction behavior.

## 4. Architecture vs. Implementation

### Architecture (ISA)

-   Defines **what** the processor makes available to software.
-   Specifies instruction behavior and the programmer-visible interface.
-   Provides a common interface between software and hardware.

### Implementation

-   Describes **how** a processor is designed to carry out the ISA.
-   Includes the internal datapath, control logic, registers, pipelines
    and other hardware structures.
-   Different processor designs can implement the same ISA in different
    ways.

**Key point:** The ISA describes what the processor should do; the
implementation describes how the hardware does it.

## 5. Key Takeaways

1.  RISC-V is an open-standard ISA.
2.  An ISA defines the instructions and programmer-visible behavior of a
    processor.
3.  Software and hardware communicate through the ISA.
4.  Machine code is represented in binary.
5.  The same ISA can have different hardware implementations.
