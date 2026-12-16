# Class 13 – RISC-V Base Integer Instruction Formats

## 1. Base Integer Instructions

RISC-V base integer instructions perform operations such as:

- Arithmetic operations.
- Logical operations.
- Data transfers between memory and registers.
- Comparisons.
- Control-flow operations.

The base instruction set uses different instruction formats to represent these operations.

The three formats covered in this class are:

1. R-type
2. I-type
3. S-type

## 2. R-Type Format

**R-type instructions** perform register-to-register operations.

Example:

```asm
add x8, x24, x8
```

Meaning:

```text
x8 = x24 + x8
```

The values in `x24` and `x8` are added, and the result is written to `x8`.

### R-Type Fields

| Bit Positions | Field | Purpose |
|---|---|---|
| 6–0 | `opcode` | Identifies the instruction class. |
| 11–7 | `rd` | Destination register. |
| 14–12 | `funct3` | Further identifies the operation. |
| 19–15 | `rs1` | First source register. |
| 24–20 | `rs2` | Second source register. |
| 31–25 | `funct7` | Further identifies the operation. |

## 3. I-Type Format

**I-type instructions** use one source register and an immediate value.

Loads and many immediate arithmetic instructions use this format.

Example:

```asm
ld x8, 16(x23)
```

Meaning:

- `x23` supplies the base address.
- `16` is the immediate offset.
- The loaded value is placed in `x8`.

### I-Type Fields

| Bit Positions | Field | Purpose |
|---|---|---|
| 6–0 | `opcode` | Identifies the instruction class. |
| 11–7 | `rd` | Destination register. |
| 14–12 | `funct3` | Further identifies the operation. |
| 19–15 | `rs1` | Source/base register. |
| 31–20 | `imm[11:0]` | 12-bit immediate value. |

## 4. S-Type Format

**S-type instructions** are used for store operations.

They transfer data from a register to memory.

Example:

```asm
sd x8, 8(x23)
```

Meaning:

- `x23` contains the base address.
- `8` is the byte offset.
- The contents of `x8` are stored in memory at the calculated address.

### S-Type Fields

The immediate is split into two parts in the instruction encoding.

| Bit Positions | Field | Purpose |
|---|---|---|
| 6–0 | `opcode` | Identifies the instruction class. |
| 11–7 | `imm[4:0]` | Lower 5 bits of the immediate. |
| 14–12 | `funct3` | Identifies the store width/type. |
| 19–15 | `rs1` | Base-address register. |
| 24–20 | `rs2` | Register containing data to store. |
| 31–25 | `imm[11:5]` | Upper 7 bits of the immediate. |

The two immediate parts are combined to form the signed 12-bit offset.

## 5. Comparison of R-Type, I-Type and S-Type

| Format | Main Purpose | Register Operands | Immediate |
|---|---|---|---|
| R-type | Register-to-register operation | `rs1`, `rs2`, `rd` | No |
| I-type | Immediate operations and loads | `rs1`, `rd` | Yes |
| S-type | Store data to memory | `rs1`, `rs2` | Yes, split across two fields |

## 6. Important Register Facts

- RISC-V has 32 integer registers (`x0` to `x31`).
- Each register is XLEN bits wide.
- Each register index is encoded using 5 bits because 2⁵ = 32.
- `x0` is hard-wired to zero.

## 7. Key Points

- R-type: Register-to-register operations, e.g. `add`.
- I-type: Immediate operations and loads, e.g. `ld`.
- S-type: Store operations, e.g. `sd`.
- Standard base instruction formats are 32 bits long.
- Opcode, register fields, function fields and immediate fields identify the operation and its operands.