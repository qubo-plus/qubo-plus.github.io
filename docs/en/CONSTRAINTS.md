---
last_modified: 2026-12-17
layout: default
nav_exclude: true
title: "Nonlinear Functions and Native Constraints"
nav_order: 27
lang: en
hreflang_alt: "ja/CONSTRAINTS"
hreflang_lang: "ja"
---

# Nonlinear Functions and Native Constraints

QUBO++ supports the following **nonlinear functions** directly inside
expressions:

| Function | Value | Typical use |
|---|---|---|
| `qbpp::abs(f)` / `qbpp::abs(f, 2)` | $\lvert f \rvert$ / $\lvert f \rvert^2$ | minimizing errors and deviations |
| `qbpp::relu(f)` / `qbpp::relu(f, 2)` | $\max(0, f)$ / $\max(0, f)^2$ | penalizing the excess over a threshold |
| `qbpp::max(f, g)` / `qbpp::min(f, g)` | maximum / minimum of two expressions | partition problems, minimizing a makespan, etc. |
| `qbpp::cons(l <= f <= u)` etc. | squared violation (0 when satisfied) | **declaring constraints** |
| `qbpp::viol(l <= f <= u)` etc. | 1 when violated (0 when satisfied) | counting violated conditions, fixed costs, logical operations |

The solvers bundled with QUBO++ handle the function values directly and
search efficiently — there is no need to design auxiliary variables or
penalty polynomials by hand. These functions can also be combined with
[Native Integer Variables](INTEGER).

Only `cons()` carries, in addition to its value, the semantics of a
*constraint* — the first half of this page covers `abs`, `relu`, `max`,
and `min`, and the second half covers `cons()`. `viol` takes the same
comparisons as `cons()`, so it is described after the ways of writing
constraints.

## Absolute value: abs

`qbpp::abs(f)` denotes $|f|$ and `qbpp::abs(f, 2)` denotes $|f|^2$
(the exponent is 1 or 2). The following program minimizes
$|x + y - 13| + |x - y - 3|$:

{% raw %}
```cpp
#include <qbpp/exhaustive_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto x = 0 <= qbpp::int_var("x") <= 10;
  auto y = 0 <= qbpp::int_var("y") <= 10;
  auto f = qbpp::abs(x + y - 13) + qbpp::abs(x - y - 3);
  f.simplify();
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search();
  std::cout << "x = " << sol(x) << ", y = " << sol(y) << std::endl;
  std::cout << "f = " << sol.energy() << std::endl;
}
```
{% endraw %}

The output of the program is as follows:

```
x = 8, y = 5
f = 0
```

As another example, the following program solves the
[partition problem](PARTITION) — splitting 8 numbers into two sets
$P$ and $Q$ so that their sums are as close as possible — by writing
its objective $|P - Q|$ directly with `abs`:

{% raw %}
```cpp
#include <qbpp/exhaustive_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto w = qbpp::array({64, 27, 47, 74, 12, 83, 63, 40});
  auto x = qbpp::var("x", w.size());
  auto p = qbpp::sum(w * x);
  auto q = qbpp::sum(w * ~x);
  auto f = qbpp::abs(p - q);
  f.simplify_as_binary();
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search();
  std::cout << "|P - Q| = " << sol.energy() << std::endl;
  std::cout << "P = " << sol(p) << ", Q = " << sol(q) << std::endl;
}
```
{% endraw %}

The output of the program is as follows:

```
|P - Q| = 0
P = 205, Q = 205
```

The [partition problem](PARTITION) page formulates the same problem as
minimizing the squared penalty $(P - Q)^2$. With `abs`, the objective
$|P - Q|$ is written as-is, and the minimum value is the difference
itself. See the case study
[Three Formulations of the Partitioning Problem](PARTITION_FORMULATIONS)
for a side-by-side comparison of the three formulations
(`sqr`, `abs`, and `cons`).

## ReLU: relu

`qbpp::relu(f)` denotes $\max(0, f)$ and `qbpp::relu(f, 2)` denotes
$\max(0, f)^2$; they are convenient for penalizing only the **excess**
over a threshold. The following program maximizes the profit $4x + 7y$
while quadratically penalizing the workload $2x + 3y$ beyond 36 and
imposing the constraint $x + y \le 12$ with `qbpp::cons()` (explained
in the second half of this page):

{% raw %}
```cpp
#include <qbpp/exhaustive_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto x = 0 <= qbpp::int_var("x") <= 20;
  auto y = 0 <= qbpp::int_var("y") <= 20;
  auto profit = 4 * x + 7 * y;
  auto overtime = qbpp::relu(2 * x + 3 * y - 36, 2);
  auto f = -profit + overtime + 100 * qbpp::cons(x + y <= 12);
  f.simplify();
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search();
  std::cout << "x = " << sol(x) << ", y = " << sol(y) << std::endl;
  std::cout << "profit = " << sol(profit) << std::endl;
}
```
{% endraw %}

The output of the program is as follows:

```
x = 0, y = 12
profit = 84
```

Passing an array to `qbpp::abs()` / `qbpp::relu()` applies the function
element-wise and returns an array of the same shape. For example,
`qbpp::sum(qbpp::relu(load - cap))` is the total amount by which the
elements of the array `load` exceed `cap`.

## Maximum and minimum: max / min

`qbpp::max(f, g)` and `qbpp::min(f, g)` denote the maximum and minimum
of two expressions. The following program solves the same
[partition problem](PARTITION) as in the `abs` example using `max`.
Since the total $P + Q$ is the same for every split, minimizing the
larger sum $\max(P, Q)$ is equivalent to minimizing the difference
$|P - Q|$:

{% raw %}
```cpp
#include <qbpp/exhaustive_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto w = qbpp::array({64, 27, 47, 74, 12, 83, 63, 40});
  auto x = qbpp::var("x", w.size());
  auto p = qbpp::sum(w * x);
  auto q = qbpp::sum(w * ~x);
  auto f = qbpp::max(p, q);
  f.simplify_as_binary();
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search();
  std::cout << "max(P, Q) = " << sol.energy() << std::endl;
  std::cout << "P = " << sol(p) << ", Q = " << sol(q) << std::endl;
}
```
{% endraw %}

The output of the program is as follows:

```
max(P, Q) = 205
P = 205, Q = 205
```

With the `max` formulation, the minimum objective value directly gives
the sum of the larger set.

For `qbpp::max` and `qbpp::min` with a negative coefficient (maximizing the maximum,
minimizing the minimum) and for the maximum or minimum of three or more expressions, see
[Minimizing and Maximizing Maxima and Minima](MAX_MIN).

Given two arrays of the same shape, or an array and an expression, they return
the element-wise maximum or minimum as an array (`qbpp::max(a, b)`,
`qbpp::min(a, 3)`, and so on).

## Declaring constraints: cons

Wrapping part of an expression in `qbpp::cons()` declares it as a
**constraint, which receives special handling**. The bundled solvers
search efficiently for good solutions that satisfy the declared
constraints.

A constraint declared with `qbpp::cons()` takes, under a variable
assignment, the **squared violation** as its value. With $f$ denoting the
body of the constraint, an equality constraint has the value

$$
\operatorname{cons}(f = k) = (f - k)^2
$$

and a range constraint has the value

$$
\operatorname{cons}(l \le f \le u) =
\begin{cases}
(l - f)^2 & (f < l) \\
0 & (l \le f \le u) \\
(f - u)^2 & (u < f)
\end{cases}
$$

(a one-sided constraint acts on its declared side only). Value-wise,
`cons()` is therefore a member of the same family of nonlinear
functions:

$$
\operatorname{cons}(f = k) = \operatorname{abs}(f - k,\, 2), \qquad
\operatorname{cons}(l \le f \le u) =
\operatorname{relu}(l - f,\, 2) + \operatorname{relu}(f - u,\, 2)
$$

(at most one side can be violated, so the two relu terms are never
positive at the same time). A weighted constraint
$P \cdot \operatorname{cons}(\cdots)$ takes $P$ times this value, and
the value of the whole model is

$$
f(\mathrm{sol}) = \mathrm{objective} + \sum_{c} P_c \cdot \mathrm{viol}_c^2
$$

which coincides with the Energy reported by the bundled solvers. For a
solution satisfying all constraints, Energy = objective.

The difference from `abs()` and `relu()` is the semantics. `cons()`
**declares the expression as a constraint**: it participates in the
violation count (Viol) and in the feasibility / `target_energy`
decisions. `abs()` and `relu()` are pure objective terms with no
constraint semantics. Use `cons()` for conditions that must be
satisfied, and `abs()` / `relu()` for quantities whose value itself is
a cost.

## Solving integer linear programming with `cons()`

In [Range Constraints and Solving Integer Linear Programming](RANGE), the
following integer linear programming problem was solved with
[integer variables](INTEGER) `qbpp::int_var` and `qbpp::cons()`:

$$
\begin{aligned}
\text{Maximize: } & & & 5x + 4y \\
\text{Subject to: } & && 2x + 3y \le 24 \\
                   & & & 7x + 5y \le 54
\end{aligned}
$$

It can be solved with `qbpp::cons()` in the same way when
[binary-encoded integer variables](BINARY_INTEGER) `qbpp::var_int` are used.
Here the comparisons are first stored in the variables `c1` and `c2` and then
wrapped in `qbpp::cons()`:

{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  auto x = 0 <= qbpp::var_int("x") <= 10;
  auto y = 0 <= qbpp::var_int("y") <= 10;
  auto f = 5 * x + 4 * y;
  auto c1 = 0 <= 2 * x + 3 * y <= 24;
  auto c2 = 0 <= 7 * x + 5 * y <= 54;
  auto g = -f + 100 * qbpp::cons(c1) + 100 * qbpp::cons(c2);
  g.simplify_as_binary();
  auto solver = qbpp::EasySolver(g);
  auto sol = solver.search({{"time_limit", 1.0}});
  std::cout << "x = " << sol(x) << ", y = " << sol(y) << std::endl;
  std::cout << "f = " << sol(f) << std::endl;
  std::cout << "violated constraints = " << g.cons(sol) << std::endl;
}
```
{% endraw %}

On their own, `c1` and `c2`, built with comparison operators, are
[penalty expressions](COMPARISON) with auxiliary variables; wrapped in
`qbpp::cons()`, they are **declared as constraints**, and the solver searches
efficiently for solutions that satisfy them.
`g.cons(sol)` returns the number of constraints violated by the solution `sol`
(0 means all constraints are satisfied).
The program outputs:

```
x = 4, y = 5
f = 40
violated constraints = 0
```

## Comparison with the penalty form

Let us solve the same problem in both styles — with the constraints added to
the objective as penalty expressions, and with them declared by
`qbpp::cons()` — and compare the size of the model handed to the solver.
`var_count` and `term_count` in `sol.info()` are the number of variables and
the number of terms of the model:

{% raw %}
```cpp
#include <qbpp/easy_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto x = 0 <= qbpp::var_int("x") <= 10;
  auto y = 0 <= qbpp::var_int("y") <= 10;
  auto f = 5 * x + 4 * y;
  auto c1 = 0 <= 2 * x + 3 * y <= 24;
  auto c2 = 0 <= 7 * x + 5 * y <= 54;

  auto gp = -f + 100 * (c1 + c2);  // penalty form
  gp.simplify_as_binary();
  auto sp = qbpp::EasySolver(gp).search({{"time_limit", 1.0}});

  auto gc = -f + 100 * qbpp::cons(c1) + 100 * qbpp::cons(c2);  // declared
  gc.simplify_as_binary();
  auto sc = qbpp::EasySolver(gc).search({{"time_limit", 1.0}});

  std::cout << "penalty: var_count = " << sp.info().get("var_count")
            << ", term_count = " << sp.info().get("term_count")
            << ", f = " << sp(f) << std::endl;
  std::cout << "cons:    var_count = " << sc.info().get("var_count")
            << ", term_count = " << sc.info().get("term_count")
            << ", f = " << sc(f) << std::endl;
}
```
{% endraw %}

The program outputs:

```
penalty: var_count = 17, term_count = 133, f = 40
cons:    var_count = 8, term_count = 8, f = 40
```

Both styles reach the optimum $f = 40$, but the models differ greatly in size.
Since $x$ and $y$ are each represented by 4 binary variables, the objective and
the constraints involve 8 variables in total. Writing an inequality constraint
as a penalty expression, however, requires **auxiliary (slack) variables** to
build a polynomial that is 0 exactly when the constraint is satisfied (see
[Range Constraints](RANGE)); in this example they add 9 more variables, for a
total of 17. Expanding the squares also grows the number of terms from 8 to
133.

Nine extra binary variables enlarge the search space by a factor of
$2^9 = 512$, and more terms make each solution more expensive to evaluate, so
the problem becomes harder for the solver. When the constraints are declared
with `qbpp::cons()`, no auxiliary variables are introduced, and only the terms of the
objective remain in the model. The wider the range of a constraint and the more
constraints a problem has, the larger this difference becomes.

## A knapsack example

As another example, the following program solves a small knapsack problem
(a capacity constraint and an equality constraint) with `cons()`:

{% raw %}
```cpp
#include <qbpp/easy_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto x = qbpp::var("x", 6);
  int value[] = {3, 5, 2, 7, 4, 6};
  int weight[] = {2, 4, 1, 5, 3, 4};

  qbpp::Expr obj, load;
  for (int i = 0; i < 6; ++i) {
    obj += -value[i] * x(i);
    load += weight[i] * x(i);
  }

  auto f = obj + 100 * qbpp::cons(load <= 8)        // capacity, weight 100
               + 10 * qbpp::cons(x(0) + x(1) == 1); // equality, weight 10
  f.simplify_as_binary();

  qbpp::EasySolver solver(f);
  auto sol = solver.search({{"time_limit", 1}});
  std::cout << "objective = " << sol.energy() << std::endl;
}
```
{% endraw %}

On many problems this yields considerably better solutions than solving
the same constraints in the classic penalty form. See "Migrating from and
comparing with the classic penalty form" below for how to migrate an
existing penalty formulation. See the
[knapsack problem](KNAPSACK) page
for a side-by-side comparison of the capacity constraint written in the
classic penalty form, with `relu`, and with `cons()`.

## Writing constraints

A constraint is a comparison with an integer right-hand side, or a chained
two-sided range, wrapped in `qbpp::cons()`. Weights are written as scalar
factors on the constraint, and constraints combine freely with the
objective and each other via `+`:

```cpp
auto a = qbpp::var("a"), b = qbpp::var("b"), c = qbpp::var("c");
auto u = qbpp::var("u"), v = qbpp::var("v"), w = qbpp::var("w");

auto cons = 1000 * qbpp::cons(a + b + c == 2)                  // equality
          + 1000 * qbpp::cons(10 * u + 30 * v - 10 * w <= 35)  // one-sided
          + 500 * qbpp::cons(0 <= a + b - c <= 1);             // two-sided
```

Wrapping an array comparison adds one constraint per element, so the
one-hot rows of a matrix are a single statement:

```cpp
auto y = qbpp::var("y", 4, 4);
auto one_hot = 1000 * qbpp::cons(qbpp::vector_sum(y) == 1);  // one per row
```

Throughout this documentation, weights are written as scalar factors
outside `qbpp::cons()`, and each `qbpp::cons()` wraps exactly one
comparison (a chained two-sided range counts as one; an array comparison
gives one constraint per element).

Applying `*=` to an accumulated constraint expression scales the weight of
every accumulated constraint at once:

```cpp
auto k0 = qbpp::var("k0"), k1 = qbpp::var("k1"), k2 = qbpp::var("k2");
auto cons4 = qbpp::cons(k0 + k1 + k2 == 2);
cons4 += qbpp::cons(k0 + k1 - k2 <= 1);
cons4 *= 1000;                      // scale ALL weights at once
```

Printing the expression shows the **objective polynomial** followed by the
declared constraints in `cons(...)` form, one per line, so the whole
expression is printed. Printing `f.cons()` shows the declared **constraint
list** alone (the weight prefix is omitted when 1, one-sided bounds are
shown one-sided):

```cpp
auto m0 = qbpp::var("m0"), m1 = qbpp::var("m1"), m2 = qbpp::var("m2");
auto printed = 1000 * qbpp::cons(m0 + m1 + m2 == 2)
             + 500 * qbpp::cons(0 <= m0 + m1 - m2 <= 1);
std::cout << printed << std::endl;
std::cout << printed.cons() << std::endl;
```

The output is:

```
1000*cons(m0 +m1 +m2 == 2)
+500*cons(0 <= m0 +m1 -m2 <= 1)
1000 * (m0 +m1 +m2 == 2)
500 * (0 <= m0 +m1 -m2 <= 1)
```

### Discrete allowed-value sets

A constraint that requires an expression to equal **one of a discrete set of
values** is written with `qbpp::equal{...}`. `qbpp::cons(s == qbpp::equal{0, 2})`
is satisfied only when `s` is 0 or 2 (`qbpp::cons(s, qbpp::equal{0, 2})` is
equivalent). Any number of values, and any integers, may be listed.

```cpp
auto e = qbpp::var("e", 5);
// choose 0 or 2 of the edges incident to each vertex
auto deg = 100 * qbpp::cons(qbpp::sum(e) == qbpp::equal{0, 2});
```

This is handy for problems that select edges forming a path or cycle in a
graph (satisfied when every vertex has degree 0 or 2). Because the allowed
values are discrete, they cannot be expressed as a two-sided range
`l <= f <= u`. The constraint list shows it as `== {0, 2}`. This constraint
is supported by `EasySolver`, `ExhaustiveSolver`, and `ABS3Solver` (the MIP
solvers do not support it), including with the double-coefficient frontend
(`DOUBLE_TYPE*`). For an array `a`, `qbpp::cons(a == qbpp::equal{0, 2})`
imposes the same allowed-value set on every element (one constraint per
element).

### Nonlinear constraint bodies

Nonlinear (degree ≥ 2) expressions inside `qbpp::cons()` are handled as
constraints too — both **equalities** (such as `x*y + z == 1`) and **ranges**
(such as `1 <= x*y + z*w <= 2`). The bundled solvers (`EasySolver`,
`ExhaustiveSolver`, `ABS3Solver`) search for assignments that satisfy them.
Constraint bodies may also contain negated literals `~x` (for example
`~x*~y*~z + w == 1`). External MIP solvers do not accept nonlinear
constraint bodies (`std::runtime_error`). To solve such a model with a MIP
solver, expand it to the classic penalty form with `qbpp::expand_cons()` (see
below), lower the terms of degree 3 or more to degree 2 with `qbpp::reduce()`,
simplify it with `simplify_as_binary()`, and hand it over in the plain mode,
without `qbpp::ilp`. The expanded expression has degree-2 terms, so the ILP
mode cannot take it. The expanded constraints become penalty terms, so they
are no longer treated as hard constraints.

## Indicator of a violation: viol

`qbpp::viol(comparison)` is 0 when the comparison holds and 1 when it does
not. The value of `qbpp::cons()` is the squared violation, whereas the value
of `viol` is 1 however large the violation is.
The comparison is written in the same forms as for `cons()` (`==`, `<=`,
`>=`, a range, `qbpp::equal{...}`), and its body may be nonlinear or
contain integer variables.

With a sum of binary variables it expresses logical operations without
auxiliary variables:

| Expression | Value is 1 when | Meaning |
|---|---|---|
| `qbpp::viol(a + b + c == 0)` | at least one is 1 | logical OR |
| `qbpp::viol(a + b + c <= 2)` | all three are 1 | logical AND |
| `qbpp::viol(a + b + c == qbpp::equal{0, 2})` | the number of 1s is odd | exclusive OR |
| `qbpp::viol(x <= 0)` | the integer variable `x` is 1 or more | whether it is used |

The following program decides the quantities $x, y, z$ of three products
(each 0 to 4, at most 6 in total). The profit per unit is 3, 4, and 2, and
a product made at all costs a setup fee of 5, 8, and 1. A setup fee is paid
only when the comparison "the quantity is 0 or less" does not hold, so it
is written directly with `viol`:

{% raw %}
```cpp
#include <qbpp/exhaustive_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto x = 0 <= qbpp::int_var("x") <= 4;
  auto y = 0 <= qbpp::int_var("y") <= 4;
  auto z = 0 <= qbpp::int_var("z") <= 4;
  auto profit = 3 * x + 4 * y + 2 * z;
  auto setup = 5 * qbpp::viol(x <= 0) + 8 * qbpp::viol(y <= 0) +
               qbpp::viol(z <= 0);
  auto f = -profit + setup + 100 * qbpp::cons(x + y + z <= 6);
  f.simplify();
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search();
  std::cout << "x = " << sol(x) << ", y = " << sol(y) << ", z = " << sol(z)
            << std::endl;
  std::cout << "profit = " << sol(profit) << ", setup = " << sol(setup)
            << std::endl;
}
```
{% endraw %}

This program produces the following output:

```
x = 0, y = 4, z = 2
profit = 20, setup = 9
```

Making 4 units of $y$ and 2 units of $z$ is optimal: the profit 20 minus
the setup fees 9 gives the maximum 11. An expression that collects `viol`
terms, such as `setup`, can also be evaluated at a solution.

Like `abs` and `relu`, `viol` is a **term of the objective**. Unlike
`cons()`, it is not counted as a constraint:

- `f.cons(sol)`, `f.violations(sol)`, `f.is_feasible(sol)`, and the
  `target_energy` test do not look at `viol` terms. Write a condition that
  must hold with `cons()`, and a condition whose violations are counted or
  cost a fee with `viol`.
- A weight is written outside `viol` (`5 * qbpp::viol(...)`). Negative
  weights are allowed. `1 - qbpp::viol(c)` is 1 when the comparison `c`
  holds.
- An array of comparisons gives an array of the same shape, element by
  element. For example, `qbpp::sum(qbpp::viol(qbpp::vector_sum(x) == 1))` is the
  number of rows that do not have exactly one 1.
- The value of `viol` is a step: it gives the solvers no guidance towards
  the comparison holding. When satisfying a condition is itself the goal,
  use `cons()` or `relu`, whose values change with the amount of the
  violation.
- `abs`, `relu`, `max`, `min`, `cons()`, and `viol` cannot be placed inside
  `viol`, and `viol` cannot be placed inside `cons()` or the body of a
  comparison (a constraint such as "at most $k$ `viol` terms are 1" cannot
  be written).
- `viol` is supported by the bundled solvers (`EasySolver`, `ABS3Solver`,
  `ExhaustiveSolver`). An expression with a `viol` is searched on the CPU
  only, also by `ABS3Solver` and `ExhaustiveSolver` (the GPU is not used).
  Passing it to a MIP solver raises `std::runtime_error`.
  `expand_cons()` expands a `viol` with a positive weight into an
  expression with auxiliary variables (a `viol` with a negative weight or
  with `qbpp::equal{...}` is an error).

## Arithmetic rules

A constraint-carrying expression `f` is a complete model description.
The rules below apply not only to `cons()` constraints but equally to
expressions containing the nonlinear functions `abs`, `relu`, `max`,
`min`, and `viol`:

- `f(sol)` matches the Energy reported by the solvers.
- `f.cons(sol)` returns the **number** of violated constraints
  (0 == all satisfied).
- A variable assignment (`qbpp::MapList`) works in place of `sol`
  ({% raw %}`f({{x, 1}, {y, 0}})`, `f.cons({{x, 1}, {y, 0}})`{% endraw %}, `f.violations(...)`).
- Objective adjustments (`+`, `-`, adding constants), nonzero scalar
  multiplication (bulk weight scaling), `simplify()`,
  `simplify_as_binary()`, and `qbpp::replace()` all preserve the constraints.
- `f.simplify_as_binary()` applies to both the objective and the
  constraints (as does `f.simplify()`, used for expressions with only
  integer variables). Call it once before handing the expression to a solver —
  in particular after `qbpp::replace()` substitutes variables.
- Weights are normally positive, but negative weights are also accepted
  (subtracting a constraint expression or applying unary minus likewise
  negates the weights). A negative weight *rewards* violation — a special
  use supported only by the bundled solvers (`EasySolver`,
  `ExhaustiveSolver`, `ABS3Solver`); handing it to a MIP solver (hard
  semantics) reports an error.
- Operations that would destroy the constraint declaration — `sqr()`,
  multiplying two expressions, multiplying by zero (the constraints
  would silently vanish), `reduce()`, ... — report an explicit error.
  Multiplying by zero is an error only for expressions containing
  `cons()`, though. Multiplying an expression without `cons()` by zero
  drops its `abs`, `relu`, `max`, and `min` terms as well and yields an
  expression whose value is always 0 (no error is reported).
- Nonlinear functions and `cons()` **cannot be nested** — placing a
  function term or a `cons()` inside a function body or inside a
  `cons()` constraint body reports an explicit error (likewise for the
  arguments of `max` / `min`). Function terms and constraints add
  freely with `+`, so write combinations as sums.

## Solver support and semantics

Every solver accepts the same expression `f` as its single argument.
The nonlinear functions `abs`, `relu`, `max`, and `min` are supported as
follows:

- The bundled solvers ([EasySolver](EASYSOLVER),
  [ABS3 Solver](ABS3), and [Exhaustive Solver](EXHAUSTIVE)) support
  `abs` and `relu` (exponents 1 and 2) as well as `max` and `min`.
- ScipSolver (Quadratic formulation) supports
  `abs` and `relu` with exponents 1 and 2. Linearization-based MIP
  solvers (SCIP Linearize, HiGHS, CBC, and GLPK) support exponent 1
  only. Both apply to the plain mode without `qbpp::ilp`; the ILP mode
  does not accept nonlinear functions.
- `max` and `min` expand to exact relu identities, so MIP solvers
  handle the convex directions — minimizing $w \cdot \max$ and
  maximizing min ($-w \cdot \min$ inside a minimized objective);
  the non-convex directions raise an explicit error.
- Any constant coefficient works on the bundled solvers, including
  negative ones (a negative coefficient rewards a large function value).
  MIP solvers accept positive coefficients only. Multiplication is
  supported by scalar constants only — multiplying by a variable or an
  expression, and `sqr()`, report an explicit error. Expressions
  containing `abs`, `relu`, `max`, or `min` do not support
  `expand_cons()` or `reduce()`.
- The value `f(sol)` of the expression at a solution `sol` always
  matches the energy reported by the solvers.

The semantics of the constraints declared with `cons()` depend on the
solver:

| Solver | Semantics |
|---|---|
| `EasySolver`, `ABS3Solver` | **soft**: violated constraints incur a penalty according to their weight; the search is driven toward good solutions that satisfy the constraints |
| `ExhaustiveSolver` | **soft**: ranks every assignment by the same penalty-inclusive energy as `EasySolver`/`ABS3Solver` and returns its **exact minimum** when the complete search finishes (early termination with `target_energy` does not by itself prove optimality) (ground truth for verifying and debugging on small instances) |
| `ScipSolver`, `HighsSolver`, `CbcSolver`, `GlpkSolver` | **hard**: linear constraints are passed to the MIP as linear constraints (weights are ignored; an error is reported if any constraint carries a negative weight), both in the plain mode without `qbpp::ilp` and in the ILP mode. Nonlinear constraint bodies and allowed-value sets `qbpp::equal{...}` raise `std::runtime_error` ([MILP solvers](MILP_SOLVERS)) |

The identical model definition can be verified with an exact solver and
then scaled up with a heuristic solver:

{% raw %}
```cpp
#include <qbpp/easy_solver.hpp>
#include <qbpp/exhaustive_solver.hpp>
#include <qbpp/qbpp.hpp>

int main() {
  auto z = qbpp::var("z", 4);
  qbpp::Expr obj = -3 * z(0) - 5 * z(1) - 2 * z(2) - 7 * z(3);
  auto f = obj + 100 * qbpp::cons(z(0) + z(1) + z(2) + z(3) == 2);
  f.simplify_as_binary();

  qbpp::ExhaustiveSolver exact(f);             // ground truth
  std::cout << "exact optimum = " << exact.search().energy() << std::endl;

  qbpp::EasySolver heuristic(f);               // same model, scales up
  auto sol = heuristic.search({{"time_limit", 1}});
  std::cout << "heuristic     = " << sol.energy() << std::endl;
}
```
{% endraw %}

With native constraints, `target_energy` stops the search only when the
energy reaches the target **and every constraint is satisfied**.

The default callback of `EasySolver` reports the feasibility progress next
to the energy: `Energy` is the penalized total, `Obj` is the objective
part, and `Viol = k/m` says `k` of the `m` constraints are still violated.
When all constraints hold, `Energy` equals `Obj`.

## Checking a solution

`violations()` evaluates every constraint against a solution and reports
the value, bounds, violation distance, and weight:

```cpp
auto s = qbpp::var("s", 3);
qbpp::Expr obj2 = -1 * s(0) - 2 * s(1) - 3 * s(2);
auto f3 = obj2 + 10 * qbpp::cons(s(0) + s(1) + s(2) == 1);
f3.simplify_as_binary();

qbpp::ExhaustiveSolver solver3(f3);
auto sol3 = solver3.search();
for (const auto& t : f3.violations(sol3)) {
  std::cout << t.lower << " <= " << t.value << " <= " << t.upper
            << "  violation = " << t.violation << std::endl;
}
std::cout << (f3.is_feasible(sol3) ? "feasible" : "infeasible")
          << std::endl;
```

`violations()`, `cons()` and `is_feasible()` accept a tolerance `tol` (for example `f.cons(sol, 1e-6)`).
A constraint whose violation is at most `tol` counts as satisfied (the reported violation itself is
unchanged). `tol` is an absolute value in the constraint's own units; the default is 0 (exact comparison).

In a model with real (double) coefficients, constraint coefficients and bounds with no finite binary
form (such as 0.06) are rounded with relative error at most 2<sup>−20</sup> when the problem is solved.
For a solution exactly on a boundary, floating-point error and this rounding can make `f.violations(sol)`
report a tiny violation, or disagree with the solver. Pass a small `tol` (such as 1e-6), or, when you
need the solver's judgement, evaluate with the expression returned by `qbpp::quantize(f)`
(see [Real (double) coefficients](VAREXPR#real-double-coefficients)).

## Expanding into the classic penalty form

`qbpp::expand_cons(f)` returns an ordinary expression in which the
declared constraints are expanded into the **classic penalty form** — the
same form you would get by writing them with the comparison operators.
Use it to hand a model to external QUBO/HUBO tools that do
not support native constraints. The in-place member `f.expand_cons()`
overwrites `f` instead. The expanded expression is not simplified; call
`simplify_as_binary()` before handing it to a solver.

```cpp
auto n0 = qbpp::var("n0"), n1 = qbpp::var("n1"), n2 = qbpp::var("n2");
auto fe = n0 + 10 * qbpp::cons(n1 + n2 == 1);
auto ge = qbpp::expand_cons(fe);   // fe is unchanged; ge is a plain Expr
ge.simplify_as_binary();
```

## Migrating from and comparing with the classic penalty form

A sum of constraints that an existing model builds in the classic penalty
form with the comparison operators can be migrated to native
constraints simply by wrapping that expression in `qbpp::cons()`. Every
constraint contained in the wrapped expression is declared individually,
keeping its weight.

```cpp
auto s0 = qbpp::var("s0"), s1 = qbpp::var("s1"), s2 = qbpp::var("s2");
qbpp::Expr obj3 = -3 * s0 + 2 * s1 - 5 * s2;
auto constraints = 100 * (s0 + s1 + s2 == 2)                  // classic penalty form
                 + 150 * (10 * s0 + 30 * s1 - 10 * s2 <= 35);
auto fp = obj3 + constraints;              // penalty form
auto fc = obj3 + qbpp::cons(constraints);  // same constraints, declared
fp.simplify_as_binary();
fc.simplify_as_binary();
std::cout << fc.cons() << std::endl;
```

The output is:

```
100 * (s0 +s1 +s2 == 2)
150 * (10*s0 +30*s1 -10*s2 <= 35)
```

`fp` is the classic penalty model (the polynomial of `constraints` is added
to the objective as is), and `fc` declares the same constraints with
`cons()`. Reserve this form — adding several constraints first and then
wrapping the sum in `qbpp::cons()` — for migrating an existing penalty
formulation or for comparing a penalty-form model with its native-constraint
counterpart. When writing new constraints, wrap each one in its own
`qbpp::cons()` with the weight outside, as described above. On many problems
`fc` yields considerably better solutions than `fp`.
Wrap only the constraints: an expression to which other terms such as the
objective have been added (`qbpp::cons(obj3 + constraints)`, for example)
is rejected with an error, because the constraints can no longer be
separated from the other terms.

**Note on the meaning of the weights**: an equality constraint `f == v` is
penalized by $(f-v)^2$ in both forms, but a range constraint (`l <= f <= u`
and the one-sided `f <= u`, `f >= l`) is penalized by $v(v+1)$ for a
violation of $v$ in the classic penalty form (the `(f-l)(f-u)` expansion
described in [Comparison Operators](COMPARISON)) and by $v^2$ with `qbpp::cons()`. For a violation of 1 the
classic form is twice as large, so migrating with the same weights makes
violating a range constraint cheaper. This changes the balance with any
penalty expressions left on the objective side — in particular expressions
such as `x * (1 - y - z)` that can become negative once a constraint is
broken — and a solution that violates a constraint may end up with a lower
energy. After migrating, check with `f.cons(sol)` or `violations(sol)` that
no violating solution is being chosen; if so, revisit the weights of the
range constraints or rewrite such expressions as linear constraints inside
`qbpp::cons()` as well.

## Free-form penalties

Passing an expression that is not a comparison to `qbpp::cons()` declares
it as a free-form penalty that is **satisfied exactly when its value is
0**. This lets you line up classic QUBO-style penalty expressions — any
expression whose value is **0 exactly when the constraint is satisfied** —
next to comparison constraints in the same form:

```cpp
auto d = qbpp::var("d"), e = qbpp::var("e"), f = qbpp::var("f");
auto g = qbpp::var("g"), h = qbpp::var("h"), i = qbpp::var("i");
auto mixed = 100 * qbpp::cons(d + e + f == 2)    // tracked comparison
           + 200 * qbpp::cons(~g * ~h * ~i);     // penalty: not all 0
```

Comparison constraints are tracked individually; the free-form part counts
as satisfied only when its value is 0. The default callback shows this
part as `Pen = ...` (0 when satisfied), and `violations()` reports it as a
final entry with bounds `[0, 0]`. Ensuring that the expression is
nonnegative with minimum 0 is the caller's responsibility.
