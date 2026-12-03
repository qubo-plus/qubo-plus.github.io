---
last_modified: 2026-12-03
layout: default
nav_exclude: true
title: "動画：地図から州を選ぶ 5 つの問題"
description: "動画「QUBO++ ケーススタディ 地図から州を選ぶ 5 つの問題（Python）」の章ごとの要点と、動画に出てくるプログラムと出力。"
lang: ja
hreflang_alt: "en/python/VIDEO_VERTEX_SELECTION"
hreflang_lang: "en"
video: vertex-selection
---

# 動画：地図から州を選ぶ 5 つの問題（Python）

動画「QUBO++ ケーススタディ 地図から州を選ぶ 5 つの問題（Python）」の手引きです。
章ごとに、要点と動画に出てくるプログラム・出力、詳しい説明のページへのリンクをまとめています。
「▶ 動画の … から再生」をクリックすると、その場面から再生します。

{% include video_embed.html slug="vertex-selection" %}

この動画で扱うこと：

- アメリカ本土 48 州の地図を、州を頂点、境界線を共有する 2 つの州を辺とするグラフ（48 頂点・105 辺）で表すこと
- 州ごとの 48 個の変数 $x$ だけで、5 つの問題を書くこと
  - 最大独立集合（18 州）、最小頂点被覆（30 州）、最大クリーク（3 州）、最小支配集合（11 州）、最小極大独立集合（11 州）
- 5 つのプログラムの違いが、目的関数の符号と制約の数行だけであること

州の名前と辺の一覧は [usa48.json](../../images/usa48.json) に入っています。このファイルを実行するディレクトリに置いて実行します。
[動画（ケーススタディ）](../VIDEO_CASE_STUDIES)の一覧に戻る

## はじめに

{% include video_seek.html t="0:00" %}

- 1 つめは隣り合わない州をできるだけ多く選ぶ問題（18 州）、2 つめはすべての境界線をできるだけ少ない州で押さえる問題（30 州）、3 つめは互いに隣り合う州をできるだけ多く選ぶ問題（3 州）です。
- 4 つめはどの州も自分か隣の州が選ばれるようにする問題（11 州）、5 つめは隣り合わない州をもう選べなくなるまで選ぶとき、最少の州の数を求める問題（11 州）です。

## 地図をグラフに

{% include video_seek.html t="1:06" %}

- 州を頂点にし、境界線を共有する 2 つの州を辺で結んだグラフを $G=(V,E)$ と書きます。48 州では、頂点は 48 個、辺は 105 本です。
- 1 点で接するだけの州どうし（フォーコーナーズで接するアリゾナとコロラドなど）は、辺で結びません。
- 州 $v$ ごとに変数 $x_v$ を 1 つ置き、$x_v=1$ なら州 $v$ を選び、$x_v=0$ なら選びません。選んだ州の数は $\sum_v x_v$ です。

## 隣り合わない州を多く選ぶ

{% include video_seek.html t="2:02" %}

- どの 2 つも辺で結ばれていない頂点の集まりを**独立集合**といい、頂点の数が最大の独立集合を**最大独立集合**といいます。
- 隣り合わないという条件は、辺 $(u,v)$ ごとの制約 $x_u+x_v\le 1$ です。目的は $\sum x$ の最大化なので、符号を反転して最小化します：

$$
f=-\sum_v x_v + 2\times\sum_{(u,v)\in E}\text{cons}(x_u+x_v\le 1)
$$

- 重みが 2 なら、隣り合う 2 つの州を両方選んだ解から一方を外すと、$\sum x$ は 1 減りますが、ペナルティは 2 以上減ります。制約を破った解は最小になりません。

詳しい説明は[最大独立集合](GRAPH)のページにあります。

## プログラム

{% include video_seek.html t="3:33" %}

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

- `edges` は隣り合う 2 つの州の番号の組の一覧（105 組）、`count` は選んだ州の数です。
- `qbpp.cons(x[u] + x[v] <= 1)` で辺ごとの制約を宣言し、重み 2 を掛けて `f` に加えます。
- 変数の値の割り当ては $2^{48}$ 通りあり、すべては調べられません。EasySolver は 10 秒で良い解を探します。`f.cons(sol)` は破った制約の数です。

## 結果：18州

{% include video_seek.html t="4:56" %}

```
count = 18, violated = 0
California, Delaware, Florida, Illinois, Louisiana, Maine, Michigan, Minnesota, Montana, Nebraska, New Mexico, Rhode Island, South Carolina, Tennessee, Utah, Vermont, Washington, West Virginia
```

- 18 州で、破った制約は 0 です。どの 2 つの州も境界線を共有していません。
- 18 州が最大であることは、別の方法でも確かめました。18 州の選び方は全部で 30 通りあります。

## すべての境界線を押さえる

{% include video_seek.html t="5:19" %}

- どの辺も、両端の頂点の少なくとも一方を選ぶ頂点の集まりを**頂点被覆**といいます。頂点の数が最小の頂点被覆を求めます。
- 制約は辺ごとの $x_u+x_v\ge 1$ で、目的は $\sum x$ の最小化です。1 つめのプログラムから、制約の不等号の向きと `count` の符号の 2 行だけが変わります：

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

詳しい説明は[最小頂点被覆](VERTEX_COVER)のページにあります。

## 18＋30＝48

{% include video_seek.html t="6:32" %}

- 頂点被覆で選ばなかった頂点は独立集合です（選ばなかった 2 つの州が隣り合っていたら、その境界線はどちらからも押さえられていません）。逆に、独立集合で選ばなかった頂点は頂点被覆です。
- そのため、最小頂点被覆の大きさ 30 と最大独立集合の大きさ 18 の和は、頂点の数 48 になります。

## 互いに隣り合う州を選ぶ

{% include video_seek.html t="7:25" %}

- どの 2 つも辺で結ばれている頂点の集まりを**クリーク**といいます。頂点の数が最大のクリークを求めます。
- 隣り合わない 2 つの州は両方を選べないので、辺のない組（1128 組のうち 1023 組）ごとに $x_u+x_v\le 1$ を加えます。$f$ の式は 1 つめの問題と同じです：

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

- コロラド・ユタ・ワイオミングの 3 州です。この地図には、4 つの州が互いに隣り合う組はありません。3 州の選び方は全部で 56 通りあります。

詳しい説明は[最大クリーク](MAX_CLIQUE)のページにあります。

## どの州も自分か隣が選ばれる

{% include video_seek.html t="8:43" %}

- どの頂点も、自分か隣が入っている頂点の集まりを**支配集合**といいます。頂点の数が最小の支配集合を求めます。
- 制約は州ごとに 1 つで、州 $v$ と隣の州の $x$ の和が 1 以上です（`t` が 1 以上）。目的は $\sum x$ の最小化、重みは 2 です：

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

- 11 州で、選んだ州と隣の州を塗ると 48 州がすべて塗られます。11 州が最小であることは、別の方法でも確かめました。

詳しい説明は[最小支配集合](DOMINATING)のページにあります。

## 選べなくなるまで選ぶ

{% include video_seek.html t="10:18" %}

- 隣り合わない州を 1 つずつ選んでいくと、やがてもう選べなくなります。もう頂点を加えられない独立集合を**極大独立集合**といいます。止まった状態では、どの州も自分か隣の州が選ばれているので、極大独立集合は支配集合でもあります。
- 選べる州からランダムに選ぶ方法を 10 万回試すと、すべて 11 州から 18 州の間で止まり、いちばん多かったのは 15 州でした。右端の 18 州は最大独立集合です。

## 最小極大独立集合

{% include video_seek.html t="11:31" %}

- 頂点の数が最小の極大独立集合を**最小極大独立集合**といいます。条件は、選んだ州が隣り合わないこと（1 つめの問題）と、もう選べないこと（4 つめの問題）の 2 つです。
- 州 $v$ の隣の数を $d_v$ とすると、2 つの条件は州ごとの 1 本の制約にまとめられます：

$$
1\le d_v x_v+\sum_{u\in N(v)}x_u\le d_v
$$

- 州 $v$ を選ぶと、$d_v x_v$ だけで上限 $d_v$ になるので、隣はどれも選べません。選ばないと、下限 1 から、隣のどれかを選ぶことになります。
- 4 つめのプログラムから 4 行を変えます。`qbpp.cons(t, between=(1, d))` で 1 以上 $d$ 以下を指定し、重みは $n+1=49$ にします：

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

- 11 州で、破った制約は 0 です。ランダムに選んだ 10 万回の左端と同じ 11 州で、最小であることは別の方法でも確かめました。
- 4 つめの答えも 11 州ですが、4 つめの解には隣り合う州（アーカンソーとテネシー）があり、5 つめの解にはありません。一般には、5 つめの答えは 4 つめの答えと同じか、より大きくなります。
- 重みを $n+1$ にする理由（重み 2 では制約を破った解が最小になるグラフがあること）も、動画で説明しています。

詳しい説明は[最小極大独立集合](MINMAX_INDEPENDENT_SET)のページにあります。

## まとめ

{% include video_seek.html t="13:59" %}

- 48 州の地図から州を選ぶ 5 つの問題の答えは、18 州・30 州・3 州・11 州・11 州でした。
- 5 つの問題は、どれも州ごとの 48 個の変数 $x$ で表し、目的関数の符号と制約を変えるだけで、別の問題が解けました。
