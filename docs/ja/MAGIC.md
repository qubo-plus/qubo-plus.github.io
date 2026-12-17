---
last_modified: 2026-11-20
layout: default
nav_exclude: true
title: "魔方陣"
nav_order: 40
lang: ja
hreflang_alt: "en/MAGIC"
hreflang_lang: "en"
---

# 魔方陣

3x3の魔方陣とは、1から9までの各整数をちょうど1回ずつ含む3x3の行列であり、すべての行、すべての列、および2つの対角線の和が15になるものです。
以下に例を示します:
```
8 1 6
3 5 7
4 9 2
```

## 魔方陣を求めるための定式化
3x3の魔方陣 $S=(s_{i,j})$ ($0\leq i,j\leq 2$) を求める問題を、ワンホット符号化を用いて定式化します。
バイナリ変数 $x_{i,j,k}$ ($0\leq i,j\leq 2, 0\leq k\leq 8$) を導入します。ここで:

$$
\begin{aligned}
x_{i,j,k}=1 &\Longleftrightarrow & s_{i,j}=k+1
\end{aligned}
$$

したがって、$X=(x_{i,j,k})$ は $3\times 3\times 9$ のバイナリ配列です。
以下の4つの制約を課します。

1. ワンホット制約（各セルに1つの値）:
各セル $(i,j)$ について、$x_{i,j,0}, x_{i,j,1}, \ldots,x _{i,j,8}$ のうちちょうど1つが1でなければなりません:

$$
\begin{aligned}
c_1(i,j): & \sum_{k=0}^8 x _{i,j,k}=1 & (0\leq i,j\leq 2)
\end{aligned}
$$

2. 各値 $k+1$ はちょうど1つのセルに現れなければなりません:

$$
\begin{aligned}
c_2(k): & \sum_{i=0}^2\sum_{j=0}^2x _{i,j,k}=1 & (0\leq k\leq 8)
\end{aligned}
$$

3. 各行および各列の和は15でなければなりません:
$$
\begin{aligned}
c_3(i): & \sum_{j=0}^2\sum_{k=0}^8  (k+1)x _{i,j,k} = 15  &(0\leq i\leq 2)\\
c_3(j): & \sum_{i=0}^2\sum_{k=0}^8 (k+1)x _{i,j,k} = 15 &(0\leq j\leq 2)
\end{aligned}
$$

4. 対角線と反対角線の和
2つの対角線の和も15でなければなりません:
$$
\begin{aligned}
c_4: &  \sum_{k=0}^8 (k+1) (x_{0,0,k}+x_{1,1,k}+x_{2,2,k}) = 15 \\
c_4:  & \sum_{k=0}^8 (k+1) (x_{0,2,k}+x_{1,1,k}+x_{2,0,k}) = 15
\end{aligned}
$$

すべての制約が満たされたとき、割り当て $X=(x_{i,j,k})$ は有効な3x3の魔方陣を表します。

## 魔方陣のためのQUBO++プログラム
以下のQUBO++プログラムは、これらの制約を実装し、魔方陣を求めます:
{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  auto x = qbpp::var("x", 3, 3, 9);

  auto c1 = qbpp::cons(qbpp::vector_sum(x) == 1);

  auto temp = qbpp::expr(9);
  for (size_t i = 0; i < 3; ++i)
    for (size_t j = 0; j < 3; ++j)
      for (size_t k = 0; k < 9; ++k) {
        temp[k] += x[i][j][k];
      }
  auto c2 = qbpp::cons(temp == 1);

  auto row = qbpp::expr(3);
  auto column = qbpp::expr(3);
  for (size_t i = 0; i < 3; ++i)
    for (size_t j = 0; j < 3; ++j)
      for (size_t k = 0; k < 9; ++k) {
        row[i] += (k + 1) * x[i][j][k];
        column[j] += (k + 1) * x[i][j][k];
      }
  auto c3 = qbpp::cons(row == 15) + qbpp::cons(column == 15);

  auto diag = qbpp::toExpr(0);
  for (size_t k = 0; k < 9; ++k)
    diag += (k + 1) * (x[0][0][k] + x[1][1][k] + x[2][2][k]);
  auto anti_diag = qbpp::toExpr(0);
  for (size_t k = 0; k < 9; ++k)
    anti_diag += (k + 1) * (x[0][2][k] + x[1][1][k] + x[2][0][k]);
  auto c4 = qbpp::cons(diag == 15) + qbpp::cons(anti_diag == 15);

  auto f = c1 + c2 + c3 + c4;
  f.simplify_as_binary();

  auto solver = qbpp::EasySolver(f);
  auto sol = solver.search({{"target_energy", 0}});
  auto result = qbpp::onehot_to_int(sol(x));
  for (size_t i = 0; i < 3; ++i) {
    for (size_t j = 0; j < 3; ++j) {
      std::cout << result[i][j] + 1 << " ";
    }
    std::cout << std::endl;
  }
}
```
{% endraw %}
このプログラムでは、$3\times 3\times9$ のバイナリ変数配列 `x` を定義しています。
次に、4種類の制約 `c1`、`c2`、`c3`、`c4` を [`qbpp::cons()`](CONSTRAINTS) で宣言し、それらを `f` にまとめます。
`qbpp::cons()` に制約の配列を渡すと、配列のすべての制約がまとめて宣言されます。
式 `f` は、すべての制約が満たされたときに最小エネルギー0を達成します。

`f` に対するEasy Solverオブジェクト solver を作成し、目標エネルギーを0に設定することで、エネルギーが0以下で、かつすべての制約を満たす解が見つかり次第、探索が終了します。
返された解は `sol` に格納されます。
最後に、`qbpp::onehot_to_int()` を使用してワンホット表現を整数に変換します。この関数は $\lbrace0,1, \ldots, 8\rbrace$ の整数からなる $3\times 3$ の配列を返します。各要素に $1$ を加えて結果の方陣を出力します。

このプログラムは以下の出力を生成します:
```
8 1 6
3 5 7
4 9 2
```

## 変数の部分固定
左上のセルに値2が割り当てられた解を求めたいとします。
ワンホット符号化では、値2は $k=1$ に対応するため、次のように固定します:

$$
\begin{aligned}
 x_{0,0,k} &=1 & {\rm if\,\,} k=1\\
 x_{0,0,k} &=0 & {\rm if\,\,} k\neq 1
\end{aligned}
$$

さらに、制約 $c_2$ により各数 $k+1$ はちょうど1回だけ出現するため、固定することで他のセルが値2を取れなくなります。
したがって、次のようにも固定できます:

$$
\begin{aligned}
 x_{i,j,1} &=0 & {\rm if\,\,} (i,j)\neq (0,0)\\
\end{aligned}
$$

これらの固定割り当てにより、残りのバイナリ変数の数が減少し、局所探索ベースのソルバーにとって有利になることが多いです。

## 変数の部分固定を用いた魔方陣のQUBO++プログラム
上記のプログラムを以下のように修正します:
{% raw %}
```cpp
  qbpp::MapList ml;
  for (size_t k = 0; k < 9; ++k) {
    if (k == 1)
      ml.push_back({x[0][0][k], 1});
    else
      ml.push_back({x[0][0][k], 0});
  }

  for (size_t i = 0; i < 3; ++i)
    for (size_t j = 0; j < 3; ++j) {
      if (!(i == 0 && j == 0)) {
        ml.push_back({x[i][j][1], 0});
      }
    }

  auto g = qbpp::replace(f, ml);
  g.simplify_as_binary();

  auto solver = qbpp::EasySolver(g);
  auto sol = solver.search({{"target_energy", 0}});

  auto full_sol = qbpp::Sol(f).set(sol, ml);
  auto result = qbpp::onehot_to_int(full_sol(x));
  for (size_t i = 0; i < 3; ++i) {
    for (size_t j = 0; j < 3; ++j) {
      std::cout << result[i][j] + 1 << " ";
    }
    std::cout << std::endl;
  }
```
{% endraw %}

このコードでは、`qbpp::MapList` オブジェクト `ml` を作成し、`push_back()` を使用して固定割り当てを追加しています。
次に、`qbpp::replace(f, ml)` を呼び出して固定値を代入し、元の `f` を変更せずに新しい式 `g` を生成します。
`ml` に含まれる変数は `g` から消えます。
Easy Solverを `g` に適用し、解 `sol` にはそれらの固定変数は含まれません。
最後に、`qbpp::Sol(f).set(sol, ml)` で `sol` の値と `ml` の固定値をまとめて、`f` の完全な解を作ります。
得られた `full_sol` は完全な魔方陣を表します。

このプログラムは以下の出力を生成します:
```
2 7 6
9 5 1
4 3 8
```
左上のセルが意図通り2であることが確認できます。

## `einsum` を使った簡潔な制約構築

上のプログラムでは制約 `c2`、`c3`、`c4` を 3 重 for ループで構築していますが、
これらはいずれも $3 \times 3 \times 9$ の二値配列 `x` に対するテンソル縮約
そのものなので、[`qbpp::einsum`](EINSUM) を使えば各制約を 1 行で書けます:

{% raw %}
```cpp
  auto vals = qbpp::array({1, 2, 3, 4, 5, 6, 7, 8, 9});

  // c2: 各値 k がちょうど 1 回現れる. temp[k] = Σ_{i,j} x[i,j,k]
  auto c2 = qbpp::cons(qbpp::einsum<1>("ijk->k", x) == 1);

  // c3: row[i] = Σ_{j,k} (k+1) x[i,j,k]、column[j] = Σ_{i,k} (k+1) x[i,j,k]
  auto row    = qbpp::einsum<1>("k,ijk->i", vals, x);
  auto column = qbpp::einsum<1>("k,ijk->j", vals, x);
  auto c3     = qbpp::cons(row == 15) + qbpp::cons(column == 15);

  // c4: 対角線 Σ_k (k+1) Σ_i x[i,i,k]   — "ii" で軸 0 と軸 1 を結合
  auto diag      = qbpp::einsum<0>("k,iik->", vals, x);

  // 反対角線: 同じパターンだが軸 1 を反転する必要がある.
  // slice と concat で反転 — 単一要素スライスは軸を size 1 で残すので、
  // 軸 1 で順番を入れ替えて concat すれば 3×3×9 の反転配列ができる.
  auto x_flip = qbpp::concat(
      qbpp::concat(x(qbpp::all, qbpp::slice(2), qbpp::all),
                   x(qbpp::all, qbpp::slice(1), qbpp::all), 1),
      x(qbpp::all, qbpp::slice(0), qbpp::all), 1);
  auto anti_diag = qbpp::einsum<0>("k,iik->", vals, x_flip);
  auto c4 = qbpp::cons(diag == 15) + qbpp::cons(anti_diag == 15);
```
{% endraw %}

各 subscript の読み方:

- **`"ijk->k"`**（c2）— `i` と `j` を縮約、`k` を残す。
- **`"k,ijk->i"`**（row）— `vals`（軸 `k`）と `x`（軸 `i, j, k`）の間で `j, k` を縮約、`i` を残す。
- **`"k,ijk->j"`**（column）— row と同じだが `j` を残す。
- **`"k,iik->"`**（対角線）— `x` 内で `ii` のラベル繰り返しが軸 0 と軸 1 を結合し（`x[i,i,k]`）、結果はスカラー（`k` と対角の `i` 両方を縮約）。

反対角は `x[i, n-1-i, k]` が必要で、これは einsum の subscript で直接表現
できないため、まず [`slice` と `concat`](SLICE_CONCAT) で `x` の軸 1 を
反転します。その後は同じ `"k,iik->"` パターンで反対角和が得られます。

得られる式は for ループ版と同じですが、各制約が数式定義そのまま
の 1 行で書けます。サイズが大きい場合は `einsum` 内部でマルチスレッド並列に
式が構築されるため高速です。

## 構造制約 `distinct()` を使う定式化
制約 1 と 2（各マスに 1 つの値、各値はちょうど 1 つのマス）は、QUBO++ の[構造制約](STRUCTURAL) `qbpp::distinct(x)` でまとめて書けます。
`qbpp::distinct(x)` の `x` は 2 次元の配列で、「各行でちょうど 1 つの変数が 1 になり、1 になる列が行ごとに異なる」という条件です。
そこで、9 つのマスを行、9 つの値を列とする $9\times 9$ のバイナリ変数配列 `x` を使い、`x[3*i+j][k]` が $x_{i,j,k}$ を表すようにします。
各マスの数 $s_{i,j}=\sum_k (k+1)\,x_{i,j,k}$ を式の配列 `s` に作れば、制約 3 と 4 は `s` の和で書けます:

{% raw %}
```cpp
#include <qbpp/qbpp.hpp>
#include <qbpp/easy_solver.hpp>

int main() {
  auto x = qbpp::var("x", 9, 9);

  auto s = qbpp::expr(3, 3);
  for (size_t i = 0; i < 3; ++i)
    for (size_t j = 0; j < 3; ++j)
      for (size_t k = 0; k < 9; ++k) s[i][j] += (k + 1) * x[3 * i + j][k];

  auto f = qbpp::distinct(x);
  for (size_t i = 0; i < 3; ++i) {
    f += qbpp::cons(s[i][0] + s[i][1] + s[i][2] == 15);
    f += qbpp::cons(s[0][i] + s[1][i] + s[2][i] == 15);
  }
  f += qbpp::cons(s[0][0] + s[1][1] + s[2][2] == 15);
  f += qbpp::cons(s[0][2] + s[1][1] + s[2][0] == 15);
  f.simplify_as_binary();

  auto solver = qbpp::EasySolver(f);
  auto sol = solver.search({{"target_energy", 0}});
  for (size_t i = 0; i < 3; ++i) {
    for (size_t j = 0; j < 3; ++j) {
      std::cout << s[i][j](sol) << " ";
    }
    std::cout << std::endl;
  }
}
```
{% endraw %}

`qbpp::distinct(x)` は重みのない制約で、ソルバーは各マスに 1〜9 の異なる数が入っている配置だけを探索し、行・列・対角線の和の条件を満たす配置を探します。
答えの各マスの数は、`s` の要素を解で評価して求めます。
このプログラムの出力の例は以下のとおりです（回転と裏返しで移り合う 8 個の魔方陣のどれが得られるかは、実行するたびに変わります）:
```
4 9 2
3 5 7
8 1 6
```
構造制約は EasySolver と ABS3Solver で使えます（MIP ソルバーへの渡し方は[構造制約](STRUCTURAL#ソルバーごとの対応)の表を参照）。ExhaustiveSolver は構造制約に対応していません。
