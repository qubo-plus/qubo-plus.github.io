---
last_modified: 2026-12-07
layout: default
nav_exclude: true
title: "Search Parameters"
nav_order: 19
lang: en
hreflang_alt: "ja/python/PARAMS"
hreflang_lang: "ja"
---

# Search Parameters

All three solvers in PyQBPP — **EasySolver**, **ExhaustiveSolver**, and **ABS3Solver** — accept search parameters through `search()`.
Parameters are passed as **keyword arguments**.
Values can be strings, integers, or floats — they are automatically converted to strings before being passed to the backend.

## Passing Parameters

Pass keyword arguments directly to `search()`:
```python
sol = solver.search(time_limit=10, target_energy=0)
```
Values can be mixed — strings, integers, and floats:
```python
sol = solver.search(time_limit=2.5, target_energy="0")
```

When you need to build parameters programmatically, create a dict and pass it with `**`:
```python
params = {}
params["time_limit"] = 10
params["target_energy"] = 0
sol = solver.search(**params)
```

No special `Params` object is needed — keyword arguments are all that is required.
Internally, PyQBPP converts each value to a string and passes the key-value pairs to the solver.

## Common Parameters

The following parameters are shared by all three solvers:

| Parameter | Type | Description |
|---|---|---|
| `target_energy` | int | Stop when a solution with energy ≤ this value is found. With constraints declared by `cons()`, every constraint must also be satisfied (see [Solver support and semantics](CONSTRAINTS#solver-support-and-semantics)). |
| `enable_default_callback` | int (`0`/`1`) | Print newly obtained best solutions to stdout. Default: `0`. |
| `topk_sols` | int | Keep up to N top-k solutions during the search. |
| `best_energy_sols` | int | Maximum number of best-energy solutions to keep. `0` = unlimited count. |

## EasySolver Parameters

| Parameter | Type | Description | Default |
|---|---|---|---|
| `time_limit` | float | Time limit in seconds. `0` for no limit. | `10.0` |
| `target_energy` | int | Target energy. | (none) |
| `enable_default_callback` | int (`0`/`1`) | Print progress. | `0` |
| `topk_sols` | int | Top-k solutions to keep. | (disabled) |
| `best_energy_sols` | int | Best-energy solutions to keep. | (disabled) |
| `thread_count` | int | Number of CPU threads used for the search. | (auto) |
| `seed` | int | Random seed (for reproducible runs). | `0` (random) |
| `hint` | Sol | A hint solution, used as the starting point of the search (see [Passing a hint solution](EASYSOLVER#passing-a-hint-solution)). `None` means no hint. | (none) |

Example:
```python
solver = qbpp.EasySolver(f)
sol = solver.search(time_limit=5, target_energy=0)
```

## ExhaustiveSolver Parameters

The ExhaustiveSolver does not have a `time_limit` parameter because it performs a complete search.

| Parameter | Type | Description | Default |
|---|---|---|---|
| `target_energy` | int | Target energy (for early termination). | (none) |
| `verbose` | int (`0`/`1`) | Display search progress percentage. | `0` |
| `enable_default_callback` | int (`0`/`1`) | Print progress. | `0` |
| `topk_sols` | int | Top-k solutions to keep. | (disabled) |
| `best_energy_sols` | int | Keep optimal solutions (value = max count, `0` = unlimited). | (disabled) |
| `all_sols` | int (`0`/`1`) | Keep all solutions, including assignments that violate `cons()` constraints ($2^n$ for $n$ binary variables). | (disabled) |

Example:
```python
solver = qbpp.ExhaustiveSolver(f)
sol = solver.search(target_energy=0)
```

Multiple solutions can be collected by combining parameters:
```python
sol = solver.search(best_energy_sols=0, target_energy=0)
for s in sol.sols:
    print(s.energy)
```

For Exhaustive Solver, collecting solutions with `topk_sols`, `best_energy_sols`, or `all_sols` disables early termination by `target_energy`; collection continues until the complete search finishes.

## ABS3Solver Parameters

| Parameter | Type | Description | Default |
|---|---|---|---|
| `time_limit` | float | Time limit in seconds. | `10.0` |
| `target_energy` | int | Target energy. | (none) |
| `enable_default_callback` | int (`0`/`1`) | Print progress. | `0` |
| `topk_sols` | int | Top-k solutions to keep. | (disabled) |
| `best_energy_sols` | int | Keep optimal solutions (value = max count, `0` = unlimited). | (disabled) |
| `cpu_enable` | int (`0`/`1`) | Enable/disable CPU solver. | `1` |
| `seed` | int | Random seed (for reproducible runs). | `0` (random) |
| `hint` | Sol | A hint solution, used as the starting point of the search (see [Passing a hint solution](EASYSOLVER#passing-a-hint-solution)). `None` means no hint. | (none) |
| `cpu_thread_count` | int | Number of CPU threads. | (auto) |
| `block_count` | int | Number of GPU blocks. | (auto) |
| `thread_count` | int | Number of GPU threads per block. | (auto) |

Example:
```python
solver = qbpp.ABS3Solver(f)
sol = solver.search(time_limit=10, target_energy=0)
```

## Automatic CPU Thread Count

When `thread_count` (Easy Solver) or `cpu_thread_count` (ABS3 Solver) is not given, the number of threads follows the number of CPUs this process may use (at least 4 for Easy Solver and ABS3 Solver).
That number is the smallest of the machine's CPU count, the CPU affinity (`taskset` etc.), the CPU limit of a container, and the cores allotted by a job scheduler (`NCPUS` of PBS, `SLURM_CPUS_PER_TASK` of Slurm).
A job on a shared node of a supercomputer uses only the cores allotted to it.
For a large model, the CPU side of ABS3 Solver limits the automatically chosen number of threads to 16 (a `cpu_thread_count` you give is used as is).
Exhaustive Solver uses the same number of CPUs.

## Running Several Searches at Once

A program can create several solvers and call `search()` on them one after another.
A search that uses the GPU (ABS3Solver, ExhaustiveSolver when it uses the GPU, and ABS2Solver) runs one at a time per process.
Calling another search that uses the GPU from a different thread while one is running raises `RuntimeError`.
To run searches that use the GPU in parallel, run them as separate processes and assign a different GPU to each process with the environment variable `CUDA_VISIBLE_DEVICES`.
Solvers that search on the CPU only (EasySolver, `ABS3Solver(f, 0)`, etc.) can run at the same time.
Each search uses the automatically chosen number of threads, so divide the threads among them with `thread_count` and `cpu_thread_count`.

## Error Handling
- An unknown parameter key raises `RuntimeError`.
- An invalid value raises `ValueError`: a string that is not a number for a numeric parameter (such as `time_limit="abc"`), a value other than `0`/`1` for a parameter that takes `0`/`1` (the bools `True`/`False` are accepted), a fraction or an out-of-range value for an integer parameter, or a negative value for `time_limit`, `thread_count`, `cpu_thread_count`, `block_count`, or `topk_sols` (also `0` for `thread_count` of Easy Solver).
- `None` (except `hint=None`) or a value that is neither a number nor a string (such as a list) raises `TypeError`.
