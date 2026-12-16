# Class 11 – RISC-V Registers and Addressing

## 1. RV32 and RV64

RISC-V has different base variants depending on the width of its general-purpose registers.

| Variant | Register Width | Meaning |
|---|---|---|
| RV32 | 32 bits | General-purpose registers are 32 bits wide. |
| RV64 | 64 bits | General-purpose registers are 64 bits wide. |

The term **XLEN** represents the width of the integer registers in a RISC-V implementation.

- In RV32, XLEN = 32.
- In RV64, XLEN = 64.

## 2. Why Does RISC-V Have 32 General-Purpose Registers?

The base RISC-V integer instruction set provides **32 integer registers**, named `x0` to `x31`.

A fixed register count helps maintain a simple instruction format and processor design.

Thirty-two registers provide a balance between:

- Keeping frequently used values close to the processor.
- Reducing memory access.
- Keeping instruction encoding manageable.
- Avoiding excessive hardware complexity.

Each register is XLEN bits wide.

- RV32: 32 registers of 32 bits each.
- RV64: 32 registers of 64 bits each.

**Important:** `x0` is hard-wired to zero. Reading it always gives zero, and writes to it are ignored.

## 3. Bytes, Words and Doublewords

| Unit | Size |
|---|---|
| Byte | 8 bits |
| Word | 4 bytes = 32 bits |
| Doubleword | 8 bytes = 64 bits |

A 64-bit value occupies 8 bytes of memory.

## 4. Unsigned Number Range

For an unsigned number represented using `n` bits:

- Number of possible bit patterns = 2ⁿ
- Minimum value = 0
- Maximum value = 2ⁿ − 1

Examples:

| Number of Bits | Number of Patterns | Unsigned Range |
|---|---|---|
| 2 | 2² = 4 | 0 to 3 |
| 3 | 2³ = 8 | 0 to 7 |
| 4 | 2⁴ = 16 | 0 to 15 |
| 64 | 2⁶⁴ | 0 to 2⁶⁴ − 1 |

Thus, a 64-bit doubleword can represent unsigned values from 0 to 2⁶⁴ − 1.

## 5. Signed Numbers and Two's Complement

RISC-V represents signed integer values using **Two's Complement**.

To form the two's-complement representation of a negative number:

1. Write the positive magnitude in binary using the required bit width.
2. Invert every bit.
3. Add 1 to the result.

For an `n`-bit two's-complement number:

- Minimum value = −2⁽ⁿ⁻¹⁾
- Maximum value = 2⁽ⁿ⁻¹⁾ − 1

For a 64-bit signed value:

−2⁶³ to 2⁶³ − 1

The most significant bit (MSB) indicates the sign in two's-complement representation:

- MSB = 0: Non-negative value.
- MSB = 1: Negative value.

## 6. Little-Endian Memory Organisation

RISC-V systems commonly use little-endian memory organisation.

In **Little-Endian**, the least significant byte of a multi-byte value is stored at the lowest memory address.

For example, if a doubleword occupies addresses `m[0]` through `m[7]`, the next doubleword begins at `m[8]`, followed by `m[16]`, and so on.

## 7. Key Points

- RISC-V has 32 integer registers (`x0` to `x31`).
- `x0` always reads as zero.
- XLEN is 32 for RV32 and 64 for RV64.
- 8 bits = 1 byte.
- 4 bytes = 1 word.
- 8 bytes = 1 doubleword.
- Unsigned n-bit range: 0 to 2ⁿ − 1.
- Signed n-bit range: −2⁽ⁿ⁻¹⁾ to 2⁽ⁿ⁻¹⁾ − 1.
- Little-endian stores the least significant byte at the lowest address.