---
last_modified: 2026-12-17
layout: default
nav_exclude: true
title: "Cutting Stock"
nav_order: 33
lang: en
hreflang_alt: "ja/BAR_CUTTING"
hreflang_lang: "ja"
---

# Cutting Stock Problem
Suppose that we are given $M$ identical bars of fixed length $L$, and a set of $N$ orders specified by pairs $(l_j,c_j)$
($0\leq j\leq N−1$), where $l_j$ is the required length and $c_j$ is the required quantity of order $j$.
The **cutting stock problem** aims to determine how the $M$ bars can be cut to satisfy all orders.

In general, the cutting stock problem is formulated as a minimization problem that seeks to minimize the number of used bars.
For simplicity, in this example we consider the feasibility problem of determining whether the $M$ bars can fulfill all $N$ orders.
The formulation that minimizes the number of bars used is described in the last section.


Let $x_{i,j}$ ($0\leq i\leq M-1, 0\leq j\leq N-1$) denote the number of pieces of order $j$ cut from bar $i$.
The following constraints must be satisfied.

### Order Constraint:
For each order $j$, the total number of pieces assigned across all bars must equal $c_j$:

$$
\begin{aligned}
 \sum_{i=0}^{M-1}x_{i,j} &= c_j & &(0\leq j\leq N-1)
\end{aligned}
$$

### Bar Constraint
For each bar $i$, the total length of the assigned pieces must not exceed $L$:

$$
\begin{aligned}
 \sum_{j=0}^{N-1}l_jx_{i,j} &\leq  L & &(0\leq i\leq M-1)
\end{aligned}
$$

## QUBO++ program
The following QUBO++ program finds a feasible cutting plan using
$M=6$ bars of length $L=60$ and the following $N=4$ orders:

| Order $j$ | 0 | 1 | 2 | 3 |
|:---:|:---:|:---:|:---:|:---:|
| Length $l_j$ | 13 | 23 | 8 | 11 |
| Quantity $c_j$ | 10 | 4 | 8 | 6 |

The QUBO++ program for this cutting stock problem is as follows:
{% raw %}
```cpp

#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  const int L = 60;
  const auto l = qbpp::array({13, 23, 8, 11});
  const auto c = qbpp::array({10, 4, 8, 6});
  const size_t N = l.size();
  const size_t M = 6;

  auto x = qbpp::var_int("x", M, N) == 0;
  for (size_t i = 0; i < M; i++) {
    for (size_t j = 0; j < N; j++) {
      x[i][j] = 0 <= qbpp::var_int() <= c[j];
    }
  }

  auto order_fulfilled_count = qbpp::vector_sum(x, 0);
  auto order_constraint = order_fulfilled_count == c;

  auto bar_length_used = qbpp::expr(M);
  for (size_t i = 0; i < M; i++) {
    bar_length_used[i] = qbpp::sum(x(i) * l);
  }
  auto bar_constraint = 0 <= bar_length_used <= L;

  auto f = qbpp::sum(order_constraint) + qbpp::sum(bar_constraint);
  f.simplify_as_binary();

  auto solver = qbpp::EasySolver(f);
  auto sol = solver.search({{"time_limit", 10.0}, {"target_energy", 0}});
  for (size_t i = 0; i < M; i++) {
    std::cout << "Bar " << i << ":  ";
    for (size_t j = 0; j < N; j++) {
      std::cout << sol(x[i][j]) << "  ";
    }
    std::cout << " used = " << sol(bar_length_used[i])
              << ", waste = " << L - sol(bar_length_used[i]) << std::endl;
  }
  for (size_t j = 0; j < N; j++) {
    std::cout << "Order " << j
              << " fulfilled = " << sol(order_fulfilled_count[j])
              << ", required = " << c[j] << std::endl;
  }
}
```
{% endraw %}
The program creates an `M`$\times$`N` matrix `x` of integer variables, initialized to the constant value 0.
The nested for loops assign to each entry `x[i][j]` a bounded integer variable, `0 <= qbpp::var_int(...) <= c[j]`, so that `x[i][j]` takes a non-negative integer value no greater than `c[j]`.

The constraints are defined as follows:
- `order_fulfilled_count`: an array of $N$ expressions where `order_fulfilled_count[j]` represents the total number of pieces produced for order $j$.
- `order_constraint`: an array of $N$ constraint expressions enforcing `order_fulfilled_count[j] == c[j]` for all $j$.
- `bar_length_used`: an array of $M$ expressions where `bar_length_used[i]` represents the total length used in bar $i$.
- `bar_constraint`: an array of $M$ constraint expressions enforcing `0 <= bar_length_used[i] <= L` for all $i$.
- `f`: the sum of all constraint expressions. After calling `f.simplify_as_binary()`, the Easy Solver searches for a solution with target energy 0 (i.e., all constraints satisfied).

The following output is an example feasible solution:
```
Bar 0:  2  0  0  3   used = 59, waste = 1
Bar 1:  4  0  1  0   used = 60, waste = 0
Bar 2:  1  1  3  0   used = 60, waste = 0
Bar 3:  0  0  4  2   used = 54, waste = 6
Bar 4:  2  1  0  1   used = 60, waste = 0
Bar 5:  1  2  0  0   used = 59, waste = 1
Order 0 fulfilled = 10, required = 10
Order 1 fulfilled = 4, required = 4
Order 2 fulfilled = 8, required = 8
Order 3 fulfilled = 6, required = 6
```
We observe that all $N=4$ orders are fulfilled using $M=6$ bars.

If we set $M=5$, the solver returns the following infeasible solution, in which not all orders are satisfied:
```
Bar 0:  4  0  1  0   used = 60, waste = 0
Bar 1:  0  0  6  1   used = 59, waste = 1
Bar 2:  2  1  0  1   used = 60, waste = 0
Bar 3:  2  0  0  3   used = 59, waste = 1
Bar 4:  1  2  0  0   used = 59, waste = 1
Order 0 fulfilled = 9, required = 10
Order 1 fulfilled = 3, required = 4
Order 2 fulfilled = 7, required = 8
Order 3 fulfilled = 5, required = 6
```

## Using `qbpp::cons()` for the constraints

The order and bar constraints can also be marked as constraints with
`qbpp::cons()`. We also make the integer variables [native integer variables](INTEGER) with
`qbpp::int_var()`, which are not expanded into binary variables and are searched as integers by the solver.
Because `qbpp::cons()` already sums an array of constraints, the
`qbpp::sum(...)` wrappers are dropped; the rest of the program, including the
`sol(bar_length_used[i])` and `sol(order_fulfilled_count[j])` reporting, stays
the same:
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  const int L = 60;
  const auto l = qbpp::array({13, 23, 8, 11});
  const auto c = qbpp::array({10, 4, 8, 6});
  const size_t N = l.size();
  const size_t M = 6;

  auto x = qbpp::int_var("x", M, N) == 0;
  for (size_t i = 0; i < M; i++) {
    for (size_t j = 0; j < N; j++) {
      x[i][j] = 0 <= qbpp::int_var() <= c[j];
    }
  }

  auto order_fulfilled_count = qbpp::vector_sum(x, 0);
  auto order_constraint = qbpp::cons(order_fulfilled_count == c);

  auto bar_length_used = qbpp::expr(M);
  for (size_t i = 0; i < M; i++) {
    bar_length_used[i] = qbpp::sum(x(i) * l);
  }
  auto bar_constraint = qbpp::cons(0 <= bar_length_used <= L);

  auto f = order_constraint + bar_constraint;
  f.simplify();

  auto solver = qbpp::EasySolver(f);
  auto sol = solver.search({{"time_limit", 10.0}, {"target_energy", 0}});
  for (size_t i = 0; i < M; i++) {
    std::cout << "Bar " << i << ":  ";
    for (size_t j = 0; j < N; j++) {
      std::cout << sol(x[i][j]) << "  ";
    }
    std::cout << " used = " << sol(bar_length_used[i])
              << ", waste = " << L - sol(bar_length_used[i]) << std::endl;
  }
  for (size_t j = 0; j < N; j++) {
    std::cout << "Order " << j
              << " fulfilled = " << sol(order_fulfilled_count[j])
              << ", required = " << c[j] << std::endl;
  }
}
```
{% endraw %}
The program finds a feasible cutting plan, for example:
```
Bar 0:  3  0  1  1   used = 58, waste = 2
Bar 1:  2  1  0  1   used = 60, waste = 0
Bar 2:  3  0  1  1   used = 58, waste = 2
Bar 3:  1  2  0  0   used = 59, waste = 1
Bar 4:  1  1  3  0   used = 60, waste = 0
Bar 5:  0  0  3  3   used = 57, waste = 3
Order 0 fulfilled = 10, required = 10
Order 1 fulfilled = 4, required = 4
Order 2 fulfilled = 8, required = 8
Order 3 fulfilled = 6, required = 6
```
The two formulations are equivalent; wrapping the constraints in `qbpp::cons()`
lets the bundled solvers handle them as constraints. `f.cons(sol)` reports the
number of violated constraints (`0` for a feasible plan).

## Minimizing the number of bars used

As noted at the beginning, the cutting stock problem is in general the problem of minimizing the number of bars used.
With `qbpp::viol()` this objective can be written directly.
`qbpp::viol()` takes a comparison and is 0 when the comparison holds and 1 when it does not (see [Nonlinear Functions and Native Constraints](CONSTRAINTS) for details).
Bar $i$ is used when its used length `bar_length_used[i]` is 1 or more.
So `qbpp::viol(bar_length_used[i] <= 0)` is 1 when bar $i$ is used and 0 when it is not.
Applying `qbpp::viol()` to the array comparison `bar_length_used <= 0` gives an array with one such term per bar, and its sum is the number of bars used.

The following program prepares $M=8$ bars and minimizes the number of bars used while fulfilling all the orders:
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  const int L = 60;
  const auto l = qbpp::array({13, 23, 8, 11});
  const auto c = qbpp::array({10, 4, 8, 6});
  const size_t N = l.size();
  const size_t M = 8;

  auto x = qbpp::int_var("x", M, N) == 0;
  for (size_t i = 0; i < M; i++) {
    for (size_t j = 0; j < N; j++) {
      x[i][j] = 0 <= qbpp::int_var() <= c[j];
    }
  }

  auto order_fulfilled_count = qbpp::vector_sum(x, 0);
  auto order_constraint = qbpp::cons(order_fulfilled_count == c);

  auto bar_length_used = qbpp::expr(M);
  for (size_t i = 0; i < M; i++) {
    bar_length_used[i] = qbpp::sum(x(i) * l);
  }
  auto bar_constraint = qbpp::cons(0 <= bar_length_used <= L);

  auto bars_used = qbpp::sum(qbpp::viol(bar_length_used <= 0));

  auto f = bars_used + 100 * (order_constraint + bar_constraint);
  f.simplify();

  auto solver = qbpp::EasySolver(f);
  auto sol = solver.search({{"time_limit", 10.0}, {"target_energy", 6}});
  std::cout << "Bars used = " << sol(bars_used) << std::endl;
  for (size_t i = 0; i < M; i++) {
    std::cout << "Bar " << i << ":  ";
    for (size_t j = 0; j < N; j++) {
      std::cout << sol(x[i][j]) << "  ";
    }
    std::cout << " used = " << sol(bar_length_used[i])
              << ", waste = " << L - sol(bar_length_used[i]) << std::endl;
  }
  for (size_t j = 0; j < N; j++) {
    std::cout << "Order " << j
              << " fulfilled = " << sol(order_fulfilled_count[j])
              << ", required = " << c[j] << std::endl;
  }
}
```
{% endraw %}
There are three changes from the program with `qbpp::cons()`:
- `M`: set to 8 so that there are spare bars.
- `bars_used`: the number of bars used, which is the objective.
- `f`: `bars_used` plus the two constraints with weight 100. The weight is larger than the number of bars `M`, so that keeping the constraints always gives a lower energy than breaking one to save bars.

A `qbpp::viol()` term is part of the objective and is not counted as a constraint.
`f.cons(sol)` counts only the constraints declared with `qbpp::cons()`, so it is `0` whenever all the order and bar constraints hold, however many bars are used.
The number of bars used is read with `sol(bars_used)`.

The total length of the orders is $13\cdot 10+23\cdot 4+8\cdot 8+11\cdot 6=352$ and a bar has length $L=60$, so at least $\lceil 352/60\rceil=6$ bars are needed.
We therefore set `target_energy` to 6, and the search ends as soon as a plan with 6 bars is found.

The program finds a cutting plan such as the following:
```
Bars used = 6
Bar 0:  4  0  1  0   used = 60, waste = 0
Bar 1:  0  0  2  4   used = 60, waste = 0
Bar 2:  4  0  1  0   used = 60, waste = 0
Bar 3:  0  2  0  1   used = 57, waste = 3
Bar 4:  0  2  0  1   used = 57, waste = 3
Bar 5:  2  0  4  0   used = 58, waste = 2
Bar 6:  0  0  0  0   used = 0, waste = 60
Bar 7:  0  0  0  0   used = 0, waste = 60
Order 0 fulfilled = 10, required = 10
Order 1 fulfilled = 4, required = 4
Order 2 fulfilled = 8, required = 8
Order 3 fulfilled = 6, required = 6
```
Two of the 8 bars are left unused, and all the orders are fulfilled with 6 bars.
Since 6 equals the lower bound obtained above, this is the minimum number of bars.
Which pieces are cut from which bar can differ from run to run.
