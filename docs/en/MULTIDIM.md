---
last_modified: 2026-11-20
layout: default
nav_exclude: true
title: "Multi-dimensional Integers, Variables, and Expressions"
nav_order: 13
lang: en
hreflang_alt: "ja/MULTIDIM"
hreflang_lang: "ja"
---

# Multi-dimensional Integers, Variables, and Expressions

## Defining multi-dimensional variables
QUBO++ supports **multi-dimensional variables** (`qbpp::Var` arrays) and **multi-dimensional integer variables** (arrays of integer-variable `qbpp::Expr`) of arbitrary depth using the functions `qbpp::var()` and `qbpp::var_int()`, respectively.
Their basic usage is as follows:
- `qbpp::var("name",s1,s2,...,sd)`: Creates an array of `qbpp::Var` objects with the given `name` and shape $s1\times s2\times \cdots\times sd$.
- `l <= qbpp::var_int("name",s1,s2,...,sd) <= u`: Creates an array of integer-variable `qbpp::Expr` objects with the specified range and shape $s1\times s2\times \cdots\times sd$.

The following QUBO++ program creates a binary variable and an integer variable, each with dimension $2\times 3\times 4$.
```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto x = qbpp::var("x", 2, 3, 4);
  auto y = 1 <= qbpp::var_int("y", 2, 3, 4) <= 8;
  std::cout << "x : " << x << std::endl;
  std::cout << "y : " << y << std::endl;
}
```
This program outputs the following:
{% raw %}
```
x : {{{x[0][0][0],x[0][0][1],x[0][0][2],x[0][0][3]},{x[0][1][0],x[0][1][1],x[0][1][2],x[0][1][3]},{x[0][2][0],x[0][2][1],x[0][2][2],x[0][2][3]}},{{x[1][0][0],x[1][0][1],x[1][0][2],x[1][0][3]},{x[1][1][0],x[1][1][1],x[1][1][2],x[1][1][3]},{x[1][2][0],x[1][2][1],x[1][2][2],x[1][2][3]}}}
y : {{{1 +y[0][0][0][0] +2*y[0][0][0][1] +4*y[0][0][0][2],1 +y[0][0][1][0] +2*y[0][0][1][1] +4*y[0][0][1][2],1 +y[0][0][2][0] +2*y[0][0][2][1] +4*y[0][0][2][2],1 +y[0][0][3][0] +2*y[0][0][3][1] +4*y[0][0][3][2]},{1 +y[0][1][0][0] +2*y[0][1][0][1] +4*y[0][1][0][2],1 +y[0][1][1][0] +2*y[0][1][1][1] +4*y[0][1][1][2],1 +y[0][1][2][0] +2*y[0][1][2][1] +4*y[0][1][2][2],1 +y[0][1][3][0] +2*y[0][1][3][1] +4*y[0][1][3][2]},{1 +y[0][2][0][0] +2*y[0][2][0][1] +4*y[0][2][0][2],1 +y[0][2][1][0] +2*y[0][2][1][1] +4*y[0][2][1][2],1 +y[0][2][2][0] +2*y[0][2][2][1] +4*y[0][2][2][2],1 +y[0][2][3][0] +2*y[0][2][3][1] +4*y[0][2][3][2]}},{{1 +y[1][0][0][0] +2*y[1][0][0][1] +4*y[1][0][0][2],1 +y[1][0][1][0] +2*y[1][0][1][1] +4*y[1][0][1][2],1 +y[1][0][2][0] +2*y[1][0][2][1] +4*y[1][0][2][2],1 +y[1][0][3][0] +2*y[1][0][3][1] +4*y[1][0][3][2]},{1 +y[1][1][0][0] +2*y[1][1][0][1] +4*y[1][1][0][2],1 +y[1][1][1][0] +2*y[1][1][1][1] +4*y[1][1][1][2],1 +y[1][1][2][0] +2*y[1][1][2][1] +4*y[1][1][2][2],1 +y[1][1][3][0] +2*y[1][1][3][1] +4*y[1][1][3][2]},{1 +y[1][2][0][0] +2*y[1][2][0][1] +4*y[1][2][0][2],1 +y[1][2][1][0] +2*y[1][2][1][1] +4*y[1][2][1][2],1 +y[1][2][2][0] +2*y[1][2][2][1] +4*y[1][2][2][2],1 +y[1][2][3][0] +2*y[1][2][3][1] +4*y[1][2][3][2]}}}
```
{% endraw %}
The type of **`x`** is **`qbpp::Array<3, qbpp::Var>`** (3-D array of `qbpp::Var`), and the type of **`y`** is **`qbpp::Array<3, qbpp::Expr>`** (3-D array of integer-variable `qbpp::Expr`).

Each `qbpp::Var` object in **`x`** can be accessed as **`x[i][j][k]`**.
Each integer-variable `qbpp::Expr` in **`y`** can be accessed as **`y[i][j][k]`**,
which is internally represented by three binary variables:
- **`y[i][j][k][0]`**
- **`y[i][j][k][1]`**
- **`y[i][j][k][2]`**

corresponding to the binary encoding of integers in the specified range.

## Integer constant arrays (`qbpp::array`)

**`qbpp::array<T>`** is a generic factory function for arrays. The element type
`T` can be `qbpp::coeff_t` (integer constant) or `qbpp::Expr`. An initializer list
of variables (`qbpp::array({x[0], x[1]})`) creates an array of `qbpp::Var`; only in
this case can `T` also be `qbpp::Term`. When `T` can be deduced from the
initializer's element type, the template parameter may be omitted.

| Call form | Return type | Description |
|---|---|---|
| `qbpp::array<qbpp::coeff_t>(s1, s2, ..., sd)` | `qbpp::Array<d, qbpp::coeff_t>` | Zero-initialized integer array of given shape |
| `qbpp::array<qbpp::Expr>(s1, s2, ..., sd)` | `qbpp::Array<d, qbpp::Expr>` | Zero-initialized expression array (same as `qbpp::expr(s1, s2, ..., sd)`) |
| `qbpp::array({v1, v2, ...})` | `qbpp::Array<1, qbpp::coeff_t>` | 1-D integer constant array (T deduced) |
| `qbpp::array({% raw %}{{a,b},{c,d}}{% endraw %})` | `qbpp::Array<2, qbpp::coeff_t>` | 2-D integer constant array (T deduced) |
| `qbpp::array(v)` (`v` is a `std::vector<int>`) | `qbpp::Array<1, qbpp::coeff_t>` | 1-D integer constant array |
| `qbpp::array(v)` (`v` is a nested `std::vector`, e.g. `std::vector<std::vector<int>>`) | `qbpp::Array<d, qbpp::coeff_t>` | Integer constant array whose dimension $d$ is the nesting depth (no upper limit) |
| `qbpp::array<qbpp::Expr>({v1, v2, ...})` | `qbpp::Array<1, qbpp::Expr>` | int values widened to `Expr` |
| `qbpp::array<qbpp::Expr>({% raw %}{{a,b},{c,d}}{% endraw %})` | `qbpp::Array<2, qbpp::Expr>` | 2-D int values widened to `Expr` |
| `qbpp::array({x[0], x[1], ...})` | `qbpp::Array<1, qbpp::Var>` | 1-D variable array (T deduced) |
| `qbpp::array<qbpp::Term>({x[0], x[1], ...})` | `qbpp::Array<1, qbpp::Term>` | Variables widened to `Term` |
| `qbpp::array({e1, e2, ...})` (`e1`, `e2` are `qbpp::Expr`) | `qbpp::Array<1, qbpp::Expr>` | 1-D expression array (T inferred) |

The shape-only form (`qbpp::array<T>(s1, s2, ...)`) requires the template
parameter explicitly because `T` cannot be deduced from the dimensions alone.

Initializer lists can be written up to 4 dimensions, while values computed while the program runs are passed as a nested `std::vector`.
The nesting depth is the number of dimensions, and the elements may be of any integral type.
If lists at the same depth have different lengths, `std::invalid_argument` is thrown, and if a value does not fit in `coeff_t`, `std::overflow_error` is thrown.

With the [double frontend](VAREXPR#real-double-coefficients) (`DOUBLE_TYPE*`), `coeff_t` is
`double`, and the constant-array factories also accept `double` values — 1-D / 2-D initializer
lists (`qbpp::array({1.5, 2.5})`) and `std::vector<double>` (also nested). In the integer frontends, passing
`double` values is a compile-time error.

Integer constant arrays can be used in element-wise operations with variable arrays. The following program computes the sum of the element-wise product of a $2\times 2$ integer constant matrix `c` and a binary variable matrix `x`:
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto c = qbpp::array({{1, 2}, {3, 4}});
  auto x = qbpp::var("x", 2, 2);
  auto f = qbpp::sum(c * x);
  std::cout << "f = " << f << std::endl;
}
```
{% endraw %}
Here `c` has type **`qbpp::Array<2, qbpp::coeff_t>`** (2-D integer constant array) and `x` has type **`qbpp::Array<2, qbpp::Var>`**.
`c * x` returns an element-wise product as a 2D array of terms (`qbpp::Array<2, qbpp::Term>`), and `qbpp::sum` sums all elements into a single `Expr`. The output of this program is:
```
f = x[0][0] +2*x[0][1] +3*x[1][0] +4*x[1][1]
```

## Creating integer variable arrays with individual ranges

When defining a multi-dimensional array of integer variables, all elements created by `l <= qbpp::var_int("name", s1, s2, ...) <= u` share the same range $[l, u]$.
In many practical problems, however, each element may need a different range.

In such cases, you can first create a **placeholder array** using **`qbpp::var_int("name", s1, s2, ...) == 0`**, and then assign individual ranges to each element in a loop:

```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto max_vals = qbpp::array({3, 7, 15, 5});
  auto x = qbpp::var_int("x", max_vals.size()) == 0;
  for (size_t i = 0; i < max_vals.size(); ++i) {
    x[i] = 0 <= qbpp::var_int() <= max_vals[i];
  }
  for (size_t i = 0; i < max_vals.size(); ++i) {
    std::cout << "x[" << i << "] = " << x[i] << std::endl;
  }
}
```
In this program, `max_vals` has type **`qbpp::Array<1, qbpp::coeff_t>`** (1-D integer constant array).
`qbpp::var_int("x", 4) == 0` creates an array of 4 constant-zero integer-variable `qbpp::Expr` objects as placeholders, so `x` has type **`qbpp::Array<1, qbpp::Expr>`**.
Each element is then reassigned with its own range using `0 <= qbpp::var_int() <= max_vals[i]`.

This technique is commonly used in problems such as the **[Cutting Stock Problem](BAR_CUTTING)**, where the upper bound of each variable differs.

> **NOTE**
> The `== 0` syntax creates an integer variable with `min_val = max_val = 0` (i.e., a constant zero).
> It does **not** create an equality constraint.
> Any integer constant can be used, e.g., `qbpp::var_int("x", 4) == 5` creates constant-five placeholders.

## Defining multi-dimensional expressions
QUBO++ allows you to define **multi-dimensional expressions** (or `qbpp::Expr` objects) with arbitrary depth using the function `qbpp::expr()` as follows:
- **`qbpp::expr(s1,s2,...,sd)`**: Creates a multi-dimensional array of `qbpp::Expr` objects with shape $s1\times s2\times \cdots\times sd$.

The following program defines a 3-dimensional array **`x`** of `qbpp::Var` objects with shape $2\times 3\times 4$ and
a 2-dimensional array `f` of  size $2\times 3$.
Then, using a triple for-loop, each `f[i][j]` accumulates the sum of `x[i][j][0]`, `x[i][j][1]`, `x[i][j][2]`, and `x[i][j][3]`:
```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto x = qbpp::var("x", 2, 3, 4);
  auto f = qbpp::expr(2, 3);
  for (size_t i = 0; i < 2; ++i) {
    for (size_t j = 0; j < 3; ++j) {
      for (size_t k = 0; k < 4; ++k) {
        f[i][j] += x[i][j][k];
      }
    }
  }
  f.simplify_as_binary();
  std::cout << "f = " << f << std::endl;
  for (size_t i = 0; i < 2; ++i) {
    for (size_t j = 0; j < 3; ++j) {
      std::cout << "f[" << i << "][" << j << "] = " << f[i][j] << std::endl;
    }
  }
}
```
Here `x` has type **`qbpp::Array<3, qbpp::Var>`** and `f` has type **`qbpp::Array<2, qbpp::Expr>`**.

Note that the `simplify_as_binary()` member function can be applied to a multi-dimensional array of `qbpp::Expr` objects.
When called on such an array, it applies `simplify_as_binary()` to each element individually (element-wise).

This program produces the following output:
{% raw %}
```
f = {{x[0][0][0] +x[0][0][1] +x[0][0][2] +x[0][0][3],x[0][1][0] +x[0][1][1] +x[0][1][2] +x[0][1][3],x[0][2][0] +x[0][2][1] +x[0][2][2] +x[0][2][3]},{x[1][0][0] +x[1][0][1] +x[1][0][2] +x[1][0][3],x[1][1][0] +x[1][1][1] +x[1][1][2] +x[1][1][3],x[1][2][0] +x[1][2][1] +x[1][2][2] +x[1][2][3]}}
f[0][0] = x[0][0][0] +x[0][0][1] +x[0][0][2] +x[0][0][3]
f[0][1] = x[0][1][0] +x[0][1][1] +x[0][1][2] +x[0][1][3]
f[0][2] = x[0][2][0] +x[0][2][1] +x[0][2][2] +x[0][2][3]
f[1][0] = x[1][0][0] +x[1][0][1] +x[1][0][2] +x[1][0][3]
f[1][1] = x[1][1][0] +x[1][1][1] +x[1][1][2] +x[1][1][3]
f[1][2] = x[1][2][0] +x[1][2][1] +x[1][2][2] +x[1][2][3]
```
{% endraw %}
## Creating an array of expressions by auto type deduction
An array of **`qbpp::Expr`** objects can be created without explicitly calling `qbpp::expr()`.
When a function call or an arithmetic operation yields an array-shaped result, an array of `qbpp::Expr` objects with the same shape can be defined using auto type deduction.

The following QUBO++ program creates an array **`f`** of `qbpp::Expr` objects with the same dimensions as an array **`x`** of `qbpp::Var` objects:
```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto x = qbpp::var("x", 2, 3);
  auto f = x + 1;
  f += x - 2;
  f.simplify_as_binary();
  for (size_t i = 0; i < 2; ++i) {
    for (size_t j = 0; j < 3; ++j) {
      std::cout << "f[" << i << "][" << j << "] = " << f[i][j] << std::endl;
    }
  }
}
```
In this program, `x` is defined as a $2 \times 3$ array of `qbpp::Var` objects (type **`qbpp::Array<2, qbpp::Var>`**).
The expression `x + 1` produces a $2 \times 3$ array of `qbpp::Expr` objects, which is used to initialize `f` via auto type deduction, so `f` has type **`qbpp::Array<2, qbpp::Expr>`**.
After that, the expression `x - 2` is added element-wise to `f`.

This program outputs:
```
f[0][0] = -1 +2*x[0][0]
f[0][1] = -1 +2*x[0][1]
f[0][2] = -1 +2*x[0][2]
f[1][0] = -1 +2*x[1][0]
f[1][1] = -1 +2*x[1][1]
f[1][2] = -1 +2*x[1][2]
```

## Arrays
QUBO++ provides a multi-dimensional array type whose number of dimensions and element type (`qbpp::Var`, `qbpp::Expr`, `qbpp::Term`, or the integer coefficient type) are fixed at compile time.
In practice you rarely need to spell out the array type by hand: the factory functions and `auto` type deduction pick the right instantiation, and the compiler checks that operations (element-wise `+`, `-`, `*`, assignment, …) are consistent with the declared element type.
Arrays provide multi-dimensional indexing via `operator[]` chaining (e.g., `x[i][j][k]`) and element-wise arithmetic operations.

Arrays are created using the following factory functions (with `Dim = d`, the number of dimensions):
- **`qbpp::var("name", s1, s2, ..., sd)`** → `qbpp::Array<d, qbpp::Var>`: multi-dimensional array of binary variables.
- **`qbpp::expr(s1, s2, ..., sd)`** → `qbpp::Array<d, qbpp::Expr>`: multi-dimensional array of zero-initialized expressions (alias for `qbpp::array<qbpp::Expr>(s1, s2, ..., sd)`).
- **`qbpp::array({v1, v2, ...})`** → `qbpp::Array<1, qbpp::coeff_t>`: 1D array of integer constants (T deduced).
- **`qbpp::array<qbpp::coeff_t>(s1, s2, ..., sd)`** → `qbpp::Array<d, qbpp::coeff_t>`: zero-initialized multi-dimensional integer array with given shape. Use `qbpp::array<qbpp::Expr>(...)` for an expression array (equivalent to `qbpp::expr(...)`).
- **`l <= qbpp::var_int("name", s1, s2, ..., sd) <= u`** → `qbpp::Array<d, qbpp::Expr>`: multi-dimensional array of integer variables.

> **NOTE — when to write the type explicitly**
> With local variables, `auto` deduces the correct `qbpp::Array<Dim, T>` instantiation so you rarely need to write the type by hand.
> The exception is **non-`static` class member variables**, for which C++ does not allow `auto` — the full type such as `qbpp::Array<2, qbpp::Expr>` must be spelled out in the member declaration.

Arrays provide the following member functions:
- **`size()`**: Returns the size of the outermost dimension.
- **`total()`**: Returns the total number of elements.
- **`ndim()`**: Returns the number of dimensions (equal to `Dim`).
- **`shape(d)`**: Returns the size of dimension `d`.
- **`empty()`**: Returns `true` if the array has no elements.
- **`operator[]`**: Returns an element (when `Dim == 1`) or a sub-array (when `Dim > 1`).
- **`begin()`** / **`end()`**: Iterators for range-based `for` loops.

> **NOTE — element type and arithmetic results**
> Arithmetic promotes the element type the same way scalar expressions do: a variable array plus `1` produces an expression array, the element-wise product of two variable arrays produces an array of terms, and so on. Compound assignments such as `+=`, `-=`, `*=` keep the left-hand side's element type fixed, so adding `1` to a variable array with `+=` is a compile-time error — use `auto f = x + 1;` to obtain an expression array instead.

In addition, arrays support the following operators for element-wise operations:
- **`+`**: Element-wise addition of two arrays, or an array and a scalar.
- **`-`**: Element-wise subtraction of two arrays, or an array and a scalar.
- **`*`**: Element-wise multiplication of two arrays, or an array and a scalar.
- unary **`-`**: Negates all elements in the array.
- unary **`~`** (variable arrays only): Negates all variable literals in the array.

Multi-dimensional arrays are implemented as a single flat array with shape information.
For example, `x` in the following code is a 2D array of variables with shape `(2, 3)`:
```cpp
  auto x = qbpp::var("x", 2, 3);
```
The element-wise operations described above are supported for multi-dimensional arrays only when the operands have the same shape.

Multi-dimensional arrays can be accessed using index-based `for` loops with `operator[]`:
```cpp
#include <qbpp/qbpp.hpp>

int main() {
  auto x = qbpp::var("x", 2, 3);
  auto f = x + 1;
  f += x - 2;
  f.simplify_as_binary();
  std::cout << "total = " << f.total() << std::endl;
  std::cout << "ndim = " << f.ndim() << std::endl;
  std::cout << "shape = (" << f.shape(0) << ", " << f.shape(1) << ")" << std::endl;
  for (size_t i = 0; i < f.size(); ++i) {
    for (size_t j = 0; j < f[i].size(); ++j) {
      std::cout << "(" << f[i][j] << ")";
    }
    std::cout << std::endl;
  }
}
```
Here, `f.total()` returns the total number of elements, `f.ndim()` the number of dimensions, and `f.shape(d)` returns the size of dimension `d`.
`f[i][j]` accesses the element at row `i`, column `j`.

This program outputs:
```
total = 6
ndim = 2
shape = (2, 3)
(-1 +2*x[0][0])(-1 +2*x[0][1])(-1 +2*x[0][2])
(-1 +2*x[1][0])(-1 +2*x[1][1])(-1 +2*x[1][2])
```

## Sub-array access and operations

To extract a sub-array (e.g., a row or column) from a multi-dimensional array, use tuple indexing via `Array::operator()`.
For slicing along arbitrary axes and concatenation, see **[Slice and Concat Functions](SLICE_CONCAT)**.
