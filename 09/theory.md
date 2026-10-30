# 9. Conditionals and Branching

## Learning objectives

After this lesson you will be able to:

- use `if`, `elif` and `else` to make decisions in a program;
- nest conditions and combine them with `and`, `or`, `not`;
- use the ternary conditional expression;
- solve selection problems such as min/max, divisibility and a quadratic equation.

---

## Decisions in a program

So far our programs ran every line top to bottom — that is the **linear** structure from Section 6. Real problems require choosing between alternatives. Branching is implemented in Python with the conditional statement `if`.

A condition is any expression that evaluates to a boolean value `True` or `False`. Conditions usually use comparison operators (`==`, `!=`, `<`, `>`, `<=`, `>=`) or logical operators (`and`, `or`, `not`).

## The if statement

The simplest form:

```python
age = int(input("Your age: "))
if age >= 18:
    print("You are an adult")
```

If the condition is true, the indented block runs; otherwise it is skipped.

## The if / else statement

When we want one action for true and another for false, we add `else`:

```python
n = int(input("Number: "))
if n % 2 == 0:
    print("even")
else:
    print("odd")
```

Exactly one of the two branches runs.

## The if / elif / else statement

For several mutually exclusive alternatives we chain with `elif` (short for "else if"):

```python
x = int(input("Number: "))
if x > 0:
    print("positive")
elif x < 0:
    print("negative")
else:
    print("zero")
```

- `if` — the first condition to test;
- `elif` — further conditions tested in order, only if all previous ones were false;
- `else` — runs when no earlier condition was true (the `else` part is optional).

Only the first branch whose condition is true executes; the others are skipped.

## Nested conditions

Conditions can be placed inside other conditions. Each level adds indentation:

```python
a = int(input())
b = int(input())
c = int(input())
if a > b:
    if a > c:
        print("a is the largest")
    else:
        print("c is the largest")
else:
    if b > c:
        print("b is the largest")
    else:
        print("c is the largest")
```

Nesting is powerful but deep nesting becomes hard to read. Often it is clearer to combine conditions with logical operators.

## Logical operators and, or, not

Conditions can be joined:

```python
x = 15
if x > 0 and x < 20:
    print("x is between 0 and 20")

if x < 0 or x > 100:
    print("x is outside the range [0, 100]")

ready = False
if not ready:
    print("not ready")
```

The operators work as follows:

- `A and B` is True only if both A and B are True;
- `A or B` is True if at least one of them is True;
- `not A` is True when A is False.

Because Python checks conditions left to right and stops as soon as the result is known (short-circuit evaluation), you can write things like `if x != 0 and 10 / x > 2` safely — the division is only evaluated when `x != 0`.

## Ternary conditional expression

A very short branch that yields a value has a compact form:

```python
status = "adult" if age >= 18 else "minor"
```

This is equivalent to:

```python
if age >= 18:
    status = "adult"
else:
    status = "minor"
```

Use the ternary form only when it keeps the code readable.

## Typical selection problems

**Minimum and maximum of several numbers.** Compare pairwise and keep the current best:

```python
a = int(input())
b = int(input())
c = int(input())
mx = a
if b > mx:
    mx = b
if c > mx:
    mx = c
print("max:", mx)
```

**Divisibility check.** A number n is divisible by k when `n % k == 0`:

```python
n = int(input())
if n % 5 == 0:
    print("divisible by 5")
else:
    print("not divisible by 5")
```

**Quadratic equation** ax² + bx + c = 0. Compute the discriminant D = b² − 4ac and branch on its sign:

```python
a = float(input())
b = float(input())
c = float(input())
D = b * b - 4 * a * c
if D > 0:
    x1 = (-b + D ** 0.5) / (2 * a)
    x2 = (-b - D ** 0.5) / (2 * a)
    print("two roots:", x1, x2)
elif D == 0:
    x = -b / (2 * a)
    print("one root:", x)
else:
    print("no real roots")
```

## Key takeaways

- `if`/`elif`/`else` selects which block runs based on conditions.
- Nested and logically combined conditions express complex decisions.
- The ternary form `value if cond else other` gives a compact single value.
- Selection solves problems such as min/max, divisibility and equation roots.

---

## Common mistakes

- Writing a semicolon or missing the colon `:` at the end of the `if` line.
- Forgetting indentation — the body of the branch must be indented.
- Using `=` (assignment) instead of `==` (comparison) in a condition.
- Believing several `if`s are equivalent to `elif`s — with separate `if`s every branch is tested.

---

## Self-check questions

1. Write an `if/elif/else` that prints whether an input number is positive, negative or zero.
2. What is the difference between two separate `if` statements and one `if/elif` chain?
3. Give the value of `(5 > 3) and not (2 == 2)`.
4. Rewrite the branch "if x >= 0 print x else print -x" using the ternary operator.
5. When solving a quadratic equation, which cases must the program handle?

---

Back to [Course plan](../README.md)
