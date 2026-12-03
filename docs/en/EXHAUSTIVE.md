---
last_modified: 2026-11-21
layout: default
nav_exclude: true
title: "Exhaustive Solver"
nav_order: 20
lang: en
hreflang_alt: "ja/EXHAUSTIVE"
hreflang_lang: "ja"
---

# Exhaustive Solver Usage
The **Exhaustive Solver** is a complete-search solver for QUBO/HUBO expressions.
Optimality is guaranteed when the complete search finishes. Early termination with `target_energy` does not prove optimality unless the target is a known lower bound, such as the known optimum.
The search is parallelized using CPU threads, and if a CUDA GPU is available, GPU acceleration is automatically enabled to further speed up the search.

Solving a problem with the Exhaustive Solver consists of the following two steps:
1. Create an Exhaustive Solver (`qbpp::ExhaustiveSolver`) object.
2. Call the `search()` member function, optionally passing parameters as an initializer list.


## Creating Exhaustive Solver object
To use the Exhaustive Solver, an Exhaustive Solver object
(`qbpp::ExhaustiveSolver`) is constructed with an expression
(`qbpp::Expr`) object as follows:
- **`qbpp::ExhaustiveSolver(const qbpp::Expr& f)`**:
Here, `f` is the expression to be solved.
It must be simplified as a binary expression in advance by calling the
`simplify_as_binary()` function
(an expression with only integer variables is simplified with `simplify()`).
This function converts the given expression `f` into an internal format that is
used during the solution search.

## Setting Parameters
Search parameters are passed directly to `search()` as an initializer list of key-value pairs.
The following parameters are available:

| Parameter | Value | Description |
|---|---|---|
| `target_energy` | energy string | Sets a target energy for early termination. When the solver finds a solution with energy ≤ the target, the search terminates immediately. With constraints declared by `cons()`, every constraint must also be satisfied (see [Solver support and semantics](CONSTRAINTS#solver-support-and-semantics)). Disabled when collecting solutions (see below). |
| `verbose` | `"1"` or `"true"` | Displays the search progress as a percentage, which is helpful for estimating the total runtime. |
| `enable_default_callback` | `"1"` or `"true"` | Enables the default callback function, which prints newly obtained best solutions. |
| `topk_sols` | integer string | Collects the top-k solutions with the lowest energy. |
| `best_energy_sols` | `"0"` | Collects optimal solutions (those with the minimum energy). The value is the maximum number to keep; `0` means unlimited (collect all). |
| `all_sols` | `"1"` or `"true"` | Collects all solutions ($2^n$ for $n$ binary variables; with native integer variables, every combination of their ranges is included). |

When collecting solutions with `topk_sols`, `best_energy_sols`, or `all_sols`, early termination by `target_energy` is disabled. The solver continues the complete search even after reaching the target.

## Searching Solutions
- **`search()`**: Returns the best solution found (without parameters). If a CUDA GPU is available, the search is automatically accelerated using the GPU alongside CPU threads.
- **`search(params)`**: Returns the solution (a `qbpp::ExhaustiveSolverSol`, derived from `qbpp::Sol`). When `topk_sols`, `best_energy_sols`, or `all_sols` is set, the collected solutions are accessible via `sol.sols`, sorted in increasing order of energy.

# Program example
The following program searches for a solution to the
**Low Autocorrelation Binary Sequences (LABS)** problem using the Exhaustive
Solver:
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/exhaustive_solver.hpp>

int main() {
  size_t size = 20;
  auto x = qbpp::var("x", size);
  auto f = qbpp::toExpr(0);
  for (size_t d = 1; d < size; ++d) {
    auto temp = qbpp::toExpr(0);
    for (size_t i = 0; i < size - d; ++i) {
      temp += (2 * x[i] - 1) * (2 * x[i + d] - 1);
    }
    f += qbpp::sqr(temp);
  }
  f.simplify_as_binary();

  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search({{"enable_default_callback", 1}});
  std::cout << sol.energy() << ": ";
  for (auto val : sol(x)) {
    std::cout << (val == 0 ? "-" : "+");
  }
  std::cout << std::endl;
}
```
{% endraw %}
The output of this program is as follows:
{% raw %}
```
TTS = 0.001s Energy = 1786
TTS = 0.001s Energy = 1546
TTS = 0.001s Energy = 926
TTS = 0.001s Energy = 422
TTS = 0.001s Energy = 350
TTS = 0.001s Energy = 282
TTS = 0.001s Energy = 266
TTS = 0.001s Energy = 254
TTS = 0.002s Energy = 226
TTS = 0.002s Energy = 158
TTS = 0.002s Energy = 150
TTS = 0.002s Energy = 122
TTS = 0.002s Energy = 114
TTS = 0.002s Energy = 110
TTS = 0.002s Energy = 98
TTS = 0.002s Energy = 82
TTS = 0.002s Energy = 74
TTS = 0.002s Energy = 66
TTS = 0.003s Energy = 58
TTS = 0.008s Energy = 34
TTS = 0.023s Energy = 26
26: -+-+----+----++-++--
```
{% endraw %}
All optimal solutions can be obtained by setting `best_energy_sols` as follows:
{% raw %}
```cpp
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search({{"best_energy_sols", 0}});
  for (const auto& s : sol.sols) {
    std::cout << s.energy() << ": ";
    for (auto val : s(x)) {
      std::cout << (val == 0 ? "-" : "+");
    }
    std::cout << std::endl;
  }
```
{% endraw %}
The output is as follows:
{% raw %}
```
26: -----+-+++-+--+++--+
26: --++-++----+----+-+-
26: -+-+----+----++-++--
26: -++---++-+---+-+++++
26: +--+++--+-+++-+-----
26: +-+-++++-++++--+--++
26: ++--+--++++-++++-+-+
26: +++++-+---+-++---++-
```
{% endraw %}
The top-k solutions with the lowest energy can be obtained by setting `topk_sols` as follows:
{% raw %}
```cpp
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search({{"topk_sols", 10}});
  for (const auto& s : sol.sols) {
    std::cout << s.energy() << ": ";
    for (auto val : s(x)) {
      std::cout << (val == 0 ? "-" : "+");
    }
    std::cout << std::endl;
  }
```
{% endraw %}
The output is as follows:
{% raw %}
```
26: -----+-+++-+--+++--+
26: --++-++----+----+-+-
26: -+-+----+----++-++--
26: -++---++-+---+-+++++
26: +--+++--+-+++-+-----
26: +-+-++++-++++--+--++
26: ++--+--++++-++++-+-+
26: +++++-+---+-++---++-
34: ++--++--+-++-+-+++++
34: +++---+-+-++++-++-++
```
{% endraw %}
Furthermore, all solutions, including non-optimal ones, can be obtained by setting `all_sols` as follows.
Note that this stores all $2^n$ solutions in memory, where $n$ is the number of variables.
For example, with $n = 20$, over one million solutions are stored, and memory usage grows exponentially with $n$.
Use this only when $n$ is small enough.
{% raw %}
```cpp
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search({{"all_sols", 1}});
  for (const auto& s : sol.sols) {
    std::cout << s.energy() << ": ";
    for (auto val : s(x)) {
      std::cout << (val == 0 ? "-" : "+");
    }
    std::cout << std::endl;
  }
```
{% endraw %}
This prints all $2^{20}$ solutions in increasing order of energy, as
shown below:
{% raw %}
```
26: -----+-+++-+--+++--+
26: --++-++----+----+-+-
26: -+-+----+----++-++--
26: -++---++-+---+-+++++
26: +--+++--+-+++-+-----
26: +-+-++++-++++--+--++
26: ++--+--++++-++++-+-+
26: +++++-+---+-++---++-
34: -----+-+--+-++--++--
34: ----+----++-++---+-+
34: ----+--+++--+-+++-+-
34: ---+++-+-+----+--+--
34: ---+++++-+++-++-+-++
34: --+--+----+-+-+++---
34: --+-+--+---+-----+++
34: --++--++-+--+-+-----
34: -+--+------+-+++---+
34: -+--+-+---+---+++++-
[omitted]
```
{% endraw %}
