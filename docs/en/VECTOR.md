---
last_modified: 2026-12-11
layout: default
nav_exclude: true
title: "Arrays"
nav_order: 3
lang: en
hreflang_alt: "ja/VECTOR"
hreflang_lang: "ja"
---

# Array of variables and array functions

QUBO++ supports arrays of variables and array operations.

## Defining an array of variables
An array of binary variables can be created using the **`qbpp::var()`** function.
- **`qbpp::var("name", size)`** returns an array of `size` variables with the given `name`.

The following program defines an array of 5 variables with the name **`x`**.
By printing `x` with `std::cout`, we can confirm that it contains the 5 variables **`x[0]`**, **`x[1]`**, **`x[2]`**, **`x[3]`**, and **`x[4]`**.
Next, using **`qbpp::toExpr(0)`** with type deduction, we create a **`qbpp::Expr`** object **`f`** whose initial value is `0`.
In the for-loop from `i = 0` to `4`, each variable `x[i]` is added to `f` using the compound operator **`+=`**.
Finally, `f` is simplified and printed using `std::cout`.
```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto x = qbpp::var("x", 5);
  std::cout << x << std::endl;
  auto f = qbpp::toExpr(0);
  for (int i = 0; i < 5; ++i) {
    f += x[i];
  }
  std::cout << "f = " << f.simplify_as_binary() << std::endl;
}
```
The output of this program is as follows:
```
{x[0],x[1],x[2],x[3],x[4]}
f = x[0] +x[1] +x[2] +x[3] +x[4]
```

> **NOTE**
> **`qbpp::var(name, size)`** returns a 1D array containing `size` elements of type `qbpp::Var`.
> Its exact type is **`qbpp::Array<1, qbpp::Var>`**, where `1` is the number of dimensions and `qbpp::Var` is the element type.
> Using `auto` lets the compiler deduce this type automatically; you need to write it out explicitly only when the array is stored as a non-`static` class member (C++ disallows `auto` there).
> The array type provides overloaded operators that support element-wise operations for its elements.

> **NOTE — Index bounds**
> In C++, `x[i]` is **not bounds-checked** (the same convention as `std::vector::operator[]`): an out-of-range or negative index is undefined behavior. Keep indices within `[0, size)`. In Python, `x[i]` raises `IndexError` on an out-of-range index.
> Element-wise array operations require **matching shapes**; combining arrays of different shapes is an error (a fatal error in C++, a raised exception in Python).

## Sum function
Using the array utility function **`qbpp::sum()`**, you can obtain the sum of an array of binary variables.
The following program uses `qbpp::sum()` to compute the sum of all variables in the array `x`:
```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto x = qbpp::var("x", 5);
  std::cout << x << std::endl;
  auto f = qbpp::sum(x);
  std::cout << "f = " << f.simplify_as_binary() << std::endl;
}
```
The output of this program is exactly the same as that of the previous program.

## QUBO for one-hot constraint
An array of binary variables is **one-hot** if it has **exactly one entry equal to 1**, that is, the sum of its elements is equal to 1.
Let $X = (x_0, x_1, \ldots, x_{n-1})$ denote an array of $n$ binary variables.
The following expression $f(X)$ takes the minimum value of 0 if and only if $X$ is one-hot:

$$
\begin{align}
f(X) &= \left(1 - \sum_{i=0}^{n-1}x_i\right)^2
\end{align}
$$

The following program creates the expression $f$ and finds all optimal solutions:
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/exhaustive_solver.hpp>

int main() {
  auto x = qbpp::var("x", 5);
  auto f = qbpp::sqr(qbpp::sum(x) - 1);
  std::cout << "f = " << f.simplify_as_binary() << std::endl;
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search({{"best_energy_sols", 0}});
  for (size_t k = 0; k < sol.sols.size(); ++k) {
    std::cout << "(" << k << ") " << sol.sols[k] << std::endl;
  }
}
```
{% endraw %}
The function **`qbpp::sum()`** computes the sum of all variables in the array.
The function **`qbpp::sqr()`** computes the square of its argument.
The Exhaustive Solver finds all optimal solutions with energy value 0, which are printed using `std::cout` as follows:
{% raw %}
```
f = 1 -x[0] -x[1] -x[2] -x[3] -x[4] +2*x[0]*x[1] +2*x[0]*x[2] +2*x[0]*x[3] +2*x[0]*x[4] +2*x[1]*x[2] +2*x[1]*x[3] +2*x[1]*x[4] +2*x[2]*x[3] +2*x[2]*x[4] +2*x[3]*x[4]
(0) 0:{{x[0],1},{x[1],0},{x[2],0},{x[3],0},{x[4],0}}
(1) 0:{{x[0],0},{x[1],1},{x[2],0},{x[3],0},{x[4],0}}
(2) 0:{{x[0],0},{x[1],0},{x[2],1},{x[3],0},{x[4],0}}
(3) 0:{{x[0],0},{x[1],0},{x[2],0},{x[3],1},{x[4],0}}
(4) 0:{{x[0],0},{x[1],0},{x[2],0},{x[3],0},{x[4],1}}
```
{% endraw %}
All 5 optimal solutions are displayed.
