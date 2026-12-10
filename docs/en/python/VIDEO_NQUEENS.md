---
last_modified: 2026-12-09
layout: default
nav_exclude: true
title: "Video: The N-Queens Problem"
description: "The chapters of the video \"QUBO++ Case Study: The N-Queens Problem (Python)\", with the programs and outputs shown in it."
lang: en
hreflang_alt: "ja/python/VIDEO_NQUEENS"
hreflang_lang: "ja"
video: nqueens
---

# Video: The N-Queens Problem (Python)

This is a guide to the video "QUBO++ Case Study: The N-Queens Problem (Python)".
For each chapter, it summarizes the main points, the programs and outputs shown in the video, and links to the pages with detailed explanations.
Click "▶ Play the video from …" to play the video from that scene.

{% include video_embed.html slug="nqueens" %}

In this video:

- The N-Queens problem, placing $N$ queens on an $N\times N$ board so that no two attack each other, with one variable $x$ per square
- The same conditions written in three ways
  - penalty expressions, constraints declared with `qbpp.cons()`, and the structural constraint `qbpp.distinct()`
- The three solved with the same EasySolver, comparing the solving time, the time to build the expression, and the memory

Back to the list of [videos (case studies)](../VIDEO_CASE_STUDIES)

## Introduction

{% include video_seek.html t="0:00" %}

- The problem of placing $N$ queens on an $N\times N$ board so that no two attack each other is written as a program in three ways: penalty expressions, the way with `cons()`, and the way with `distinct()`.
- The three are solved with the same solver and their solving times are compared. On large boards, only the way with `distinct()` is orders of magnitude faster.

## The N-Queens Problem

{% include video_seek.html t="0:36" %}

- A chess queen moves any number of squares across, up and down, and diagonally, and can capture a piece on a square it can reach.
- The N-Queens problem places $N$ queens on an $N\times N$ board so that no two attack each other: no two queens in the same row, the same column, or on the same diagonal.
- A $4\times 4$ board has 2 answers and an $8\times 8$ board has 92. The $2\times 2$ and $3\times 3$ boards have no answer, and every board of $4\times 4$ or larger has one.

## Variables and Conditions

{% include video_seek.html t="1:26" %}

- Each square gets one 0-1 variable. The variable of the square in row $r$ and column $c$ is $x_{r,c}$: $x_{r,c}=1$ puts a queen there and $0$ does not. An $8\times 8$ board has 64 variables.
- There are three kinds of conditions: in each row and each column the sum of $x$ is 1 (exactly one queen), and on each diagonal it is at most 1 (at most one queen). There are more diagonals than rows and some have no queen, so the diagonals use "at most 1".
- On a diagonal going up to the right, $r+c$ is the same; on a diagonal going down to the right, $r-c$ is the same. In each direction there are $2N-1$ diagonals, and the two at the ends are the single corner squares. On a one-square diagonal the sum of $x$ is 0 or 1, so the condition always holds, and the conditions go on the other $2N-3$ diagonals in each direction (13 each on an $8\times 8$ board):

$$
\begin{aligned}
\sum_{c} x_{r,c} &= 1 && (0\le r\le N-1)\\
\sum_{r} x_{r,c} &= 1 && (0\le c\le N-1)\\
\sum_{r+c=k} x_{r,c} &\le 1 && (1\le k\le 2N-3)\\
\sum_{r-c=d} x_{r,c} &\le 1 && (-(N-2)\le d\le N-2)
\end{aligned}
$$

## The Common Part of the Program

{% include video_seek.html t="2:35" %}

The first half of the program is the same for the three ways:

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]
```

- `n` is the size of the board. `qbpp.var` makes the $n\times n$ array `x` of variables.
- `a` and `b` are arrays of expressions that hold the sum of $x$ on each diagonal; `qbpp.expr` makes an array of $2n-1$ empty expressions.
- The double loop visits every square and adds its $x$ to the sum of its up-right diagonal `a[r + c]` and of its down-right diagonal `b[r - c + n - 1]`. $r-c$ takes the values $-7$ to $7$, so $n-1$ is added to number them 0 to 14.
- Only the part that builds `f` after this differs among the three ways. `f` is built so that an assignment that makes `f` zero is an answer.

## Way 1: Penalty Expressions

{% include video_seek.html t="3:40" %}

- An expression that is 0 when a condition holds and positive when it is broken is a penalty expression. With $s$ the sum of $x$ in a row, the penalty expression for $s=1$ is $(s-1)^2$ (1, 0, 1, 4 for $s=0,1,2,3$).
- For a diagonal, the condition $s\le 1$ has the penalty expression $s(s-1)$ (0, 0, 2, 6 for $s=0,1,2,3$).

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.sum(qbpp.vector_sum(x, axis=1) == 1) + \
    qbpp.sum(qbpp.vector_sum(x, axis=0) == 1) + \
    qbpp.sum(a[1:-1] <= 1) + qbpp.sum(b[1:-1] <= 1)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(target_energy=0)
for r in range(n):
    print(" ".join("Q" if sol(x[r][c]) == 1 else "." for c in range(n)))
print(f"energy = {sol.energy}, terms = {f.term_count()}")
```
```
. . . Q . . . .
Q . . . . . . .
. . . . Q . . .
. . . . . . . Q
. . . . . Q . .
. . Q . . . . .
. . . . . . Q .
. Q . . . . . .
energy = 0, terms = 792
```

- `qbpp.vector_sum(x, axis=1)` is the array of the row sums, and `== 1` turns it into the array of the rows' penalty expressions. `qbpp.sum` adds all the elements. With `axis=0` it is the column sums.
- `a[1:-1]` is `a` without its first and last elements (the corner diagonals). The range is 1 wide, so `<= 1` becomes $s(s-1)$ without auxiliary variables.
- `f` is 0 or more, and 0 only when every condition holds. Every condition gives 0 when it holds, so no weights are needed.
- With `target_energy=0`, `search` stops when it finds a solution with energy 0. The answer may change from run to run. The last number is the number of terms of `f`.

Penalty expressions are explained in detail on the [Comparison Constraints](COMPARISON) page.

## The Number of Terms

{% include video_seek.html t="5:40" %}

- Expanding $s(s-1)$ or $(s-1)^2$ gives one product term for each pair of squares on the same line. For example, the four-square diagonal `a[3]` gives six terms.
- The number of terms is the number of squares plus the number of pairs of squares on the same line: 792 on an $8\times 8$ board, about 1.66 million on $100\times 100$, and about 1.67 billion on $1000\times 1000$.
- The number of terms grows roughly with $N^3$ (about $\frac{5}{3}N^3$): when $N$ grows 10 times, the terms grow about 1000 times. The time and memory to build the expression grow with the terms.

## Way 2: cons()

{% include video_seek.html t="6:30" %}

Replacing `qbpp.sum` with `qbpp.cons` in the penalty program is all it takes: four places differ.

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.cons(qbpp.vector_sum(x, axis=1) == 1) + \
    qbpp.cons(qbpp.vector_sum(x, axis=0) == 1) + \
    qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(target_energy=0)
for r in range(n):
    print(" ".join("Q" if sol(x[r][c]) == 1 else "." for c in range(n)))
print(f"energy = {sol.energy}, violated = {f.cons(sol)}")
```
```
Q . . . . . . .
. . . . Q . . .
. . . . . . . Q
. . . . . Q . .
. . Q . . . . .
. . . . . . Q .
. Q . . . . . .
. . . Q . . . .
energy = 0, violated = 0
```

- A comparison wrapped in `cons()` is treated as a constraint. The polynomial part of `f` is empty, and `f` holds only the list of constraints. The solver receives the constraints as they are, without expanding them into an expression.
- The energy is the sum of the squared violations of the constraints, and it is 0 only when every constraint holds. `f.cons(sol)` is the number of constraints that do not hold.
- There are $N$ row constraints, $N$ column constraints and $2\times(2N-3)$ diagonal constraints: $6N-6$ in all (42 on an $8\times 8$ board, and only 5,994 on $1000\times 1000$). The expression does not grow with the board.

On a $4\times 4$ board, `print(f)` shows one constraint per line:

```python
import pyqbpp as qbpp

n = 4
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.cons(qbpp.vector_sum(x, axis=1) == 1) + \
    qbpp.cons(qbpp.vector_sum(x, axis=0) == 1) + \
    qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()
print(f)
```
```
cons(x[0][0] +x[0][1] +x[0][2] +x[0][3] == 1)
+cons(x[1][0] +x[1][1] +x[1][2] +x[1][3] == 1)
+cons(x[2][0] +x[2][1] +x[2][2] +x[2][3] == 1)
+cons(x[3][0] +x[3][1] +x[3][2] +x[3][3] == 1)
+cons(x[0][0] +x[1][0] +x[2][0] +x[3][0] == 1)
+cons(x[0][1] +x[1][1] +x[2][1] +x[3][1] == 1)
+cons(x[0][2] +x[1][2] +x[2][2] +x[3][2] == 1)
+cons(x[0][3] +x[1][3] +x[2][3] +x[3][3] == 1)
+cons(x[0][1] +x[1][0] <= 1)
+cons(x[0][2] +x[1][1] +x[2][0] <= 1)
+cons(x[0][3] +x[1][2] +x[2][1] +x[3][0] <= 1)
+cons(x[1][3] +x[2][2] +x[3][1] <= 1)
+cons(x[2][3] +x[3][2] <= 1)
+cons(x[0][2] +x[1][3] <= 1)
+cons(x[0][1] +x[1][2] +x[2][3] <= 1)
+cons(x[0][0] +x[1][1] +x[2][2] +x[3][3] <= 1)
+cons(x[1][0] +x[2][1] +x[3][2] <= 1)
+cons(x[2][0] +x[3][1] <= 1)
```

`cons()` is explained in detail on the [Nonlinear Functions and Native Constraints](CONSTRAINTS) page.

## Way 3: distinct()

{% include video_seek.html t="7:41" %}

The two lines of the row and column conditions become one line, `qbpp.distinct(x)`. The diagonal conditions stay with `cons()`:

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.distinct(x) + qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(target_energy=0)
for r in range(n):
    print(" ".join("Q" if sol(x[r][c]) == 1 else "." for c in range(n)))
print(f"energy = {sol.energy}, violated = {f.cons(sol)}")
```
```
. . . Q . . . .
. Q . . . . . .
. . . . . . Q .
. . Q . . . . .
. . . . . Q . .
. . . . . . . Q
Q . . . . . . .
. . . . Q . . .
energy = 0, violated = 0
```

- `qbpp.distinct(x)` is the condition that each row of `x` has exactly one 1 and that the columns of the 1s all differ. So each row and each column has exactly one queen.
- The `distinct()` condition is a constraint without a weight, and the solver searches only the assignments that satisfy it. For example, swapping the columns of the queens of two rows keeps one queen per row and column. Repeating such swaps, the solver reduces the overlaps on the diagonals.
- The 64 variables of an $8\times 8$ board have $2^{64}$ assignments (about 18 quintillion), but there are only $8!=40{,}320$ placements with one queen per row and column. The returned solution always has one queen per row and column.

On a $4\times 4$ board, `print(f)` shows the `distinct` line and the diagonal constraints:

```python
import pyqbpp as qbpp

n = 4
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.distinct(x) + qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()
print(f)
```
```
distinct(4 rows, 4 values)
+cons(x[0][1] +x[1][0] <= 1)
+cons(x[0][2] +x[1][1] +x[2][0] <= 1)
+cons(x[0][3] +x[1][2] +x[2][1] +x[3][0] <= 1)
+cons(x[1][3] +x[2][2] +x[3][1] <= 1)
+cons(x[2][3] +x[3][2] <= 1)
+cons(x[0][2] +x[1][3] <= 1)
+cons(x[0][1] +x[1][2] +x[2][3] <= 1)
+cons(x[0][0] +x[1][1] +x[2][2] +x[3][3] <= 1)
+cons(x[1][0] +x[2][1] +x[3][2] <= 1)
+cons(x[2][0] +x[3][1] <= 1)
```

More details are on the [Structural Constraints](STRUCTURAL) and [N-Queens Problem](QUEENS) pages.

## Comparing the Three

{% include video_seek.html t="8:57" %}

The three ways were solved for several board sizes $N$ and timed (median, seconds):

| $N$ | penalty expressions | `cons()` | `distinct()` |
|---|---|---|---|
| 100 | 0.088 | 0.095 | 0.0019 |
| 500 | 2.52 | 14.6 | 0.059 |
| 1000 | 49.1 | 88.8 | 0.101 |
| 2000 | — | not solved in 300 s | 0.604 |
| 4000 | — | — | 2.40 |
| 10000 | — | — | 15.1 |

Conditions: QUBO++ 2026.12.08, Python 3.12, EasySolver, CPU: AMD EPYC 9965 (2.25 GHz, up to 3.7 GHz), 48 cores, 754 GB memory. `target_energy=0`, a time limit of 300 s (600 s for `distinct()` at $N=4000$, 900 s at 8000 and above), the median of 5 runs for $N\le 2000$.

- Penalty expressions and `cons()` take sharply more time as $N$ grows. `cons()` did not solve $N=2000$ within 300 s.
- For penalty expressions, building time and memory become the problem: at $N=1000$, building the expression took 56 s and 125 GB of memory (0.8 s and 1.4 GB for `cons()`). At $N=2000$ there would be 13.3 billion terms, so it was not run.
- `distinct()` searches only placements with one queen per row and column, and all that remains is to reduce the overlaps on the diagonals, so it solves orders of magnitude faster than the other two. Its building time and memory are as small as those of `cons()`.
- The numbers are one example from this measurement. Times change with the computer and the QUBO++ version.

## A Large Board

{% include video_seek.html t="10:42" %}

- With `distinct()`, a $10000\times 10000$ board (100 million variables) was solved. The program only changes the value of `n` to 10000. A solution was found in 15 seconds.
- As penalty expressions, it would have about 1.67 trillion terms.
- The video shows the queens of the solution as dots and zooms in on the top-left part to check that every row and every column has one queen and every diagonal has at most one.

## Summary

{% include video_seek.html t="11:14" %}

- Penalty expressions combine the conditions into one polynomial. As the board grows, the number of terms grows with $N^3$. To pass the problem to other QUBO solvers, the penalty form is needed.
- `cons()` passes the constraints to the solver unexpanded, so the expression stays small.
- `distinct()` lets the solver handle one per row and column directly. Writing fixed forms with `distinct()` and the rest with `cons()` solves fast.
