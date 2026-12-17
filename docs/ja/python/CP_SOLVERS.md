---
last_modified: 2026-12-10
layout: default
nav_exclude: true
title: "CP ソルバー"
nav_order: 24
lang: ja
hreflang_alt: "en/python/CP_SOLVERS"
hreflang_lang: "en"
---

# CP ソルバー — Google OR-Tools CP-SAT

このページは **制約プログラミング (CP)** のバックエンドを扱います。これは
QUBO/HUBO を直接扱うサンプラ（[QUBO/HUBO ソルバー](QUBO_HUBO_SOLVERS)）でも
MILP ソルバー（[MILP ソルバー](MILP_SOLVERS)）でもありません。CP エンジンは
Boolean／整数変数を制約のもとで SAT 風のコアで探索します。
**最適性が証明されるのは、終了ステータスが `OPTIMAL` の場合です。**[ネイティブ整数変数](INTEGER)（`integer=`）や
`qbpp.cons()` を含むモデルは、整数変数と線形の制約行からなる ILP 形式で
そのまま渡されます（目的関数と制約は線形である必要があります）。

> **⚠️ Experimental — PyQBPP のみ。** OR-Tools ライブラリ本体は実用に供されて
> いる製品ですが、**PyQBPP 連携は実験的** で、ラッパ API は予告なく変更される
> 可能性があります。この連携は Python からのみ利用可能で、C++ エントリーポイントは
> ありません。OR-Tools の Python パッケージ (`pip install ortools`) が必要で、
> ソルバー生成時に遅延 import されます。

## OrToolsCpSatSolver

[Google OR-Tools CP-SAT](https://developers.google.com/optimization/cp/cp_solver)
は SAT ベースの制約プログラミングエンジン。CP-SAT は二次目的関数を
ネイティブには受け付けないため、PyQBPP は各非線形単項
``ℓ_a ℓ_b ... ℓ_k``（各 ``ℓ`` は ``x_i`` または ``~x_i``）を新しい
Boolean ``z`` として `z = ℓ_a ∧ ... ∧ ℓ_k` で制約し、結果として線形
目的関数を最小化します。**HUBO は任意次数**で同じエンコーディングが
効き、**否定リテラルも CP-SAT の `BoolVar.Not()` でネイティブに**扱われます
（`all_positive` 展開は不要 — m 個の否定リテラルを含む単項を 2^m 倍に
膨らませずに済みます）：

```python
sol = qbpp.OrToolsCpSatSolver(e).search(time_limit=5.0)
```

これにより `OrToolsCpSatSolver` は、任意次数の HUBO **かつ** 否定リテラルを
ネイティブに受け付けながら、`OPTIMAL` で終了した場合に最適性を証明できる、PyQBPP 唯一の外部
ソルバーになっています。

`search()` でよく使う kwargs:
`time_limit`（秒、`parameters.max_time_in_seconds`）、
`thread_count`（`num_search_workers`）、`log`（真偽値）、`hint`（その探索だけの
ヒント解として CP-SAT に渡す `Sol`）。

時間制限などで探索を打ち切った場合、`FEASIBLE`（実行可能解は得られたが最適性は未証明）が返ることがあります。`sol.info["status"]` を確認してください。CP-SAT が解を 1 つも見つけられなかった場合（モデルが実行不可能、または最初の解の前に制限時間に達した場合など）、`search()` は `RuntimeError`（"... found no solution (status: ...)"）を送出するので、返された解のステータスは必ず `OPTIMAL` か `FEASIBLE` です。

## 戻り値の型

`OrToolsCpSatSolver` は PyQBPP 標準の `SolverSol`
(`EasySolverSol`/`ABS3SolverSol` と同じ型) を返すため、プログラムの後段は
ソルバー非依存に保てます:

```python
print(sol.info["status"])
if sol.info["status"] in ("OPTIMAL", "FEASIBLE"):
    print(sol.energy)            # 最良目的関数値
    print(sol.tts)               # 探索全体の所要時間（秒）
    print(sol.info["solver"])    # "OrToolsCpSatSolver"
    for s in sol.sols:           # 追加で得られた解
        print(s.energy, s.tts)
```
