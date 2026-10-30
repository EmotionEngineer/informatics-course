# 8. Variables, Data Types and Operations

## Learning objectives

After this lesson you will be able to:

- explain variables and assignment;
- distinguish the basic data types `int`, `float`, `str`, `bool`;
- convert values between types;
- use arithmetic, string, comparison and logical operations with correct precedence.

---

## Variables and assignment

A **variable** is a named place in memory that stores a value. To put a value into a variable we use assignment with the single equals sign `=`:

```python
age = 18
pi = 3.14
name = "Anna"
ready = True
```

Read `age = 18` as "the variable age is assigned the value 18". Testing for equality is different and uses `==` (see below).

Python is **dynamically typed**: you do not declare a variable's type; Python infers it from the value you assign. The same variable can even be reassigned a value of a different type later (though that is usually poor practice).

Rules for variable names:

- must start with a letter or an underscore `_`;
- may contain only letters, digits and underscores;
- must not be a Python keyword (`if`, `for`, `while`, `def`, ...);
- are case-sensitive: `age`, `Age` and `AGE` are three different variables.

The common style convention is `snake_case`, for example `user_age` and `total_sum`.

## Basic data types

Python provides many built-in types. The four most basic are:

| Type | Meaning | Example |
|------|---------|---------|
| `int` | integer | `42`, `-7` |
| `float` | real number | `3.14`, `2.5`, `1e3` |
| `str` | string (text) | `"hello"`, `'x'` |
| `bool` | logical value | `True`, `False` |

Check the type of any value with `type()`:

```python
print(type(42))     # <class 'int'>
print(type(3.14))   # <class 'float'>
print(type("a"))    # <class 'str'>
print(type(True))   # <class 'bool'>
```

## Type conversion

Values are converted with built-in functions that return a new value of the requested type:

```python
int("25")     # -> 25
float("2.5")  # -> 2.5
str(42)       # -> "42"
int(3.99)     # -> 3    (truncates, does not round)
float(7)      # -> 7.0
bool(0)       # -> False
bool(5)       # -> True
```

**Caution.** Converting a string that is not a valid number raises a `ValueError`:

```python
int("abc")    # ValueError
```

We will learn how to catch such errors safely in Section 16.

## Arithmetic operations

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `+` | addition | `7 + 2` | 9 |
| `-` | subtraction | `7 - 2` | 5 |
| `*` | multiplication | `7 * 2` | 14 |
| `/` | true division (float) | `7 / 2` | 3.5 |
| `//` | integer (floor) division | `7 // 2` | 3 |
| `%` | remainder (modulo) | `7 % 2` | 1 |
| `**` | exponentiation | `2 ** 3` | 8 |

Integer division `//` and remainder `%` are extremely useful:

```python
print(17 // 5)   # 3
print(17 % 5)    # 2
# indeed, 17 = 5*3 + 2
```

An integer is even when `n % 2 == 0`; the last digit of a number is `n % 10`; and `n // 10` removes the last digit.

**Operator precedence** from highest to lowest: parentheses `( )`, then exponentiation `**`, then `*`, `/`, `//`, `%`, then `+`, `-`. Use parentheses to make expressions clear:

```python
print(2 + 3 * 4)     # 14  (multiplication first)
print((2 + 3) * 4)   # 20  (parentheses force addition first)
```

## Operations with strings

Strings support concatenation and repetition:

```python
"ab" + "cd"    # -> "abcd"
"ab" * 3       # -> "ababab"
```

**Indexing** accesses one character by its position. Positions start at 0, and negative indices count from the end:

```python
s = "Python"
s[0]    # "P"
s[-1]   # "n"
```

**Slicing** `[start:end]` extracts a substring; the end index is exclusive:

```python
s[1:4]    # "yth"
s[:3]     # "Pyt"
s[3:]     # "hon"
s[::-1]   # "nohtyP"
```

Strings behave differently from numbers: `"5" + "5"` is `"55"` (joining), while `5 + 5` is `10`. Mixing incompatible types, such as `"a" + 1`, raises a `TypeError`.

## Comparison and logical operations

Comparisons return boolean values: `==` (equal), `!=` (not equal), `<`, `>`, `<=`, `>=`.

```python
print(5 == 5)   # True
print(5 != 3)   # True
print(5 < 3)    # False
```

Logical operators combine boolean values:

- `and` — True only if both operands are True;
- `or` — True if at least one operand is True;
- `not` — negates its operand.

```python
x = 7
print(x > 0 and x < 10)   # True
print(x < 0 or x > 100)   # False
print(not (x == 7))       # False
```

Comparisons and logical operations are the ingredients of conditions, which we use in the next lesson.

## Key takeaways

- A variable is a named memory cell; `=` assigns, `==` compares.
- Basic types are `int`, `float`, `str`, `bool`; check them with `type()`.
- Convert with `int()`, `float()`, `str()`; invalid input raises `ValueError`.
- Arithmetic includes `//`, `%`, `**`; use parentheses for clarity.
- Strings concatenate, repeat, index and slice.
- Comparisons together with `and`/`or`/`not` yield booleans for conditions.

---

## Common mistakes

- Confusing `=` (assignment) with `==` (comparison).
- Doing arithmetic on the result of `input()` without converting it first.
- Expecting `7 / 2` to be an integer — true division always gives a float; use `//`.
- Adding a string and a number (raises `TypeError`).

---

## Self-check questions

1. What is the difference between `=` and `==` in Python?
2. What does `type(2.0)` return, and why is `2.0` not an `int`?
3. Use `//` and `%` to split a two-digit number into its digits.
4. Give the results of `10 // 3`, `10 % 3`, `2 ** 4`.
5. Give the output of concatenating `"ab"` and `"cd"`, and of the slice `s[1:4]` for `s = "Python"`.

---

Back to [Course plan](../README.md)
