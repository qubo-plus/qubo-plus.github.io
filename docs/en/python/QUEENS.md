---
last_modified: 2026-12-09
layout: default
nav_exclude: true
title: "N-Queens"
nav_order: 81
lang: en
hreflang_alt: "ja/python/QUEENS"
hreflang_lang: "ja"
---

# N-Queens Problem
The **8-Queens problem** aims to place 8 queens on a chessboard so that no two queens attack each other; that is, no two queens share the same row, the same column, or the same diagonal (in either direction).
The **N-Queens problem** generalizes this: place
$N$ queens on an $N\times N$ chessboard under the same conditions.

To formulate this problem using PyQBPP, we use an $N\times N$ matrix $X=(x_{i,j})$ of binary variables, where
$x_{i,j}=1$ if a queen is placed at row $i$ and column $j$, and $x_{i,j}=0$ otherwise.
We impose the following constraints:
- Exactly one queen in each row:

$$
\begin{aligned}
\sum_{j=0}^{N-1} x_{i,j}&=1 && (0\leq i\leq N-1)
\end{aligned}
$$

- Exactly one queen in each column:

$$
\begin{aligned}
\sum_{i=0}^{N-1} x_{i,j}&=1 && (0\leq j\leq N-1)
\end{aligned}
$$

- At most one queen on each diagonal (from top-right to bottom-left):
A diagonal is characterized by $i+j=k$.
We consider only diagonals of length at least 2, i.e.,
$k=1,2,\ldots,2N−3$, and require:

$$
\begin{aligned}
0\leq \sum_{\substack{0\le i,j \le N-1\\ i+j=k}}x_{i,j}\leq 1 &&(1\leq k\leq 2N-3)
\end{aligned}
$$

- The sum of each anti-diagonal of $X$ is 0 or 1:
An anti-diagonal is characterized by $j−i=d$.
We consider only anti-diagonals of length at least 2, i.e.,
$d=−(N−2),\ldots,(N−2)$, and require:

$$
\begin{aligned}
0\leq \sum_{\substack{0\le i,j \le N-1\\ j-i=d}}x_{i,j}\leq 1 &&(-(N-2)\leq d\leq (N-2))
\end{aligned}
$$

{% include video_embed.html slug="nqueens" %}

The video solves the N-Queens problem in three ways, with penalty expressions, `cons()` and `distinct()`, and compares the solving times for several board sizes. The programs in the video, chapter by chapter, are on the page [Video: The N-Queens Problem](VIDEO_NQUEENS).

## PyQBPP program
The following PyQBPP program declares the constraints above with [`qbpp.cons()`](CONSTRAINTS) and then finds a feasible solution using the Easy Solver:
{% raw %}
```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))

f = qbpp.cons(qbpp.vector_sum(x, axis=0) == 1) + \
    qbpp.cons(qbpp.vector_sum(x, axis=1) == 1)

m = 2 * n - 3
a = qbpp.expr(shape=m)
b = qbpp.expr(shape=m)

for i in range(m):
    k = i + 1
    for r in range(n):
        c = k - r
        if 0 <= c < n:
            a[i] += x[r][c]

    d = i - (n - 2)
    for r in range(n):
        c = r + d
        if 0 <= c < n:
            b[i] += x[r][c]

f += qbpp.cons(a <= 1)
f += qbpp.cons(b <= 1)

f.simplify_as_binary()

solver = qbpp.EasySolver(f)
sol = solver.search(target_energy=0)
for i in range(n):
    for j in range(n):
        print("Q" if sol(x[i][j]) == 1 else ".", end="")
    print()
print(f"violated constraints = {f.cons(sol)}")
```
{% endraw %}
An `n`$\times$`n` matrix `x` of binary variables is introduced, where `x[i][j] = 1` indicates that a queen is placed at row `i` and column `j`.
The column-wise sums are computed using `qbpp.vector_sum(x, axis=0)`, which returns a vector of `n` expressions (one per column).
Applying `... == 1` element-wise produces an array of constraints that each column sum equals 1.
Similarly, we build the row-wise one-hot constraints using `qbpp.vector_sum(x, axis=1)`.
Wrapping an array of constraints with `qbpp.cons(...)` declares all of its constraints at once, which are then combined into `f`.

To enforce diagonal constraints, we build two vectors of expressions, `a` and `b`, each of length `m = 2*n - 3`, using `qbpp.expr(shape=m)` which creates a one-dimensional array of zero expressions.
For each index `i`, `a[i]` accumulates variables on a diagonal with a fixed value of `r + c` (diagonals from top-right to bottom-left), excluding diagonals of length 1.
Similarly, `b[i]` accumulates variables on an anti-diagonal with a fixed value of `c - r` (diagonals from top-left to bottom-right), again excluding diagonals of length 1.
The element-wise comparison `a <= 1` (and similarly for `b`) produces an array of constraints that each diagonal/anti-diagonal contains at most one queen.
They are declared with `qbpp.cons(...)` and added to `f`.

After simplifying the expression with the in-place call `f.simplify_as_binary()`, the Easy Solver searches for a solution with target energy 0 by passing `target_energy=0` as a keyword argument to `search()`.
For an expression with declared constraints, the search stops when the energy is at most the target and all constraints are satisfied.
The returned object `sol` supports evaluation via the call syntax `sol(x[i][j])`, which returns the assigned value (0 or 1) of the binary variable `x[i][j]`.
The resulting assignment `sol` is then printed as an 8-by-8 board, where `Q` denotes a queen and `.` denotes an empty square.
Since `sol(x[i][j])` returns an integer value, it is compared with `1` to decide whether to print `Q` or `.`.
Finally, the number of violated constraints `f.cons(sol)` is printed.
For example, the program may produce the following output:
```
......Q.
.Q......
.....Q..
..Q.....
Q.......
...Q....
.......Q
....Q...
violated constraints = 0
```
This output confirms a valid placement of eight queens, since no two queens share the same row, column, diagonal, or anti-diagonal.

## Writing the row and column conditions with the structural constraint `distinct()`
The row and column conditions can also be written with the [structural constraint](STRUCTURAL) `qbpp.distinct(x)` of QUBO++.
`qbpp.distinct(x)` states that "exactly one variable is 1 in each row of `x`, and the columns where the rows have their 1 are all different".
For an $N\times N$ array `x`, this is the same as placing exactly one queen in each row and in each column.
Change the first statement that builds `f` in the program above (the two `qbpp.cons()` for the rows and the columns) to the following line:
```python
f = qbpp.distinct(x)
```
The diagonal conditions are added with `qbpp.cons()` as before.
A structural constraint is a constraint without a weight: the solver searches only placements with exactly one queen in each row and each column, and looks for one that satisfies the diagonal conditions.
It therefore finds a solution quickly even for a large $N$.
The output has the same form as that of the program above.
Structural constraints are supported by the EasySolver and the ABS3Solver (for MIP solvers, see the table in [Structural constraints](STRUCTURAL#solver-support)). The ExhaustiveSolver does not support them.
