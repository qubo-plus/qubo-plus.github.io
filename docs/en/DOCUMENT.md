---
last_modified: 2026-12-11
layout: default
title: "QUBO++ (C++)"
nav_order: 5
lang: en
hreflang_alt: "ja/DOCUMENT"
hreflang_lang: "ja"
mode_counterpart: "/en/python/DOCUMENT.html"
---

# QUBO++ (C++) Documentation

## Getting Started
If you are new to QUBO++, start with the [Quick Start](QUICK).
To try it without installing, use the [Playground](DEMOS).

1. [HUBO and QUBO](HUBO_QUBO)
2. [Expressive Power of QUBO++](MODELING)
3. [Quick Start](QUICK)
4. [Installation and License Management](INSTALL)

## Tutorial
A step-by-step introduction to QUBO++.
Reading the pages in order, you learn how to define variables and expressions, model optimization problems, and solve them.
To learn from videos, watch the [hands-on](VIDEO_HANDSON) series and then the [tutorials](VIDEOS).
The tutorials use Python programs; the episode "[QUBO++ in C++](VIDEO_CPP)" explains the differences in C++.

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
- [Comparison Operators](COMPARISON)
- [Expression Classes](EXPRESSION)
- [Evaluating Expressions](EVAL)
- [Replace Functions](REPLACE)
- [Negated Literals](NEGATIVE)
- [Fixing Variables and Sentinels](FIX_VARIABLES)
- [Reducing HUBO to QUBO](REDUCE)

### Arrays
- [Basic Operators and Functions for Arrays](OPVECTOR)
- [Multi-dimensional Integers, Variables, and Expressions](MULTIDIM)
- [Sum Functions for Multi-dimensional Arrays](SUM)
- [Einsum Function for Tensor Contraction](EINSUM)
- [Slice and Concat Functions](SLICE_CONCAT)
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

- [QUBO/HUBO Solvers](python/QUBO_HUBO_SOLVERS) — external solvers that take the QUBO/HUBO model **directly** (no linearization; PyQBPP only): many heuristic samplers/annealers and exact backends.
- [MILP Solvers (SCIP, HiGHS, GLPK, CBC)](MILP_SOLVERS) — exact solvers that require **linearization** of the QUBO into a pure MILP.
- [CP Solvers (OR-Tools CP-SAT)](CP_SOLVERS) — constraint-programming engine (PyQBPP only).

## Reference
- [API Reference](API) — every function and class with its parameters, return value, and exceptions
- Cheat sheets (the common ways of writing things, one page each):
  - [Variables and Expressions](QR_VARIABLE)
  - [Operators and Functions for Expressions](QR_OPERATION)
  - [Operations and Functions for Integer Variables and Constraints](QR_INTCONSTRAINT)
  - [Solutions](QR_SOLUTION)
  - [Printing Objects](QR_PRINT)

## Case Studies
Examples of solving optimization, mathematical, and graph problems with QUBO++.
See the [Case Studies](CASE_STUDIES) page for the full list.

## Unofficial features

> The following is **unofficial**. It may change or be removed without notice,
> and it may stop being published. No performance is guaranteed.

- [ABS2 Solver](ABS2) — a GPU-only QUBO solver. On dense QUBO problems it sometimes outperforms ABS3 (distributed as a separate plugin).
