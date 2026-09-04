# 5. Representation of Numbers in a Computer

## Learning objectives

After this lesson you will be able to:

- explain direct, inverse and two's complement codes and their ranges;
- store signed and unsigned integers of a fixed size;
- describe the representation of real numbers with mantissa and exponent;
- give an overview of the IEEE 754 standard;
- explain how text, graphics and sound are encoded numerically.

---

## Why representation matters

In Section 3 we saw that computers use binary digits. But knowing that a number is stored as bits is not enough: we must agree on *how many* bits are used and *how* the value (including sign and decimal point) is encoded. This agreement is called the **representation** of numbers. The choice of representation determines:
- the **range** of numbers we can store;
- the **accuracy** of calculations;
- how easily the hardware can perform arithmetic.

There are two big families of numbers, and each is stored differently:
1. **Integers** (whole numbers, possibly negative);
2. **Real (floating-point) numbers**.

## Unsigned integers

An **unsigned** integer uses all its bits for the value. For n bits the range is:
    0 … (2^n − 1).

**Example (8 bits):** range 0 … 255.
- 0000 0000 = 0
- 1111 1111 = 255

Unsigned numbers are simple, but they cannot be negative. To store negative numbers we reserve one bit (the most significant one) for the sign.

## Signed integers: direct code

In the **direct code**, the most significant bit is the sign bit (0 = plus, 1 = minus) and the remaining bits hold the absolute value of the number.

**Example (8 bits), the number −5:**
- sign bit 1, |−5| = 5 = 0000101₂ → 1000 0101.

The direct code is easy for a human to read, but it has two serious drawbacks:
1. It contains **two representations of zero**: 0000 0000 (+0) and 1000 0000 (−0).
2. Arithmetic is complicated: to add numbers of different signs you must compare magnitudes and subtract, which is awkward for hardware.

## Inverse and two's complement codes

**Inverse code (one's complement).** For a negative number, invert (flip) every bit of the positive number.
- +5 = 0000 0101.
- −5 in inverse code = 1111 1010.

**Two's complement (дополнительный код).** For a negative number, take the inverse code and add 1.
- Inverse of 0000 0101 is 1111 1010.
- Add 1: 1111 1011 → this is −5 in two's complement.

Check the meaning: in two's complement, adding the positive and negative numbers gives zero.
- 0000 0101 + 1111 1011 = 1 0000 0000. The leading 1 overflows out of 8 bits, leaving 0000 0000 = 0. 

**Why two's complement wins:**
- It has **a single representation of zero** (0000 0000).
- **Subtraction becomes addition**: A − B = A + (two's complement of B). Hardware needs only an adder.
- The range is nicely symmetric: for n bits it is −(2^(n−1)) … (2^(n−1) − 1), e.g. −128 … 127 for 8 bits.

The most significant bit still behaves as a sign bit (0 for non-negative, 1 for negative), but the code is no longer a plain "sign + magnitude".

## Real numbers: fixed vs floating point

Real numbers cannot all be stored as integers. The naive idea of a **fixed-point** form (a fixed number of decimal digits after the point) limits the range of magnitudes too much. Instead, computers use the **scientific (floating-point) notation**:

    value = mantissa × base^exponent

In decimal, 1234.56 = 1.23456 × 10³. In binary the base is 2.

The number is split into:
- **mantissa** (m) — the significant digits;
- **exponent / order** (e) — the power to which the base is raised.

By moving the exponent we can represent very large and very small numbers with the same number of significant digits (the mantissa length fixes the precision, the exponent length fixes the range).

## IEEE 754 overview

The international standard **IEEE 754** defines how floating-point numbers are stored and rounded. The two most common formats are:
- **Single precision (32 bits):** 1 sign bit + 8 exponent bits + 23 mantissa bits.
- **Double precision (64 bits):** 1 sign bit + 11 exponent bits + 52 mantissa bits.

Important practical consequences of floating-point arithmetic:
- Numbers are stored **approximately** when they are not representable exactly in binary (for example 0.1₁₀ is an infinite binary fraction).
- Calculations accumulate small **rounding errors**, so comparing floats for exact equality (`x == 0.1`) is unreliable; instead compare a difference against a small tolerance.
- The **range** is huge but **not infinite**: overflow (number too large) and underflow (too small) produce special values such as `inf` and `nan`.

This is why, later in the course, integer and floating-point data types behave differently in programs.

## Encoding of text, graphics and sound (briefly)

**Text.** Characters are assigned numeric codes. The early **ASCII** standard used 7 bits (then stored in 8-bit bytes). Because ASCII cannot cover all languages, the modern **Unicode** standard was created; its practical encoding **UTF-8** uses a variable number of bytes per character and is backward-compatible with ASCII. Cyrillic letters live in the same Unicode space and occupy two bytes in UTF-8.

**Graphics (raster).** An image is a grid of **pixels**; for each pixel we store the intensities of its colour channels (e.g. red, green, blue). The number of bits per pixel determines how many distinct colours can be shown (e.g. 8 bits → 256 colours, 24 bits → about 16.7 million colours).

**Sound.** A continuous acoustic signal is **sampled** many times per second (the sampling rate) and each sample's level is rounded to the nearest representable value (**quantization**). The result is a sequence of numbers that can be stored and later reconstructed.

In every case the underlying storage is a string of bits — confirming the idea that all information reduces to sequences of zeros and ones.

## Key takeaways

- Unsigned integers cover 0 … (2^n − 1); signed integers need a sign representation.
- Two's complement is the standard because it gives one zero and turns subtraction into addition.
- Real numbers use mantissa + exponent; IEEE 754 fixes the format (float/double).
- Floating-point values are approximate — never test floats for exact equality.
- Text, images and sound are all encoded into bits (Unicode, pixels, sampling).

---

## Common mistakes

- storing negative numbers by direct sign+absolute value in real hardware (two's complement is used);
- forgetting that two's complement of a negative number = inverse + 1;
- testing floating-point equality with == because of rounding errors;
- confusing the sign bit count and the range of single vs double precision.

---

## Self-check questions

1. What is the range of unsigned integers in 8 bits? Of signed integers in two's complement?
2. Write +5 and −5 in 8 bits using: direct code, inverse code, two's complement.
3. Why does two's complement make subtraction equal to addition?
4. Explain, in your own words, mantissa and exponent in floating-point representation.
5. Why should you not compare two floating-point numbers with == ? Give an example.

---

Back to [Course plan](../README.md)
