---
last_modified: 2026-12-09
layout: default
nav_exclude: true
title: "動画：配送計画問題"
description: "動画「QUBO++ ケーススタディ 配送計画問題 CVRP（Python）」の章ごとの要点と、動画に出てくるプログラムと出力。"
lang: ja
hreflang_alt: "en/python/VIDEO_CVRP"
hreflang_lang: "en"
video: cvrp
---

# 動画：配送計画問題（Python）

動画「QUBO++ ケーススタディ 配送計画問題 CVRP（Python）」の手引きです。
章ごとに、要点と動画に出てくるプログラム・出力、詳しい説明のページへのリンクをまとめています。
「▶ 動画の … から再生」をクリックすると、その場面から再生します。

{% include video_embed.html slug="cvrp" %}

この動画で扱うこと：

- 車両ごとに、地点から地点への移動を 0 と 1 の変数 $x_{v,i,j}$ で表し、走行距離の和と積載量を $x$ の 1 次式で書くこと
- ルートの条件を構造制約 `qbpp.cycles(x, depot=0)` の 1 つの項で、容量の条件を `qbpp.cons()` で書くこと
- 15 地点・3 台の問題を EasySolver で解き、答えが最適であることを別の計算で確かめること
- 1 台が寄れる配送先の数の上限を足すこと、配送先 200 か所・車両 7 台の問題に上限を足して解くこと

[動画（ケーススタディ）](../VIDEO_CASE_STUDIES)の一覧に戻る

## はじめに

{% include video_seek.html t="0:00" %}

- 配送計画問題は、デポを出た車両が配送先に荷物を届けてデポに戻るとき、積める量の上限を守りながら、走行距離の和が最小になるルートを求める問題です。英語の頭文字をとって CVRP（Capacitated Vehicle Routing Problem）とも呼ばれます。
- QUBO++ では、ルートの条件を `qbpp.cycles` の 1 つの項で、積める量の条件を `cons()` で書きます。

## 配送計画問題

{% include video_seek.html t="0:48" %}

- 例は 15 地点・3 台の問題です。地点 0 は車両が出発して戻ってくるデポで、ほかの 14 地点は荷物を届ける配送先です。配送先ごとに届ける荷物の量（需要）が決まっています。
- 3 台の車両の積める量の上限（容量）は 200、250、300 です。容量は車両ごとに違っていてもかまいません。
- 各車両はデポを出て配送先をいくつか回り、デポに戻ります。各配送先には、ちょうど 1 台の車両が 1 回だけ寄ります。1 台の車両が寄る配送先の需要の和（積載量）は、その車両の容量以下でなければなりません。使わない車両があってもかまいません。
- 2 地点の間の距離は、まっすぐ結んだ長さとします。以上の条件のもとで、全車両の走行距離の和を最小にします。

## 変数と目的関数

{% include video_seek.html t="1:51" %}

- 車両ごとに、地点から地点への移動を 0 と 1 の変数で表します。$x_{v,i,j}$ は、車両 $v$ が地点 $i$ から地点 $j$ へ進むとき 1、それ以外は 0 です。3 台・15 地点なので、変数は $3\times 15\times 15$ の配列になります（$i=j$ の変数は使いません）。
- 地点 $i$ と $j$ の距離を $c_{i,j}$、地点 $j$ の需要を $d_j$ とすると、走行距離の和と、車両 $v$ の積載量は次の式です：

$$
\begin{aligned}
\text{total} &= \sum_{v}\sum_{i\neq j} c_{i,j}\,x_{v,i,j}\\
\text{load}_v &= \sum_{i\neq j} d_j\,x_{v,i,j}
\end{aligned}
$$

- 値が 1 の $x$ の距離だけが足されるので、total はルートの長さの和になります。各配送先には 1 回だけ入るので、$\text{load}_v$ は車両 $v$ が寄った配送先の需要の和です。
- 走行距離の和も積載量も $x$ の 1 次式です。容量の条件は $\text{load}_v \le q_v$（$q_v$ は車両 $v$ の容量）という不等式です。

## ルートの条件と部分巡回路

{% include video_seek.html t="3:06" %}

- 各配送先には、どれか 1 台の車両の矢印が 1 本入って 1 本出ます。各車両は、デポから出る矢印が 1 本なら、デポに入る矢印も 1 本です。
- しかし、矢印の本数の条件だけでは足りません。どの配送先にも矢印が 1 本入って 1 本出ていても、配送先のいくつかがデポを通らない輪（部分巡回路）になる割り当てがあります。部分巡回路の配送先には、デポから荷物が届きません。
- 動画の例では、配送先 2、3、5、12 が部分巡回路になる割り当ての走行距離の和は 1818.22 で、答えの 1821.13 より短くなります。本数の条件だけでは、部分巡回路のある割り当てが選ばれてしまいます。
- QUBO++ では、ルートの条件を `qbpp.cycles(x, depot=0)` の 1 つの項で書けます。各車両の矢印は、デポを通る 1 つの輪になるか、1 本もありません。デポ以外の地点は、ちょうど 1 台の車両の輪に入ります。
- `cycles()` は重みのない制約で、ソルバーはルートの形を保ったまま、配送先を別のルートへ移したり、順番を入れ替えたりして探索します。

詳しい説明は[構造制約](STRUCTURAL)のページにあります。

## QUBOだけで書くとき

{% include video_seek.html t="4:46" %}

- `cycles()` は QUBO++ のソルバーが直接扱う制約です。式全体を 2 次の多項式（QUBO）にしたいときは、車両ごとに、何番目にどの地点に寄るかを 0 と 1 の変数で表します。寄る地点がない番目にはデポを入れます。
- 何番目まで用意するかは、先に決めておく必要があります。15 地点の例では 9 番目までで、変数は $3\times 9\times 15=405$ 個です。
- 距離は続けて寄る 2 地点の変数の積なので、2 次の項がたくさん現れます。15 地点の例でも、目的関数の項は 5124 個です。
- この書き方のプログラムは、[容量制約付き配車計画問題（CVRP）](CVRP)のページにあります。動画では `cycles()` を使う書き方で進めます。

## プログラム

{% include video_seek.html t="5:22" %}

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

- 距離が実数なので、実数の係数を使える `pyqbpp.d` を読み込みます。`locations` は地点ごとの x 座標・y 座標・需要の表、`capacity` は 3 台の車両の容量です。
- `qbpp.var` で $3\times 15\times 15$ の変数の配列 `x` を作ります。`total` は走行距離の和、`load` は車両ごとの積載量を入れる式です。
- 3 重のループで、すべての車両と地点の組を回ります。$i$ と $j$ が違うとき 2 地点の距離 `d` を求め、`total` に距離と `x[v][i][j]` の積を、`load[v]` に地点 $j$ の需要と `x[v][i][j]` の積を足します。
- `f` は `total` に `qbpp.cycles(x, depot=0)` を足したものです。車両ごとに、積載量が容量以下という制約を `qbpp.cons` で足します。重みの 3000 は、容量を超えると、距離の得より損が大きくなる値です。
- `f.simplify_as_binary()` で式を整理し、CPU で動く EasySolver で 10 秒探索します。
- 各車両のルートは、デポから、値が 1 の `x` をたどって求めます。デポに戻ったら、その車両のルートは終わりです。

## 結果

{% include video_seek.html t="7:04" %}

動画の実行の出力です：

```
violated = 0, total = 1821.13
vehicle 0: load = 165, route = [0, 6, 1, 7, 13, 0]
vehicle 1: load = 241, route = [0, 4, 9, 5, 2, 3, 12, 0]
vehicle 2: load = 267, route = [0, 10, 11, 14, 8, 0]
```

- 違反している制約は 0 で、走行距離の和は 1821.13 です。車両 0 は 4 か所に寄り積載量 165（容量 200）、車両 1 は 6 か所で 241（容量 250）、車両 2 は 4 か所で 267（容量 300）です。
- ルートを逆向きに回っても走行距離は同じなので、逆向きのルートが出力されることもあります。
- 1821.13 が最小かどうかは、別の計算で確かめられます。14 か所の配送先を 3 台に分ける方法は $3^{14}$、約 478 万通りです。分け方ごとに各車両の最短のルートを求めて全部を比べると、最小は 1821.13 で、ソルバーの答えは最適な答えでした。

## 条件を足す

{% include video_seek.html t="8:06" %}

1 台の車両が寄れる配送先を 5 か所までにします。式を作る部分で変わるのは 4 行だけです（`stops` の 3 行と `qbpp.cons` の 1 行）：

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

- `stops[v]` は車両 `v` が寄る配送先の数を入れる式で、`j` がデポでないとき `x[v][i][j]` を足します。各車両について、`stops[v]` が 5 以下という制約を `qbpp.cons` で足します。
- 走行距離の和は 1971.48 に増えました。6 か所に寄っていた車両 1 は 5 か所になり、車両 0 と車両 1 のルートが組み替わりました。
- 同じように全部の分け方を調べると最小は 1971.48 で、この条件のもとでもソルバーの答えは最適な答えでした。

## 大きな問題

{% include video_seek.html t="9:11" %}

配送先は 200 か所で、地点の座標と需要は乱数で作ります。各車両の容量は 500、需要の和は 3044 なので、車両は最低 7 台必要で、ちょうど 7 台にします。1 台が寄れる配送先は 32 か所まで、走行距離は 2100 までとします：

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

- `stops[v]` は前の章と同じく寄る配送先の数、`length[v]` は車両 `v` の走行距離を入れる式です。2 つの上限を、それぞれ `qbpp.cons` で足します。
- 距離は四捨五入した整数にしたので、`pyqbpp` をそのまま読み込みます。変数は $7\times 201\times 201$、約 28 万個です。
- 違反している制約は 0 で、7 台とも寄る配送先は 32 か所以下、走行距離は 2100 以下です。走行距離の和は 12855 でした。
- 上限の 2 行（`stops[v] <= 32` と `length[v] <= 2100` の `qbpp.cons`）を除いて解くと、走行距離の和は 12707 でした。2 つの上限を足しても、走行距離の和は 1% ほどしか増えていません。
- この大きさでは、最適な答えかどうかを確かめることはできません。ただし、どのルートも途中で自分と交差していません。
- 答えは実行ごとに変わることがあります。

## まとめ

{% include video_seek.html t="10:41" %}

- 地点から地点への移動を変数にすると、走行距離の和と積載量は 1 次式になります。
- ルートの条件は `qbpp.cycles` の 1 つの項で書けます。部分巡回路を防ぐための、複雑な式は要りません。
- 容量の条件は `cons()` で書きます。寄れる配送先の数や走行距離のような条件も、`cons()` で足せます。

関連するページ：

- [容量制約付き配車計画問題（CVRP）](CVRP)：同じ 15 地点の問題の、`cycles()` を使うプログラムとスロットを使う QUBO のプログラム
- [構造制約](STRUCTURAL)：`distinct()`・`cycle()`・`cycles()` の説明
- [非線形関数とネイティブ制約](CONSTRAINTS)：`cons()` の説明
