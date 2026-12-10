---
last_modified: 2026-12-03
layout: default
nav_exclude: true
title: "最小極大独立集合"
nav_order: 112
lang: ja
hreflang_alt: "en/python/MINMAX_INDEPENDENT_SET"
hreflang_lang: "en"
---

# 最小極大独立集合問題
無向グラフ $G=(V,E)$ の**独立集合**とは、どの2頂点も辺で結ばれていない頂点の部分集合 $S\subseteq V$ のことです。
**極大独立集合**とは、独立集合のまま頂点をこれ以上加えられない独立集合のことです。
**最小極大独立集合問題**は、要素数が最小の極大独立集合を求める問題です。

[最大独立集合問題](GRAPH)が頂点をできるだけ多く選ぶのに対して、この問題は「もう1つも選べない」状態を、できるだけ少ない頂点で作ります。
辺を選ぶ[最小極大マッチング問題](MINMAX_MATCHING)の、頂点を選ぶ版にあたります。

独立集合 $S$ が極大であるのは、$S$ に入っていないどの頂点も、$S$ の頂点のどれかと隣り合っているときです。
隣り合う頂点が $S$ に1つもない頂点が残っていれば、その頂点を $S$ に加えられるからです。
$N(i)$ を頂点 $i$ と隣り合う頂点の集合とし、$N[i]=\lbrace i\rbrace\cup N(i)$ とすると、この条件は「すべての頂点 $i$ について $N[i]\cap S$ が空でない」と書けます。
これは[支配集合](DOMINATING)の条件と同じです。
つまり、極大独立集合は独立な支配集合であり、この問題は、独立という条件を加えた最小支配集合問題でもあります。

{% include video_embed.html slug="vertex-selection" %}

動画では、アメリカ本土 48 州の地図で、最大独立集合・最小頂点被覆・最大クリーク・最小支配集合・最小極大独立集合の 5 つの問題を、州ごとの同じ変数で解きます。動画のプログラムと章ごとの説明は[動画：地図から州を選ぶ 5 つの問題](VIDEO_VERTEX_SELECTION)のページにあります。

## 最小極大独立集合問題の定式化
$n$ 頂点のグラフ $G=(V,E)$（頂点に $0,1,\ldots,n-1$ のラベルが付いている）に対して、$n$ 個のバイナリ変数 $x_0, x_1, \ldots, x_{n-1}$ を導入します。ここで $x_i=1$ は頂点 $i$ が $S$ に含まれる場合です。

$S$ が極大独立集合であるための条件は、頂点ごとに次の2つに分けられます：
- 頂点 $i$ を選んだときは、頂点 $i$ と隣り合う頂点を1つも選ばない（独立）。
- 頂点 $i$ を選ばないときは、頂点 $i$ と隣り合う頂点を少なくとも1つ選ぶ（極大）。

頂点 $i$ と隣り合う頂点の数（次数）を $d_i$ とすると、この2つは頂点ごとの1本の不等式にまとめられます：

$$
\begin{aligned}
1 \leq d_i x_i+\sum_{j\in N(i)}x_j &\leq d_i && (0\leq i\leq n-1)
\end{aligned}
$$

- $x_i=1$ のとき：$d_i x_i=d_i$ なので、上限から $\sum_{j\in N(i)}x_j=0$ でなければなりません。頂点 $i$ と隣り合う頂点は1つも選ばれていません（独立）。
- $x_i=0$ のとき：下限から $\sum_{j\in N(i)}x_j\geq 1$ でなければなりません。頂点 $i$ と隣り合う頂点が少なくとも1つ選ばれています（極大）。和は $d_i$ を超えないので、上限はいつも満たされます。

なお、隣り合う頂点がない頂点（$d_i=0$）は必ず $S$ に入るので、そのような頂点があるグラフでは、その頂点の制約を $x_i\geq 1$ にします。

PyQBPP では、この不等式を [`qbpp.cons()`](CONSTRAINTS) で囲んで制約として宣言します。
制約を破ると、違反量の2乗に重みを掛けた値がエネルギーに加わります。

目的関数は、選択された頂点の数を最小化することです：

$$
\begin{aligned}
\text{objective} = \sum_{i=0}^{n-1} x_i
\end{aligned}
$$

制約の重みを $n+1$ として、式 $f$ は次のようになります：

$$
\begin{aligned}
f &= \text{objective} + (n+1)\times \sum_{i=0}^{n-1} \text{cons}\Bigl(1 \leq d_i x_i+\sum_{j\in N(i)}x_j \leq d_i\Bigr)
\end{aligned}
$$

制約を1本でも破った解のエネルギーは $n+1$ 以上になり、どの極大独立集合のエネルギー（$n$ 以下）よりも大きくなります。
重みを2のような小さな定数にしない理由は、[最小支配集合との違い](#最小支配集合との違い)の節で説明します。

## PyQBPPプログラム
以下のPyQBPPプログラムは、$N=16$ 頂点のグラフに対する解を求めます：
```python
import pyqbpp as qbpp

N = 16
edges = [
    (0, 1),  (0, 2),  (1, 3),  (1, 4),  (2, 5),  (2, 6),
    (3, 7),  (3, 13), (4, 6),  (4, 7),  (5, 8),  (6, 8),
    (6, 14), (7, 14), (8, 9),  (9, 10), (9, 12), (10, 11),
    (10, 12),(11, 13),(12, 14),(13, 15),(14, 15)]

adj = [[] for _ in range(N)]
for u, v in edges:
    adj[u].append(v)
    adj[v].append(u)

x = qbpp.var("x", shape=N)

objective = qbpp.sum(x)

constraint = 0
for i in range(N):
    d = len(adj[i])
    t = d * x[i]
    for j in adj[i]:
        t += x[j]
    constraint += qbpp.cons(t, between=(1, d))

f = objective + (N + 1) * constraint
f.simplify_as_binary()

solver = qbpp.ExhaustiveSolver(f)
sol = solver.search()

print(f"objective = {sol(objective)}")
print(f"violated constraints = {f.cons(sol)}")
print("Selected nodes:", end="")
for i in range(N):
    if sol(x[i]) == 1:
        print(f" {i}", end="")
print()
```
このプログラムは、まず辺リスト `edges` から隣接リスト `adj` を構築します。各 `adj[i]` には頂点 `i` と隣り合う頂点が格納されます。
`constraint` は頂点ごとの制約 `qbpp.cons(t, between=(1, d))` の和です。ここで `d` は頂点 `i` の次数 $d_i$、`t` は $d_i x_i+\sum_{j\in N(i)}x_j$ です。
Exhaustive Solver を `f` に適用して最適解 `sol` を求めます。
`sol` に対する `objective` の値と、破った制約の本数 `f.cons(sol)` が出力され、続いて選択された頂点のリストが出力されます。

このプログラムの出力は以下のとおりです：
```
objective = 5
violated constraints = 0
Selected nodes: 0 4 5 12 13
```
5個の頂点からなる極大独立集合が得られました。
同じグラフの[最大独立集合](GRAPH)は7個なので、このグラフの極大独立集合の大きさは5から7までです。
また、このグラフの[最小支配集合](DOMINATING)も5個で、独立という条件を加えても頂点の数は増えません。

## 最小支配集合との違い
一般には、最小極大独立集合は最小支配集合より大きくなることがあります。
頂点0と頂点1が隣り合い、頂点0に頂点2・3・4が、頂点1に頂点5・6・7がつながる8頂点のグラフを考えます。
プログラムの `N` と `edges` を次のように変えます：
```python
N = 8
edges = [(0, 1), (0, 2), (0, 3), (0, 4), (1, 5), (1, 6), (1, 7)]
```
出力は次のとおりです：
```
objective = 4
violated constraints = 0
Selected nodes: 1 2 3 4
```

このグラフの最小支配集合は頂点0と頂点1の2個です（左の図）。
しかし、頂点0と頂点1は隣り合っているので、独立集合ではありません。
独立集合では頂点0と頂点1の一方しか選べず、選ばなかったほうだけと隣り合う3頂点はすべて選ぶことになるので、最小極大独立集合は4個です（右の図）。

<p align="center">
  <img src="../../images/doublestar_dominating.svg" alt="8頂点のグラフの最小支配集合" width="38%">
  <img src="../../images/doublestar_minmaxindependent.svg" alt="8頂点のグラフの最小極大独立集合" width="38%">
</p>

この例は、制約の重みをグラフによらず決めておく必要があることも示しています。
頂点0と頂点1を選んだ解では、頂点0の式の値は $d_0+1=5$ で上限4を1だけ超え、頂点1の式も同じです。
破る制約はこの2本で、違反量はどちらも1なので、重みを $w$ とするとエネルギーは $2+2w$ です。
最適解のエネルギーは4なので、このグラフでは重み2で足ります。
しかし、頂点0と頂点1にそれぞれ $k$ 個の頂点をつなぐと、最小極大独立集合は $k+1$ 個になり、頂点0と頂点1を選んだ解のエネルギーは $2+2w$ のままです。
制約を破った解が最適解に混ざらないためには $2+2w>k+1$、つまり $w>(k-1)/2$ が必要で、必要な重みはグラフによって変わります。
そこで、グラフによらず安全な重み $n+1$ を使います。

## 制約を分けて書く
独立の条件と極大の条件は、別々の制約として書くこともできます。
独立の条件は、[最大独立集合問題](GRAPH)と同じ辺ごとの不等式 $x_i+x_j\leq 1$（$(i,j)\in E$）です。
極大の条件は、[最小支配集合問題](DOMINATING)と同じ頂点ごとの不等式 $\sum_{j\in N[i]}x_j\geq 1$ です。
プログラムの `constraint` の構築から `f` の定義までを、次のように変えても同じ答えが得られます：
```python
independent = 0
for u, v in edges:
    independent += qbpp.cons(x[u] + x[v] <= 1)

maximal = 0
for i in range(N):
    t = x[i]
    for j in adj[i]:
        t += x[j]
    maximal += qbpp.cons(t >= 1)

f = objective + (N + 1) * (independent + maximal)
```
16頂点のグラフに対する出力は次のとおりです：
```
objective = 5
violated constraints = 0
Selected nodes: 0 4 5 12 13
```
制約の本数は、1本にまとめた形の頂点の数（16本）から、辺の数と頂点の数の和（39本）に増えます。

## 最小極大マッチング問題との関係
1本にまとめた制約は、[最小極大マッチング問題](MINMAX_MATCHING)の条件 $1\leq \lvert N(u)\rvert+\lvert N(v)\rvert\leq 2$ と同じ考え方です。
最小極大マッチング問題の条件は、辺 $(u,v)$ の変数に係数2を掛け、端点を共有するほかの辺の変数を足した式になっています。
ある辺と端点を共有する辺は、2つの端点のどちらかに集まっていて、同じ端点からは1本しか選べないので、選ばれるのは多くても2本です。
このため、マッチングでは係数と上限が2で済みます。
一般のグラフでは、選ばれていない頂点と隣り合う頂点が3つ以上選ばれることがあるので、係数と上限を $d_i$ にします。

## matplotlib による可視化
以下のコードは、最小極大独立集合の解を可視化します。上記のプログラムの末尾に追加してください：
```python
import matplotlib.pyplot as plt
import networkx as nx

G = nx.Graph()
G.add_nodes_from(range(N))
G.add_edges_from(edges)
pos = nx.spring_layout(G, seed=42)

colors = ["#e74c3c" if sol(x[i]) == 1 else "#d5dbdb" for i in range(N)]
nx.draw(G, pos, with_labels=True, node_color=colors, node_size=400,
        font_size=9, edge_color="#888888", width=1.2)
plt.title("Minimum Maximal Independent Set")
plt.savefig("minmax_independent_set.png", dpi=150, bbox_inches="tight")
plt.show()
```
選択された頂点は赤色で表示されます。赤い頂点どうしは隣り合わず、灰色の頂点はどれも赤い頂点と隣り合っていることを確認できます。

描画される画像は以下と同等です（以下の画像はC++版の `qbpp::graph::GraphDrawer` で生成されたものです）：

<p align="center">
  <img src="../../images/minmaxindependentset.svg" alt="最小極大独立集合問題の解" width="80%">
</p>
