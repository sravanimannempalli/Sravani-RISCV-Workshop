# Class 12 – RISC-V Load and Store Instructions

## 1. Accessing Data in Memory

To use data stored in memory, a program generally:

1. Calculates or obtains the memory address.
2. Loads the required data into a register.
3. Performs operations on the register contents.
4. Stores the result back into memory if required.

RISC-V follows a **Load-Store Architecture**.

This means:
- Arithmetic instructions operate on registers.
- Load instructions transfer data from memory to registers.
- Store instructions transfer data from registers to memory.

## 2. Load Instruction

A **Load** instruction transfers data from memory into a destination register.

General format:

```asm
ld rd, offset(rs1)
```

Where:

- `ld` = Load Doubleword (64 bits).
- `rd` = Destination register.
- `rs1` = Base-address register.
- `offset` = Signed immediate offset in bytes.

Effective address:

```text
Effective Address = Contents of rs1 + Offset
```

### Example

```asm
ld x8, 16(x23)
```

Meaning:

1. Take the address stored in `x23`.
2. Add an offset of 16 bytes.
3. Read the 64-bit doubleword from that memory address.
4. Place the loaded value in `x8`.

## 3. Store Instruction

A **Store** instruction transfers data from a register into memory.

General format:

```asm
sd rs2, offset(rs1)
```

Where:

- `sd` = Store Doubleword (64 bits).
- `rs2` = Register containing the data to store.
- `rs1` = Base-address register.
- `offset` = Signed immediate offset in bytes.

### Example

```asm
sd x8, 8(x23)
```

Meaning:

1. Calculate the address by adding 8 to the contents of `x23`.
2. Take the 64-bit value stored in `x8`.
3. Store it in memory at the calculated address.

## 4. Load vs Store

| Feature | Load (`ld`) | Store (`sd`) |
|---|---|---|
| Data Movement | Memory → Register | Register → Memory |
| Register Role | Destination register | Source-data register |
| Example | `ld x8, 16(x23)` | `sd x8, 8(x23)` |

## 5. RISC-V Instruction Length and Fields

The standard base RISC-V instruction formats are 32 bits long.

Common fields include:

| Field | Bit Positions |
|---|---|
| `opcode` | 6–0 |
| `rd` | 11–7 |
| `funct3` | 14–12 |
| `rs1` | 19–15 |
| `rs2` | 24–20 |
| `funct7` | 31–25 |

Not every instruction uses every field.

For example, an I-type instruction uses an immediate field instead of `rs2` and `funct7`.

## 6. Key Points

- `ld` loads a 64-bit doubleword from memory into a register.
- `sd` stores a 64-bit doubleword from a register into memory.
- Effective address = Base register value + Immediate offset.
- Load and store instructions are used for memory access.
- Normal arithmetic operations work on registers in RISC-V.