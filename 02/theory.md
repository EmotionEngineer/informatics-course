# 2. Measuring and Encoding Information

## Learning objectives

After this lesson you will be able to:

- distinguish the alphabetic and probabilistic approaches to measuring information;
- apply the Hartley formula N = 2^i to simple problems;
- convert between bits, bytes, kilobytes, megabytes and gigabytes;
- explain what encoding is and give examples for different types of data.

---

## Why do we need to measure information

To store and transmit information we must know how much "space" it takes — just as to pack a suitcase we need to know its volume. But unlike volume or mass, information is intangible, so we need special units and special formulas to measure it.

There are two standard approaches:
1. **Alphabetic (volumetric) approach** — measures the amount of information in a text based only on the size of the alphabet and the number of characters. The content of the message is irrelevant.
2. **Probabilistic (content) approach** — measures information by how much a message reduces uncertainty. The content of the message matters.

Both approaches give the same units (bits), but they answer slightly different questions. In this course the alphabetic approach is used most often because it is simple and exact.

## The alphabetic approach

Imagine an alphabet with **N** characters. Each character is one of N equally possible symbols. To tell apart all N characters we need a certain number of binary digits (bits) per character.

The connection between the size of the alphabet N and the number of bits I per character is:

    N = 2^I

or equivalently, I = log2(N).

**Examples**
- Alphabet of 2 characters (binary): N = 2 → I = 1 bit per character.
- Alphabet of 4 characters: N = 4 = 2² → I = 2 bits.
- Alphabet of 32 characters: N = 32 = 2⁵ → I = 5 bits.
- Alphabet of 256 characters (a byte-oriented code): N = 256 = 2⁸ → I = 8 bits.

The **volume of a text** is then:
    volume = (number of characters) × (bits per character).

If a text has K characters and the alphabet has N = 2^I symbols, the total information is K × I bits.

## The probabilistic approach and the Hartley formula

For **equally probable** events, the amount of information obtained from a message equals:

    N = 2^i

where
- **N** — the number of equally likely outcomes (alternatives);
- **i** — the amount of information in bits obtained from the message.

Inverting the formula, i = log2(N).

**Example.** A die has 6 equally likely outcomes. A message telling you the exact result carries i = log2(6) ≈ 2.585 bits. This is not a whole number, which is normal.

For events with **different probabilities**, Shannon generalized the formula (studied only briefly here):

    H = − Σ p(x) · log2(p(x))

where p(x) is the probability of outcome x. The more "surprising" an outcome, the more information it carries.

## Units of information

The smallest unit of information is the **bit** — the amount of information that distinguishes between two equally likely alternatives (0 or 1, yes or no).

Eight bits form one **byte**. Larger units are formed in powers of 1024 (2^10) in computer science:

| Unit | Abbreviation | Value |
|------|-------------|-------|
| bit | bit | 0 or 1 |
| byte | B | 8 bits |
| kilobyte | KB | 1024 bytes = 2^10 B |
| megabyte | MB | 1024 KB = 2^20 B |
| gigabyte | GB | 1024 MB = 2^30 B |
| terabyte | TB | 1024 GB = 2^40 B |

**Example.** How many bytes are in 3 KB? 3 × 1024 = 3072 bytes. How many bits in 2 bytes? 2 × 8 = 16 bits.

## What is encoding

**Encoding** is representing information in some other form according to a fixed set of rules (a code). Encoding is always reversible in principle: the original can be recovered by decoding, if the rules are known.

Each type of information needs its own way of encoding:

- **Characters** are encoded with character tables. In the ASCII table each character occupies one byte (7 bits for the basic Latin set). The modern **Unicode** standard (for example, encoding **UTF-8**) covers almost all world scripts, including Cyrillic.
- **Numbers** are written in a positional number system — for a computer this is the binary system (Section 3).
- **Graphics** (raster images) are represented as a rectangular grid of points (pixels), each with its own colour value. The more pixels and the more colour levels, the better the image quality but the more memory it takes.
- **Sound** is converted from a continuous (analog) signal into a sequence of numbers by **sampling** — measuring the signal level many times per second and **quantizing** each measured value to the nearest representable number.

In all cases the final form inside a computer is a sequence of zeros and ones — bits. Encoding is the bridge between the human world and the digital world.

## Key takeaways

- The alphabetic approach: volume = number of characters × bits per character, with N = 2^I.
- The probabilistic approach uses N = 2^i for equally likely events and the Shannon formula for unequal ones.
- Units grow by powers of 1024: bit, byte, KB, MB, GB.
- Encoding is reversible and turns characters, numbers, images and sound into bits.

---

## Common mistakes

- confusing bits and bytes — 1 byte is always 8 bits;
- using 1000 instead of 1024 when converting between KB, MB, GB in the binary sense;
- applying the alphabetic formula when probabilities are unequal (that needs the Shannon formula).

---

## Self-check questions

1. An alphabet has 64 characters. How many bits are needed to store one character?
2. A text contains 120 characters of a 32-character alphabet. What is its volume in bits and in bytes?
3. Convert 4 MB to kilobytes and then to bytes.
4. What is the difference between the alphabetic and the probabilistic approaches?
5. Give one example of encoding for each type: text, number, image, sound.

---

Back to [Course plan](../README.md)
