---
last_modified: 2026-12-11
layout: default
nav_exclude: true
title: "置換行列"
nav_order: 5
lang: ja
hreflang_alt: "en/PERMUTATION"
hreflang_lang: "en"
---

# 置換行列の生成

多くの組合せ最適化問題は、最適な置換を見つけることが目的であるという意味で置換ベースです。
このような最適化問題を定式化する基本的な手法として、QUBO定式化ではバイナリ変数の行列が使用されます。

## 置換行列
$X=(x_{i,j})$ ($0\leq i,j\leq n-1$) を $n\times n$ のバイナリ値の行列とします。
行列 $X$ は、以下に示すように、すべての行とすべての列にちょうど1つの1のエントリがある場合にのみ**置換行列**と呼ばれます。

<p align="center">
  <img src="../images/matrix.svg" alt="Permutation matrix" width="50%">
</p>

**置換行列**は $n$ 個の数 $(0,1,\ldots,n-1)$ の置換を表し、$x_{i,j} = 1$ であるのは $i$ 番目の要素が $j$ である場合に限ります。
例えば、上記の置換行列は置換 $(1,3,0,2)$ を表しています。

## 置換行列のQUBO定式化
バイナリ変数行列 $X=(x_{i,j})$ ($0\leq i,j\leq n-1$) が置換行列を格納するのは、各行と各列の和が1である場合に限ります。
したがって、以下のQUBO関数は $X$ が置換行列を格納する場合にのみ最小値0を取ります：

$$
\begin{aligned}
f(X) &= \sum_{i=0}^{n-1}\left(1-\sum_{j=0}^{n-1}x_{i,j}\right)^2+\sum_{j=0}^{n-1}\left(1-\sum_{i=0}^{n-1}x_{i,j}\right)^2
\end{aligned}
$$

## 置換行列を生成するQUBO++プログラム
上記の式 $f(X)$ に基づいて、以下のようにQUBO++プログラムを設計できます：
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/exhaustive_solver.hpp>

int main() {
  auto x = qbpp::var("x", 4, 4);
  auto f = qbpp::toExpr(0);

  for (size_t i = 0; i < 4; i++) {
    auto s = qbpp::toExpr(0);
    for (size_t j = 0; j < 4; j++) {
      s += x[i][j];
    }
    f += qbpp::sqr(1 - s);
  }

  for (size_t j = 0; j < 4; j++) {
    auto s = qbpp::toExpr(0);
    for (size_t i = 0; i < 4; i++) {
      s += x[i][j];
    }
    f += qbpp::sqr(1 - s);
  }

  f.simplify_as_binary();
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sols = solver.search({{"best_energy_sols", 0}});
  for (size_t k = 0; k < sols.sols.size(); k++) {
    const auto& sol = sols.sols[k];
    std::cout << "Solution " << k << " : " << sol(x) << std::endl;
  }
}
```
{% endraw %}

このプログラムでは、**`qbpp::var("x",4,4)`**は**`x`**という名前の形状 $4\times 4$ の `Var` の配列を返します。
`x` の厳密な型は **`qbpp::Array<2, qbpp::Var>`** で、`2` は次元数、`qbpp::Var` は要素の型を表します。
`qbpp::Expr` オブジェクト**`f`**に対して、2つの二重forループが $f(X)$ の式を追加します。
Exhaustive Solverを使用して、すべての最適解が計算され**`sols`**に格納されます。
`sols` 内のすべての解が1つずつ表示されます。
ここで、`sol(x)` は `sol` における `x` の値の行列を返します。
このプログラムは以下のように24個すべての置換を出力します：
{% raw %}
```cpp
Solution 0 : {{0,0,0,1},{0,0,1,0},{0,1,0,0},{1,0,0,0}}
Solution 1 : {{0,0,1,0},{0,0,0,1},{0,1,0,0},{1,0,0,0}}
Solution 2 : {{0,0,0,1},{0,1,0,0},{0,0,1,0},{1,0,0,0}}
Solution 3 : {{0,1,0,0},{0,0,0,1},{0,0,1,0},{1,0,0,0}}
Solution 4 : {{0,0,1,0},{0,1,0,0},{0,0,0,1},{1,0,0,0}}
Solution 5 : {{0,1,0,0},{0,0,1,0},{0,0,0,1},{1,0,0,0}}
Solution 6 : {{0,0,0,1},{0,0,1,0},{1,0,0,0},{0,1,0,0}}
Solution 7 : {{0,0,1,0},{0,0,0,1},{1,0,0,0},{0,1,0,0}}
Solution 8 : {{0,0,0,1},{1,0,0,0},{0,0,1,0},{0,1,0,0}}
Solution 9 : {{1,0,0,0},{0,0,0,1},{0,0,1,0},{0,1,0,0}}
Solution 10 : {{0,0,1,0},{1,0,0,0},{0,0,0,1},{0,1,0,0}}
Solution 11 : {{1,0,0,0},{0,0,1,0},{0,0,0,1},{0,1,0,0}}
Solution 12 : {{0,0,0,1},{0,1,0,0},{1,0,0,0},{0,0,1,0}}
Solution 13 : {{0,1,0,0},{0,0,0,1},{1,0,0,0},{0,0,1,0}}
Solution 14 : {{0,0,0,1},{1,0,0,0},{0,1,0,0},{0,0,1,0}}
Solution 15 : {{1,0,0,0},{0,0,0,1},{0,1,0,0},{0,0,1,0}}
Solution 16 : {{0,1,0,0},{1,0,0,0},{0,0,0,1},{0,0,1,0}}
Solution 17 : {{1,0,0,0},{0,1,0,0},{0,0,0,1},{0,0,1,0}}
Solution 18 : {{0,0,1,0},{0,1,0,0},{1,0,0,0},{0,0,0,1}}
Solution 19 : {{0,1,0,0},{0,0,1,0},{1,0,0,0},{0,0,0,1}}
Solution 20 : {{0,0,1,0},{1,0,0,0},{0,1,0,0},{0,0,0,1}}
Solution 21 : {{1,0,0,0},{0,0,1,0},{0,1,0,0},{0,0,0,1}}
Solution 22 : {{0,1,0,0},{1,0,0,0},{0,0,1,0},{0,0,0,1}}
Solution 23 : {{1,0,0,0},{0,1,0,0},{0,0,1,0},{0,0,0,1}}
```
{% endraw %}
> **注意**
> `qbpp::var("x",4,4)` は $4\times 4$ のバイナリ変数配列を生成します。
> 各 `qbpp::Var` オブジェクトは `x[i][j]` として表され、`sol` における `x[i][j]` の値は `sol(x[i][j])` または `x[i][j](sol)` のいずれかで取得できます。


## 配列関数と演算を使った置換行列のQUBO定式化
`qbpp::vector_sum()` を使用して、バイナリ変数の行列 `x` の行方向と列方向の和を計算できます：
- **`qbpp::vector_sum(x, 1)`**: `x` の各行の和を計算し、それらの和を含むサイズ `n` の配列を返します。
- **`qbpp::vector_sum(x, 0)`**: `x` の各列の和を計算し、それらの和を含むサイズ `n` の配列を返します。

> **注意**:
> 多次元配列 `x` と軸 `k` に対して、`qbpp::vector_sum(x, k)` は軸 `k` に沿った和を計算し、次元が1つ減った多次元配列を返します。
> 2次元配列（行列）`x` の場合、軸 `1` は行方向に、軸 `0` は列方向に対応します。

スカラー-配列演算を使用して、各要素から1を引くことができます：
- **`qbpp::vector_sum(x, 1) - 1`**: 行方向の各和から1を引きます。
- **`qbpp::vector_sum(x, 0) - 1`**: 列方向の各和から1を引きます。

これら2つのサイズ `n` の配列に対して、`qbpp::sqr()` は各要素を2乗し、`qbpp::sum()` はすべての要素の和を計算します。

以下のQUBO++プログラムは、これらの配列関数と演算を使用してQUBO定式化を実装しています：
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/exhaustive_solver.hpp>

int main() {
  auto x = qbpp::var("x", 4, 4);
  auto f = qbpp::sum(qbpp::sqr(qbpp::vector_sum(x, 1) - 1)) +
           qbpp::sum(qbpp::sqr(qbpp::vector_sum(x, 0) - 1));
  f.simplify_as_binary();
  auto solver = qbpp::ExhaustiveSolver(f);
  auto sols = solver.search({{"best_energy_sols", 0}});
  for (size_t k = 0; k < sols.sols.size(); k++) {
    const auto& sol = sols.sols[k];
    const auto& row = qbpp::onehot_to_int(x(sol), 1);
    const auto& column = qbpp::onehot_to_int(x(sol), 0);
    std::cout << "Solution " << k << ": " << row << ", " << column << std::endl;
  }
}
```
{% endraw %}
このプログラムでは、`x(sol)` は `sol` における `x` に割り当てられた値の行列を返します。これは `x` と同じ形状の整数値の行列です。
`qbpp::onehot_to_int()` は軸に沿ったone-hot配列を対応する整数に変換します。
- **`qbpp::onehot_to_int(x(sol), 1)`**: 各行に対応する整数を計算し、4つの整数の配列として返します。これが置換を表します。
- **`qbpp::onehot_to_int(x(sol), 0)`**: 各列に対応する整数を返し、4つの整数の配列として返します。これが置換の逆を表します。
このプログラムはすべての置換とその逆を整数ベクトルとして以下のように出力します：
```
Solution 0: {3,2,1,0}, {3,2,1,0}
Solution 1: {2,3,1,0}, {3,2,0,1}
Solution 2: {3,1,2,0}, {3,1,2,0}
Solution 3: {1,3,2,0}, {3,0,2,1}
Solution 4: {2,1,3,0}, {3,1,0,2}
Solution 5: {1,2,3,0}, {3,0,1,2}
Solution 6: {3,2,0,1}, {2,3,1,0}
Solution 7: {2,3,0,1}, {2,3,0,1}
Solution 8: {3,0,2,1}, {1,3,2,0}
Solution 9: {0,3,2,1}, {0,3,2,1}
Solution 10: {2,0,3,1}, {1,3,0,2}
Solution 11: {0,2,3,1}, {0,3,1,2}
Solution 12: {3,1,0,2}, {2,1,3,0}
Solution 13: {1,3,0,2}, {2,0,3,1}
Solution 14: {3,0,1,2}, {1,2,3,0}
Solution 15: {0,3,1,2}, {0,2,3,1}
Solution 16: {1,0,3,2}, {1,0,3,2}
Solution 17: {0,1,3,2}, {0,1,3,2}
Solution 18: {2,1,0,3}, {2,1,0,3}
Solution 19: {1,2,0,3}, {2,0,1,3}
Solution 20: {2,0,1,3}, {1,2,0,3}
Solution 21: {0,2,1,3}, {0,2,1,3}
Solution 22: {1,0,2,3}, {1,0,2,3}
Solution 23: {0,1,2,3}, {0,1,2,3}
```

## 割当問題とそのQUBO定式化
$C = (c_{i,j})$ をサイズ $n \times n$ のコスト行列とします。
$C$ に対する**割当問題**は、総コストを最小化する置換
$p:\lbrace 0,1,\ldots, n-1\rbrace \rightarrow \lbrace 0,1,\ldots, n-1\rbrace$
を見つけることです：

$$
\begin{aligned}
 g(p) &= \sum_{i=0}^{n-1}c_{i,p(i)}
\end{aligned}
$$

この問題のQUBO定式化には、サイズ $n \times n$ の置換行列 $X = (x_{i,j})$ を使用して以下のように定義できます：

$$
\begin{aligned}
 g(X) &= \sum_{i=0}^{n-1}\sum_{j=0}^{n-1}c_{i,j}x_{i,j}
\end{aligned}
$$

明らかに、$X$ が置換 $p$ を表す場合にのみ $g(p) = g(X)$ が成り立ちます。

置換行列のQUBO定式化 $f(X)$ と総コスト $g(X)$ を組み合わせて、割当問題のQUBO定式化を得ます：

$$
\begin{aligned}
 h(X) &= P\cdot f(X)+g(X) \\
     &=P\left(\sum_{i=0}^{n-1}\left(1-\sum_{j=0}^{n-1}x_{i,j}\right)^2+\sum_{j=0}^{n-1}\left(1-\sum_{i=0}^{n-1}x_{i,j}\right)^2\right)+\sum_{i=0}^{n-1}\sum_{j=0}^{n-1}c_{i,j}x_{i,j}
\end{aligned}
$$

ここで、$P$ は $f(X)$ にエンコードされた置換制約を優先するための十分に大きな正の定数です。

## 割当問題のQUBO++プログラム
これで割当問題のQUBO++プログラムを設計する準備が整いました。
このプログラムでは、サイズ $4\times4$ の固定行列 $C$ が整数定数の配列として与えられます。
`qbpp::array({...})` は入れ子の初期化子リストから整数定数配列を構築します。形状はリストの入れ子の深さから自動判定され（リストのリストなら 2 次元配列になる）、ここでは $4\times4$ の `Array<2, coeff_t>` が生成されます。
$f(X)$ と $g(X)$ の式は配列関数と演算を使用して定義されます。
ここで、`qbpp::vector_sum(x, 1) == 1` は等式が満たされた場合に最小値0を取るQUBO式の配列を返します。
実際には、`qbpp::sqr(qbpp::vector_sum(x, 1) - 1)` と同じQUBO式を返します。
また、`c * x` は `c` と `x` の要素ごとの積を計算して得られる行列を返すため、`qbpp::sum(c * x)` は `g(X)` を返します。

{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  auto c = qbpp::array({{58, 73, 91, 44}, {62, 15, 87, 39}, {78, 56, 23, 94}, {11, 85, 68, 72}});
  auto x = qbpp::var("x", 4, 4);
  auto f = qbpp::sum(qbpp::vector_sum(x, 1) == 1) +
           qbpp::sum(qbpp::vector_sum(x, 0) == 1);
  auto g = qbpp::sum(c * x);
  auto h = 1000 * f + g;
  h.simplify_as_binary();

  auto solver = qbpp::EasySolver(h);
  auto sol = solver.search({{"time_limit", 1.0}});
  std::cout << "sol = " << sol << std::endl;
  auto result = qbpp::onehot_to_int(x(sol), 1);
  std::cout << "Result : " << result << std::endl;
  for (size_t i = 0; i < result.size(); ++i) {
    std::cout << "c[" << i << "][" << result[i] << "] = " << c[i][result[i]]
              << std::endl;
  }
}
```
{% endraw %}

Easy Solverを使用して `h` の解を求めます。
`h` に対するEasy Solverオブジェクト `solver` について、`search()` に {% raw %}`{{"time_limit", 1.0}}`{% endraw %} を渡して解の探索の制限時間を1.0秒に設定します。
得られた置換は `result` に格納され、選択された `c[i][j]` の値が順に出力されます。
このプログラムの出力は以下のとおりです：

{% raw %}
```
sol = 93:{{x[0][0],0},{x[0][1],0},{x[0][2],0},{x[0][3],1},{x[1][0],0},{x[1][1],1},{x[1][2],0},{x[1][3],0},{x[2][0],0},{x[2][1],0},{x[2][2],1},{x[2][3],0},{x[3][0],1},{x[3][1],0},{x[3][2],0},{x[3][3],0}}
Result : {3,1,2,0}
c[0][3] = 44
c[1][1] = 15
c[2][2] = 23
c[3][0] = 11
```
{% endraw %}
> **注意**
> 式 `f` と整数 `m` に対して、`f == m` は式 `qbpp::sqr(f - m)` を返します。
> これは等式 `f == m` が満たされる場合にのみ最小値0を取ります。

## ネイティブ制約 `cons()` による割当問題の記述

上のプログラムでは、置換制約 `f` を重み1000のペナルティ式として目的関数に加えました。
QUBO++ では、行と列の one-hot 制約を `qbpp::cons()` で囲んで**制約であることを明示**できます:

{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  auto c = qbpp::array({{58, 73, 91, 44}, {62, 15, 87, 39}, {78, 56, 23, 94}, {11, 85, 68, 72}});
  auto x = qbpp::var("x", 4, 4);
  auto g = qbpp::sum(c * x);
  auto h = g + 1000 * (qbpp::cons(qbpp::vector_sum(x, 1) == 1) +
                       qbpp::cons(qbpp::vector_sum(x, 0) == 1));
  h.simplify_as_binary();

  auto solver = qbpp::EasySolver(h);
  auto sol = solver.search({{"time_limit", 1.0}});
  auto result = qbpp::onehot_to_int(x(sol), 1);
  std::cout << "Result : " << result << std::endl;
  std::cout << "violated constraints = " << h.cons(sol) << std::endl;
  for (size_t i = 0; i < result.size(); ++i) {
    std::cout << "c[" << i << "][" << result[i] << "] = " << c[i][result[i]]
              << std::endl;
  }
}
```
{% endraw %}

配列の比較 `qbpp::vector_sum(x, 1) == 1` を `qbpp::cons()` で囲むと、
**要素ごと**（ここでは行ごと・列ごと）**に1本の制約**として宣言されます。
宣言された制約は**制約として特別に処理**され、バンドルされたソルバーは
制約を満たす置換行列を効率よく探索します。
`h.cons(sol)` は解 `sol` で違反している制約の本数を返します（0 なら `x` は置換行列）。
このプログラムの出力は以下のとおりです:

```
Result : {3,1,2,0}
violated constraints = 0
c[0][3] = 44
c[1][1] = 15
c[2][2] = 23
c[3][0] = 11
```

`cons()` の詳しい使い方は[ネイティブ制約](CONSTRAINTS)をご覧ください。

## 構造制約 `distinct()` による割当問題の記述

置換行列であるという条件は、QUBO++ の[構造制約](STRUCTURAL) `qbpp::distinct(x)` でも書けます。
`qbpp::distinct(x)` は、「`x` の各行でちょうど 1 つの変数が 1 になり、1 になる列が行ごとに異なる」という条件で、
$n\times n$ の `x` では `x` が置換行列であることと同じです。
構造制約は重みのない制約なので、ペナルティの重みを決める必要はありません。
ソルバーは置換行列だけを探索するので、得られる `x` は必ず置換行列で、エネルギーは総コスト $g(X)$ です:

{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  auto c = qbpp::array({{58, 73, 91, 44}, {62, 15, 87, 39}, {78, 56, 23, 94}, {11, 85, 68, 72}});
  auto x = qbpp::var("x", 4, 4);
  auto h = qbpp::sum(c * x) + qbpp::distinct(x);
  h.simplify_as_binary();

  auto solver = qbpp::EasySolver(h);
  auto sol = solver.search({{"time_limit", 1.0}});
  auto result = qbpp::onehot_to_int(x(sol), 1);
  std::cout << "Result : " << result << std::endl;
  std::cout << "total cost = " << sol.energy() << std::endl;
  for (size_t i = 0; i < result.size(); ++i) {
    std::cout << "c[" << i << "][" << result[i] << "] = " << c[i][result[i]]
              << std::endl;
  }
}
```
{% endraw %}

このプログラムの出力は以下のとおりです:

```
Result : {3,1,2,0}
total cost = 93
c[0][3] = 44
c[1][1] = 15
c[2][2] = 23
c[3][0] = 11
```

構造制約は EasySolver と ABS3Solver で使えます。ExhaustiveSolver は構造制約に対応していません。
`distinct()` の詳しい使い方は[構造制約](STRUCTURAL)をご覧ください。
