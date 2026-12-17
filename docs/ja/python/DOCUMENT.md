---
last_modified: 2026-12-11
layout: default
title: "PyQBPP (Python)"
nav_order: 5
lang: ja
hreflang_alt: "en/python/DOCUMENT"
hreflang_lang: "en"
mode_counterpart: "/ja/DOCUMENT.html"
---

# PyQBPP ドキュメント
PyQBPP（QUBO++のPythonバインディング）のドキュメントは現在作成中です。
一部のページには不完全または暫定的な情報が含まれている場合があります。

## はじめに
初めての方は、[クイックスタート](QUICK)から読んでください。
インストールなしで試すには、[Playground](../DEMOS)が使えます。

1. [HUBO と QUBO](../HUBO_QUBO)
2. [PyQBPP の表現力](MODELING)
3. [クイックスタート](QUICK)
4. [インストール](INSTALL)

## チュートリアル
PyQBPP を段階的に紹介します。
ページを順に読むと、変数と式の定義、最適化問題のモデル化、求解の方法を学べます。
動画で学ぶなら、[ハンズオン](VIDEO_HANDSON)のあと[チュートリアル](../VIDEOS)の順がおすすめです。

1. [変数の定義と式の作成](VARIABLE)
2. [式の求解](SOLVE)
3. [変数の配列と配列関数](VECTOR)
4. [変数配列を用いた分割問題の求解](PARTITION)
5. [置換行列と割当問題の求解](PERMUTATION)
6. [整数変数と連立方程式の求解](INTEGER)
7. [整数変数による因数分解](FACTORIZATION)
8. [範囲制約と整数線形計画法の求解](RANGE)

## ガイド
機能ごとに詳しく説明します。
必要なところから読んでください。

### 変数と式
- [変数と式のデータ型](VAREXPR)
- [基本演算子と関数](OPERATOR)
- [比較制約](COMPARISON)
- [式のクラス](EXPRESSION)
- [式の評価](EVAL)
- [置換関数](REPLACE)
- [否定リテラル](NEGATIVE)
- [変数の固定と番兵](FIX_VARIABLES)
- [HUBO の QUBO への変換](REDUCE)

### 配列
- [配列用の基本演算子と関数](OPVECTOR)
- [多次元変数と式](MULTIDIM)
- [多次元配列の和関数](SUM)
- [テンソル縮約のための Einsum 関数](EINSUM)
- [スライスと連結](SLICE_CONCAT)
- [ワンホットから整数への変換](ONEHOT)

### 整数変数と制約
- [バイナリエンコードの整数変数](BINARY_INTEGER)
- [非線形関数とネイティブ制約](CONSTRAINTS)
- [最大値・最小値の最小化と最大化](MAX_MIN)
- [構造制約: distinct・cycle・cycles](STRUCTURAL)

### ソルバー
- [Easy Solverの使い方](EASYSOLVER)
- [Exhaustive Solverの使い方](EXHAUSTIVE)
- [ABS3 Solverの使い方](ABS3)
- [探索パラメータ](PARAMS)
- [高速化のための Tips](TIPS)
- [複数ノードでの実行](MULTINODE)（実験的）

### 外部ソルバー
バンドルされたソルバーのほかに、外部のソルバーへモデルを渡せます。
各ソルバーを別にインストールする必要があり、API は予告なく変更されることがあります。

- [QUBO/HUBO ソルバー](QUBO_HUBO_SOLVERS) — QUBO/HUBO モデルを**直接**受け取る（線形化不要）ソルバー: dimod ExactSolver, IBM Qiskit Optimization（厳密・二次直接）、および D-Wave samplers (Neal / Tabu / Steepest Descent), OpenJij, TYTAN-SDK MIKAS, qubovert, Simulated Bifurcation（ヒューリスティックなサンプラ・アニーラ）。
- [MILP ソルバー (SCIP, HiGHS, GLPK, CBC)](MILP_SOLVERS) — QUBO を純 MILP に**線形化**してから解く厳密ソルバー。
- [CP ソルバー (OR-Tools CP-SAT)](CP_SOLVERS) — 制約プログラミングエンジン。任意次数の HUBO と否定リテラルをネイティブに扱えます。

## リファレンス
- [API リファレンス](API) — すべての関数とクラスの引数・戻り値・例外
- 早見表（よく使う書き方を 1 ページずつにまとめたもの）:
  - [変数と式](QR_VARIABLE)
  - [演算子と関数](QR_OPERATION)
  - [整数変数と制約に関する演算と関数](QR_INTCONSTRAINT)
  - [解](QR_SOLUTION)
  - [表示](QR_PRINT)

## 活用事例
最適化問題・数学の問題・グラフの問題などを PyQBPP で解く例です。
一覧は[活用事例](CASE_STUDIES)のページにあります。

## 非公式機能

> 以下は **unofficial** な機能です。予告なく変更・削除される可能性があり、
> 公開を中断することもあります。性能は保証しません。

- [ABS2 Solver](ABS2) — GPU 専用の QUBO ソルバー。密な QUBO 問題では ABS3 を上回る場合があります（別配布のプラグインです）。
