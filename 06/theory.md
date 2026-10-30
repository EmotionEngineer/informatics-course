# 6. Algorithms: Concept, Properties and Representation

## Learning objectives

After this lesson you will be able to:

- define an algorithm and give real-life and computational examples;
- state and explain the five main properties of algorithms;
- represent an algorithm verbally, as a flowchart, in pseudocode and in code;
- identify the flowchart symbols and the three control structures.

---

## What is an algorithm

An **algorithm** is a precise, ordered sequence of actions that transforms input data into a desired result and solves a whole class of similar problems.

The word comes from the medieval scholar **al-Khwarizmi**, whose Latinized name gave us "algorithm". In daily life we follow algorithms without noticing: a cooking recipe, furniture-assembly instructions, or the rules of a board game are algorithms in the broad sense.

For programming, an algorithm is the **idea behind the program**. A program is an algorithm expressed in a programming language so that a computer can execute it. You cannot write a good program without first designing a good algorithm — this is why we study algorithms before writing much code.

## Properties of an algorithm

For a description to count as an algorithm, it must satisfy several essential properties:

1. **Discreteness (step-by-step).** The process is divided into separate elementary steps executed one after another. An algorithm is always a sequence, never one big blurred action.

2. **Determinism (definiteness, unambiguity).** Every step is formulated precisely, so that at each moment the next action is uniquely defined. The executor must not have to guess.

3. **Effectiveness (result).** The algorithm always produces a result; each step is a feasible, elementary operation.

4. **Finiteness.** The algorithm finishes after a finite number of steps and cannot loop forever.

5. **Mass character (generality).** The algorithm solves a **class** of problems, not a single case. For example, "sum the integers from 1 to n" is general; "add 1, 2, 3, 4, 5" is just one calculation, not a strict algorithm.

## Executors and the command system

An algorithm is always written **for an executor** — a person or a device able to perform the described actions. The executor understands only the commands in its **command system**.

- For a cook, the command system is the set of kitchen actions.
- For a computer, it is the set of operations the language or the processor understands.

Consequently, an algorithm must use only commands available to its executor; otherwise it cannot be carried out. This is why the same idea often has to be expressed differently for different executors.

## Forms of representing algorithms

The same algorithm can be presented in several forms, from least to most formal:

1. **Natural language (verbal).** A step-by-step description in words. Easy for humans but long and sometimes ambiguous.
2. **Flowchart (block diagram).** A graphical scheme using standard symbols and arrows. Very clear for seeing the structure.
3. **Pseudocode.** A half-formal notation resembling a program but without strict syntax. A good compromise between readability and precision.
4. **Program code.** The algorithm written in a real programming language (in our course, Python) and ready to be executed.

**Verbal example** — find the largest of three numbers:

1. Read three numbers a, b, c.
2. Set max = a.
3. If b > max, then max = b.
4. If c > max, then max = c.
5. Output max.

## Flowchart symbols

A flowchart uses standard shapes connected by arrows that show the order of execution:

| Symbol | Shape | Meaning |
|--------|-------|---------|
| Start/End | **Oval** | beginning and end of the algorithm |
| Input/Output | **Parallelogram** | reading data or outputting results |
| Action | **Rectangle** | an operation or calculation |
| Condition | **Diamond** | a yes/no question with two exits |
| Direction | **Arrow** | the order of steps |

To read a flowchart you follow the arrows from the start oval; at a diamond you choose one exit depending on the answer to the condition.

## The three basic control structures

Every algorithm, however complex, is built from just three **control structures**:

1. **Linear structure** — steps are executed one after another in the written order.
2. **Branching structure** — a condition selects one of two (or more) paths, which later join again. The pattern is "if a condition holds, do one action, otherwise do another".
3. **Loop (cycle) structure** — a group of steps repeats while a condition holds (or a fixed number of times).

Sequences, branches and loops — combined and nested — can express any algorithm. We will meet them again in Python as ordinary statements, `if/else`, and `for`/`while`.

## Key takeaways

- An algorithm is a precise, ordered, finite set of actions that solves a class of tasks.
- Its properties are discreteness, determinism, effectiveness, finiteness and mass character.
- It is written for a specific executor with a specific command system.
- It can be presented verbally, as a flowchart, in pseudocode, or as code.
- All algorithms combine the linear, branching and loop structures.

---

## Common mistakes

- Confusing a single calculation with an algorithm (an algorithm must be general).
- Writing ambiguous steps that violate determinism.
- Creating non-terminating loops (they violate finiteness).

---

## Self-check questions

1. Define an algorithm and name its five properties.
2. Is a single recipe for one cake an algorithm in the strict sense? Explain.
3. Describe in words the flowchart for finding the largest of three numbers.
4. Give a real-life example for each control structure.
5. Why must an algorithm be written in the executor's command system?

---

Back to [Course plan](../README.md)
