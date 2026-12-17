---
last_modified: 2026-12-09
layout: default
nav_exclude: true
title: "CVRP"
nav_order: 61
lang: ja
hreflang_alt: "en/python/CVRP"
hreflang_lang: "en"
---

# 容量制約付き配車計画問題（CVRP）
**容量制約付き配車計画問題（CVRP）**は、単一の**デポ**から出発して戻る $V$ 台の**車両**の経路集合を求め、すべての**顧客**にサービスを提供することを目的とする問題です。
**場所**を $i \in \lbrace 0,1,\ldots,N-1\rbrace$ でインデックス付けし、場所0をデポ、場所 $1,\ldots,N-1$ を顧客とします。
各顧客 $i\in \lbrace 1,\ldots,N-1\rbrace$ には配送すべき需要量 $d_i$ があります（デポでは $d_0=0$ とします）。
各車両 $v \in \lbrace 0,\ldots,V-1\rbrace$ はデポを出発し、顧客の部分集合を訪問してデポに戻ります。このとき、経路上の配送需要の合計が車両容量 $q_v$ を超えないという容量制約を満たす必要があります。
目的関数は、全車両の総移動コストを最小化することです。

場所は2次元平面上の点であり、2つの場所間の移動コストはユークリッド距離であると仮定します。
$c_{i,j}$ を場所 $i$ と $j$ の間の距離（コスト）とします。

このページでは、CVRP を 2 通りの方法で式にします。

- [構造制約 `cycles()` を使う定式化](#構造制約-cycles-を使う定式化): 車両ごとに、場所から場所への移動（辺）を表すバイナリ変数を用意し、各車両の辺がデポを通る 1 つの閉路になり、どの顧客もちょうど 1 台の車両が訪れるという条件を QUBO++ の[構造制約](STRUCTURAL) `qbpp.cycles(x, depot=0)` で加えます。容量の条件だけを `qbpp.cons()` で書きます。QUBO++ の EasySolver や ABS3Solver で解くときは、この方法が簡単です。
- [スロットを使う QUBO 定式化](#qubo定式化バイナリ変数の配列): 各車両が何番目にどの場所を訪れるかを one-hot のスロットで表し、制約をペナルティ式で書きます。式は 2 次の多項式（QUBO）になります。

{% include video_embed.html slug="cvrp" %}

動画では、構造制約 `cycles()` を使う定式化で 15 地点・3 台の問題を解き、1 台が寄れる顧客の数の上限を足した問題と、顧客 200 か所・車両 7 台の問題も解きます。動画のプログラムと章ごとの説明は[動画：配送計画問題](VIDEO_CVRP)のページにあります。

## 構造制約 `cycles()` を使う定式化
車両 $v$ が場所 $i$ から場所 $j$ へ進むとき 1 になるバイナリ変数 $x_{v,i,j}$（$i \neq j$）を使います。
全車両の総移動コストは

$$
\sum_{v=0}^{V-1}\sum_{i\neq j} c_{i,j}\,x_{v,i,j}
$$

です。車両 $v$ が配送する需要の合計は、車両 $v$ が入る場所の需要の和

$$
\sum_{i\neq j} d_j\,x_{v,i,j}
$$

で、これが $q_v$ 以下という容量制約を `qbpp.cons()` で加えます。
経路の条件、つまり「各車両の辺は、デポ（場所 0）を通る 1 つの閉路か、1 本も選ばれていない（その車両は使わない）」と「デポ以外の場所は、ちょうど 1 台の車両の閉路に含まれる」は、構造制約 `qbpp.cycles(x, depot=0)` で表します。
この条件は重みのない制約で、ソルバーは経路を保ったまま探索します。
スロットの数を決める必要も、経路のための one-hot 制約もありません。

以下のプログラムは、後の節のプログラムと同じ $N=15$ 箇所・$V=3$ 台のインスタンスを、制限時間 10 秒で解きます。
距離は後の節と同じく、実数（double）の正確なユークリッド距離です。

{% raw %}
```python
import math
import pyqbpp.d as qbpp

locations = [
    (200, 200, 0),  (330, 320, 38), (17, 390, 25),  (57, 352, 13),
    (79, 233, 95),  (9, 316, 16),   (397, 279, 48), (251, 348, 32),
    (258, 157, 63), (3, 215, 31),   (214, 107, 48), (389, 9, 80),
    (106, 371, 61), (198, 314, 47), (315, 155, 76)]
vehicle_capacity = [200, 250, 300]
N, V = len(locations), len(vehicle_capacity)

def dist(i, j):                      # exact Euclidean distance (double)
    x1, y1 = locations[i][0], locations[i][1]
    x2, y2 = locations[j][0], locations[j][1]
    return math.sqrt((x1 - x2) ** 2 + (y1 - y2) ** 2)

x = qbpp.var("x", shape=(V, N, N))

objective = 0.0
vehicle_load = [0 for _ in range(V)]
for v in range(V):
    for i in range(N):
        for j in range(N):
            if i != j:
                objective += dist(i, j) * x[v][i][j]
                vehicle_load[v] += locations[j][2] * x[v][i][j]

capacity_constraint = 0
for v in range(V):
    capacity_constraint += qbpp.cons(vehicle_load[v], between=(0, vehicle_capacity[v]))

f = objective + 3000 * capacity_constraint + qbpp.cycles(x, depot=0)
f.simplify_as_binary()
sol = qbpp.EasySolver(f).search(time_limit=10.0)
print("violated constraints =", f.cons(sol))
print(f"objective = {sol(objective):.2f}")
for v in range(V):
    load = int(sol(vehicle_load[v]))
    route = f"Vehicle {v} : load = {load} / {vehicle_capacity[v]} : 0 "
    node = 0
    while True:
        node = next(j for j in range(N) if j != node and sol(x[v][node][j]) == 1)
        if node == 0:
            break
        route += f"-> {node}({locations[node][2]}) "
    print(route + "-> 0")
```
{% endraw %}

変数の配列 `x` の `x[v][i][j]` が、車両 `v` の辺 $i\to j$ を表します。
三重ループで、総移動コスト `objective` と、車両ごとの積載量 `vehicle_load` を作ります。
容量制約は、車両ごとに `qbpp.cons(vehicle_load[v], between=(0, vehicle_capacity[v]))` で宣言し、重み 3000 を掛けます。
最後に、`qbpp.cycles(x, depot=0)` を足します。
解の経路は、車両ごとにデポから値が 1 の辺をたどって求めます。

このプログラムは以下の出力を生成します:
```
violated constraints = 0
objective = 1821.13
Vehicle 0 : load = 165 / 200 : 0 -> 13(47) -> 7(32) -> 1(38) -> 6(48) -> 0
Vehicle 1 : load = 241 / 250 : 0 -> 4(95) -> 9(31) -> 5(16) -> 2(25) -> 3(13) -> 12(61) -> 0
Vehicle 2 : load = 267 / 300 : 0 -> 8(63) -> 14(76) -> 11(80) -> 10(48) -> 0
```

総移動コスト 1821.13 は、このインスタンスの最適値です（後の節を参照）。
各経路を逆向きに回っても総移動コストは同じなので、逆向きの経路が出力されることもあります。

構造制約は EasySolver と ABS3Solver で使えます。ExhaustiveSolver は構造制約に対応していません。
式を QUBO として量子アニーラなどに渡したいときは、次の節以降の定式化を使います。


## QUBO++定式化：バイナリ変数の配列
この節以降では、同じ問題をスロットを使って QUBO として式にします。

各車両に $L$ 個の**スロット**を割り当て、車両 $v$ のスロット $t$ には車両 $v$ が $t$ 番目に訪問する顧客を格納します。
スロットは**空**であってもよく、これはデポ（場所0）をスロットに割り当てることで表現します。空のスロットは、その車両が $L$ 人未満の顧客を担当することを意味するだけです。

スロット数 $L$ は、1台の車両が担当できる顧客数の上界であり、需要量と最大の車両容量から事前に計算します：
需要量を昇順にソートし、最大容量を超えるまで貪欲に加算したときの個数が $L$ です。
以下で解くインスタンスでは $L=9$ となり、この定式化は $V\times L\times N = 3\times 9\times 15 = 405$ 個のバイナリ変数を使用します。

すなわち、$V\times L\times N$ のバイナリ変数配列 $A=(a_{v,t,i})$（$0\leq v\leq V-1$, $0\leq t\leq L-1$, $0\leq i\leq N-1$）を使用します。
ここで $a_{v,t,i}$ は、車両 $v$ のスロット $t$ が場所 $i$ を保持する場合にのみ1となります（$i=0$ はそのスロットが空であることを意味します）。

次の図は、$V=3$・$N=15$・$L=9$ のインスタンス（下のプログラムで解く
インスタンス）に対する $A=(a_{v,t,i})$ の割り当ての一例で、CVRPの解を
表しています。各車両（0・1・2）ごとに $L\times N$ の格子を示し、色の付いた
セルが $a_{v,t,i}=1$（車両 $v$ のスロット $t$ が場所 $i$ を保持）を表します。
デポ（場所0）に割り当てられたスロットは空きスロットです。

<p align="center">
  <img src="../../images/cvrp15_assign.png" alt="割り当て配列 a_{v,t,i}" width="90%">
</p>

各車両はデポ（場所0）から出発し、空でないスロットに格納された顧客を順に
訪問した後、デポに戻ります。各顧客 $1,\ldots,14$ はちょうど1台の車両の
ちょうど1つのスロットに現れるため、この配列は実行可能なCVRPの解を
表しています。空のスロットが顧客の後ろに並んでいますが、定式化はこれを
要求しません：2人の顧客の間に空きスロットがあることは、その間に車両が
デポを経由することを意味するだけで、三角不等式のもとで経路が短くなる
ことはありません。したがって空のスロットの位置に関する追加の制約は不要で、
最適解は自然に無駄のない経路になります。

## QUBO++定式化のための制約

### 行制約（各スロットのone-hot）
各スロットはちょうど1つの場所（顧客、または空のスロットを表すデポ）を保持しなければなりません。
次のone-hot制約を課します：

$$
\begin{aligned}
\text{row}\_\text{constraint} & = \sum_{v=0}^{V-1}\sum_{t=0}^{L-1}\bigr(\sum_{i=0}^{N-1} a_{v,t,i} = 1\bigl)\\
 &= \sum_{v=0}^{V-1}\sum_{t=0}^{L-1}\bigr(1-\sum_{i=0}^{N-1} a_{v,t,i}\bigl)^2
\end{aligned}
$$

**row\_constraint** は、すべての行がone-hotである場合にのみ最小値 $0$ をとります。

### 列制約
各顧客は、ちょうど1台の車両のちょうど1つのスロットに保持されなければなりません：

$$
\begin{aligned}
\text{column}\_\text{constraint}
& = \sum_{i=1}^{N-1}\bigr(\sum_{v=0}^{V-1}\sum_{t=0}^{L-1} a_{v,t,i} = 1\bigl)\\
 &= \sum_{i=1}^{N-1}\bigr(1-\sum_{v=0}^{V-1}\sum_{t=0}^{L-1} a_{v,t,i}\bigl)^2
\end{aligned}
$$

**column\_constraint** は、すべての顧客 $i = 1, \dots ,N−1$ がちょうど1回訪問される場合にのみ0となります。
デポの列 $i=0$ にはこのような制約を課さないことに注意してください：空のスロットはいくつあっても構いません。

### 容量制約
各車両 $v$ について、配送する需要の合計は

$$
\sum_{t=0}^{L-1}\sum_{i=1}^{N-1}d_ia_{v,t,i}
$$

であり、これは $q_v$ 以下でなければなりません。
したがって、次の制約が0でなければなりません：

$$
\begin{aligned}
\text{capacity}\_\text{constraint} &= \sum_{v=0}^{V-1}\Bigr(0\leq \sum_{t=0}^{L-1}\sum_{i=1}^{N-1}d_ia_{v,t,i}\leq q_v\Bigl)
\end{aligned}
$$

**capacity\_constraint** は、すべての車両が容量を超えない場合にのみ0となります。


## QUBO定式化のための目的関数

車両の巡回コストは、デポから最初のスロットへの区間、連続するスロット間の区間、最後のスロットからデポへ戻る区間から構成されます：

$$
\begin{aligned}
\text{objective} &= \sum_{v=0}^{V-1}\Bigr(\sum_{i=1}^{N-1}c_{0,i}a_{v,0,i}
+ \sum_{t=0}^{L-2}\sum_{i=0}^{N-1}\sum_{j=0}^{N-1}c_{i,j}a_{v,t,i}a_{v,t+1,j}
+ \sum_{i=1}^{N-1}c_{i,0}a_{v,L-1,i}\Bigl)
\end{aligned}
$$

ユークリッド距離では $c_{i,i}=0$ なので、経路の先頭や末尾にある空のスロットが余分なコストを生むことはなく、すべての制約が満たされているとき
$\text{objective}$ は全車両の総移動コストに等しくなります。

## CVRPのQUBO定式化

目的関数と制約を組み合わせて、次のQUBOを得ます：

$$
\begin{aligned}
f &= \text{objective} + P\cdot \text{cons}(\text{row}\_\text{constraint}+\text{column}\_\text{constraint}+\text{capacity}\_\text{constraint})
\end{aligned}
$$

ここで $P$ は制約の重みです。制約部分を `qbpp.cons()` で囲むことで
制約として宣言され、ソルバーは制約を満たすように効率よく探索を行います
（[ネイティブ制約](CONSTRAINTS)を参照）。

## PyQBPPプログラム
以下のPyQBPPプログラムは、ランダムに生成した $N=15$ 箇所の場所（デポ＋顧客14）と $V=3$ 台の車両からなるCVRPインスタンスの解を、制限時間10秒で求めます。距離は `math.sqrt` で計算した**正確なユークリッド距離**（丸めなし）を用い、[実数（double）係数](VAREXPR#実数double係数)フロントエンド `pyqbpp.d` をインポートして `objective` を実数で構築します。

```python
import math
import pyqbpp.d as qbpp

locations = [
    (200, 200, 0),  (330, 320, 38), (17, 390, 25),  (57, 352, 13),
    (79, 233, 95),  (9, 316, 16),   (397, 279, 48), (251, 348, 32),
    (258, 157, 63), (3, 215, 31),   (214, 107, 48), (389, 9, 80),
    (106, 371, 61), (198, 314, 47), (315, 155, 76)]
vehicle_capacity = qbpp.array([200, 250, 300])
N, V = len(locations), len(vehicle_capacity)

def dist(i, j):                      # exact Euclidean distance (double)
    x1, y1 = locations[i][0], locations[i][1]
    x2, y2 = locations[j][0], locations[j][1]
    return math.sqrt((x1 - x2) ** 2 + (y1 - y2) ** 2)

sorted_demands = sorted(locations[i][2] for i in range(1, N))
max_capacity = max(vehicle_capacity[v] for v in range(V))
L, acc = 0, 0
for d in sorted_demands:
    if acc + d > max_capacity: break
    acc += d; L += 1

a = qbpp.var("a", shape=(V, L, N))
row_constraint = qbpp.sum(qbpp.vector_sum(a) == 1)
column_sum = [0 for _ in range(N - 1)]
for v in range(V):
    for t in range(L):
        for i in range(1, N):
            column_sum[i - 1] += a[v][t][i]
column_constraint = 0
for i in range(N - 1):
    column_constraint += (column_sum[i] == 1)
vehicle_load = [0 for _ in range(V)]
capacity_constraint = 0
for v in range(V):
    for t in range(L):
        for i in range(1, N):
            vehicle_load[v] += a[v][t][i] * locations[i][2]
    capacity_constraint += (0 <= vehicle_load[v]) & (qbpp.same <= vehicle_capacity[v])
objective = 0.0
for v in range(V):
    for i in range(1, N):
        objective += dist(0, i) * a[v][0][i]
    for t in range(L - 1):
        for i in range(N):
            for j in range(N):
                if dist(i, j) != 0:
                    objective += dist(i, j) * a[v][t][i] * a[v][t + 1][j]
    for i in range(1, N):
        objective += dist(i, 0) * a[v][L - 1][i]

f = objective + 3000 * qbpp.cons(row_constraint + column_constraint +
                                 capacity_constraint)
f.simplify_as_binary()
sol = qbpp.EasySolver(f).search(time_limit=10.0)
print("violated constraints =", f.cons(sol))
print(f"objective = {sol(objective):.2f}")
for v in range(V):
    load = int(sol(vehicle_load[v]))
    cap = int(vehicle_capacity[v])
    route = f"Vehicle {v} : load = {load} / {cap} : 0 "
    for t in range(L):
        for i in range(1, N):
            if sol(a[v][t][i]) == 1:
                route += f"-> {i}({locations[i][2]}) "; break
    print(route + "-> 0")
```

このプログラムは、スロット数 `L`（このインスタンスでは9）を計算して$V\times L\times N = 3\times 9\times 15 = 405$ 個のバイナリ変数配列 `a` を定義し、目的関数項と制約項を `qbpp.cons()` で結合します：`f = objective + 3000 * qbpp.cons(...)`。そして Easy Solver で制限時間10秒で `f` を最小化します。`f.cons(sol)` は違反している制約の本数（全充足なら0）です。実行例として次の結果が得られます：
```
violated constraints = 0
objective = 1821.13
Vehicle 0 : load = 165 / 200 : 0 -> 6(48) -> 1(38) -> 7(32) -> 13(47) -> 0
Vehicle 1 : load = 241 / 250 : 0 -> 4(95) -> 9(31) -> 5(16) -> 2(25) -> 3(13) -> 12(61) -> 0
Vehicle 2 : load = 267 / 300 : 0 -> 10(48) -> 11(80) -> 14(76) -> 8(63) -> 0
```
この総移動コスト1821.13は、このインスタンスの最適値です。14 か所の顧客を 3 台の車両に分ける $3^{14}$ 通りの分け方をすべて調べ、分け方ごとに各車両の最短の経路を求めて比べると、最小は 1821.13 になります。ヒューリスティックソルバーのため、10秒の実行では 1821.13 よりわずかに大きい解が得られることもあります。

## matplotlibによる可視化
以下のコードは得られた解を可視化し、`cvrp15.png` に書き出します：
```python
import matplotlib.pyplot as plt

vehicle_colors = ["#e74c3c", "#3498db", "#2ecc71"]
plt.figure(figsize=(6, 6))
for i, (lx, ly, q) in enumerate(locations):
    plt.plot(lx, ly, "ko", markersize=8)
    plt.annotate(f"{i}" + (f"({q})" if q > 0 else ""),
                 (lx, ly), textcoords="offset points", xytext=(5, 5))

for v in range(V):
    route_nodes = [0]
    for t in range(L):
        for i in range(1, N):
            if sol(a[v][t][i]) == 1:
                route_nodes.append(i)
                break
    route_nodes.append(0)
    for k in range(len(route_nodes) - 1):
        fr, to = route_nodes[k], route_nodes[k + 1]
        plt.annotate("", xy=(locations[to][0], locations[to][1]),
                     xytext=(locations[fr][0], locations[fr][1]),
                     arrowprops=dict(arrowstyle="->", color=vehicle_colors[v],
                                    lw=2))
plt.title("CVRP Solution")
plt.savefig("cvrp15.png", dpi=150, bbox_inches="tight")
plt.show()
```

得られた解の可視化（`cvrp15.png`）を以下に示します：

<p align="center">
  <img src="../../images/cvrp15.png" alt="N=15のCVRPインスタンスの解" width="70%">
</p>
