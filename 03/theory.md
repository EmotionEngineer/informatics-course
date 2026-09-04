# 3. Positional and Non-Positional Number Systems

## Learning objectives

After this lesson you will be able to:

- explain what a number system is and what base and alphabet mean;
- distinguish positional from non-positional systems and give examples;
- name the bases and alphabets of the decimal, binary, octal and hexadecimal systems;
- explain why the binary system is used in computers.

---

## What is a number system

A **number system** is a set of symbols (digits) and rules for writing and reading numbers. Throughout history people invented many ways to record quantities. All of them fall into two big classes:

- **Non-positional** systems, where the value of a digit does not depend on its position in the number;
- **Positional** systems, where the value of a digit depends on its position.

Modern mathematics and computing use almost exclusively positional systems.

## Non-positional systems

In a non-positional number system each symbol has a fixed value, and that value does not change when the symbol moves to a different place in the number.

The best-known non-positional system is the **Roman numeral system**, which uses the symbols I (1), V (5), X (10), L (50), C (100), D (500), M (1000). For example, the number **MDCCLXXVI** is read as 1000 + 500 + 100 + 100 + 50 + 10 + 10 + 5 + 1 = 1776.

A special additional rule: if a smaller digit stands **before** a larger one, it is subtracted. Thus **IX** means 10 − 1 = 9, and **XL** means 50 − 10 = 40. Without this rule Roman numerals would be purely additive.

Other examples of non-positional systems from history include the ancient Egyptian and the Slavic (Cyrillic) numeral systems.

The main drawbacks of non-positional systems are that they need many different symbols for large numbers and they make arithmetic (especially multiplication and division) very difficult. That is why positional systems replaced them.

## Positional systems: base and alphabet

In a **positional** number system the value contributed by a digit equals the digit multiplied by a power of the **base**.

Every positional system is characterized by:
- its **base** (основание) — the number of distinct digits used;
- its **alphabet** — the ordered set of digits from 0 up to (base − 1).

The base tells us how many units of a lower rank are combined into one unit of the next higher rank. For example, in the decimal system 10 ones form one ten.

Each position of a digit is called a **rank** (разряд). Moving one position to the left multiplies the digit's place value by the base; moving right divides it by the base. Ranks are numbered from the decimal point: positions to the left are ... 3, 2, 1, 0 and to the right are −1, −2, ...

## The four systems we use

**Decimal (base 10).** Alphabet: 0–9. Used by people because of counting on ten fingers. The number 237₁₀ means 2×10² + 3×10¹ + 7×10⁰.

**Binary (base 2).** Alphabet: 0, 1. The fundamental system of computers.

**Octal (base 8).** Alphabet: 0–7. Used as a compact way to write binary numbers (one octal digit = three binary digits).

**Hexadecimal (base 16).** Alphabet: 0–9 and A, B, C, D, E, F, where A = 10, B = 11, C = 12, D = 13, E = 14, F = 15. Used in programming to write memory addresses, colours, and binary values compactly (one hex digit = four binary digits).

**Notation.** To avoid ambiguity, the base is written as a subscript: 101₁₀ means "one hundred and one in decimal", while 101₂ means "five" (in binary).

## Why computers use the binary system

A computer is built from electronic elements that can be in two stable states — for example, a transistor is either conducting (1) or not conducting (0). Two-state elements have decisive advantages:

- **Simplicity and reliability.** It is far easier and cheaper to reliably distinguish two clearly different states (on/off, high/low voltage) than, say, ten different voltage levels.
- **Resistance to noise.** A two-level signal can be read confidently even with interference; a ten-level signal would be corrupted easily.
- **Simple logic.** All arithmetic and logic reduce to operations with just 0 and 1, which map directly onto digital circuits (AND, OR, NOT gates).

Because of this, all information inside a computer is ultimately represented as sequences of binary digits — bits.

## Correspondence table 0–15

Knowing the first numbers in all four systems by heart saves a great deal of time:

| Decimal | Binary | Octal | Hexadecimal |
|--------:|-------:|------:|------------:|
| 0 | 0000 | 0 | 0 |
| 1 | 0001 | 1 | 1 |
| 2 | 0010 | 2 | 2 |
| 3 | 0011 | 3 | 3 |
| 4 | 0100 | 4 | 4 |
| 5 | 0101 | 5 | 5 |
| 6 | 0110 | 6 | 6 |
| 7 | 0111 | 7 | 7 |
| 8 | 1000 | 10 | 8 |
| 9 | 1001 | 11 | 9 |
| 10 | 1010 | 12 | A |
| 11 | 1011 | 13 | B |
| 12 | 1100 | 14 | C |
| 13 | 1101 | 15 | D |
| 14 | 1110 | 16 | E |
| 15 | 1111 | 17 | F |

Study the pattern: in octal and hexadecimal new "digits" (10, 11, ...) appear earlier than in decimal, because the base is smaller/larger — the whole numbers 8–15 occupy one digit in hex but spill into two digits in octal.

## Key takeaways

- Non-positional systems (Roman) give each symbol a fixed value; positional systems use powers of the base.
- A positional system is defined by its base and its alphabet.
- Binary is the natural system for computers; octal and hex are compact notations for it.
- The table 0–15 is the foundation for fast conversion in the next lesson.

---

## Common mistakes

- thinking octal and hexadecimal digits continue as 8, 9, 10 — in hex after 9 come A, B, C...;
- writing 16 as a single hex digit — it needs two (10₁₆);
- forgetting the base subscript and misreading binary as decimal.

---

## Self-check questions

1. What distinguishes a positional number system from a non-positional one? Give one example of each.
2. Write the alphabet of the hexadecimal system.
3. Explain in your own words why a computer uses the binary rather than the decimal system.
4. Fill in the table of numbers 0–15 in all four systems from memory.
5. What value does the digit 5 have in 753 in the decimal system? In what position (rank) does it stand?

---

Back to [Course plan](../README.md)
