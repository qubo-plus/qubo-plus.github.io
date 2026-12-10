---
last_modified: 2026-12-10
layout: default
nav_exclude: true
title: "動画：巡回セールスマン問題"
description: "動画「QUBO++ ケーススタディ 巡回セールスマン問題 TSP（Python）」の章ごとの要点と、動画に出てくるプログラムと出力。"
lang: ja
hreflang_alt: "en/python/VIDEO_TSP"
hreflang_lang: "en"
video: tsp
---

# 動画：巡回セールスマン問題（Python）

動画「QUBO++ ケーススタディ 巡回セールスマン問題 TSP（Python）」の手引きです。
章ごとに、要点と動画に出てくるプログラム・出力、詳しい説明のページへのリンクをまとめています。
「▶ 動画の … から再生」をクリックすると、その場面から再生します。

{% include video_embed.html slug="tsp" %}

この動画で扱うこと：

- 都市から都市への移動を 0 と 1 の変数 $x_{i,j}$ で表し、巡回路の長さを $x$ の 1 次式で書くこと
- 巡回路の条件を構造制約 `qbpp.cycle(x)` の 1 つの項で書くこと（部分巡回路を防ぐための式は要らない）
- 47 都道府県庁所在地の最短の巡回路を EasySolver で求めること
- `qbpp.replace` で 1 本の移動を固定して、東京を出発し大阪で終わる最短の経路を求めること
- 距離 0 の仮の都市を足して、出発と最後の都市を決めない最短の経路を求めること
- TSPLIB の 1002 都市の問題 pr1002 で、既知の最適値の巡回路が得られること

[動画（ケーススタディ）](../VIDEO_CASE_STUDIES)の一覧に戻る

## はじめに

{% include video_seek.html t="0:00" %}

- 巡回セールスマン問題は、すべての都市を 1 回ずつ回って出発地に戻る、最短の巡回路を求める問題です。英語の頭文字をとって TSP（Traveling Salesman Problem）とも呼ばれます。
- QUBO++ では、巡回路の条件を `qbpp.cycle` の 1 つの項で書けます。

## 巡回セールスマン問題

{% include video_seek.html t="0:44" %}

- 例は 47 都道府県庁所在地で、都市は札幌から那覇まで 47 あります。セールスマンはある都市を出発して、すべての都市を 1 回ずつ訪れ、最後に出発した都市に戻ります。1 周する道順を巡回路と呼びます。
- 2 都市の間の距離は、地球の表面に沿った最短の距離を km 単位の整数に丸めたものです。たとえば、東京と大阪の間は 398 km です。
- 巡回路の長さは、続けて訪れる 2 都市の間の距離の和です。長さが最小の巡回路を求めます。巡回路は 1 周なので、どの都市から出発しても長さは同じです。

## 変数と目的関数

{% include video_seek.html t="1:35" %}

- 都市から都市への移動を 0 と 1 の変数で表します。$x_{i,j}$ は、都市 $i$ から都市 $j$ へ進むとき 1、それ以外は 0 です。47 都市なので、変数は $47\times 47$ の配列になります（$i=j$ の対角の変数は使いません）。
- 巡回路では、1 になる $x$ は 47 個で、各行と各列に 1 つずつです。たとえば、札幌（都市 0）から青森（都市 1）へ進むなら $x_{0,1}=1$ です。
- 都市 $i$ と $j$ の距離を $d_{i,j}$ とすると、巡回路の長さは次の式です：

$$
\text{total} = \sum_{i\neq j} d_{i,j}\,x_{i,j}
$$

- 値が 1 の $x$ の距離だけが足されるので、total は巡回路の長さになります。巡回路の長さは $x$ の 1 次式で、これを目的関数として最小にします。

## 巡回路の条件と部分巡回路

{% include video_seek.html t="2:31" %}

- 各都市には、矢印が 1 本入って 1 本出ます。$x$ で書くと、各行と各列の和が 1 という式です。
- しかし、矢印の本数の条件だけでは足りません。本数の条件だけで長さを最小にすると、どの都市にも矢印が 1 本入って 1 本出ていても、9 つの輪に分かれた割り当てになります（北海道と北東北、関東、九州北部のような地方ごとの輪）。巡回路の一部だけを回る輪を、部分巡回路と呼びます。
- 9 つの輪の長さの和は 5230 km で、答えの 5668 km より短くなります。本数の条件だけでは、部分巡回路に分かれた割り当てが選ばれてしまいます。
- 部分巡回路を防ぐ方法はいくつか知られていますが、都市の組ごとに条件を足す方法では組の数が指数的に増え、訪れる順番を表す整数の変数を足す方法では式が複雑になります。
- QUBO++ では、`qbpp.cycle(x)` の 1 つの項で書けます。$x$ の矢印が、すべての都市を通る 1 つの巡回路になるという条件です。
- `cycle()` は重みのない制約で、ソルバーは巡回路の形を保ったまま、巡回路の一部を逆にしたり、都市を別の位置へ移したりして探索します。

詳しい説明は[構造制約](STRUCTURAL)のページにあります。

## QUBOだけで書くとき

{% include video_seek.html t="4:07" %}

- `cycle()` は QUBO++ のソルバーが直接扱う制約です。式全体を 2 次の多項式（QUBO）にしたいときは、何番目にどの都市を訪れるかを 0 と 1 の変数で表し、各番目に都市が 1 つ、各都市に番目が 1 つという条件を式に足します。
- 距離は、続けて訪れる 2 つの番目の変数の積なので、2 次の項になります。47 都市では、目的関数の項が約 10 万個になります。
- この書き方のプログラムは、[巡回セールスマン問題](TSP)のページの「TSPのQUBO定式化」にあります。動画では `cycle()` を使う書き方で進めます。

## プログラム

{% include video_seek.html t="4:44" %}

```python
import math
import pyqbpp as qbpp

cities = [("Sapporo", 43.0621, 141.3544), ("Aomori", 40.8220, 140.7472),
          ("Morioka", 39.7020, 141.1544), ("Sendai", 38.2681, 140.8693),
          ("Akita", 39.7198, 140.1022), ("Yamagata", 38.2554, 140.3395),
          ("Fukushima", 37.7609, 140.4734), ("Mito", 36.3658, 140.4711),
          ("Utsunomiya", 36.5550, 139.8828), ("Maebashi", 36.3894, 139.0633),
          ("Saitama", 35.8616, 139.6453), ("Chiba", 35.6073, 140.1063),
          ("Tokyo", 35.6938, 139.7033), ("Yokohama", 35.4437, 139.6381),
          ("Niigata", 37.9161, 139.0365), ("Toyama", 36.6959, 137.2136),
          ("Kanazawa", 36.5610, 136.6566), ("Fukui", 36.0640, 136.2196),
          ("Kofu", 35.6621, 138.5683), ("Nagano", 36.6485, 138.1942),
          ("Gifu", 35.4233, 136.7606), ("Shizuoka", 34.9756, 138.3826),
          ("Nagoya", 35.1814, 136.9063), ("Tsu", 34.7186, 136.5055),
          ("Otsu", 35.0178, 135.8548), ("Kyoto", 35.0116, 135.7681),
          ("Osaka", 34.6937, 135.5024), ("Kobe", 34.6894, 135.1958),
          ("Nara", 34.6852, 135.8048), ("Wakayama", 34.2305, 135.1709),
          ("Tottori", 35.5010, 134.2352), ("Matsue", 35.4681, 133.0487),
          ("Okayama", 34.6553, 133.9198), ("Hiroshima", 34.3852, 132.4552),
          ("Yamaguchi", 34.1781, 131.4737), ("Tokushima", 34.0703, 134.5549),
          ("Takamatsu", 34.3428, 134.0464), ("Matsuyama", 33.8392, 132.7655),
          ("Kochi", 33.5588, 133.5311), ("Fukuoka", 33.5901, 130.4016),
          ("Saga", 33.2635, 130.3008), ("Nagasaki", 32.7503, 129.8778),
          ("Kumamoto", 32.8031, 130.7078), ("Oita", 33.2395, 131.6092),
          ("Miyazaki", 31.9077, 131.4203), ("Kagoshima", 31.5967, 130.5573),
          ("Naha", 26.2124, 127.6791)]

n = len(cities)


def km(a, b):   # the distance along the surface of the earth
    la1, lo1, la2, lo2 = map(math.radians, a[1:] + b[1:])
    h = (math.sin((la2 - la1) / 2) ** 2
         + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2)
    return round(2 * 6371 * math.asin(math.sqrt(h)))


x = qbpp.var("x", shape=(n, n))
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += km(cities[i], cities[j]) * x[i][j]

f = total + qbpp.cycle(x)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"violated = {f.cons(sol)}, total = {sol(total)}")
tour = [0]
while True:
    i = tour[-1]
    tour.append(next(j for j in range(n) if sol(x[i][j]) == 1))
    if tour[-1] == 0:
        break
print(" -> ".join(cities[i][0] for i in tour))
```

- `cities` は、都市ごとの名前・緯度・経度の表です。
- `km` は、2 都市の緯度と経度から、地球の表面に沿った距離を求める関数です。距離は km 単位の整数に丸めます。
- `qbpp.var` で、$n\times n$ の変数の配列 `x` を作ります。`total` は巡回路の長さを入れる式です。
- 2 重のループで、すべての都市の組を回ります。$i$ と $j$ が違うとき、距離と `x[i][j]` の積を `total` に足します。
- `f` は、`total` に `qbpp.cycle(x)` を足したものです。`f.simplify_as_binary()` で式を整理し、CPU で動く EasySolver で 10 秒探索します。
- 違反している制約の数と巡回路の長さを表示します。巡回路は、都市 0 の札幌から、値が 1 の `x` をたどって求めます。札幌に戻ったら巡回路は終わりで、都市の名前を矢印でつないで表示します。

## 結果

{% include video_seek.html t="6:02" %}

動画の実行の出力です：

```
violated = 0, total = 5668
Sapporo -> Aomori -> Akita -> Niigata -> Nagano -> Toyama -> Kanazawa -> Fukui -> Tottori -> Matsue -> Hiroshima -> Yamaguchi -> Fukuoka -> Saga -> Nagasaki -> Naha -> Kagoshima -> Miyazaki -> Kumamoto -> Oita -> Matsuyama -> Kochi -> Okayama -> Takamatsu -> Tokushima -> Wakayama -> Kobe -> Osaka -> Nara -> Kyoto -> Otsu -> Tsu -> Gifu -> Nagoya -> Shizuoka -> Kofu -> Maebashi -> Saitama -> Tokyo -> Yokohama -> Chiba -> Mito -> Utsunomiya -> Fukushima -> Yamagata -> Sendai -> Morioka -> Sapporo
```

- 違反している制約は 0 で、巡回路の長さは 5668 km です。
- 札幌を出発して日本海側を南へ進み、九州に入ります。長崎から那覇へ向かって鹿児島に戻り、そのあと四国と近畿を通って、太平洋側を北へ戻ります。
- 巡回路を逆向きに回っても長さは同じなので、逆向きの巡回路が出力されることもあります。
- 5668 km が最小であることは、別の方法で確かめました。

## 経路にする

{% include video_seek.html t="6:36" %}

東京を出発して、すべての都市を 1 回ずつ訪れ、大阪で終わる経路を求めます。大阪から東京へは戻りません。
巡回路の条件はそのままで、大阪から東京への矢印を必ず使うことにします。その矢印を除くと、東京から大阪への経路が残ります。
式を作る部分で変わるのは 2 行だけです（`tokyo, osaka = 12, 26` と `qbpp.replace` の行）：

```python
import math
import pyqbpp as qbpp

cities = [("Sapporo", 43.0621, 141.3544), ("Aomori", 40.8220, 140.7472),
          ("Morioka", 39.7020, 141.1544), ("Sendai", 38.2681, 140.8693),
          ("Akita", 39.7198, 140.1022), ("Yamagata", 38.2554, 140.3395),
          ("Fukushima", 37.7609, 140.4734), ("Mito", 36.3658, 140.4711),
          ("Utsunomiya", 36.5550, 139.8828), ("Maebashi", 36.3894, 139.0633),
          ("Saitama", 35.8616, 139.6453), ("Chiba", 35.6073, 140.1063),
          ("Tokyo", 35.6938, 139.7033), ("Yokohama", 35.4437, 139.6381),
          ("Niigata", 37.9161, 139.0365), ("Toyama", 36.6959, 137.2136),
          ("Kanazawa", 36.5610, 136.6566), ("Fukui", 36.0640, 136.2196),
          ("Kofu", 35.6621, 138.5683), ("Nagano", 36.6485, 138.1942),
          ("Gifu", 35.4233, 136.7606), ("Shizuoka", 34.9756, 138.3826),
          ("Nagoya", 35.1814, 136.9063), ("Tsu", 34.7186, 136.5055),
          ("Otsu", 35.0178, 135.8548), ("Kyoto", 35.0116, 135.7681),
          ("Osaka", 34.6937, 135.5024), ("Kobe", 34.6894, 135.1958),
          ("Nara", 34.6852, 135.8048), ("Wakayama", 34.2305, 135.1709),
          ("Tottori", 35.5010, 134.2352), ("Matsue", 35.4681, 133.0487),
          ("Okayama", 34.6553, 133.9198), ("Hiroshima", 34.3852, 132.4552),
          ("Yamaguchi", 34.1781, 131.4737), ("Tokushima", 34.0703, 134.5549),
          ("Takamatsu", 34.3428, 134.0464), ("Matsuyama", 33.8392, 132.7655),
          ("Kochi", 33.5588, 133.5311), ("Fukuoka", 33.5901, 130.4016),
          ("Saga", 33.2635, 130.3008), ("Nagasaki", 32.7503, 129.8778),
          ("Kumamoto", 32.8031, 130.7078), ("Oita", 33.2395, 131.6092),
          ("Miyazaki", 31.9077, 131.4203), ("Kagoshima", 31.5967, 130.5573),
          ("Naha", 26.2124, 127.6791)]

n = len(cities)


def km(a, b):   # the distance along the surface of the earth
    la1, lo1, la2, lo2 = map(math.radians, a[1:] + b[1:])
    h = (math.sin((la2 - la1) / 2) ** 2
         + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2)
    return round(2 * 6371 * math.asin(math.sqrt(h)))


x = qbpp.var("x", shape=(n, n))
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += km(cities[i], cities[j]) * x[i][j]

f = total + qbpp.cycle(x)
tokyo, osaka = 12, 26
f = qbpp.replace(f, {x[osaka][tokyo]: 1})
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
length = sol(total) - km(cities[osaka], cities[tokyo])
print(f"violated = {f.cons(sol)}, length = {length}")
path = [tokyo]
while path[-1] != osaka:
    i = path[-1]
    path.append(next(j for j in range(n) if sol(x[i][j]) == 1))
print(" -> ".join(cities[i][0] for i in path))
```

```
violated = 0, length = 5591
Tokyo -> Saitama -> Chiba -> Yokohama -> Shizuoka -> Kofu -> Maebashi -> Utsunomiya -> Mito -> Fukushima -> Yamagata -> Sendai -> Morioka -> Sapporo -> Aomori -> Akita -> Niigata -> Nagano -> Toyama -> Kanazawa -> Fukui -> Gifu -> Nagoya -> Tsu -> Nara -> Otsu -> Kyoto -> Tottori -> Matsue -> Hiroshima -> Yamaguchi -> Fukuoka -> Saga -> Nagasaki -> Naha -> Kagoshima -> Miyazaki -> Kumamoto -> Oita -> Matsuyama -> Kochi -> Okayama -> Takamatsu -> Tokushima -> Wakayama -> Kobe -> Osaka
```

- `qbpp.replace` で、`x[osaka][tokyo]` を 1 に置き換えます。置き換えた矢印の距離は定数になるので、最適な経路は変わりません。
- 経路の長さは、巡回路の長さから大阪から東京への距離を引いたものです。
- 違反している制約は 0、経路の長さは 5591 km でした。東京から関東と東北を回って北海道へ渡り、日本海側を西へ進みます。九州と沖縄を回ってから四国を通り、最後に大阪に着きます。
- 5591 km が最小であることも、別の方法で確かめました。

`replace` で変数を固定する方法は、[構造制約](STRUCTURAL)のページにもあります。

## 出発と最後を決めない経路

{% include video_seek.html t="7:50" %}

今度は、出発する都市も最後の都市も決めずに、最短の経路を求めます。
各都市との距離がすべて 0 の仮の都市を 1 つ置き、仮の都市を含めた 48 都市で最短の巡回路を求めます。
巡回路から、仮の都市に出入りする 2 本の矢印を除くと、経路が残ります。除いた 2 本の距離は 0 なので、巡回路の長さと経路の長さは同じで、最短の巡回路から最短の経路が得られます。

```python
import math
import pyqbpp as qbpp

cities = [("Sapporo", 43.0621, 141.3544), ("Aomori", 40.8220, 140.7472),
          ("Morioka", 39.7020, 141.1544), ("Sendai", 38.2681, 140.8693),
          ("Akita", 39.7198, 140.1022), ("Yamagata", 38.2554, 140.3395),
          ("Fukushima", 37.7609, 140.4734), ("Mito", 36.3658, 140.4711),
          ("Utsunomiya", 36.5550, 139.8828), ("Maebashi", 36.3894, 139.0633),
          ("Saitama", 35.8616, 139.6453), ("Chiba", 35.6073, 140.1063),
          ("Tokyo", 35.6938, 139.7033), ("Yokohama", 35.4437, 139.6381),
          ("Niigata", 37.9161, 139.0365), ("Toyama", 36.6959, 137.2136),
          ("Kanazawa", 36.5610, 136.6566), ("Fukui", 36.0640, 136.2196),
          ("Kofu", 35.6621, 138.5683), ("Nagano", 36.6485, 138.1942),
          ("Gifu", 35.4233, 136.7606), ("Shizuoka", 34.9756, 138.3826),
          ("Nagoya", 35.1814, 136.9063), ("Tsu", 34.7186, 136.5055),
          ("Otsu", 35.0178, 135.8548), ("Kyoto", 35.0116, 135.7681),
          ("Osaka", 34.6937, 135.5024), ("Kobe", 34.6894, 135.1958),
          ("Nara", 34.6852, 135.8048), ("Wakayama", 34.2305, 135.1709),
          ("Tottori", 35.5010, 134.2352), ("Matsue", 35.4681, 133.0487),
          ("Okayama", 34.6553, 133.9198), ("Hiroshima", 34.3852, 132.4552),
          ("Yamaguchi", 34.1781, 131.4737), ("Tokushima", 34.0703, 134.5549),
          ("Takamatsu", 34.3428, 134.0464), ("Matsuyama", 33.8392, 132.7655),
          ("Kochi", 33.5588, 133.5311), ("Fukuoka", 33.5901, 130.4016),
          ("Saga", 33.2635, 130.3008), ("Nagasaki", 32.7503, 129.8778),
          ("Kumamoto", 32.8031, 130.7078), ("Oita", 33.2395, 131.6092),
          ("Miyazaki", 31.9077, 131.4203), ("Kagoshima", 31.5967, 130.5573),
          ("Naha", 26.2124, 127.6791)]

n = len(cities)


def km(a, b):   # the distance along the surface of the earth
    la1, lo1, la2, lo2 = map(math.radians, a[1:] + b[1:])
    h = (math.sin((la2 - la1) / 2) ** 2
         + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2)
    return round(2 * 6371 * math.asin(math.sqrt(h)))


x = qbpp.var("x", shape=(n + 1, n + 1))   # city n: a dummy city, 0 km from every city
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += km(cities[i], cities[j]) * x[i][j]

f = total + qbpp.cycle(x)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"violated = {f.cons(sol)}, length = {sol(total)}")
path = [next(j for j in range(n) if sol(x[n][j]) == 1)]
while sol(x[path[-1]][n]) == 0:
    i = path[-1]
    path.append(next(j for j in range(n) if sol(x[i][j]) == 1))
print(" -> ".join(cities[i][0] for i in path))
```

```
violated = 0, length = 4356
Naha -> Kagoshima -> Miyazaki -> Kumamoto -> Nagasaki -> Saga -> Fukuoka -> Oita -> Yamaguchi -> Hiroshima -> Matsuyama -> Kochi -> Matsue -> Tottori -> Okayama -> Takamatsu -> Tokushima -> Wakayama -> Kobe -> Osaka -> Nara -> Kyoto -> Otsu -> Tsu -> Nagoya -> Gifu -> Fukui -> Kanazawa -> Toyama -> Nagano -> Maebashi -> Kofu -> Shizuoka -> Yokohama -> Tokyo -> Saitama -> Chiba -> Mito -> Utsunomiya -> Niigata -> Fukushima -> Yamagata -> Sendai -> Morioka -> Akita -> Aomori -> Sapporo
```

- 変数の配列 `x` を $48\times 48$ にします。都市 47 が仮の都市です。
- 仮の都市の距離は 0 なので、`total` の式は 47 都市のままです。
- 仮の都市の両隣が、経路の出発と最後の都市になります。経路は、仮の都市の次の都市から、仮の都市に戻るまでたどります。
- 違反している制約は 0、経路の長さは 4356 km でした。経路は那覇から札幌までで、日本の南の端と北の端を結んでいます。東京と大阪を両端に決めた経路より、1235 km 短くなります。
- 4356 km が最小であることも、別の方法で確かめました。

## 大きな問題

{% include video_seek.html t="9:13" %}

巡回セールスマン問題の問題集 [TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/) にある、1002 都市の問題 pr1002 を解きます。最小の長さは 259,045 であることが知られています。
都市の座標は TSPLIB のファイル `pr1002.tsp` から読み込みます（TSPLIB のサイトから入手して展開し、プログラムと同じディレクトリに置きます）。

```python
import math
import pyqbpp as qbpp

cities = []
for line in open("pr1002.tsp"):
    t = line.split()
    if len(t) == 3 and t[0].isdigit():
        cities.append((float(t[1]), float(t[2])))
n = len(cities)

x = qbpp.var("x", shape=(n, n))
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += round(math.dist(cities[i], cities[j])) * x[i][j]

f = total + qbpp.cycle(x)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"cities = {n}, violated = {f.cons(sol)}, total = {sol(total)}")
```

```
cities = 1002, violated = 0, total = 259045
```

- 距離は、TSPLIB の決まりどおり、四捨五入した整数です。式を作る部分は 47 都市のプログラムと同じです。
- 変数は $1002\times 1002$、約 100 万個です。
- 違反している制約は 0 で、巡回路の長さは 259,045、最適解です。
- 答えは実行する環境によって変わることがあります。

## まとめ

{% include video_seek.html t="10:03" %}

- 都市から都市への移動を変数にすると、巡回路の長さは 1 次式になります。
- 巡回路の条件は `qbpp.cycle` の 1 つの項で書けます。部分巡回路を防ぐための、複雑な式は要りません。
- 出発と最後の都市を決めるには、`qbpp.replace` で矢印を 1 に固定します。出発と最後を決めないときは、距離 0 の仮の都市を 1 つ足します。
- 1000 都市を超える問題でも、最適解が得られました。

関連するページ：

- [巡回セールスマン問題](TSP)：`cycle()` を使うプログラムと、順番を変数にする QUBO のプログラム
- [構造制約](STRUCTURAL)：`distinct()`・`cycle()`・`cycles()` の説明
- [動画：配送計画問題](VIDEO_CVRP)：車両ごとのルートを `cycles()` で書く問題
