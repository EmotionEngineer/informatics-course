# 4. Converting Between Number Systems

## Learning objectives

After this lesson you will be able to:

- convert numbers from any base to decimal using the expanded form;
- convert whole numbers from decimal to any other base by repeated division;
- convert directly between binary, octal and hexadecimal using triads and tetrads;
- convert fractional numbers in both directions;
- perform addition, subtraction and multiplication in the binary system.

---

## General principle of conversion

Conversion between number systems is governed by one idea: a number is a sum of digits multiplied by powers of the base. Any conversion is an application of this definition. There are two "directions":

1. **To decimal** — expand the number into powers of its base and add up (fast, one method for every base).
2. **From decimal** — divide (for whole parts) or multiply (for fractional parts) by the new base.

The third, very useful case — converting **between** bases that are powers of two — avoids decimal altogether by grouping binary digits.

## Converting any base to decimal (expanded form)

Every positional number can be written as an **expanded sum**:

    (d_k d_{k-1} ... d_1 d_0)_b = d_k·b^k + d_{k-1}·b^{k-1} + ... + d_1·b + d_0

Add all the terms to get the decimal value.

**Example 1: binary → decimal.** Convert 101101₂.
= 1·2⁵ + 0·2⁴ + 1·2³ + 1·2² + 0·2¹ + 1·2⁰
= 32 + 0 + 8 + 4 + 0 + 1 = **45₁₀**.

**Example 2: octal → decimal.** Convert 57₈.
= 5·8¹ + 7·8⁰ = 40 + 7 = **47₁₀**.

**Example 3: hexadecimal → decimal.** Convert 2F₁₆.
Recall F = 15.
= 2·16¹ + 15·16⁰ = 32 + 15 = **47₁₀**.

Note that the same decimal value 47 can be written as 45... no — as 101101? Careful: in example 1 we got 45₁₀ for 101101₂, and 47₁₀ for 57₈ and 2F₁₆. Always check arithmetic with the powers of the base.

## Converting decimal to another base (whole numbers)

To convert a **whole** decimal number to base b, repeatedly **divide by b**, keeping the remainders. The remainders, read from the **last to the first**, form the digits of the result.

**Example:** convert 45₁₀ to binary.
- 45 ÷ 2 = 22, remainder 1
- 22 ÷ 2 = 11, remainder 0
- 11 ÷ 2 = 5, remainder 1
- 5 ÷ 2 = 2, remainder 1
- 2 ÷ 2 = 1, remainder 0
- 1 ÷ 2 = 0, remainder 1

Read remainders bottom-up: **101101₂**. (Check: this matches Example 1 in reverse — good.)

**Example:** convert 45₁₀ to hexadecimal.
- 45 ÷ 16 = 2, remainder 13 → D
- 2 ÷ 16 = 0, remainder 2

Read bottom-up: **2D₁₆**.

## Converting between bases that are powers of two

Because 8 = 2³ and 16 = 2⁴, octal and hexadecimal digits correspond exactly to groups of binary digits. This gives a fast, decimal-free conversion.

**Rule for octal:** each octal digit ↔ a group of **three** binary digits (a *triad*).
**Rule for hexadecimal:** each hex digit ↔ a group of **four** binary digits (a *tetrad*).

Use the 0–15 table from Section 3.

**Example: binary → hex.** Convert 110110101₂ to hex. Split from the right into tetrads:
- 1 1011 0101 → pad the leading group with zeros: 0001 1011 0101
- 0001 = 1, 1011 = B, 0101 = 5
Result: **1B5₁₆**.

**Example: hex → binary.** Convert 2F₁₆ to binary:
- 2 = 0010, F = 1111
Result: **0010 1111** = 101111₂.

**Example: binary → octal.** Convert 110110101₂. Split from the right into triads:
- 110 110 101 → 6 6 5
Result: **665₈**.

## Converting fractional numbers

Fractions are handled separately in each direction.

**From any base to decimal (fractional part).** Multiply each fractional digit by the base raised to a *negative* power:
    (0.c₁ c₂ c₃)_b = c₁·b⁻¹ + c₂·b⁻² + c₃·b⁻³
**Example:** 0.101₂ = 1·2⁻¹ + 0·2⁻² + 1·2⁻³ = 0.5 + 0 + 0.125 = **0.625₁₀**.

**From decimal to another base (fractional part).** Repeatedly **multiply the fractional part by the base**; the integer part of each product becomes the next digit of the fraction, written from left to right. Continue until the fractional part is zero or the desired precision is reached.

**Example:** convert 0.625₁₀ to binary.
- 0.625 × 2 = 1.25 → digit 1, fraction 0.25
- 0.25 × 2 = 0.5 → digit 0, fraction 0.5
- 0.5 × 2 = 1.0 → digit 1, fraction 0
Stop: **0.101₂**.

A number that is finite in one base may be infinite in another (for example, 0.1₁₀ is an infinite repeating fraction in binary), which is why floating-point storage is not exact — Section 5.

## Arithmetic in the binary system

Binary arithmetic follows the same rules as decimal, but uses only digits 0 and 1.

**Addition.** 0+0=0, 0+1=1, 1+0=1, 1+1=0 carry 1 (because 1+1=10₂).
```
  1011
+ 1101
------
 11000
```
Check the columns from the right; a carry moves to the next higher column.

**Subtraction** borrows from the next higher digit when needed (1 − 1 = 0, 1 − 0 = 1, 0 − 1 borrows 1 → 1).

**Multiplication** is the easiest: since digits are only 0 or 1, the product is the multiplicand shifted by each 1-bit of the multiplier, then added.
```
    1101   (13)
  ×  101   (5)
---------
    1101
   0000
  1101
---------
  1000001  (65)
```
Computers realize that subtraction can be turned into addition using the two's complement code (Section 5), so a processor needs only an adding circuit for all integer arithmetic.

## Key takeaways

- To convert to decimal, use the expanded (power) form and add.
- To convert from decimal, divide by the base and read remainders bottom-up.
- Between 2, 8 and 16 use triads (octal) and tetrads (hex) directly.
- Fractions: multiply by the base to leave decimal; use negative powers to enter decimal.
- Binary arithmetic reduces to the rules of 0 and 1, and subtraction can become addition via two's complement.

---

## Common mistakes

- reading remainders top-down instead of bottom-up when converting from decimal;
- forgetting to pad the leading binary group with zeros when building triads/tetrads;
- applying the decimal-division method to convert straight between 2/8/16 (that wastes effort).

---

## Self-check questions

1. Convert 100110₂, 63₈ and 1A₁₆ to decimal.
2. Convert 100₁₀ to binary and to hexadecimal.
3. Convert 111010101110₂ to octal and to hexadecimal without using decimal.
4. Convert 0.5₁₀ and 0.25₁₀ to binary.
5. Add 1101₂ and 1011₂ in binary and check the answer in decimal.

---

Back to [Course plan](../README.md)
