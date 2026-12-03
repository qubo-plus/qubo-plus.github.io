---
last_modified: 2026-12-03
layout: default
nav_exclude: true
title: "Minimum Maximal Independent Set"
nav_order: 102
lang: en
hreflang_alt: "ja/MINMAX_INDEPENDENT_SET"
hreflang_lang: "ja"
---

# Minimum Maximal Independent Set Problem
An **independent set** of an undirected graph $G=(V,E)$ is a subset $S\subseteq V$ of nodes in which no two nodes are connected by an edge.
A **maximal independent set** is an independent set to which no more nodes can be added while keeping it independent.
The **minimum maximal independent set problem** aims to find a maximal independent set with the minimum cardinality.

While the [maximum independent set problem](GRAPH) selects as many nodes as possible, this problem reaches the state where "no more nodes can be selected" with as few nodes as possible.
It is the node-selection counterpart of the [minimum maximal matching problem](MINMAX_MATCHING), which selects edges.

An independent set $S$ is maximal when every node not in $S$ is adjacent to some node in $S$.
If a node with no neighbor in $S$ remained, that node could be added to $S$.
Let $N(i)$ be the set of nodes adjacent to node $i$, and let $N[i]=\lbrace i\rbrace\cup N(i)$. Then this condition can be written as "$N[i]\cap S$ is not empty for every node $i$".
This is the same as the condition for a [dominating set](DOMINATING).
In other words, a maximal independent set is an independent dominating set, and this problem is also the minimum dominating set problem with independence added as a condition.

{% include video_embed.html slug="vertex-selection" %}

The video solves five problems on the map of the 48 contiguous US states, the maximum independent set, minimum vertex cover, maximum clique, minimum dominating set and minimum maximal independent set, with the same variables, one per state. The program in the video, chapter by chapter, is on the page [Video: Picking States on a Map](python/VIDEO_VERTEX_SELECTION).

## Formulation of the minimum maximal independent set problem
On an $n$-node graph $G=(V,E)$ with nodes labeled $0,1,\ldots,n-1$, we introduce $n$ binary variables $x_0, x_1, \ldots, x_{n-1}$ where $x_i=1$ if and only if node $i$ is included in $S$.

The conditions for $S$ to be a maximal independent set can be divided into two conditions for each node:
- If node $i$ is selected, no node adjacent to node $i$ is selected (independence).
- If node $i$ is not selected, at least one node adjacent to node $i$ is selected (maximality).

Let $d_i$ be the number of nodes adjacent to node $i$ (its degree). Then these two conditions can be combined into a single inequality for each node:

$$
\begin{aligned}
1 \leq d_i x_i+\sum_{j\in N(i)}x_j &\leq d_i && (0\leq i\leq n-1)
\end{aligned}
$$

- If $x_i=1$: since $d_i x_i=d_i$, the upper bound requires $\sum_{j\in N(i)}x_j=0$. No node adjacent to node $i$ is selected (independence).
- If $x_i=0$: the lower bound requires $\sum_{j\in N(i)}x_j\geq 1$. At least one node adjacent to node $i$ is selected (maximality). The sum never exceeds $d_i$, so the upper bound always holds.

Note that a node with no adjacent nodes ($d_i=0$) always belongs to $S$, so for a graph with such nodes, the constraint for that node should be $x_i\geq 1$.

In QUBO++, this inequality is enclosed in [`qbpp::cons()`](CONSTRAINTS) to declare it as a constraint.
When a constraint is violated, the square of the violation multiplied by the weight is added to the energy.

The objective is to minimize the number of selected nodes:

$$
\begin{aligned}
\text{objective} = \sum_{i=0}^{n-1} x_i
\end{aligned}
$$

With the weight $n+1$ for the constraints, the expression $f$ is:

$$
\begin{aligned}
f &= \text{objective} + (n+1)\times \sum_{i=0}^{n-1} \text{cons}\Bigl(1 \leq d_i x_i+\sum_{j\in N(i)}x_j \leq d_i\Bigr)
\end{aligned}
$$

A solution that violates even one constraint has an energy of at least $n+1$, which is larger than the energy of any maximal independent set (at most $n$).
The reason why the weight is not a small constant such as 2 is explained in the section [Difference from the minimum dominating set](#difference-from-the-minimum-dominating-set).

## QUBO++ program
The following QUBO++ program finds a solution for a graph with $N=16$ nodes:
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/exhaustive_solver.hpp>
#include <qbpp/graph.hpp>

int main() {
  const size_t N = 16;
  std::vector<std::pair<size_t, size_t>> edges = {
      {0, 1},   {0, 2},   {1, 3},   {1, 4},   {2, 5},  {2, 6},
      {3, 7},   {3, 13},  {4, 6},   {4, 7},   {5, 8},  {6, 8},
      {6, 14},  {7, 14},  {8, 9},   {9, 10},  {9, 12}, {10, 11},
      {10, 12}, {11, 13}, {12, 14}, {13, 15}, {14, 15}};

  std::vector<std::vector<size_t>> adj(N);
  for (const auto& e : edges) {
    adj[e.first].push_back(e.second);
    adj[e.second].push_back(e.first);
  }

  auto x = qbpp::var("x", N);

  auto objective = qbpp::sum(x);

  auto constraint = qbpp::toExpr(0);
  for (size_t i = 0; i < N; ++i) {
    const int d = static_cast<int>(adj[i].size());
    auto t = qbpp::toExpr(d * x[i]);
    for (size_t j : adj[i]) {
      t += x[j];
    }
    constraint += qbpp::cons(1 <= t <= d);
  }

  auto f = objective + (N + 1) * constraint;
  f.simplify_as_binary();

  auto solver = qbpp::ExhaustiveSolver(f);
  auto sol = solver.search();

  std::cout << "objective = " << objective(sol) << std::endl;
  std::cout << "violated constraints = " << f.cons(sol) << std::endl;

  qbpp::graph::GraphDrawer graph;
  for (size_t i = 0; i < N; ++i) {
    graph.add_node(qbpp::graph::Node(i).color(sol(x[i])));
  }
  for (const auto& e : edges) {
    graph.add_edge(qbpp::graph::Edge(e.first, e.second));
  }
  graph.write("minmaxindependentset.svg");
}
```
{% endraw %}
This program first builds the adjacency list `adj` from the edge list `edges`, where each `adj[i]` stores the nodes adjacent to node `i`.
`constraint` is the sum of the constraints `qbpp::cons(1 <= t <= d)` for the nodes, where `d` is the degree $d_i$ of node `i` and `t` is $d_i x_i+\sum_{j\in N(i)}x_j$.
The Exhaustive Solver is applied to `f` to obtain an optimal solution `sol`.
The value of `objective` and the number of violated constraints `f.cons(sol)` for `sol` are printed, and the resulting graph is saved as `minmaxindependentset.svg`, in which the selected nodes are highlighted.

This program produces the following output:
```
objective = 5
violated constraints = 0
```
The image file contains the following image:

<p align="center">
  <img src="../images/minmaxindependentset.svg" alt="A solution of the minimum maximal independent set problem" width="80%">
</p>

A maximal independent set with 5 nodes is obtained.
No two colored nodes are adjacent, and every other node is adjacent to a colored node.
The [maximum independent set](GRAPH) of the same graph has 7 nodes, so the maximal independent sets of this graph have 5 to 7 nodes.
The [minimum dominating set](DOMINATING) of this graph also has 5 nodes, so adding independence as a condition does not increase the number of nodes.

## Difference from the minimum dominating set
In general, a minimum maximal independent set can be larger than a minimum dominating set.
Consider a graph with 8 nodes in which nodes 0 and 1 are adjacent, nodes 2, 3, and 4 are connected to node 0, and nodes 5, 6, and 7 are connected to node 1.
Change `N` and `edges` of the program as follows:
{% raw %}
```cpp
  const size_t N = 8;
  std::vector<std::pair<size_t, size_t>> edges = {
      {0, 1}, {0, 2}, {0, 3}, {0, 4}, {1, 5}, {1, 6}, {1, 7}};
```
{% endraw %}
The output is as follows:
```
objective = 4
violated constraints = 0
```

The minimum dominating set of this graph consists of the 2 nodes 0 and 1 (left figure).
However, nodes 0 and 1 are adjacent, so it is not an independent set.
An independent set can contain only one of nodes 0 and 1, and the 3 nodes adjacent only to the other one must all be selected, so the minimum maximal independent set has 4 nodes (right figure).

<p align="center">
  <img src="../images/doublestar_dominating.svg" alt="Minimum dominating set of the 8-node graph" width="38%">
  <img src="../images/doublestar_minmaxindependent.svg" alt="Minimum maximal independent set of the 8-node graph" width="38%">
</p>

This example also shows that the weight of the constraints must be chosen independently of the graph.
In the solution that selects nodes 0 and 1, the expression for node 0 has the value $d_0+1=5$, which exceeds the upper bound 4 by 1, and the same holds for node 1.
These 2 constraints are violated, each by 1, so with the weight $w$ the energy is $2+2w$.
The energy of the optimal solution is 4, so the weight 2 is sufficient for this graph.
However, if $k$ nodes are connected to each of nodes 0 and 1, the minimum maximal independent set has $k+1$ nodes, while the energy of the solution that selects nodes 0 and 1 remains $2+2w$.
To keep solutions that violate the constraints out of the optimal solutions, $2+2w>k+1$, that is, $w>(k-1)/2$ is required, so the necessary weight depends on the graph.
For this reason, we use the weight $n+1$, which is safe for any graph.

## Writing the constraints separately
The independence condition and the maximality condition can also be written as separate constraints.
The independence condition is the inequality $x_i+x_j\leq 1$ for each edge $(i,j)\in E$, as in the [maximum independent set problem](GRAPH).
The maximality condition is the inequality $\sum_{j\in N[i]}x_j\geq 1$ for each node, as in the [minimum dominating set problem](DOMINATING).
Changing the part of the program from the construction of `constraint` to the definition of `f` as follows gives the same answer:
```cpp
  auto independent = qbpp::toExpr(0);
  for (const auto& e : edges) {
    independent += qbpp::cons(x[e.first] + x[e.second] <= 1);
  }

  auto maximal = qbpp::toExpr(0);
  for (size_t i = 0; i < N; ++i) {
    auto t = qbpp::toExpr(x[i]);
    for (size_t j : adj[i]) {
      t += x[j];
    }
    maximal += qbpp::cons(t >= 1);
  }

  auto f = objective + (N + 1) * (independent + maximal);
```
The output for the 16-node graph is as follows:
```
objective = 5
violated constraints = 0
```
The number of constraints increases from the number of nodes (16) in the combined form to the number of edges plus the number of nodes (39).

## Relation to the minimum maximal matching problem
The combined constraint follows the same idea as the condition $1\leq \lvert N(u)\rvert+\lvert N(v)\rvert\leq 2$ of the [minimum maximal matching problem](MINMAX_MATCHING).
The condition of the minimum maximal matching problem is the variable of edge $(u,v)$ multiplied by the coefficient 2, plus the variables of the other edges that share an endpoint with it.
The edges that share an endpoint with an edge are gathered at one of its two endpoints, and only one edge can be selected at each endpoint, so at most 2 of them are selected.
This is why the coefficient and the upper bound can be 2 for matchings.
In a general graph, 3 or more nodes adjacent to an unselected node may be selected, so the coefficient and the upper bound are set to $d_i$.
