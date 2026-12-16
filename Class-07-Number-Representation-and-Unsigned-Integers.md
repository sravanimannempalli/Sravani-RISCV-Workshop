# Class 07 – Number Representation and Unsigned Integers

## 1. Introduction to Number Representation

A computer stores and processes information using binary digits, also called **bits**. A bit can have one of two values: `0` or `1`.

A decimal number entered by a programmer must be represented in binary before a processor can operate on it.

In a 64-bit RISC-V architecture, an integer register is 64 bits wide. A 64-bit value is also called a **doubleword**.

## 2. Units of Data

The common data-size terms are:

| Unit | Size |
|---|---:|
| Bit | 1 binary digit |
| Byte | 8 bits |
| Word (in the RV64 context used in this class) | 32 bits = 4 bytes |
| Doubleword | 64 bits = 8 bytes = 2 words |


- 8 bits = 1 byte.
- 4 bytes = 1 word (32 bits).
- 8 bytes = 1 doubleword (64 bits).


## 3. Number of Patterns Represented by Bits

Each bit has two possible values: `0` or `1`.

Therefore, with `n` bits, the total number of possible binary patterns is:

\[
2^n
\]

For unsigned representation, the values range from:

\[
0 \text{ to } (2^n - 1)
\]

### Examples

| Number of bits | Total patterns | Unsigned range |
|---:|---:|---:|
| 2 | \(2^2 = 4\) | 0 to 3 |
| 3 | \(2^3 = 8\) | 0 to 7 |
| 4 | \(2^4 = 16\) | 0 to 15 |
| 8 | \(2^8 = 256\) | 0 to 255 |
| 64 | \(2^{64}\) | 0 to \(2^{64}-1\) |

For example, 2 bits can represent these four patterns:

| Binary pattern | Unsigned decimal value |
|---|---:|
| `00` | 0 |
| `01` | 1 |
| `10` | 2 |
| `11` | 3 |

## 4. Unsigned 64-Bit Integers in RISC-V

An unsigned 64-bit integer uses all 64 bits to represent a non-negative value.

Its range is:

\[
0 \text{ to } (2^{64}-1)
\]

The maximum unsigned 64-bit value is:

\[
18,446,744,073,709,551,615
\]

In general, an `n`-bit unsigned number has:
- Minimum value: \(0\)
- Maximum value: \(2^n-1\)
- Total possible values: \(2^n\)

## 5. Overflow

Overflow occurs when an arithmetic result is outside the range that can be represented using the available number of bits.

For example, an unsigned 4-bit value can represent only 0 to 15. Adding 1 to 15 produces a mathematical result of 16, which cannot be represented in 4 bits.

In fixed-width unsigned arithmetic, the stored result wraps around modulo \(2^n\). For 4 bits:

```text
  1111   (15)
+ 0001   (1)
------
 10000   (16, requires 5 bits)
```

Keeping only the lowest 4 bits gives:

```text
0000
```

This illustrates wraparound. The RISC-V base integer `ADD` instruction does not set a separate arithmetic-overflow flag; software can check for overflow when needed.

## 6. Integer and Floating-Point Operations

The lecture material introduces these operation categories:

- Integer addition
- Floating-point addition
- Integer multiplication and division
- Floating-point multiplication and division

Integer operations work with integer values. Floating-point operations work with values represented using floating-point formats, such as single precision or double precision.

## 7. Key Takeaways

1. A bit is a binary digit that can be 0 or 1.
2. 8 bits make one byte.
3. In the RV64 context of this class, a word is 32 bits and a doubleword is 64 bits.
4. `n` bits provide \(2^n\) possible patterns.
5. An unsigned `n`-bit number ranges from 0 to \(2^n-1\).
6. An unsigned 64-bit value ranges from 0 to \(2^{64}-1\).
7. Overflow occurs when a result is outside the representable range.
