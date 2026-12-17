---
last_modified: 2026-11-20
layout: default
nav_exclude: true
title: "魔方陣"
nav_order: 80
lang: ja
hreflang_alt: "en/python/MAGIC"
hreflang_lang: "en"
---

# 魔方陣
3x3の魔方陣とは、1から9までの各整数をちょうど1回ずつ含み、すべての行、列、および2つの対角線の和が15となる3x3の行列です。
以下に例を示します：
```
8 1 6
3 5 7
4 9 2
```

## 魔方陣を求めるための定式化
one-hotエンコーディングを用いて、3x3の魔方陣 $S=(s_{i,j})$（$0\leq i,j\leq 2$）を求める問題を定式化します。
バイナリ変数 $x_{i,j,k}$（$0\leq i,j\leq 2, 0\leq k\leq 8$）を導入します：

$$
\begin{aligned}
x_{i,j,k}=1 &\Longleftrightarrow & s_{i,j}=k+1
\end{aligned}
$$

したがって、$X=(x_{i,j,k})$ は $3\times 3\times 9$ のバイナリ配列です。
以下の4つの制約を課します。

1. one-hot制約（各セルに1つの値）：
各セル $(i,j)$ について、$x_{i,j,0}, x_{i,j,1}, \ldots,x _{i,j,8}$ のうちちょうど1つが1でなければなりません：

$$
\begin{aligned}
c_1(i,j): & \sum_{k=0}^8 x _{i,j,k}=1 & (0\leq i,j\leq 2)
\end{aligned}
$$

2. 各値 $k+1$ はちょうど1つのセルに現れなければなりません：

$$
\begin{aligned}
c_2(k): & \sum_{i=0}^2\sum_{j=0}^2x _{i,j,k}=1 & (0\leq k\leq 8)
\end{aligned}
$$

3. 各行と各列の和は15でなければなりません：
$$
\begin{aligned}
c_3(i): & \sum_{j=0}^2\sum_{k=0}^8  (k+1)x _{i,j,k} = 15  &(0\leq i\leq 2)\\
c_3(j): & \sum_{i=0}^2\sum_{k=0}^8 (k+1)x _{i,j,k} = 15 &(0\leq j\leq 2)
\end{aligned}
$$

4. 対角線と反対角線の和
2つの対角線の和も15でなければなりません：
$$
\begin{aligned}
c_4: &  \sum_{k=0}^8 (k+1) (x_{0,0,k}+x_{1,1,k}+x_{2,2,k}) = 15 \\
c_4:  & \sum_{k=0}^8 (k+1) (x_{0,2,k}+x_{1,1,k}+x_{2,0,k}) = 15
\end{aligned}
$$

すべての制約が満たされたとき、割り当て $X=(x_{i,j,k})$ は有効な3x3の魔方陣を表します。

## 魔方陣のPyQBPPプログラム
以下のPyQBPPプログラムはこれらの制約を実装し、魔方陣を求めます：
```python
import pyqbpp as qbpp

x = qbpp.var("x", shape=(3, 3, 9))

c1 = qbpp.cons(qbpp.vector_sum(x) == 1)

temp = qbpp.expr(shape=9)
for i in range(3):
    for j in range(3):
        for k in range(9):
            temp[k] += x[i][j][k]
c2 = qbpp.cons(temp == 1)

row = qbpp.expr(shape=3)
column = qbpp.expr(shape=3)
for i in range(3):
    for j in range(3):
        for k in range(9):
            row[i] += (k + 1) * x[i][j][k]
            column[j] += (k + 1) * x[i][j][k]
c3 = qbpp.cons(row == 15) + qbpp.cons(column == 15)

diag = 0
for k in range(9):
    diag += (k + 1) * (x[0][0][k] + x[1][1][k] + x[2][2][k])
anti_diag = 0
for k in range(9):
    anti_diag += (k + 1) * (x[0][2][k] + x[1][1][k] + x[2][0][k])
c4 = qbpp.cons(diag == 15) + qbpp.cons(anti_diag == 15)

f = c1 + c2 + c3 + c4
f.simplify_as_binary()

solver = qbpp.EasySolver(f)
sol = solver.search(target_energy=0)
for i in range(3):
    for j in range(3):
        val = next(k for k in range(9) if sol(x[i][j][k]) == 1)
        print(val + 1, end=" ")
    print()
```
このプログラムでは、$3\times 3\times9$ のバイナリ変数配列 `x` を定義します。
次に、4種類の制約 `c1`、`c2`、`c3`、`c4` を [`qbpp.cons()`](CONSTRAINTS) で宣言し、それらを `f` にまとめます。
`qbpp.cons()` に制約の配列を渡すと、配列のすべての制約がまとめて宣言されます。
式 `f` はすべての制約が満たされたとき最小エネルギー0を達成します。

`f` に対するEasy Solverオブジェクト `solver` を作成し、`search()` に `target_energy=0` を渡します。これにより、エネルギーが0以下で、かつすべての制約を満たす解が見つかり次第、探索が終了します。
得られたone-hotエンコーディングは、`sol(x[i][j][k]) == 1` となるインデックス `k` を見つけることでデコードされます。

このプログラムの出力は以下の通りです：
```
8 1 6
3 5 7
4 9 2
```

## 変数の部分的固定
左上のセルに値2を割り当てた解を求めたいとします。
one-hotエンコーディングでは、値2は $k=1$ に対応するため、以下を固定します：

$$
\begin{aligned}
 x_{0,0,k} &=1 & {\rm if\,\,} k=1\\
 x_{0,0,k} &=0 & {\rm if\,\,} k\neq 1
\end{aligned}
$$

さらに、制約 $c_2$ が各数 $k+1$ がちょうど1回現れることを強制するため、この固定は他のどのセルも値2を取れないことを直ちに意味します。
したがって、以下も固定できます：

$$
\begin{aligned}
 x_{i,j,1} &=0 & {\rm if\,\,} (i,j)\neq (0,0)\\
\end{aligned}
$$

これらの固定された割り当ては残りのバイナリ変数の数を減らし、局所探索ベースのソルバーにとって有益な場合が多いです。

## 変数を部分的に固定した魔方陣のPyQBPPプログラム
上記のプログラムを以下のように修正します：
```python
import pyqbpp as qbpp

x = qbpp.var("x", shape=(3, 3, 9))

c1 = qbpp.cons(qbpp.vector_sum(x) == 1)

temp = qbpp.expr(shape=9)
for i in range(3):
    for j in range(3):
        for k in range(9):
            temp[k] += x[i][j][k]
c2 = qbpp.cons(temp == 1)

row = qbpp.expr(shape=3)
column = qbpp.expr(shape=3)
for i in range(3):
    for j in range(3):
        for k in range(9):
            row[i] += (k + 1) * x[i][j][k]
            column[j] += (k + 1) * x[i][j][k]
c3 = qbpp.cons(row == 15) + qbpp.cons(column == 15)

diag = 0
for k in range(9):
    diag += (k + 1) * (x[0][0][k] + x[1][1][k] + x[2][2][k])
anti_diag = 0
for k in range(9):
    anti_diag += (k + 1) * (x[0][2][k] + x[1][1][k] + x[2][0][k])
c4 = qbpp.cons(diag == 15) + qbpp.cons(anti_diag == 15)

f = c1 + c2 + c3 + c4
f.simplify_as_binary()

ml = {x[0][0][k]: 1 if k == 1 else 0 for k in range(9)}
ml.update({x[i][j][1]: 0 for i in range(3) for j in range(3) if not (i == 0 and j == 0)})

g = qbpp.replace(f, ml)
g.simplify_as_binary()

solver = qbpp.EasySolver(g)
sol = solver.search(target_energy=0)
full_sol = qbpp.Sol(f).set(sol, ml)

for i in range(3):
    for j in range(3):
        val = next(k for k in range(9) if full_sol(x[i][j][k]) == 1)
        print(val + 1, end=" ")
    print()
```

このコードでは、固定された割り当てを含む辞書 `ml` を作成します。
次に、元の式 `f` に対する解オブジェクト `full_sol` を作成します。
`replace(f, ml)` を呼び出すと、固定された値が `f` に代入され、`ml` に含まれる変数は `g` から消えます。
その結果、ソルバーが返す解 `sol` にはそれらの固定された変数が含まれません。
最後に、`set()` を使って `sol` と `ml` を `full_sol` にマージすることで、完全な割り当てを再構築します。
再構築された解 `full_sol` は完全な魔方陣を表します。

このプログラムの出力は以下の通りです：
```
2 7 6
9 5 1
4 3 8
```
意図通り、左上のセルが2であることを確認できます。

## `einsum` を使った簡潔な制約構築

上のプログラムでは制約 `c2`、`c3`、`c4` を 3 重 for ループで構築していますが、
これらはいずれも $3 \times 3 \times 9$ の二値配列 `x` に対するテンソル縮約
そのものなので、[`qbpp.einsum`](EINSUM) を使えば各制約を 1 行で書けます:

```python
vals = qbpp.array([1, 2, 3, 4, 5, 6, 7, 8, 9])

# c2: 各値 k がちょうど 1 回現れる. temp[k] = Σ_{i,j} x[i,j,k]
c2 = qbpp.cons(qbpp.einsum("ijk->k", x) == 1)

# c3: row[i] = Σ_{j,k} (k+1) x[i,j,k]、column[j] = Σ_{i,k} (k+1) x[i,j,k]
row    = qbpp.einsum("k,ijk->i", vals, x)
column = qbpp.einsum("k,ijk->j", vals, x)
c3 = qbpp.cons(row    == 15) + \
     qbpp.cons(column == 15)

# c4: 対角線 Σ_k (k+1) Σ_i x[i,i,k]  — "ii" で軸 0 と軸 1 を結合
diag = qbpp.einsum("k,iik->", vals, x)

# 反対角線: 同じパターンだが軸 1 を反転する必要がある。
# スライスと concat で x を軸 1 に沿って反転する。
x_flip = qbpp.concat([x[:, 2:3, :], x[:, 1:2, :], x[:, 0:1, :]], axis=1)
anti_diag = qbpp.einsum("k,iik->", vals, x_flip)
c4 = qbpp.cons(diag == 15) + qbpp.cons(anti_diag == 15)
```

各 subscript の読み方:

- **`"ijk->k"`**（c2）— `i` と `j` を縮約、`k` を残す。
- **`"k,ijk->i"`**（row）— `vals`（軸 `k`）と `x`（軸 `i, j, k`）の間で `j, k` を縮約、`i` を残す。
- **`"k,ijk->j"`**（column）— row と同じだが `j` を残す。
- **`"k,iik->"`**（対角線）— `x` 内で `ii` のラベル繰り返しが軸 0 と軸 1 を結合し（`x[i,i,k]`）、結果はスカラー（`k` と対角の `i` 両方を縮約）。

反対角は `x[i, n-1-i, k]` が必要で、これは einsum の subscript で直接表現
できないため、Python のスライス構文（`x[:, 2:3, :]`、`x[:, 1:2, :]`、
`x[:, 0:1, :]` — 単一要素スライスは軸を残します）と
`qbpp.concat(..., axis=1)` で `x` の軸 1 を反転します。その後は同じ
`"k,iik->"` パターンで反対角和が得られます。

得られる式は for ループ版と同じですが、各制約が数式定義そのまま
の 1 行で書けます。サイズが大きい場合は、`einsum` の処理が C++
バックエンド内でマルチスレッド実行されるため、for ループ版のように 1 反復ごとに
Python から QUBO++ を呼び出すオーバーヘッドがなく、大幅に高速になります。

## 構造制約 `distinct()` を使う定式化
制約 1 と 2（各マスに 1 つの値、各値はちょうど 1 つのマス）は、QUBO++ の[構造制約](STRUCTURAL) `qbpp.distinct(x)` でまとめて書けます。
`qbpp.distinct(x)` の `x` は 2 次元の配列で、「各行でちょうど 1 つの変数が 1 になり、1 になる列が行ごとに異なる」という条件です。
そこで、9 つのマスを行、9 つの値を列とする $9\times 9$ のバイナリ変数配列 `x` を使い、`x[3*i+j][k]` が $x_{i,j,k}$ を表すようにします。
各マスの数 $s_{i,j}=\sum_k (k+1)\,x_{i,j,k}$ を式のリスト `s` に作れば、制約 3 と 4 は `s` の和で書けます:

{% raw %}
```python
import pyqbpp as qbpp

x = qbpp.var("x", shape=(9, 9))

s = [[0] * 3 for _ in range(3)]
for i in range(3):
    for j in range(3):
        for k in range(9):
            s[i][j] += (k + 1) * x[3 * i + j][k]

f = qbpp.distinct(x)
for i in range(3):
    f += qbpp.cons(s[i][0] + s[i][1] + s[i][2] == 15)
    f += qbpp.cons(s[0][i] + s[1][i] + s[2][i] == 15)
f += qbpp.cons(s[0][0] + s[1][1] + s[2][2] == 15)
f += qbpp.cons(s[0][2] + s[1][1] + s[2][0] == 15)
f.simplify_as_binary()

solver = qbpp.EasySolver(f)
sol = solver.search(target_energy=0)
for i in range(3):
    for j in range(3):
        print(sol(s[i][j]), end=" ")
    print()
```
{% endraw %}

`qbpp.distinct(x)` は重みのない制約で、ソルバーは各マスに 1〜9 の異なる数が入っている配置だけを探索し、行・列・対角線の和の条件を満たす配置を探します。
答えの各マスの数は、`s` の要素を解で評価して求めます。
このプログラムの出力の例は以下のとおりです（回転と裏返しで移り合う 8 個の魔方陣のどれが得られるかは、実行するたびに変わります）:
```
4 9 2
3 5 7
8 1 6
```
構造制約は EasySolver と ABS3Solver で使えます（MIP ソルバーへの渡し方は[構造制約](STRUCTURAL#ソルバーごとの対応)の表を参照）。ExhaustiveSolver は構造制約に対応していません。
