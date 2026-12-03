---
last_modified: 2026-12-03
layout: default
nav_exclude: true
title: "Video: Picking States on a Map"
description: "The chapters of the video \"QUBO++ Case Study: Picking States on a Map (Python)\", with the programs and outputs shown in it."
lang: en
hreflang_alt: "ja/python/VIDEO_VERTEX_SELECTION"
hreflang_lang: "ja"
video: vertex-selection
---

# Video: Picking States on a Map (Python)

This is a guide to the video "QUBO++ Case Study: Picking States on a Map (Python)".
For each chapter, it summarizes the main points, the programs and outputs shown in the video, and links to the pages with detailed explanations.
Click "▶ Play the video from …" to play the video from that scene.

{% include video_embed.html slug="vertex-selection" %}

In this video:

- The map of the 48 contiguous US states as a graph with a vertex per state and an edge between two states that share a border (48 vertices, 105 edges)
- Five problems written with only the 48 variables $x$, one per state
  - maximum independent set (18 states), minimum vertex cover (30), maximum clique (3), minimum dominating set (11), minimum maximal independent set (11)
- The five programs differ only in the sign of the objective and a few lines of constraints

The state names and the edges are in [usa48.json](../../images/usa48.json). Put this file in the directory where you run the programs.
Back to the list of [videos (case studies)](../VIDEO_CASE_STUDIES)

## Introduction

{% include video_seek.html t="0:00" %}

- The first problem picks as many non-adjacent states as possible (18 states), the second covers every border with as few states as possible (30), and the third picks as many mutually adjacent states as possible (3).
- In the fourth, every state is picked or has a picked neighbor, with as few states as possible (11); the fifth picks non-adjacent states until none is left and asks for the fewest states (11).

## From Map to Graph

{% include video_seek.html t="0:53" %}

- With the states as vertices and an edge between two states that share a border, the graph is written $G=(V,E)$. The 48 states give 48 vertices and 105 edges.
- States that touch at only one point (such as Arizona and Colorado at the Four Corners) are not joined by an edge.
- One variable $x_v$ per state $v$: $x_v=1$ picks state $v$, and $x_v=0$ does not. The number of picked states is $\sum_v x_v$.

## Many Non-Adjacent States

{% include video_seek.html t="1:44" %}

- A set of vertices with no edge between any two is an **independent set**, and an independent set with the most vertices is a **maximum independent set**.
- No two adjacent is the constraint $x_u+x_v\le 1$ for each edge $(u,v)$. The goal is the largest $\sum x$, so we flip the sign and minimize:

$$
f=-\sum_v x_v + 2\times\sum_{(u,v)\in E}\text{cons}(x_u+x_v\le 1)
$$

- With weight 2, dropping one of two adjacent picked states lowers $\sum x$ by 1 but the penalty by 2 or more, so a solution that breaks a constraint is never the minimum.

The [maximum independent set](GRAPH) page explains it in detail.

## The Program

{% include video_seek.html t="2:59" %}

```python
import json
import pyqbpp as qbpp

data = json.load(open("usa48.json"))
names, edges = data["names"], data["edges"]
n = len(names)

x = qbpp.var("x", shape=n)
count = qbpp.sum(x)

constraint = 0
for u, v in edges:
    constraint += qbpp.cons(x[u] + x[v] <= 1)

f = -count + 2 * constraint
f.simplify_as_binary()
sol = qbpp.EasySolver(f).search(time_limit=10)

print(f"count = {sol(count)}, violated = {f.cons(sol)}")
print(", ".join(names[v] for v in range(n) if sol(x[v]) == 1))
```

- `edges` lists the pairs of adjacent states by number (105 pairs), and `count` is the number of picked states.
- `qbpp.cons(x[u] + x[v] <= 1)` declares the constraint of each edge, added to `f` with weight 2.
- There are $2^{48}$ assignments, too many to check them all; EasySolver looks for a good solution in 10 seconds. `f.cons(sol)` is the number of broken constraints.

## Result: 18 States

{% include video_seek.html t="4:06" %}

```
count = 18, violated = 0
California, Delaware, Florida, Illinois, Louisiana, Maine, Michigan, Minnesota, Montana, Nebraska, New Mexico, Rhode Island, South Carolina, Tennessee, Utah, Vermont, Washington, West Virginia
```

- 18 states, with no constraint broken. No two of them share a border.
- We also confirmed by another method that 18 is the maximum. There are 30 ways to pick 18 states.

## Covering Every Border

{% include video_seek.html t="4:25" %}

- A set of vertices that has at least one end of every edge is a **vertex cover**. We look for a vertex cover with the fewest vertices.
- The constraint is $x_u+x_v\ge 1$ for each edge, and the goal is the smallest $\sum x$. From the first program, only two lines change, the direction of the inequality and the sign of `count`:

```python
import json
import pyqbpp as qbpp

data = json.load(open("usa48.json"))
names, edges = data["names"], data["edges"]
n = len(names)

x = qbpp.var("x", shape=n)
count = qbpp.sum(x)

constraint = 0
for u, v in edges:
    constraint += qbpp.cons(x[u] + x[v] >= 1)

f = count + 2 * constraint
f.simplify_as_binary()
sol = qbpp.EasySolver(f).search(time_limit=10)

print(f"count = {sol(count)}, violated = {f.cons(sol)}")
print(", ".join(names[v] for v in range(n) if sol(x[v]) == 1))
```

```
count = 30, violated = 0
Alabama, Arizona, Arkansas, Colorado, Delaware, Georgia, Idaho, Indiana, Iowa, Kansas, Kentucky, Massachusetts, Mississippi, Missouri, Nevada, New Hampshire, New Mexico, New York, North Carolina, North Dakota, Ohio, Oregon, Pennsylvania, Rhode Island, South Dakota, Texas, Virginia, West Virginia, Wisconsin, Wyoming
```

The [minimum vertex cover](VERTEX_COVER) page explains it in detail.

## 18 + 30 = 48

{% include video_seek.html t="5:23" %}

- The vertices left out of a vertex cover form an independent set (if two unpicked states were adjacent, their border would be covered from neither side). Conversely, the vertices left out of an independent set form a vertex cover.
- So the size 30 of a minimum vertex cover and the size 18 of a maximum independent set add up to the number of vertices, 48.

## States That Are All Adjacent

{% include video_seek.html t="6:04" %}

- A set of vertices where every two are joined by an edge is a **clique**. We look for a clique with the most vertices.
- Two non-adjacent states cannot both be picked, so $x_u+x_v\le 1$ is added for each pair without an edge (1,023 of the 1,128 pairs). The expression $f$ is the same as in the first problem:

```python
import json
import pyqbpp as qbpp

data = json.load(open("usa48.json"))
names, edges = data["names"], data["edges"]
n = len(names)

x = qbpp.var("x", shape=n)
count = qbpp.sum(x)

adjacent = set()
for u, v in edges:
    adjacent.add((u, v))
    adjacent.add((v, u))

constraint = 0
for u in range(n):
    for v in range(u + 1, n):
        if (u, v) not in adjacent:
            constraint += qbpp.cons(x[u] + x[v] <= 1)

f = -count + 2 * constraint
f.simplify_as_binary()
sol = qbpp.EasySolver(f).search(time_limit=10)

print(f"count = {sol(count)}, violated = {f.cons(sol)}")
print(", ".join(names[v] for v in range(n) if sol(x[v]) == 1))
```

```
count = 3, violated = 0
Colorado, Utah, Wyoming
```

- Colorado, Utah and Wyoming. On this map, no four states are all adjacent to each other. There are 56 ways to pick 3 states.

The [maximum clique](MAX_CLIQUE) page explains it in detail.

## Every State or a Neighbor

{% include video_seek.html t="7:07" %}

- A set of vertices where every vertex is in it or next to one in it is a **dominating set**. We look for a dominating set with the fewest vertices.
- There is one constraint per state: the sum of $x$ over state $v$ and its neighbors is at least 1 (`t` at least 1). The goal is the smallest $\sum x$, with weight 2:

```python
import json
import pyqbpp as qbpp

data = json.load(open("usa48.json"))
names, edges = data["names"], data["edges"]
n = len(names)

x = qbpp.var("x", shape=n)
count = qbpp.sum(x)

adj = [[] for _ in range(n)]
for u, v in edges:
    adj[u].append(v)
    adj[v].append(u)

constraint = 0
for v in range(n):
    t = x[v]
    for u in adj[v]:
        t += x[u]
    constraint += qbpp.cons(t >= 1)

f = count + 2 * constraint
f.simplify_as_binary()
sol = qbpp.EasySolver(f).search(time_limit=10)

print(f"count = {sol(count)}, violated = {f.cons(sol)}")
print(", ".join(names[v] for v in range(n) if sol(x[v]) == 1))
```

```
count = 11, violated = 0
Arizona, Arkansas, Colorado, Georgia, Idaho, Indiana, Maine, Massachusetts, Minnesota, Pennsylvania, Tennessee
```

- 11 states; coloring them and their neighbors covers all 48 states. We also confirmed by another method that 11 is the minimum.

The [minimum dominating set](DOMINATING) page explains it in detail.

## Picking Until No More

{% include video_seek.html t="8:23" %}

- Picking non-adjacent states one by one, at some point none is left. An independent set that cannot grow is a **maximal independent set**. When it stops, every state is picked or has a picked neighbor, so a maximal independent set is also a dominating set.
- Picking at random among the states still possible, 100,000 runs all stopped between 11 and 18 states, most often at 15. The 18 at the right end is the maximum independent set.

## Minimum Maximal Independent Set

{% include video_seek.html t="9:19" %}

- A maximal independent set with the fewest vertices is a **minimum maximal independent set**. Its two conditions are that picked states are not adjacent (the first problem) and that no more can be picked (the fourth problem).
- With $d_v$ the number of neighbors of state $v$, the two conditions combine into one constraint per state:

$$
1\le d_v x_v+\sum_{u\in N(v)}x_u\le d_v
$$

- If $v$ is picked, $d_v x_v$ alone reaches the upper bound $d_v$, so no neighbor is picked. If not, the lower bound 1 needs a picked neighbor.
- Four lines of the fourth program change. `qbpp.cons(t, between=(1, d))` sets the range from 1 to $d$, and the weight is $n+1=49$:

```python
import json
import pyqbpp as qbpp

data = json.load(open("usa48.json"))
names, edges = data["names"], data["edges"]
n = len(names)

x = qbpp.var("x", shape=n)
count = qbpp.sum(x)

adj = [[] for _ in range(n)]
for u, v in edges:
    adj[u].append(v)
    adj[v].append(u)

constraint = 0
for v in range(n):
    d = len(adj[v])
    t = d * x[v]
    for u in adj[v]:
        t += x[u]
    constraint += qbpp.cons(t, between=(1, d))

f = count + (n + 1) * constraint
f.simplify_as_binary()
sol = qbpp.EasySolver(f).search(time_limit=10)

print(f"count = {sol(count)}, violated = {f.cons(sol)}")
print(", ".join(names[v] for v in range(n) if sol(x[v]) == 1))
```

```
count = 11, violated = 0
Arkansas, California, Colorado, Georgia, Idaho, Indiana, Minnesota, New Hampshire, Pennsylvania, Rhode Island, Virginia
```

- 11 states, with no constraint broken: the same 11 as the left end of the 100,000 random runs, and we also confirmed by another method that it is the minimum.
- The fourth answer is also 11 states, but its solution has adjacent states (Arkansas and Tennessee), and the fifth has none. In general, the fifth answer is at least the fourth.
- The video also explains why the weight is $n+1$ (on some graphs, weight 2 lets a solution that breaks constraints be a minimum).

The [minimum maximal independent set](MINMAX_INDEPENDENT_SET) page explains it in detail.

## Summary

{% include video_seek.html t="11:12" %}

- The answers of the five problems of picking states on the 48-state map were 18, 30, 3, 11 and 11 states.
- All five problems used the same 48 variables $x$, one per state; changing the sign of the objective and the constraints solved a different problem.
