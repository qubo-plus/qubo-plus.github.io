---
last_modified: 2026-12-09
layout: default
nav_exclude: true
title: "Video: The Vehicle Routing Problem"
description: "The chapters of the video \"QUBO++ Case Study: The Vehicle Routing Problem (Python)\", with the programs and outputs shown in it."
lang: en
hreflang_alt: "ja/python/VIDEO_CVRP"
hreflang_lang: "ja"
video: cvrp
---

# Video: The Vehicle Routing Problem (Python)

This is a guide to the video "QUBO++ Case Study: The Vehicle Routing Problem (Python)".
For each chapter, it summarizes the main points, the programs and outputs shown in the video, and links to the pages with detailed explanations.
Click "▶ Play the video from …" to play the video from that scene.

{% include video_embed.html slug="cvrp" %}

In this video:

- For each vehicle, a 0-1 variable $x_{v,i,j}$ for each move between two locations, with the total distance and the loads linear in $x$
- The route conditions as one term, the structural constraint `qbpp.cycles(x, depot=0)`, and the capacities with `qbpp.cons()`
- Solving a problem with 15 locations and 3 vehicles with EasySolver, and checking with a separate calculation that the answer is optimal
- Adding a limit on the number of customers per vehicle, and solving a problem with 200 customers and 7 vehicles with limits

Back to the list of [videos (case studies)](../VIDEO_CASE_STUDIES)

## Introduction

{% include video_seek.html t="0:00" %}

- In the vehicle routing problem, vehicles leave the depot, deliver to the customers and return, and we look for the routes with the shortest total distance that stay within the capacities. It is also called the CVRP, for Capacitated Vehicle Routing Problem.
- In QUBO++, the route condition is one term, `qbpp.cycles`, and the capacity condition is written with `cons()`.

## The Vehicle Routing Problem

{% include video_seek.html t="0:40" %}

- The example has 15 locations and 3 vehicles. Location 0 is the depot, where the vehicles start and end; the other 14 locations are the customers. Each customer has an amount to deliver, its demand.
- The capacities, the upper limits of what the 3 vehicles can carry, are 200, 250 and 300. They may differ from vehicle to vehicle.
- Each vehicle leaves the depot, visits some customers, and returns. Each customer is visited exactly once, by exactly one vehicle. The total demand of the customers a vehicle visits, its load, must not exceed the capacity of the vehicle. Some vehicles may stay unused.
- The distance between two locations is the straight-line length. Under these conditions, we minimize the total distance driven by all vehicles.

## Variables and Objective

{% include video_seek.html t="1:35" %}

- For each vehicle, each move between two locations is a 0-1 variable: $x_{v,i,j}$ is 1 if vehicle $v$ goes from location $i$ to location $j$, and 0 otherwise. With 3 vehicles and 15 locations, $x$ is a $3\times 15\times 15$ array (the variables with $i=j$ are not used).
- With $c_{i,j}$ the distance between locations $i$ and $j$ and $d_j$ the demand of location $j$, the total distance and the load of vehicle $v$ are:

$$
\begin{aligned}
\text{total} &= \sum_{v}\sum_{i\neq j} c_{i,j}\,x_{v,i,j}\\
\text{load}_v &= \sum_{i\neq j} d_j\,x_{v,i,j}
\end{aligned}
$$

- Only the $x$'s equal to 1 add their distance, so total is the sum of the route lengths. Each customer is entered once, so $\text{load}_v$ is the total demand of the customers vehicle $v$ visits.
- Both are linear in $x$. The capacity condition is the inequality $\text{load}_v \le q_v$, where $q_v$ is the capacity of vehicle $v$.

## Route Conditions and Subtours

{% include video_seek.html t="2:37" %}

- At each customer, one arrow of some vehicle comes in and one goes out. If one arrow of a vehicle leaves the depot, one also comes back.
- These conditions on the numbers of arrows are not enough: even when every customer has one arrow in and one out, some customers can form a loop that does not pass through the depot, a subtour. The goods from the depot never reach the customers of a subtour.
- In the example of the video, an assignment where customers 2, 3, 5 and 12 form a subtour has the total distance 1818.22, shorter than the answer 1821.13. With only the conditions on the arrows, an assignment with a subtour wins.
- In QUBO++, the route conditions are one term, `qbpp.cycles(x, depot=0)`: the arrows of each vehicle form one loop through the depot, or there are none, and every location other than the depot is in exactly one vehicle's loop.
- `cycles()` is a constraint without a weight, and the solver searches keeping this route shape, for example moving a customer to another route or swapping an order.

See [Structural Constraints](STRUCTURAL) for details.

## QUBO-Only Formulation

{% include video_seek.html t="3:58" %}

- `cycles()` is a constraint handled directly by the QUBO++ solvers. To make the whole expression a quadratic polynomial (QUBO), a 0-1 variable tells which location each vehicle visits at each step; a step with no location to visit gets the depot.
- The number of steps must be decided in advance. The example with 15 locations needs 9 steps: $3\times 9\times 15=405$ variables.
- Each distance is a product of the variables of two consecutive steps, so many quadratic terms appear: 5,124 terms in the objective even for the example with 15 locations.
- The program of this formulation is on the page [Capacitated Vehicle Routing Problem (CVRP)](CVRP). The video continues with the formulation with `cycles()`.

## The Program

{% include video_seek.html t="4:29" %}

```python
import math
import pyqbpp.d as qbpp

locations = [(200, 200, 0), (330, 320, 38), (17, 390, 25),
             (57, 352, 13), (79, 233, 95), (9, 316, 16),
             (397, 279, 48), (251, 348, 32), (258, 157, 63),
             (3, 215, 31), (214, 107, 48), (389, 9, 80),
             (106, 371, 61), (198, 314, 47), (315, 155, 76)]
capacity = [200, 250, 300]
N, V = len(locations), len(capacity)

x = qbpp.var("x", shape=(V, N, N))
total = 0
load = [0] * V
for v in range(V):
    for i in range(N):
        for j in range(N):
            if i != j:
                d = math.dist(locations[i][:2], locations[j][:2])
                total += d * x[v][i][j]
                load[v] += locations[j][2] * x[v][i][j]

f = total + qbpp.cycles(x, depot=0)
for v in range(V):
    f += 3000 * qbpp.cons(load[v] <= capacity[v])
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"violated = {f.cons(sol)}, total = {sol(total):.2f}")
for v in range(V):
    route = [0]
    while True:
        i = route[-1]
        route.append(next(j for j in range(N) if sol(x[v][i][j]) == 1))
        if route[-1] == 0:
            break
    print(f"vehicle {v}: load = {int(sol(load[v]))}, route = {route}")
```

- The distances are real numbers, so we import `pyqbpp.d`, which accepts real coefficients. `locations` lists the x and y coordinates and the demand of each location, and `capacity` holds the capacities of the 3 vehicles.
- `qbpp.var` creates `x`, a $3\times 15\times 15$ array of variables. `total` is the total distance, and `load` holds the load of each vehicle.
- Three nested loops go over all vehicles and pairs of locations. When $i$ and $j$ differ, we compute their distance `d`, add the distance times `x[v][i][j]` to `total`, and the demand of $j$ times `x[v][i][j]` to `load[v]`.
- `f` is `total` plus `qbpp.cycles(x, depot=0)`. For each vehicle, `qbpp.cons` adds the constraint that the load is at most the capacity. With the weight 3000, exceeding a capacity costs more than it saves in distance.
- `f.simplify_as_binary()` simplifies the expression, and EasySolver, which runs on the CPU, searches for 10 seconds.
- Each route follows the `x`'s with value 1, starting from the depot. When it returns to the depot, the route of that vehicle is complete.

## Results

{% include video_seek.html t="5:53" %}

The output of the run in the video:

```
violated = 0, total = 1821.13
vehicle 0: load = 165, route = [0, 6, 1, 7, 13, 0]
vehicle 1: load = 241, route = [0, 4, 9, 5, 2, 3, 12, 0]
vehicle 2: load = 267, route = [0, 10, 11, 14, 8, 0]
```

- The number of violated constraints is 0, and the total distance is 1821.13. Vehicle 0 visits 4 customers with load 165 (capacity 200), vehicle 1 visits 6 with load 241 (capacity 250), and vehicle 2 visits 4 with load 267 (capacity 300).
- Driving a route in reverse gives the same distance, so a reversed route may be printed.
- Whether 1821.13 is the minimum can be checked by another calculation. There are $3^{14}$, about 4.78 million, ways to split the 14 customers among the 3 vehicles. Finding the shortest route of each vehicle for each split and comparing them all, the minimum is 1821.13: the solver's answer is optimal.

## Adding a Condition

{% include video_seek.html t="6:56" %}

Each vehicle may visit at most 5 customers. In the part that builds the expression, only 4 lines change (the 3 lines of `stops` and the line of `qbpp.cons`):

```python
import math
import pyqbpp.d as qbpp

locations = [(200, 200, 0), (330, 320, 38), (17, 390, 25),
             (57, 352, 13), (79, 233, 95), (9, 316, 16),
             (397, 279, 48), (251, 348, 32), (258, 157, 63),
             (3, 215, 31), (214, 107, 48), (389, 9, 80),
             (106, 371, 61), (198, 314, 47), (315, 155, 76)]
capacity = [200, 250, 300]
N, V = len(locations), len(capacity)

x = qbpp.var("x", shape=(V, N, N))
total = 0
load = [0] * V
stops = [0] * V
for v in range(V):
    for i in range(N):
        for j in range(N):
            if i != j:
                d = math.dist(locations[i][:2], locations[j][:2])
                total += d * x[v][i][j]
                load[v] += locations[j][2] * x[v][i][j]
                if j != 0:
                    stops[v] += x[v][i][j]

f = total + qbpp.cycles(x, depot=0)
for v in range(V):
    f += 3000 * qbpp.cons(load[v] <= capacity[v])
    f += 3000 * qbpp.cons(stops[v] <= 5)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"violated = {f.cons(sol)}, total = {sol(total):.2f}")
for v in range(V):
    route = [0]
    while True:
        i = route[-1]
        route.append(next(j for j in range(N) if sol(x[v][i][j]) == 1))
        if route[-1] == 0:
            break
    print(f"vehicle {v}: load = {int(sol(load[v]))}, stops = {int(sol(stops[v]))}, route = {route}")
```

```
violated = 0, total = 1971.48
vehicle 0: load = 180, stops = 5, route = [0, 4, 9, 5, 2, 3, 0]
vehicle 1: load = 226, stops = 5, route = [0, 12, 13, 7, 1, 6, 0]
vehicle 2: load = 267, stops = 4, route = [0, 10, 11, 14, 8, 0]
```

- `stops[v]` counts the customers visited by vehicle `v`: when `j` is not the depot, `x[v][i][j]` is added. For each vehicle, `qbpp.cons` adds the constraint that `stops[v]` is at most 5.
- The total distance increases to 1971.48. Vehicle 1, which visited 6 customers, now visits 5, and the routes of vehicles 0 and 1 change.
- Checking all splits in the same way, the minimum is 1971.48: with this condition too, the solver's answer is optimal.

## A Larger Problem

{% include video_seek.html t="7:54" %}

There are 200 customers, with random coordinates and demands. Each vehicle has capacity 500 and the total demand is 3,044, so at least 7 vehicles are needed; we use exactly 7. Each vehicle may visit at most 32 customers and drive at most 2100:

```python
import math
import random
import pyqbpp as qbpp

random.seed(1)
locations = [(500, 500, 0)]
for _ in range(200):
    locations.append((random.randint(0, 1000), random.randint(0, 1000), random.randint(1, 30)))
capacity = [500] * 7
N, V = len(locations), len(capacity)

x = qbpp.var("x", shape=(V, N, N))
total = 0
load = [0] * V
stops = [0] * V
length = [0] * V
for v in range(V):
    for i in range(N):
        for j in range(N):
            if i != j:
                d = round(math.dist(locations[i][:2], locations[j][:2]))
                total += d * x[v][i][j]
                load[v] += locations[j][2] * x[v][i][j]
                length[v] += d * x[v][i][j]
                if j != 0:
                    stops[v] += x[v][i][j]

f = total + qbpp.cycles(x, depot=0)
for v in range(V):
    f += 3000 * qbpp.cons(load[v] <= capacity[v])
    f += 3000 * qbpp.cons(stops[v] <= 32)
    f += 3000 * qbpp.cons(length[v] <= 2100)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"violated = {f.cons(sol)}, total = {sol(total)}")
for v in range(V):
    route = [0]
    while True:
        i = route[-1]
        route.append(next(j for j in range(N) if sol(x[v][i][j]) == 1))
        if route[-1] == 0:
            break
    print(f"vehicle {v}: load = {sol(load[v])}, stops = {sol(stops[v])}, "
          f"length = {sol(length[v])}, route = {route}")
```

```
violated = 0, total = 12855
vehicle 0: load = 497, stops = 29, length = 1950, route = [0, 91, 146, 188, 192, 3, 82, 109, 179, 84, 77, 97, 140, 6, 171, 98, 90, 181, 14, 185, 141, 169, 123, 142, 131, 85, 193, 194, 88, 8, 0]
vehicle 1: load = 460, stops = 31, length = 1865, route = [0, 69, 65, 151, 48, 197, 106, 100, 94, 75, 62, 170, 70, 103, 138, 60, 120, 78, 25, 95, 176, 66, 187, 17, 175, 150, 22, 4, 19, 196, 10, 121, 0]
vehicle 2: load = 421, stops = 31, length = 1767, route = [0, 118, 5, 41, 28, 144, 177, 195, 165, 27, 13, 161, 130, 56, 182, 160, 86, 99, 23, 110, 116, 155, 61, 133, 113, 92, 117, 72, 81, 180, 183, 55, 0]
vehicle 3: load = 459, stops = 32, length = 2012, route = [0, 71, 42, 38, 49, 16, 132, 163, 30, 162, 52, 12, 129, 124, 29, 157, 149, 96, 148, 24, 168, 119, 59, 76, 154, 2, 9, 37, 11, 40, 189, 166, 57, 0]
vehicle 4: load = 316, stops = 21, length = 1428, route = [0, 68, 184, 127, 104, 134, 122, 153, 108, 80, 128, 15, 105, 135, 32, 83, 125, 143, 53, 20, 114, 54, 0]
vehicle 5: load = 408, stops = 25, length = 1771, route = [0, 45, 89, 159, 73, 50, 174, 167, 152, 147, 93, 200, 58, 46, 36, 18, 115, 158, 1, 156, 26, 172, 21, 87, 33, 39, 0]
vehicle 6: load = 483, stops = 31, length = 2062, route = [0, 101, 35, 107, 47, 178, 173, 43, 164, 51, 7, 111, 79, 126, 74, 102, 186, 198, 112, 137, 136, 199, 63, 64, 34, 145, 190, 44, 31, 67, 139, 191, 0]
```

- `stops[v]` counts the visited customers, as in the previous chapter, and `length[v]` is the distance driven by vehicle `v`. Each of the two limits is added with `qbpp.cons`.
- The distances are rounded to integers, so we import `pyqbpp` itself. There are $7\times 201\times 201$, about 280 thousand, variables.
- The number of violated constraints is 0: all 7 vehicles visit at most 32 customers and drive at most 2100. The total distance is 12855.
- Without the two limit lines (the `qbpp.cons` of `stops[v] <= 32` and `length[v] <= 2100`), the total distance is 12707. The two limits increase the total distance by only about 1%.
- At this size, we cannot check whether the answer is optimal. Still, no route crosses itself.
- The answer may change from run to run.

## Summary

{% include video_seek.html t="9:13" %}

- With the moves between locations as variables, the total distance and the loads are linear.
- The route condition is one term, `qbpp.cycles`. No complicated expressions are needed to prevent subtours.
- The capacity condition is written with `cons()`. Limits on the number of customers or the distance are added with `cons()` too.

Related pages:

- [Capacitated Vehicle Routing Problem (CVRP)](CVRP): the same problem with 15 locations, with the program using `cycles()` and the QUBO program with slots
- [Structural Constraints](STRUCTURAL): `distinct()`, `cycle()` and `cycles()`
- [Nonlinear Functions and Native Constraints](CONSTRAINTS): `cons()`
