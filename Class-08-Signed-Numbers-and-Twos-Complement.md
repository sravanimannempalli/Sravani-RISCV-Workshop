# Class 08 – Signed Number Representation and Two's Complement

## 1. Introduction to Signed Numbers

Computers must represent both positive and negative numbers. A common method used for signed binary integers is **Two's Complement representation**.

In a fixed-width signed binary number:
- The most significant bit (MSB) is the sign bit.
- MSB `0` indicates a non-negative value.
- MSB `1` indicates a negative value.

For standard two's complement representation, the sign bit is part of the number's value; it is not simply stored separately from the remaining bits.

## 2. Two's Complement Method

To represent a negative integer using a fixed number of bits:

1. Write the positive magnitude in binary using the required number of bits.
2. Invert every bit (`0` becomes `1`, and `1` becomes `0`). This is the **one's complement**.
3. Add `1` to the inverted result.

The final result is the two's complement representation of the negative number.

### Example: Represent -5 using 8 bits

**Step 1: Write +5 in 8-bit binary.**

```text
00000101
```

**Step 2: Invert every bit.**

```text
11111010
```

**Step 3: Add 1.**

```text
  11111010
+ 00000001
----------
  11111011
```

Therefore, the 8-bit two's complement representation of `-5` is:

```text
11111011
```

## 3. Positive and Negative Numbers

For an `n`-bit two's complement number:
- If the MSB is `0`, the value is non-negative.
- If the MSB is `1`, the value is negative.

For example, in 8-bit representation:
- `00000101` represents `+5`.
- `11111011` represents `-5`.

## 4. Signed 64-Bit Integer Range

A 64-bit signed two's complement number has:
- 1 sign bit (the MSB).
- 63 remaining bit positions.

Its range is:

\[
-2^{63} \text{ to } (2^{63}-1)
\]

Therefore:
- Minimum value: \(-9,223,372,036,854,775,808\)
- Maximum value: \(9,223,372,036,854,775,807\)

The range is not symmetric: the negative side includes one additional value.

## 5. Signed vs. Unsigned 64-Bit Numbers

| Feature | Unsigned 64-bit | Signed 64-bit (two's complement) |
|---|---|---|
| Number of bits | 64 | 64 |
| Interpretation | All bits represent magnitude | MSB has negative weight |
| Minimum value | 0 | \(-2^{63}\) |
| Maximum value | \(2^{64}-1\) | \(2^{63}-1\) |
| Can represent negative values? | No | Yes |

### Unsigned range

\[
0 \text{ to } (2^{64}-1)
\]

### Signed range

\[
-2^{63} \text{ to } (2^{63}-1)
\]

The same 64-bit pattern can represent different values depending on whether it is interpreted as signed or unsigned.

## 6. Understanding the MSB

For a 64-bit signed two's complement number, the MSB is bit 63.

- MSB = `0`: non-negative range, from 0 to \(2^{63}-1\).
- MSB = `1`: negative range, from \(-2^{63}\) to -1.

For example:

```text
Positive 5: 00000000 ... 00000101
Negative 5: 11111111 ... 11111011
```

The ellipses indicate the omitted leading bits; each example is 64 bits wide.

## 7. Signed Integer Instructions

Signed and unsigned values are handled using RISC-V integer instructions. Some instructions interpret operands as signed, while others interpret them as unsigned.

Examples include:

| Instruction | Purpose |
|---|---|
| `ADD` | Integer addition |
| `SUB` | Integer subtraction |
| `SLT` | Set destination to 1 if signed source 1 is less than signed source 2 |
| `SLTU` | Set destination to 1 if unsigned source 1 is less than unsigned source 2 |
| `DIV` | Signed integer division (M extension) |
| `DIVU` | Unsigned integer division (M extension) |
| `REM` | Signed remainder (M extension) |
| `REMU` | Unsigned remainder (M extension) |

The bit pattern is stored in the register; the instruction determines how the value is interpreted for operations such as comparison and division.

## 8. Overflow in Signed Arithmetic

Signed overflow occurs when the mathematical result is outside the range supported by the signed number of bits.

For an `n`-bit signed two's complement number, the range is:

\[
-2^{n-1} \text{ to } (2^{n-1}-1)
\]

For example, an 8-bit signed number can represent values from -128 to +127. A mathematical result greater than +127 or less than -128 cannot be represented in that format.

The base RISC-V integer addition and subtraction instructions do not automatically set a dedicated overflow flag. Software can use checks or other instructions to detect overflow.


## 10. Key Takeaways

1. Signed integers represent both positive and negative values.
2. Two's complement is the standard signed integer representation used by RISC-V.
3. To form a negative value, invert the fixed-width binary representation of its positive magnitude and add 1.
4. In two's complement, MSB `0` indicates a non-negative value and MSB `1` indicates a negative value.
5. A signed 64-bit integer ranges from \(-2^{63}\) to \(2^{63}-1\).
6. An unsigned 64-bit integer ranges from 0 to \(2^{64}-1\).
7. Signed and unsigned instructions can interpret the same bit pattern differently.

## 11. What I Learned

In this class, I learned how computers represent signed and unsigned integers. I studied the two's complement method for representing negative numbers, the role of the most significant bit, the range of 64-bit signed integers, and the difference between signed and unsigned arithmetic in RISC-V.
