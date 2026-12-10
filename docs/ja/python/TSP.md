---
last_modified: 2026-12-10
layout: default
nav_exclude: true
title: "TSP"
nav_order: 62
lang: ja
hreflang_alt: "en/python/TSP"
hreflang_lang: "en"
---

# 巡回セールスマン問題
巡回セールスマン問題（TSP）は、すべての頂点をちょうど1回ずつ訪問して出発点に戻る最短巡回路を求める問題です。
頂点は平面上に配置され、巡回路の長さはユークリッド距離で測られるものとします。

以下の図は、9頂点と最適巡回路の例を示しています:

<p align="center">
  <img src="../../images/tsp_solution.svg" alt="頂点とTSPの解の例" width="50%">
</p>


このページでは、TSP を 2 通りの方法で式にします。

- [構造制約 `cycle()` を使う定式化](#構造制約-cycle-を使う定式化): 頂点から頂点への移動（辺）ごとにバイナリ変数を用意し、選んだ辺が 1 つの巡回路になるという条件を QUBO++ の[構造制約](STRUCTURAL) `qbpp.cycle(x)` で加えます。式は巡回路の長さだけで、ペナルティの重みを決める必要はありません。QUBO++ の EasySolver や ABS3Solver で解くときは、この方法が簡単です。
- [TSPのQUBO定式化](#tspのqubo定式化): 頂点を訪れる順番を置換行列で表し、制約をペナルティ式で書きます。式は 2 次の多項式（QUBO）なので、量子アニーラなど QUBO を受け付けるほかのソルバーにも渡せます。

{% include video_embed.html slug="tsp" %}

動画では、構造制約 `cycle()` を使う定式化で 47 都道府県庁所在地の最短の巡回路を求め、出発と最後の都市を決めた経路と決めない経路、TSPLIB の 1002 都市の問題 pr1002 も解きます。動画のプログラムと章ごとの説明は[動画：巡回セールスマン問題](VIDEO_TSP)のページにあります。

## 構造制約 `cycle()` を使う定式化
頂点 $i$ から頂点 $j$ へ進むとき 1 になるバイナリ変数 $x_{i,j}$（$i \neq j$）を使います。
頂点 $i$ と $j$ の距離を $d_{i,j}$ とすると、巡回路の長さは

$$
\sum_{i\neq j} d_{i,j}\,x_{i,j}
$$

です。値が 1 の変数の辺 $i\to j$ が、すべての頂点をちょうど 1 回ずつ通る 1 つの巡回路になるという条件は、`qbpp.cycle(x)` で表します。
この条件は重みのない制約で、ソルバーは巡回路を保ったまま探索します。

{% raw %}
```python
import math
import pyqbpp as qbpp

nodes = [(10, 12),  (33, 125),  (12, 226),
         (121, 11), (108, 142), (111, 243),
         (220, 4),  (210, 113), (211, 233)]

def dist(i, j):
    dx = nodes[i][0] - nodes[j][0]
    dy = nodes[i][1] - nodes[j][1]
    return round(math.sqrt(dx * dx + dy * dy))

n = len(nodes)
x = qbpp.var("x", shape=(n, n))

f = 0
for i in range(n):
    for j in range(n):
        if i != j:
            f += dist(i, j) * x[i][j]
f += qbpp.cycle(x)
f.simplify_as_binary()

solver = qbpp.EasySolver(f)
sol = solver.search(time_limit=1.0)

print(f"length = {sol.energy}")
tour, v = [0], 0
while True:
    v = next(j for j in range(n) if j != v and sol(x[v][j]) == 1)
    tour.append(v)
    if v == 0:
        break
print("tour:", " -> ".join(map(str, tour)))
```
{% endraw %}

変数の配列 `x` の `x[i][j]` が辺 $i\to j$ を表します。
二重ループで $d_{i,j}\,x_{i,j}$ を足して巡回路の長さを作り、`qbpp.cycle(x)` を加えます。
自分自身への辺 `x[i][i]` は解では常に 0 なので、式に入れる必要はありません。
得られた解では、エネルギーが巡回路の長さです。
巡回路は、頂点 0 から値が 1 の辺をたどって求めます。

このプログラムは以下の出力を生成します:
```
length = 959
tour: 0 -> 3 -> 6 -> 7 -> 8 -> 5 -> 2 -> 4 -> 1 -> 0
```
距離は対称なので、逆向きの巡回路が出力されることもあります。

構造制約は EasySolver と ABS3Solver で使えます。ExhaustiveSolver は構造制約に対応していません。
式を QUBO として量子アニーラなどに渡したいときは、次の節以降の定式化を使います。

## TSPのQUBO定式化
この節以降では、同じ問題を QUBO として式にします。変数 $x$ の意味が前の節とは違うことに注意してください。

巡回路は頂点の順列として表現できます。
そこで、TSPの解を符号化するために[置換行列](PERMUTATION)を使用します。

$X=(x_{i,j})$（$0\leq i,j\leq n-1$）を $n\times n$ のバイナリ値の行列とします。
行列 $X$ は**置換行列**であり、各行と各列にちょうど1つの1が含まれます。以下に例を示します。

<p align="center">
  <img src="../../images/matrix.svg" alt="4x4の置換行列" width="50%">
</p>

$x_{k,i}$ を「巡回路の $k$ 番目の位置が頂点 $i$ である」と解釈します。
したがって、$X$ のすべての行とすべての列はone-hotでなければなりません。すなわち以下の制約が成り立つ必要があります:

$$
\begin{aligned}
{\rm row}:& \sum_{j=0}^{n-1}x_{i,j}=1 & (0\leq i\leq n-1)\\
{\rm column}:& \sum_{i=0}^{n-1}x_{i,j}=1 & (0\leq j\leq n-1)
\end{aligned}
$$

$d_{i,j}$ を頂点 $i$ と $j$ の間の距離とします。
置換行列 $X$ に対する巡回路の長さは次のように書けます:

$$
\begin{aligned}
{\rm objective}: &\sum_{k=0}^{n-1}\sum_{i=0}^{n-1}\sum_{j=0}^{n-1} d_{i,j}x_{k,i}x_{(k+1)\bmod n,j}
\end{aligned}
$$

この式は、頂点 $i$ が位置 $k$ で訪問され、頂点 $j$ が次の位置（$(k+1)\bmod n$）で訪問されるときにちょうど $d_{i,j}$ を加算するので、巡回路の総距離に等しくなります。

## TSPのPyQBPPプログラム
上記の置換行列による定式化を用いて、TSPのPyQBPPプログラムを以下のように記述できます:
{% raw %}
```python
import math
import pyqbpp as qbpp

nodes = [(10, 12),  (33, 125),  (12, 226),
         (121, 11), (108, 142), (111, 243),
         (220, 4),  (210, 113), (211, 233)]

def dist(i, j):
    dx = nodes[i][0] - nodes[j][0]
    dy = nodes[i][1] - nodes[j][1]
    return round(math.sqrt(dx * dx + dy * dy))

n = len(nodes)
x = qbpp.var("x", shape=(n, n))

constraint = qbpp.sum(qbpp.vector_sum(x, axis=1) == 1) + \
             qbpp.sum(qbpp.vector_sum(x, axis=0) == 1)

objective = 0
for i in range(n):
    next_i = (i + 1) % n
    for j in range(n):
        for k in range(n):
            if k != j:
                objective += dist(j, k) * x[i][j] * x[next_i][k]

f = objective + constraint * 1000
f.simplify_as_binary()

solver = qbpp.EasySolver(f)
sol = solver.search(time_limit=1.0)

# 置換行列から巡回路（頂点番号の配列）を求める
tour = qbpp.onehot_to_int(sol(x))
print(f"Tour: {tour}")
```
{% endraw %}
このプログラムでは、頂点 `0` から `8` の座標がリスト `nodes` に格納されており、ヘルパー関数 `dist(i, j)` が2頂点間の丸めたユークリッド距離を計算します。
バイナリ変数の2次元配列 `x` を作成し、one-hot制約と巡回路長の目的関数を構成します。
これらの項は、制約にペナルティ重み（ここでは `1000`）を付けて加算することで、1つのQUBO式 `f` にまとめられます。実行可能性が優先されます。

次に、1.0秒の制限時間で `EasySolver` を使って `f` を解きます。
得られた割り当て `sol(x)` は置換行列を形成します。
この行列は `qbpp.onehot_to_int()` を使って整数の配列（順列）`tour` に変換され、出力されます。

このプログラムは以下の出力を生成します:
```
Tour: [7, 8, 5, 2, 4, 1, 0, 3, 6]
```

### 正確な距離（double）で最適化する

上の `dist` 関数は、デフォルトの係数型が整数のため、各ユークリッド距離を `round()` で最も近い整数に丸めています。丸めずに**正確な**ツアー長を最適化したい場合は、[実数（double）係数](VAREXPR#実数double係数) を使います。`pyqbpp.d` をインポートし、`round()` を外すだけです:

```python
import pyqbpp.d as qbpp        # import pyqbpp as qbpp の代わりに

def dist(i, j):
    dx = nodes[i][0] - nodes[j][0]
    dy = nodes[i][1] - nodes[j][1]
    return math.sqrt(dx * dx + dy * dy)   # round() なし
```

プログラムの残りは変更不要です。ソルバーは同じ最適巡回路を発見し、`sol.energy` は丸めた距離の和ではなく、**正確なツアー長**を `float`（例: `960.443`）で返します。

## スライス、`concat`、`einsum` を使った簡潔な目的関数

`objective` を構築する三重 for ループは数式
$\sum_{i,j,k} d_{j,k}\, x_{i,j}\, x_{(i+1) \bmod n, k}$ をそのまま書き下したものですが、
2 つの補助配列を用意すれば
[`qbpp.einsum`](EINSUM) の 1 行で書き換えられます。

1. 距離行列 `d`（形状 $n \times n$、`d[j, k] = dist(j, k)`）
2. `x` を軸 0 で巡回シフトした変数行列 `x_next`
   （`x_next[i, k] = x[(i+1) % n, k]`、[スライスと `concat`](SLICE_CONCAT) で構築）

これらを使うと、目的関数は次の 1 行
`qbpp.einsum("jk,ij,ik->", d, x, x_next)` に置き換わり、三重ループ全体が
不要になります。

```python
# 距離行列を 2 次元の整数配列として作成
d = qbpp.array([dist(j, k) for j in range(n) for k in range(n)],
               shape=(n, n))

# x を軸 0 で巡回シフト:
#   x_next[i, k] = x[(i+1) % n, k]
x_next = qbpp.concat([x[1:], x[:1]], axis=0)

# Σ_{i,j,k} d[j,k] * x[i,j] * x_next[i,k]
objective = qbpp.einsum("jk,ij,ik->", d, x, x_next)
```

`qbpp.array(..., shape=(n, n))` は平坦化したリストから $n \times n$ の距離行列を
作成します。`x[1:]` と `x[:1]` で `x` の行をスライスし、`qbpp.concat([...],
axis=0)` で連結することで、`x` を 1 行だけ巡回シフトした `x_next` が得られます。
subscript `"jk,ij,ik->"` によって `d` と `x` の間で `j` を、
`d` と `x_next` の間で `k` を、`x` と `x_next` の間で `i` を共有させ、
`i, j, k` すべてを総和してスカラー目的関数を得ます。

ループ版にあった `if k != j` の対角項スキップは不要です。
`dist(j, j)` は常に 0 なので、対角項は自動的に消えます。

得られる QUBO 式の項集合はループ版と完全に同じですが、構築コードは大幅に
短くなります。さらに $n$ が大きい場合は、einsum 版は縮約全体が C++
バックエンド内でマルチスレッド実行されるため、ループ版のように 1 反復ごとに
Python から QUBO++ を呼び出すオーバーヘッドがなく、大幅に高速になります。

## 最初の頂点の固定
一般性を失うことなく、頂点0を巡回路の出発点と仮定できます。
TSPの巡回路は巡回シフトに対して不変であるため、出発位置を固定しても最適巡回路長は変わりません。

出発頂点を固定することで、QUBO式中のバイナリ変数の数を削減できます。
具体的には、置換行列において頂点0を位置0に割り当てることを強制します。
そのために、以下のバイナリ変数を固定します:

$$
\begin{aligned}
x_{0,0} &= 1\\
x_{i,0} &= 0& (i\geq 1)\\
x_{0,j} &= 0& (j\geq 1)
\end{aligned}
$$

これらの割り当てにより、頂点0は位置0にのみ現れ、他の頂点は位置0に割り当てられません。
結果として、実効的な問題サイズが削減され、局所探索ベースのソルバーにとってQUBOが解きやすくなります。

## 最初の頂点を固定するPyQBPPプログラム
PyQBPPでは、固定された変数の割り当てを、変数から値へのPython辞書を `qbpp.replace()` 関数に渡すことで適用できます:
{% raw %}
```python
ml = {x[0][0]: 1}
ml.update({x[i][0]: 0 for i in range(1, n)})
ml.update({x[0][i]: 0 for i in range(1, n)})

g = qbpp.replace(f, ml)
g.simplify_as_binary()

solver = qbpp.EasySolver(g)
sol = solver.search(time_limit=1.0)

full_sol = qbpp.Sol(f).set(sol, ml)

# 置換行列から巡回路（頂点番号の配列）を求める
tour = qbpp.onehot_to_int(full_sol(x))
print(f"Tour: {tour}")
```
{% endraw %}
まず、変数の固定割り当てを格納するPython辞書 `ml` を作成します。
各キーはバイナリ変数、各値はその固定値（`0` または `1`）です。

次に、`qbpp.replace(f, ml)` を呼び出します。これは `ml` で指定された固定値を元のQUBO式 `f` に代入して得られる新しい式を返します。
結果の式は `g` に格納され、簡約化されます。

次に、`g` に対するソルバーを作成して解 `sol` を得ます。
`sol` は縮小された問題に対応するため、`f` に対する `qbpp.Sol` オブジェクトを作成し、ソルバーの出力 `sol` と固定割り当て `ml` の両方を `set(sol, ml)` で設定します。
結果の `full_sol` は `x` のすべての変数に対する完全な割り当てを格納します。

最後に、`full_sol(x)` で表される置換行列が `qbpp.onehot_to_int()` を使って順列に変換され、出力されます。

このプログラムは頂点0から始まる以下の巡回路を生成します:
```
Tour: [0, 3, 6, 7, 8, 5, 2, 4, 1]
```

## 制約を `qbpp.cons()` で宣言する
行と列のワンホット制約を [`qbpp.cons()`](CONSTRAINTS) で制約として宣言することもできます。
「TSPのPyQBPPプログラム」の節のプログラムの `constraint` を次のように変えます：
```python
constraint = qbpp.cons(qbpp.vector_sum(x, axis=1) == 1) + \
             qbpp.cons(qbpp.vector_sum(x, axis=0) == 1)
```
重み1000はそのままです。`qbpp.cons()` で宣言した制約はペナルティ式に展開されずにソルバーに渡され、ソルバーは制約を満たすように探索します。
出力は次のとおりで、始点と向きを除いて、その節のプログラムと同じ巡回路が得られます：
```
Tour: [1, 0, 3, 6, 7, 8, 5, 2, 4]
```

## matplotlibによる可視化
以下のコードはTSPの解を可視化します。各頂点はラベル付きの点として描画され、巡回路の各辺は赤い有向矢印として表示されます:
{% raw %}
```python
import matplotlib.pyplot as plt

plt.figure(figsize=(6, 6))
for i, (nx_, ny) in enumerate(nodes):
    plt.plot(nx_, ny, "ko", markersize=8)
    plt.annotate(str(i), (nx_, ny), textcoords="offset points", xytext=(5, 5))

for i in range(n):
    fr = tour[i]
    to = tour[(i + 1) % n]
    plt.annotate("", xy=(nodes[to][0], nodes[to][1]),
                 xytext=(nodes[fr][0], nodes[fr][1]),
                 arrowprops=dict(arrowstyle="->", color="#e74c3c", lw=2))
plt.title("TSP Tour")
plt.savefig("tsp.png", dpi=150, bbox_inches="tight")
plt.show()
```
{% endraw %}
巡回路は、訪問順に頂点を結ぶ赤い有向矢印で表示されます。
