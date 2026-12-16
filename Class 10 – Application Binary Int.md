# Class 10 – Application Binary Interface (ABI)

## 1. What is an ABI?

An **Application Binary Interface (ABI)** defines the low-level rules that allow compiled programs, libraries, operating systems, and hardware to work together.

It specifies conventions such as:
- How function arguments are passed.
- Where function return values are placed.
- Which registers a function may change.
- Which registers must be preserved.
- How the stack is organised.
- How a program requests services from the operating system.

The ABI acts as an agreement followed by compiled machine-code programs.

## 2. API vs ABI

| API – Application Programming Interface | ABI – Application Binary Interface |
|---|---|
| Used mainly at the source-code level. | Used at the binary or machine-code level. |
| Defines functions, classes and methods. | Defines calling conventions, register usage and data layout. |
| Helps programmers use software components. | Helps compiled programs and libraries interact. |
| Example: A C library function declaration. | Example: Which RISC-V registers carry function arguments. |

## 3. How an Application Reaches the Hardware

A simplified view of the relationship:

1. An **Application Program** is written using a programming language.
2. The application uses **APIs and standard libraries**.
3. When it requires an operating-system service, it makes a **System Call**.
4. The **ABI** defines binary-level conventions for interaction.
5. The program executes machine instructions based on an **Instruction Set Architecture (ISA)**.
6. The processor implements the ISA using hardware.

### Important Terms

- **Operating System (OS):** Manages computer resources and provides services to applications.
- **Standard Libraries:** Collections of reusable functions.
- **System Call:** A controlled request made by an application to the operating system.
- **ISA:** Defines the instructions and architectural behaviour supported by a processor.
- **RTL (Register Transfer Level):** A hardware-design representation describing data movement and operations in digital hardware.

## 4. ABI, ISA and Hardware

ABI and ISA are related, but they are not the same.

- **ABI:** Specifies conventions that compiled programs must follow.
- **ISA:** Specifies the instructions that a processor supports.
- **Hardware:** Implements the ISA.

Examples of ISAs include:
- RISC-V
- ARM
- x86

## 6. Key Points

- ABI stands for Application Binary Interface.
- API is mainly a source-level interface.
- ABI is a binary-level interface.
- ABI conventions allow separately compiled programs and libraries to work together.
- ISA defines the instructions a processor understands.
- RISC-V, ARM and x86 are examples of ISAs.