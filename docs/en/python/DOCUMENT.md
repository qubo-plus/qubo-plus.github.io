---
last_modified: 2026-12-11
layout: default
title: "PyQBPP (Python)"
nav_order: 5
lang: en
hreflang_alt: "ja/python/DOCUMENT"
hreflang_lang: "ja"
mode_counterpart: "/en/DOCUMENT.html"
---

# PyQBPP Document
This documentation for PyQBPP (Python binding of QUBO++) is currently under development.
Some pages may contain incomplete or provisional information.

## Getting Started
If you are new to PyQBPP, start with the [Quick Start](QUICK).
To try it without installing, use the [Playground](../DEMOS).

1. [HUBO and QUBO](../HUBO_QUBO)
2. [Expressive Power of PyQBPP](MODELING)
3. [Quick Start](QUICK)
4. [Installation](INSTALL)

## Tutorial
A step-by-step introduction to PyQBPP.
Reading the pages in order, you learn how to define variables and expressions, model optimization problems, and solve them.
To learn from videos, watch the [hands-on](VIDEO_HANDSON) series and then the [tutorials](../VIDEOS).

1. [Defining Variables and Creating Expressions](VARIABLE)
2. [Solving Expressions](SOLVE)
3. [Array of Variables and Array Functions](VECTOR)
4. [Solving Partitioning Problem Using Array of Variables](PARTITION)
5. [Permutation Matrix and Solving Assignment Problem](PERMUTATION)
6. [Integer Variables and Solving Simultaneous Equations](INTEGER)
7. [Factorization with Integer Variables](FACTORIZATION)
8. [Range Constraints and Solving Integer Linear Programming](RANGE)

## Guide
Each feature explained in detail.
Read the parts you need.

### Variables and Expressions
- [Data Types of Variables and Expressions](VAREXPR)
- [Basic Operators and Functions](OPERATOR)
- [Comparison Constraints](COMPARISON)
- [Expression Classes](EXPRESSION)
- [Evaluating Expressions](EVAL)
- [Replace Functions](REPLACE)
- [Negated Literals](NEGATIVE)
- [Fixing Variables and Sentinels](FIX_VARIABLES)
- [Reducing HUBO to QUBO](REDUCE)

### Arrays
- [Basic Operators and Functions for Arrays](OPVECTOR)
- [Multi-dimensional Variables and Expressions](MULTIDIM)
- [Sum Functions for Multi-dimensional Arrays](SUM)
- [Einsum Function for Tensor Contraction](EINSUM)
- [Slice and Concat](SLICE_CONCAT)
- [One-Hot to Integer Conversion](ONEHOT)

### Integer Variables and Constraints
- [Binary-Encoded Integer Variables](BINARY_INTEGER)
- [Nonlinear Functions and Native Constraints](CONSTRAINTS)
- [Minimizing and Maximizing Maxima and Minima](MAX_MIN)
- [Structural Constraints: distinct, cycle, and cycles](STRUCTURAL)

### Solvers
- [Easy Solver Usage](EASYSOLVER)
- [Exhaustive Solver Usage](EXHAUSTIVE)
- [ABS3 Solver Usage](ABS3)
- [Search Parameters](PARAMS)
- [Performance Tips](TIPS)
- [Running on Multiple Nodes](MULTINODE) (experimental)

### External Solvers
Besides the bundled solvers, a model can be handed to external solvers.
Each solver must be installed separately, and these APIs may change without notice.

- [QUBO/HUBO Solvers](QUBO_HUBO_SOLVERS) — solvers that take the QUBO/HUBO model **directly** (no linearization): dimod ExactSolver, IBM Qiskit Optimization (exact / quadratic-direct), plus the D-Wave samplers (Neal / Tabu / Steepest Descent), OpenJij, TYTAN-SDK MIKAS, qubovert, Simulated Bifurcation (heuristic samplers / annealers).
- [MILP Solvers (SCIP, HiGHS, GLPK, CBC)](MILP_SOLVERS) — exact solvers that require **linearization** of the QUBO into a pure MILP.
- [CP Solvers (OR-Tools CP-SAT)](CP_SOLVERS) — constraint-programming engine; HUBO of any degree and negated literals handled natively.

## Reference
- [API Reference](API) — every function and class with its parameters, return value, and exceptions
- Cheat sheets (the common ways of writing things, one page each):
  - [Variables and Expressions](QR_VARIABLE)
  - [Operators and Functions](QR_OPERATION)
  - [Operations and Functions for Integer Variables and Constraints](QR_INTCONSTRAINT)
  - [Solutions](QR_SOLUTION)
  - [Printing Objects](QR_PRINT)

## Case Studies
Examples of solving optimization, mathematical, and graph problems with PyQBPP.
See the [Case Studies](CASE_STUDIES) page for the full list.

## Unofficial features

> The following is **unofficial**. It may change or be removed without notice,
> and it may stop being published. No performance is guaranteed.

- [ABS2 Solver](ABS2) — a GPU-only QUBO solver. On dense QUBO problems it sometimes outperforms ABS3 (distributed as a separate plugin).
