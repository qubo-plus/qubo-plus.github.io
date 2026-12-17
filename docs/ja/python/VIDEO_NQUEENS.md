---
last_modified: 2026-12-09
layout: default
nav_exclude: true
title: "動画：Nクイーン問題"
description: "動画「QUBO++ ケーススタディ Nクイーン問題（Python）」の章ごとの要点と、動画に出てくるプログラムと出力。"
lang: ja
hreflang_alt: "en/python/VIDEO_NQUEENS"
hreflang_lang: "en"
video: nqueens
---

# 動画：Nクイーン問題（Python）

動画「QUBO++ ケーススタディ Nクイーン問題（Python）」の手引きです。
章ごとに、要点と動画に出てくるプログラム・出力、詳しい説明のページへのリンクをまとめています。
「▶ 動画の … から再生」をクリックすると、その場面から再生します。

{% include video_embed.html slug="nqueens" %}

この動画で扱うこと：

- $N\times N$ の盤に $N$ 個のクイーンを、どの 2 つも取り合わないように置く N クイーン問題を、マスごとの変数 $x$ で表すこと
- 同じ条件を 3 つの書き方でプログラムにすること
  - ペナルティ式、`qbpp.cons()` で宣言する制約、構造制約 `qbpp.distinct()`
- 3 つの書き方を同じ EasySolver で解き、解けるまでの時間・式を作る時間・メモリを比べること

[動画（ケーススタディ）](../VIDEO_CASE_STUDIES)の一覧に戻る

## はじめに

{% include video_seek.html t="0:00" %}

- $N\times N$ の盤に $N$ 個のクイーンを、互いに取り合わないように置く問題を、3 つの書き方でプログラムにします。1 つめはペナルティ式、2 つめは `cons()` を使う書き方、3 つめは `distinct()` を使う書き方です。
- 3 つの書き方を同じソルバーで解いて、解けるまでの時間を比べます。盤が大きくなると、`distinct()` の書き方だけが桁違いに速く解けます。

## Nクイーン問題

{% include video_seek.html t="0:47" %}

- チェスのクイーンは、縦・横・斜めに何マスでも進めて、進める先にある相手の駒を取ることができます。
- N クイーン問題は、$N\times N$ の盤に $N$ 個のクイーンを、どの 2 つも取り合わないように置く問題です。つまり、同じ行・同じ列・同じ斜めの線に 2 つのクイーンを置きません。
- 答えは、$4\times 4$ の盤で 2 通り、$8\times 8$ の盤で 92 通りです。$2\times 2$ と $3\times 3$ の盤には答えがなく、$4\times 4$ 以上の盤には必ず答えがあります。

## 変数と条件

{% include video_seek.html t="1:48" %}

- マスごとに 0 と 1 の変数を 1 つ置きます。$r$ 行 $c$ 列のマスの変数を $x_{r,c}$ と書き、$x_{r,c}=1$ ならそのマスにクイーンを置き、$0$ なら置きません。$8\times 8$ の盤では、変数は 64 個です。
- 条件は 3 種類です。各行と各列では $x$ の和が 1（クイーンがちょうど 1 つ）、斜めの線では $x$ の和が 1 以下（クイーンは多くても 1 つ）です。斜めの線は行より多く、クイーンのない線もあるので、1 以下にします。
- 右上がりの斜めの線の上では $r+c$ が、右下がりの斜めの線の上では $r-c$ が同じです。どちらの向きも斜めの線は $2N-1$ 本で、両端の 2 本は盤の角の 1 マスだけの線です。1 マスだけの線では $x$ の和は 0 か 1 なので条件はいつも満たされ、角の線を除いた $2N-3$ 本ずつに条件を付けます（$8\times 8$ の盤では 13 本ずつ）：

$$
\begin{aligned}
\sum_{c} x_{r,c} &= 1 && (0\le r\le N-1)\\
\sum_{r} x_{r,c} &= 1 && (0\le c\le N-1)\\
\sum_{r+c=k} x_{r,c} &\le 1 && (1\le k\le 2N-3)\\
\sum_{r-c=d} x_{r,c} &\le 1 && (-(N-2)\le d\le N-2)
\end{aligned}
$$

## 共通部分のプログラム

{% include video_seek.html t="3:09" %}

プログラムの前半は、3 つの書き方で同じです：

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]
```

- `n` は盤の大きさです。`qbpp.var` で $n\times n$ の変数の配列 `x` を作ります。
- `a` と `b` は、斜めの線ごとの $x$ の和を入れる式の配列で、`qbpp.expr` で長さ $2n-1$ の空の式の配列を作ります。
- 2 重のループで盤のすべてのマスを回り、マスの $x$ を右上がりの線の和 `a[r + c]` と右下がりの線の和 `b[r - c + n - 1]` に足します。$r-c$ は $-7$ から $7$ までの値をとるので、$n-1$ を足して 0 から 14 の番号にしています。
- このあと `f` を作る部分だけが、3 つの書き方で違います。`f` が 0 になる割り当てを探せば答えが見つかるように `f` を作ります。

## 書き方1：ペナルティ式

{% include video_seek.html t="4:25" %}

- 条件を満たすと 0、破ると正の値になる式を、ペナルティ式と呼びます。行の $x$ の和を $s$ とすると、行の条件 $s=1$ のペナルティ式は $(s-1)^2$ です（$s=0,1,2,3$ のとき $1,0,1,4$）。
- 斜めの線の条件 $s\le 1$ のペナルティ式は $s(s-1)$ です（$s=0,1,2,3$ のとき $0,0,2,6$）。

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.sum(qbpp.vector_sum(x, axis=1) == 1) + \
    qbpp.sum(qbpp.vector_sum(x, axis=0) == 1) + \
    qbpp.sum(a[1:-1] <= 1) + qbpp.sum(b[1:-1] <= 1)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(target_energy=0)
for r in range(n):
    print(" ".join("Q" if sol(x[r][c]) == 1 else "." for c in range(n)))
print(f"energy = {sol.energy}, terms = {f.term_count()}")
```
```
. . . Q . . . .
Q . . . . . . .
. . . . Q . . .
. . . . . . . Q
. . . . . Q . .
. . Q . . . . .
. . . . . . Q .
. Q . . . . . .
energy = 0, terms = 792
```

- `qbpp.vector_sum(x, axis=1)` は各行の和の配列で、`== 1` を付けると各行のペナルティ式の配列になります。`qbpp.sum` で要素を全部足します。`axis=0` にすると各列の和になります。
- `a[1:-1]` は `a` の最初と最後（角の線）を除いた部分です。範囲の幅が 1 なので、`<= 1` は補助の変数を使わずに $s(s-1)$ の形になります。
- `f` は 0 以上で、0 になるのは条件を全部満たすときだけです。どの条件も満たせば 0 なので、重みを付ける必要はありません。
- `search` に `target_energy=0` を渡すと、エネルギーが 0 の解が見つかったところで探索を止めます。答えは実行ごとに変わることがあります。最後の数は `f` の項の数です。

ペナルティ式の書き方の詳しい説明は[比較制約](COMPARISON)のページにあります。

## 項の数

{% include video_seek.html t="6:44" %}

- $s(s-1)$ や $(s-1)^2$ を展開すると、同じ線の上の 2 つのマスの組ごとに積の項が 1 つできます。たとえば 4 マスの線 `a[3]` からは 6 つの項ができます。
- 項の数は、マスの数に、同じ線の上の 2 マスの組の数を足したものです。$8\times 8$ の盤で 792、$100\times 100$ の盤で約 166 万、$1000\times 1000$ の盤では約 16 億 7 千万になります。
- 項の数はおよそ $N^3$ に比例して増え（約 $\frac{5}{3}N^3$）、$N$ が 10 倍になると約 1000 倍です。式を作る時間とメモリも、項の数に応じて増えます。

## 書き方2：cons()

{% include video_seek.html t="7:38" %}

ペナルティ式のプログラムの `qbpp.sum` を `qbpp.cons` に替えるだけで、違いは 4 か所です：

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.cons(qbpp.vector_sum(x, axis=1) == 1) + \
    qbpp.cons(qbpp.vector_sum(x, axis=0) == 1) + \
    qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(target_energy=0)
for r in range(n):
    print(" ".join("Q" if sol(x[r][c]) == 1 else "." for c in range(n)))
print(f"energy = {sol.energy}, violated = {f.cons(sol)}")
```
```
Q . . . . . . .
. . . . Q . . .
. . . . . . . Q
. . . . . Q . .
. . Q . . . . .
. . . . . . Q .
. Q . . . . . .
. . . Q . . . .
energy = 0, violated = 0
```

- `cons()` で囲んだ比較は、制約として扱われます。`f` の多項式の部分は空で、制約の一覧だけが入ります。ソルバーは制約を式に展開せずにそのまま受け取ります。
- エネルギーは制約ごとの違反の量の 2 乗の和で、制約を全部満たすときだけ 0 になります。`f.cons(sol)` は満たしていない制約の数です。
- 制約の数は、行の $N$ 本・列の $N$ 本・斜めの線の $2\times(2N-3)$ 本で $6N-6$ 本です（$8\times 8$ の盤で 42 本、$1000\times 1000$ の盤でも 5994 本）。盤が大きくなっても、式は大きくなりません。

$4\times 4$ の盤で `f` を `print` すると、制約が 1 行に 1 つずつ表示されます：

```python
import pyqbpp as qbpp

n = 4
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.cons(qbpp.vector_sum(x, axis=1) == 1) + \
    qbpp.cons(qbpp.vector_sum(x, axis=0) == 1) + \
    qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()
print(f)
```
```
cons(x[0][0] +x[0][1] +x[0][2] +x[0][3] == 1)
+cons(x[1][0] +x[1][1] +x[1][2] +x[1][3] == 1)
+cons(x[2][0] +x[2][1] +x[2][2] +x[2][3] == 1)
+cons(x[3][0] +x[3][1] +x[3][2] +x[3][3] == 1)
+cons(x[0][0] +x[1][0] +x[2][0] +x[3][0] == 1)
+cons(x[0][1] +x[1][1] +x[2][1] +x[3][1] == 1)
+cons(x[0][2] +x[1][2] +x[2][2] +x[3][2] == 1)
+cons(x[0][3] +x[1][3] +x[2][3] +x[3][3] == 1)
+cons(x[0][1] +x[1][0] <= 1)
+cons(x[0][2] +x[1][1] +x[2][0] <= 1)
+cons(x[0][3] +x[1][2] +x[2][1] +x[3][0] <= 1)
+cons(x[1][3] +x[2][2] +x[3][1] <= 1)
+cons(x[2][3] +x[3][2] <= 1)
+cons(x[0][2] +x[1][3] <= 1)
+cons(x[0][1] +x[1][2] +x[2][3] <= 1)
+cons(x[0][0] +x[1][1] +x[2][2] +x[3][3] <= 1)
+cons(x[1][0] +x[2][1] +x[3][2] <= 1)
+cons(x[2][0] +x[3][1] <= 1)
```

`cons()` の詳しい説明は[非線形関数とネイティブ制約](CONSTRAINTS)のページにあります。

## 書き方3：distinct()

{% include video_seek.html t="9:04" %}

行の条件と列の条件の 2 行を、`qbpp.distinct(x)` の 1 行に替えます。斜めの線の条件は `cons()` のままです：

```python
import pyqbpp as qbpp

n = 8
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.distinct(x) + qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(target_energy=0)
for r in range(n):
    print(" ".join("Q" if sol(x[r][c]) == 1 else "." for c in range(n)))
print(f"energy = {sol.energy}, violated = {f.cons(sol)}")
```
```
. . . Q . . . .
. Q . . . . . .
. . . . . . Q .
. . Q . . . . .
. . . . . Q . .
. . . . . . . Q
Q . . . . . . .
. . . . Q . . .
energy = 0, violated = 0
```

- `qbpp.distinct(x)` は、`x` の各行で 1 がちょうど 1 つで、1 になる列が行ごとにすべて違う、という条件です。つまり、各行と各列にクイーンがちょうど 1 つずつになります。
- `distinct()` の条件は重みを持たない制約で、ソルバーはこの条件を満たす割り当てだけを探索します。たとえば 2 つの行のクイーンの列を入れ替えても、各行と各列に 1 つずつのままです。列の入れ替えを繰り返して、斜めの線の重なりを減らしていきます。
- $8\times 8$ の盤の 64 個の変数の割り当ては $2^{64}$ 通り（約 1800 京通り）ですが、各行と各列に 1 つずつの置き方は $8!=40320$ 通りです。返ってくる解は、必ず各行と各列に 1 つずつになります。

$4\times 4$ の盤で `f` を `print` すると、`distinct` の行と、斜めの線の制約が並びます：

```python
import pyqbpp as qbpp

n = 4
x = qbpp.var("x", shape=(n, n))
a = qbpp.expr(shape=2 * n - 1)
b = qbpp.expr(shape=2 * n - 1)
for r in range(n):
    for c in range(n):
        a[r + c] += x[r][c]
        b[r - c + n - 1] += x[r][c]

f = qbpp.distinct(x) + qbpp.cons(a[1:-1] <= 1) + qbpp.cons(b[1:-1] <= 1)
f.simplify_as_binary()
print(f)
```
```
distinct(4 rows, 4 values)
+cons(x[0][1] +x[1][0] <= 1)
+cons(x[0][2] +x[1][1] +x[2][0] <= 1)
+cons(x[0][3] +x[1][2] +x[2][1] +x[3][0] <= 1)
+cons(x[1][3] +x[2][2] +x[3][1] <= 1)
+cons(x[2][3] +x[3][2] <= 1)
+cons(x[0][2] +x[1][3] <= 1)
+cons(x[0][1] +x[1][2] +x[2][3] <= 1)
+cons(x[0][0] +x[1][1] +x[2][2] +x[3][3] <= 1)
+cons(x[1][0] +x[2][1] +x[3][2] <= 1)
+cons(x[2][0] +x[3][1] <= 1)
```

詳しい説明は[構造制約](STRUCTURAL)と [N-Queens 問題](QUEENS)のページにあります。

## 3つを比べる

{% include video_seek.html t="10:35" %}

3 つの書き方で、盤の大きさ $N$ を変えて解けるまでの時間を測りました（中央値、秒）：

| $N$ | ペナルティ式 | `cons()` | `distinct()` |
|---|---|---|---|
| 100 | 0.088 | 0.095 | 0.0019 |
| 500 | 2.52 | 14.6 | 0.059 |
| 1000 | 49.1 | 88.8 | 0.101 |
| 2000 | — | 300 秒で解けず | 0.604 |
| 4000 | — | — | 2.40 |
| 10000 | — | — | 15.1 |

測定の条件：QUBO++ 2026.12.08・Python 3.12、EasySolver、CPU は AMD EPYC 9965（2.25 GHz・最大 3.7 GHz）の 48 コア、メモリ 754 GB。`target_energy=0`、時間の上限 300 秒（`distinct()` の $N=4000$ は 600 秒、8000 以上は 900 秒）、$N\le 2000$ は 5 回の中央値。

- ペナルティ式と `cons()` は、$N$ が大きくなると時間が急に増えます。`cons()` は $N=2000$ を 300 秒で解けませんでした。
- ペナルティ式は、式を作る時間とメモリが問題になります。$N=1000$ で、式を作るのに 56 秒・メモリ 125 GB を使いました（`cons()` は 0.8 秒・1.4 GB）。$N=2000$ では項が 133 億個になるので、測っていません。
- `distinct()` は各行と各列に 1 つずつの置き方だけを探し、残るのは斜めの線の重なりを減らすことだけなので、ほかの 2 つより桁違いに速く解けます。式を作る時間とメモリも、`cons()` と同じくらい小さくて済みます。
- 数値はこの測定での一例です。計算機や QUBO++ の版が変われば、時間も変わります。

## 大きな盤

{% include video_seek.html t="12:29" %}

- `distinct()` の書き方で、$10000\times 10000$ の盤（変数 1 億個）を解きました。プログラムは `n` の値を 10000 に変えるだけです。解が見つかるまでの時間は 15 秒でした。
- ペナルティ式で書くと、項は約 1 兆 6700 億個になります。
- 動画では、解のクイーンの位置を点で表示し、左上の部分を拡大して、どの行・どの列にもクイーンが 1 つずつ、どの斜めの線にも多くても 1 つであることを確かめます。

## まとめ

{% include video_seek.html t="13:06" %}

- ペナルティ式は、条件を 1 つの多項式にまとめる書き方です。盤が大きくなると、項の数が $N^3$ に比例して増えます。ほかの QUBO ソルバーに渡すときは、ペナルティ式の形が必要です。
- `cons()` は制約を展開せずにソルバーに渡すので、式が大きくなりません。
- `distinct()` は、各行・各列に 1 つという条件をソルバーが直接扱います。形の決まった条件は `distinct()`、ほかは `cons()` で書くと、速く解けます。
