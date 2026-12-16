# Class 02 -- Software, Hardware and RISC-V Implementation

## 1. Applications and Software

An application is a program designed to perform a task, such as
calculations, browsing the web or editing documents. Applications rely
on system software and hardware to run.

## 2. System Software

System software provides services and resources that allow applications
to execute.

### Operating System (OS)

The operating system: - Manages system resources. - Allocates and
manages memory. - Handles input and output. - Provides services to
applications. - Coordinates access to hardware.

### Compiler

A compiler translates a program from a high-level programming language
into a lower-level representation.

### Assembler

An assembler translates assembly-language instructions into machine-code
instructions.

### Linker

A linker combines object files and required libraries to create an
executable program.

## 3. Program Compilation and Execution

A simplified program-development flow is:

1.  **Source code:** The programmer writes a program, for example in C.
2.  **Compilation:** The compiler translates the source code into
    assembly or object code, depending on the toolchain.
3.  **Assembly:** The assembler converts assembly instructions into
    machine-code object code.
4.  **Linking:** The linker combines object files and libraries.
5.  **Execution:** The processor executes the machine instructions.

**Simplified flow:**
`Source Program → Compiler → Assembly → Assembler → Object File → Linker → Executable`

The exact stages and intermediate files depend on the compiler and
toolchain.

## 4. Instruction Set Architecture (ISA)

ISA stands for **Instruction Set Architecture**. It is the abstract
interface between software and a processor. It specifies the
instructions and the behavior that software can rely on.

For example, a program may need to add two values. The compiler can
represent that operation using an instruction supported by the target
ISA.

## 5. From ISA to Hardware Implementation

The ISA describes the processor's instruction-level interface. A
hardware designer can implement that behavior using a hardware
description language such as Verilog.

The broad design flow is:

1.  **Assembly instructions:** A program contains instructions such as
    `add x6, x10, x6`.
2.  **Assembler:** The assembler translates assembly instructions into
    binary machine code.
3.  **RTL (Register Transfer Level):** RTL describes the behavior and
    data movement of digital hardware using a hardware description
    language.
4.  **Synthesis:** A synthesis tool translates the RTL design into a
    gate-level netlist.
5.  **Hardware implementation:** The design can then proceed through
    physical-design steps to become a hardware implementation.


## From ISA to Hardware Implementation

The following diagram illustrates how RISC-V instructions are translated into machine code and implemented using hardware design.

![RISC-V ISA to Hardware Implementation](isa-to-hardware.png)

**Figure 1: RISC-V ISA-to-Hardware Implementation Flow**

The process involves assembly instructions, machine-code generation, RTL description, synthesis into a netlist, and hardware implementation.


### Important distinction

-   **ISA:** Defines what instructions do from the software programmer's
    point of view.
-   **RTL:** Describes the digital hardware behavior used to implement
    the design.
-   **Synthesis:** Converts RTL into a hardware netlist.
-   **Hardware implementation:** Realizes the synthesized design using
    physical hardware.

## 6. Key Takeaways

1.  Applications use system software and hardware to perform tasks.
2.  The operating system manages resources and provides services.
3.  A compiler and assembler translate programs into machine
    instructions.
4.  The ISA defines the interface between software and the processor.
5.  RTL describes hardware behavior.
6.  Synthesis converts RTL into a gate-level netlist.
7.  Different hardware implementations can support the same ISA.
