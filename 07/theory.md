# 7. Introduction to Python. Working in Google Colab

## Learning objectives

After this lesson you will be able to:

- explain why Python suits a beginner;
- work in Google Colab: code cells, Markdown cells and running order;
- write programs with `print()` and read input with `input()`;
- use comments and correct indentation;
- save, export and share a Colab notebook.

---

## Why Python

Python is one of the most popular programming languages and an ideal first language because:

- **Readable.** Its syntax is close to plain English, so you can almost read a program like text.
- **Simple structure.** Indentation (leading spaces) marks code blocks instead of the braces used by many other languages.
- **High level.** Python handles many low-level details automatically.
- **Universal.** The same language is used for education, data science, web development, automation and machine learning.

Python code is executed by an **interpreter**, which reads and runs the program step by step. This makes experimentation fast: you type code, run it and immediately see the result.

## What is Google Colab

**Google Colab** is a free cloud service that lets you write and run Python in the browser — nothing needs to be installed on your computer. It is built on the widely used **Jupyter** notebook technology.

A Colab document is a **notebook** with the extension `.ipynb`, made of **cells**:

- **Code cells** hold Python programs. Run a cell by clicking its play button or pressing **Shift+Enter**.
- **Text (Markdown) cells** hold formatted explanations written in the simple **Markdown** notation. They are not executed.

Two rules about notebooks are essential:

- Cells run **in order from top to bottom** (when you run them in order).
- Variables created in one cell remain available in all later cells of the same session. This is convenient but can cause bugs if you run cells out of order.

Create a notebook at colab.research.google.com → File → New notebook. Python is already installed there — there is no setup step.

## Output with print()

In a code cell type and run:

```python
print("Hello, world!")
```

The function `print()` outputs its arguments to the screen. You can print several values in one call, separated by commas:

```python
name = "Anna"
age = 18
print("Hello,", name, "you are", age)
```

`print()` automatically places spaces between comma-separated values and adds a newline at the end. Useful options: `print(..., end="")` removes the trailing newline, and `print(..., sep="")` removes the separators.

Arithmetic works directly inside print:

```python
print(2 + 2)     # -> 4
print(7 // 2)    # -> 3
```

## Comments and indentation

**Comments** explain code to humans and are ignored by Python. They begin with `#`:

```python
# this is a comment
print("output")   # inline comment after code
```

Write useful comments that say *why*, not the obvious *what*.

**Indentation** is a defining feature of Python: it determines which statements belong to a block (inside an `if`, a loop, or a function). Inconsistent indentation raises an `IndentationError`. The conventional amount is four spaces:

```python
if age >= 18:
    print("adult")   # indented -> inside the if
print("done")        # not indented -> always runs
```

## Reading input with input()

To get data from the user we use `input()`:

```python
name = input("What is your name? ")
print("Hello,", name)
```

Key facts:

- `input()` **always returns a string**, whatever the user types.
- The text in brackets is a prompt shown to the user.
- In Colab, input appears as a small field **under the cell**; you type there and press Enter.

Because `input()` returns a string, to read a number you must convert it:

```python
age = input("Age: ")    # a string, e.g. "18"
age = int(age)          # now an integer
# or more briefly:
n = int(input("Number: "))
```

## Saving, exporting and sharing notebooks

Colab notebooks live in **Google Drive** and save automatically. Useful actions:

- **Rename** via the title at the top — use your full name and group number.
- **Export to .py:** File → Download → Download .py (this saves only the code cells).
- **Export to .ipynb:** to keep the whole notebook with all cells.
- **Share:** click the Share button (top right) → set access to *Anyone with the link* (Viewer) → copy the link. This link is how you submit your homework.

Good course habit: run every cell from top to bottom before sharing, so the teacher sees all the outputs.

## Key takeaways

- Python is readable and high-level; Google Colab runs it in the browser with no installation.
- A notebook contains ordered code cells and Markdown cells; variables persist across cells.
- `print()` outputs, `input()` reads a string that often needs conversion with `int()` or `float()`.
- Comments start with `#`; indentation defines blocks.
- Share notebooks by link to submit your work.

---

## Common mistakes

- Forgetting that `input()` returns a string, so numbers must be converted.
- Mixing tabs and spaces in indentation (causes `IndentationError`).
- Running cells out of order and relying on variables that have not been defined yet.

---

## Self-check questions

1. What is a code cell and what is a Markdown cell? How do you run one?
2. Write a program that reads your name and age and prints them.
3. Why does `input()` return a string, and how do you read an integer?
4. Why is indentation important in Python?
5. List two ways to export or share a Colab notebook.

---

Back to [Course plan](../README.md)
