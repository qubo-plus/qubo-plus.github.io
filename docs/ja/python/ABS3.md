---
last_modified: 2026-11-20
layout: default
nav_exclude: true
title: "ABS3 Solver"
nav_order: 21
lang: ja
hreflang_alt: "en/python/ABS3"
hreflang_lang: "en"
---

# ABS3 Solverの使い方
ABS3 Solverを使用して式 `f` を解くには、以下の2つのステップで行います:
1. 式 `f` に対して **`ABS3Solver`** オブジェクトを作成する。
2. キーワード引数を指定して **`search()`** メソッドを呼び出し、得られた解を取得する。

## ABS3 Solverを使用したLABS問題の求解
以下のプログラムは、ABS3 Solverを使用して **Low Autocorrelation Binary Sequence (LABS)** 問題を解きます:
```python
import pyqbpp as qbpp

size = 100
x = qbpp.var("x", shape=size)
f = 0
for d in range(1, size):
    temp = 0
    for i in range(size - d):
        temp += (2 * x[i] - 1) * (2 * x[i + d] - 1)
    f += qbpp.sqr(temp)
f.simplify_as_binary()

solver = qbpp.ABS3Solver(f)
sol = solver.search(time_limit=10.0, enable_default_callback=1)
bits = "".join("-" if sol(x[i]) == 0 else "+" for i in range(size))
print(f"{sol.energy}: {bits}")
```
このプログラムでは、まず式 `f` に対して `ABS3Solver` オブジェクト `solver` を作成します。
次に、`search()` メソッドにパラメータをキーワード引数として渡して呼び出します。
`time_limit` は最大探索時間を秒単位で指定し、`enable_default_callback=1` は探索中に新たに見つかった最良解のエネルギーとTTSを出力する組み込みコールバックを有効にします。
このメソッドは指定された制限時間内に見つかった最良解を返し、`sol` に格納されます。

プログラムは解のエネルギーと対応するバイナリ列を出力します。"+"は1を、"-"は0を表します。

このプログラムは以下のような出力を生成します:
{% raw %}
```
TTS = 0.002s Energy = 1218
TTS = 0.002s Energy = 1170
TTS = 0.002s Energy = 994
TTS = 0.015s Energy = 958
TTS = 0.018s Energy = 922
TTS = 0.034s Energy = 874
TTS = 4.364s Energy = 834
834: -+--+---++-++-+---++-++--+++--+-+-+++++----+++-+-+---++-+--+-----+--+----++----+-+--++++++---+------
```
{% endraw %}

## ABS3 Solverオブジェクト
`ABS3Solver` オブジェクトは、与えられた式に対して作成されます。
コンストラクタは式を内部データフォーマットに変換してホストメモリにロードし、GPUが利用可能な場合はデバイスメモリにも転送します。
以降 `search()` を複数回呼び出してもこのロードは1度きりなので、同じ式に対して繰り返し探索する際のオーバーヘッドがありません。

省略可能な第2引数 `gpu` でGPUの使用を制御します:
- **`ABS3Solver(f)`**: 利用可能なすべてのGPUを自動的に使用します。GPUが利用できない場合はCPUのみモードにフォールバックします。
- **`ABS3Solver(f, 0)`**: CPUのみモードを強制します（GPUは使用されません）。
- **`ABS3Solver(f, n)`**: `n` 個のGPUを使用します。式は `n` 個のGPUすべてにロードされます。

探索パラメータは `search()` にキーワード引数として直接渡します。
上記の例では:
- **`time_limit=10.0`**: 制限時間を10.0秒に設定します。
- **`enable_default_callback=1`**: 新たに得られた解のエネルギーとTTSを出力する組み込みコールバック関数を有効にします。

## ABS3パラメータ
パラメータは `search()` メソッドにキーワード引数として直接渡します。
上記のプログラムでは、`time_limit=10.0` で制限時間を10.0秒に設定し、`enable_default_callback=1` で新たに得られた解のエネルギーを出力する組み込みコールバック関数を有効にしています。

戻り値は解で、`sol.energy`（エネルギー値）、`sol(x)`（変数値の取得）、`sol.info`（ソルバー情報の辞書）などを提供します。詳細は [QR_SOLUTION](QR_SOLUTION) を参照してください。

### 基本オプション

| キー | 型 | 説明 |
|----|----|----|
| **`time_limit`** | float | 制限時間（秒）。制限時間に達すると探索を終了します |
| **`target_energy`** | int | ターゲットエネルギーが達成されると探索を終了します。`cons()` で制約を宣言したモデルでは、全制約の充足も停止の条件（[ソルバーごとの対応と意味論](CONSTRAINTS#ソルバーごとの対応と意味論)）。 |
| **`hint`** | Sol | ヒント解。探索の出発点になります（[Solution Hint](#solution-hint)）。`None` はヒントなし |

### 詳細オプション

| キー | 型 | 説明 |
|----|----|----|
| **`enable_default_callback`** | int (0 または 1) | エネルギーとTTSを出力する組み込みコールバックを有効にします |
| **`cpu_enable`** | int (0 または 1) | GPUと並行して動作するCPUソルバーの有効/無効（デフォルト: 1） |
| **`cpu_thread_count`** | int | CPUソルバーのスレッド数（デフォルト: 自動） |
| **`block_count`** | int | GPU当たりのCUDAブロック数 |
| **`thread_count`** | int | CUDAブロック当たりのスレッド数 |
| **`topk_sols`** | int | 最良エネルギーのtop-K解を返します |
| **`best_energy_sols`** | int | 最大数（`0` = 無制限）。見つかった最良エネルギーを持つすべての解を返します |
| **`seed`** | int | 乱数シード（`0` = 未指定、既定は非決定）。初期解や提案に使う乱数列を固定します。注: 完全な実行再現は直列構成（例: `cpu_thread_count=1` かつ GPU なし）でのみ保証されます — 多スレッドや GPU ではタイミングの非決定性が残ります |

## 複数解の収集

ABS3 Solverは探索中に複数の解を収集できます。
2つのモードが利用可能です:

### Top-K解 (`topk_sols`)

`topk_sols` パラメータはエネルギーの昇順にソートされたtop-K解を収集します。

```python
sol = solver.search(topk_sols=10)  # 最大10個の最良解を収集
```

### 最良エネルギー解 (`best_energy_sols`)

`best_energy_sols` パラメータは見つかった最良エネルギーを共有するすべての解を収集します。
より良いエネルギーが発見されると、プールがクリアされ、新しい最良エネルギーの解のみが保持されます。

```python
sol = solver.search(best_energy_sols=0)  # すべての最良エネルギー解を収集（無制限）
```

または、`best_energy_sols` を最大数付きで設定することもできます:
```python
sol = solver.search(best_energy_sols=100)  # 最大100個を収集
```

`topk_sols` と `best_energy_sols` は同じ内部プールを共有することに注意してください。
両方が指定された場合、最後に指定されたものが有効になります。

### 収集された解へのアクセス

`search()` の戻り値は解で、`sol.sols` プロパティを介して収集された解のリストにアクセスできます:

```python
sol = solver.search(topk_sols=5)

print(f"Best energy: {sol.energy}")
print(f"Number of solutions: {len(sol.sols)}")

for s in sol.sols:
    print(f"energy = {s.energy}  TTS = {s.tts}s")
```

戻り値オブジェクトは以下をサポートします:
- **`sol.energy`** — 最良解のエネルギー
- **`sol.tts`** — 最良解が見つかるまでの時間（秒）
- **`sol.sols`** — 収集された解のリスト（エネルギーの昇順）
- **`sol.sols[i]`** — i番目の解へのアクセス
- **`len(sol.sols)`** — 収集された解の数
- **`sol.info`** — ソルバー情報の辞書

## カスタムコールバック

組み込みコールバック（`enable_default_callback=1` で有効化）は、新しい最良解が見つかるたびにエネルギーとTTSを出力するだけです。
より細かい制御が必要な場合は、次の 2 つの方法があります。どちらも同じイベント・同じメソッドが使えます。

1. **関数を登録する** — `solver.set_callback(fn)`。`fn` はソルバー自身を引数として `fn(solver)` の形で呼ばれます。継承が不要なので、既存のクラス階層やミックスインと組み合わせたいときはこちらを使ってください
2. **サブクラス化する** — `ABS3Solver` を継承して `callback()` メソッド（引数なし）をオーバーライドします

両方を指定した場合はオーバーライドが優先されます（登録した関数は呼ばれません）。両方を実行したい場合は、オーバーライドの中で `super().callback()` を呼んでください。

コールバックは以下のイベントのいずれかで呼び出されます:

| イベント値 | 名前 | 説明 |
|:-:|----|----|
| `0` | `Start` | `search()` の開始時に1回呼び出されます |
| `1` | `BestUpdated` | 新しい最良解が見つかるたびに呼び出されます |
| `2` | `Timer` | 設定可能な間隔で定期的に呼び出されます |

`callback()` の中（および登録した関数が受け取ったソルバー `s` に対して）では、以下のメソッドが利用可能です:
- **`self.event()`** — コールバックを発火したイベント（`qbpp.CallbackEvent`）。`qbpp.CallbackEvent.BestUpdated` や `EVENT_*` 定数（`EVENT_START`=0, `EVENT_BEST_UPDATED`=1, `EVENT_TIMER`=2）と比較できます（例: `if self.event() == self.EVENT_BEST_UPDATED:`）
- **`self.best_sol()`** — 現在の最良解を返します。`.energy`, `.tts`, `.get(var)` などが使用できます
- **`self.timer(seconds)`** — 定期的な `Timer` コールバックの間隔を秒単位で設定。`0` でタイマーを無効化（下記参照）
- **`self.hint(sol)`** — 探索中にソルバーにヒント解を提供（[Solution Hint](#solution-hint) を参照）
- **`self.terminate()`** — 現在の探索を協調的に中断します（下記[探索の中断](#探索の中断)を参照）

### タイマー制御

`Timer` イベントはデフォルトでは有効になっていません。
定期的なタイマーコールバックを有効にするには、`callback()` メソッド内で `self.timer(seconds)` を呼び出します:
- **`self.timer(1.0)`** — 1秒ごとに `Timer` コールバックを発火します
- **`self.timer(0)`** — タイマーを無効にします
- `self.timer()` が呼ばれない場合、タイマー間隔は変更されません

通常、`self.timer()` は `Start` コールバック中に1回呼び出されて間隔を設定します。
`BestUpdated` や `Timer` コールバック中にも呼び出して、タイマーを動的に調整または無効にすることができます。

### 方法1: 関数を登録する

```python
import pyqbpp as qbpp

def on_event(s):
    if s.event() == 0:        # Start
        s.timer(1.0)          # 1秒ごとのタイマーコールバックを有効化
    if s.event() == 1:        # BestUpdated
        sol = s.best_sol()
        print(f"New best: energy={sol.energy} TTS={sol.tts:.3f}s")

x = qbpp.var("x", shape=8)
f = qbpp.sqr(qbpp.sum(x) - 4)
f.simplify_as_binary()

solver = qbpp.ABS3Solver(f)
solver.set_callback(on_event)
sol = solver.search(time_limit=5, target_energy=0)
print(f"energy={sol.energy}")
```

引数は関数でなくても、呼び出し可能なオブジェクト（`__call__` を持つクラスのインスタンス）であれば何でも渡せます。状態を持たせたい場合に便利です:

```python
class BestWatcher:
    def __init__(self):
        self.history = []

    def __call__(self, s):
        if s.event() == 1:                        # BestUpdated
            self.history.append(s.best_sol().energy)

watcher = BestWatcher()
solver = qbpp.ABS3Solver(f)
solver.set_callback(watcher)
sol = solver.search(time_limit=5)
print(watcher.history)
```

登録を解除するには `solver.set_callback(None)` を呼びます。

### 方法2: サブクラス化する

```python
import pyqbpp as qbpp

class MySolver(qbpp.ABS3Solver):
    def callback(self):
        if self.event() == 0:        # Start
            self.timer(1.0)          # 1秒ごとのタイマーコールバックを有効化
        if self.event() == 1:        # BestUpdated
            sol = self.best_sol()
            print(f"New best: energy={sol.energy} TTS={sol.tts:.3f}s")

x = qbpp.var("x", shape=8)
f = qbpp.sqr(qbpp.sum(x) - 4)
f.simplify_as_binary()

solver = MySolver(f)
sol = solver.search(time_limit=5, target_energy=0)
print(f"energy={sol.energy}")
```

## 探索の中断

`self.terminate()` を呼び出すと、実行中の `search()` を協調的に中断させ、これまでに発見した最良解を保持したまま即座に return させることができます。

呼び出せる場所:
- **`callback()` の内部（または登録した関数の中）** — `self.best_sol().energy` などを観察して停止を判断
- **別スレッド** — 外部からのキャンセル、シグナルハンドラ、ウォッチドッグなど

`terminate()` の利点は、**現在の最良解を見て柔軟に停止条件を組み立てられる** ことです。`target_energy` は事前に閾値を1つ固定する必要がありますが、`terminate()` なら:
- 任意の `energy` 条件（例: `energy <= 0`、`energy < prev_best * 0.99`）
- 経過時間と組み合わせた条件（例:「5秒以内に改善が無ければ停止」）
- 制約違反量と目的関数の重み付け（例: `onehot_violation == 0 and objective <= threshold`）
- 外部要因（GUI のキャンセルボタン、別ソルバーの完了通知など）

など、**実行時に評価できる任意の条件**で停止を制御できます。

同じインスタンスで再度 `search()` を呼び出すと、停止フラグは自動的にクリアされます。

### 例: energy が 0 になったら停止

`target_energy` を使わず、コールバックで `energy == 0` を観測した瞬間に `self.terminate()` を呼び出します。

```python
import pyqbpp as qbpp

class TerminateOnZero(qbpp.ABS3Solver):
    def callback(self):
        if self.event() == qbpp.ABS3Solver.EVENT_BEST_UPDATED:
            sol = self.best_sol()
            print(f"energy={sol.energy} tts={sol.tts:.3f}s")
            if sol.energy == 0:
                self.terminate()    # 同じ energy で再び呼ばれることはないので 1 回限り

x = qbpp.var("x", shape=10)
f = qbpp.sqr(qbpp.sum(x) - 5)
f.simplify_as_binary()
solver = TerminateOnZero(f)
# target_energy は指定しない。callback の terminate() のみで停止する
sol = solver.search(time_limit=60)
print(f"final energy={sol.energy}")
```

## Solution Hint

ヒント解を使用すると、以前に見つかった解や別の方法で求めた解から探索を始められます。
`sol` には同じ式の解（前回の `search()` の結果、`qbpp.Sol(f)` で作って値を設定した解、コールバックの `best_sol()`）を渡します。

最も簡単な方法は、`search()` の前に `solver.hint(sol)` を呼び出すことです:
```python
solver.hint(prev_sol)            # 探索にヒント解を提供
sol = solver.search(time_limit=10)
```

- **探索の前**: `search()` の前に `solver.hint(sol)` で渡した解、または `search()` の `hint=` 引数で渡した解が、次の `search()` の出発点になります。両方を指定した場合は `hint=` 引数が優先されます。`search()` は渡した解より悪い解を返しません
- **探索中**（コールバックの中、または別のスレッド）: `hint(sol)` を呼ぶと、その解が実行中の探索に渡されます。探索はその解からも続けられ、`search()` は渡した解より悪い解を返しません。渡した解がそれまでの最良解より良ければ、`BestUpdated` イベントで最良解の更新が通知されます

整数変数を含む式でも同じように使えます（整数変数の値も渡されます）。

外部ソルバーを並行して実行するような使い方では、定期的なタイマー（例: `self.timer(1.0)`）を設定し、`Timer` イベントで新しい外部解を確かめて `self.hint(sol)` で渡すのが便利です。

### 例: ヒント解の提供

以下の例は素因数分解問題を2回解きます。
1回目の実行では通常通り最適解を見つけます。
2回目の実行では `solver.hint(sol1)` を介して最初の解をヒントとして提供し、ソルバーの収束を大幅に高速化します。
このペナルティ式（$(pq - 899 \cdot 997)^2$ を展開した式）の係数は 32 ビット整数に収まらないので、`pyqbpp.c64e64` を使って係数とエネルギーを 64 ビット整数にしています（[整数の範囲：係数型とエネルギー型](VAREXPR#整数の範囲係数型とエネルギー型)を参照）。

```python
import pyqbpp.c64e64 as qbpp

p = qbpp.var("p", between=(2, 1000))
q = qbpp.var("q", between=(2, 1000))
f = qbpp.sqr(p * q - 899 * 997)
f.simplify_as_binary()

solver = qbpp.ABS3Solver(f)

# 実行1: 通常の探索
sol1 = solver.search(target_energy=0, time_limit=10, enable_default_callback=1)
print(f"Run 1: p={sol1(p)} q={sol1(q)} energy={sol1.energy} TTS={sol1.tts:.3f}s")

# 実行2: 前回の解をヒントとして提供
solver.hint(sol1)
sol2 = solver.search(target_energy=0, time_limit=10, enable_default_callback=1)
print(f"Run 2: p={sol2(p)} q={sol2(q)} energy={sol2.energy} TTS={sol2.tts:.3f}s")
```

2回目の探索は、ヒント解のエネルギーを評価して出発点とし、そこからより良い解の探索を続けます。
