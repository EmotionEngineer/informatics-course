# 10. Loops. Controlling Repetition

## Learning objectives

After this lesson you will be able to:

- repeat code with `for` loops and `range()`;
- repeat code with `while` loops controlled by a condition;
- use `break`, `continue` and `else` in loops;
- build accumulators (sum, product, counters) and solve series problems.

---

## Why loops

Programs often need to repeat an action many times. Instead of copying the same lines, we use a **loop**. Python has two kinds of loops:

- `for` — repeats a fixed, known number of times (or once per item of a sequence);
- `while` — repeats while a condition stays true (used when the number of repetitions is not known in advance).

This corresponds to the loop (cycle) structure of an algorithm from Section 6.

## The for loop and range()

The general form:

```python
for variable in iterable:
    block of code
```

The most common iterable for counting is `range()`:

```python
for i in range(5):
    print(i)          # prints 0 1 2 3 4
```

`range(start, stop, step)`:

- `range(5)` produces 0, 1, 2, 3, 4 (the stop value is exclusive);
- `range(2, 8)` produces 2, 3, ..., 7;
- `range(0, 10, 2)` produces the even numbers 0, 2, ..., 8;
- `range(5, 0, -1)` produces 5, 4, 3, 2, 1 (a negative step counts down).

```python
for i in range(1, 11):
    print(i, "squared =", i * i)
```

## The while loop

```python
n = 10
while n > 0:
    print(n)
    n = n - 1
```

The loop body repeats while the condition `n > 0` is true. Something inside the body must eventually make the condition false, otherwise the loop never ends (an **infinite loop**). In Colab an infinite loop can be stopped with Runtime → Interrupt.

A classic `while` problem is extracting the digits of a number:

```python
n = int(input("Number: "))
while n > 0:
    digit = n % 10
    print(digit)
    n = n // 10
```

## break and continue

- `break` immediately exits the loop;
- `continue` skips the rest of the current iteration and moves to the next one.

```python
for i in range(1, 100):
    if i % 17 == 0:
        print("first multiple of 17:", i)
        break            # stop after the first found

for i in range(1, 11):
    if i % 2 == 0:
        continue         # skip even numbers
    print(i)             # prints 1 3 5 7 9
```

`break` is often used to search: we stop as soon as the answer is found instead of scanning everything.

## The else clause of a loop

A loop may have an `else` block that runs only if the loop ended **without** a `break`:

```python
for i in range(2, n):
    if n % i == 0:
        print(n, "is not prime")
        break
else:
    print(n, "is prime")
```

If a divisor is found, `break` runs and the `else` is skipped; if no divisor is found, the loop completes and the `else` reports that n is prime.

## Accumulators: sum, product, counter

The standard pattern of a loop is an **accumulator** — a variable that collects the result. The accumulator must be initialized **before** the loop (sum starts at 0, product at 1):

```python
total = 0
for i in range(1, 101):
    total = total + i       # or: total += i
print(total)                # 5050

product = 1
for i in range(1, 6):
    product *= i            # factorial 5! = 120
print(product)

count = 0
for ch in "hello":
    if ch == "l":
        count += 1
print(count)                # 2
```

Python also has shortcut operators: `total += i` is the same as `total = total + i` (and similarly for `-=`, `*=`, `//=`).

## Nested loops

A loop inside another loop is called **nested**. The inner loop runs completely for each pass of the outer loop — useful for rows and columns:

```python
for i in range(1, 4):          # rows
    for j in range(1, 4):      # columns
        print(i, j)
```

## Typical loop problems

- **Sum of a series:** sum 1 + 2 + ... + n, or the squares 1² + 2² + ... + n².
- **Factorial:** n! = 1 × 2 × ... × n.
- **Exponentiation** by repeated multiplication.
- **Primality test:** no divisor in range 2 up to the square root of n.
- **Counting digits** of a number with `while` and `//`.

```python
n = int(input("n: "))
fact = 1
for i in range(2, n + 1):
    fact *= i
print("factorial:", fact)
```

## Key takeaways

- `for` + `range()` handles a known number of repetitions; `while` handles unknown termination.
- `break` exits, `continue` skips to the next iteration, `else` runs when there was no `break`.
- Accumulators (sum, product, counter) are the core technique inside loops.
- Nested loops process rows and columns; while loops are ideal for digit extraction.

---

## Common mistakes

- Forgetting to initialize the accumulator before the loop (sum = 0, product = 1).
- Writing a `while` loop whose condition never becomes false (infinite loop).
- Using `range(n)` and forgetting that it ends at n − 1 (off-by-one errors).
- Modifying the loop variable inside a `for` loop expecting it to change the iteration count.

---

## Self-check questions

1. What does `range(3, 10, 2)` produce?
2. Write a loop that prints all even numbers from 2 to 20.
3. Explain the difference between `break` and `continue`.
4. Why must a sum accumulator start at 0 but a product accumulator start at 1?
5. Write `while` code that counts the digits of a positive integer.

---

Back to [Course plan](../README.md)
