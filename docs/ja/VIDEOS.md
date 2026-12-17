---
last_modified: 2026-12-11
layout: default
title: "動画（チュートリアル）"
nav_title: "チュートリアル"
parent: "動画"
description: "QUBO++ のチュートリアル動画（YouTube）。使い方を主に Python 版で順に紹介します。C++ 版の回もあります。"
nav_order: 2
lang: ja
hreflang_alt: "en/VIDEOS"
hreflang_lang: "en"
mode_shared: true
---

# 動画（チュートリアル）

QUBO++ の使い方を動画で順に説明します。
最初の「QUBO++ 入門（Python）」で全体をひととおり紹介し、そのあとの回で 1 つずつ詳しく説明します。
プログラムは Python です。C++ の書き方と Python との違いは「[C++ 版](VIDEO_CPP)」の回で説明しています。
動画は YouTube のチャンネル [QUBO++](https://www.youtube.com/@qubo-plus){:target="_blank" rel="noopener"} で公開していて、再生リスト [QUBO++ 入門（日本語）](https://www.youtube.com/playlist?list=PLd4ZkJ2RrmHI){:target="_blank" rel="noopener"} にまとめています。
画像をクリックすると、このページで再生できます。
Playground に入力して動かしながら覚える初心者向けの回は動画（ハンズオン）の [C++ 版](VIDEO_HANDSON)と [Python 版](python/VIDEO_HANDSON)、具体的な問題を解く例は[動画（ケーススタディ）](VIDEO_CASE_STUDIES)のページにあります。

<div class="video-list">
{%- assign tutorials = site.data.videos.episodes | where_exp: "ep", "ep.kind != 'case' and ep.kind != 'intro' and ep.kind != 'handson'" -%}
{%- for ep in tutorials %}
{% include video_embed.html slug=ep.slug caption="full" %}
{%- endfor %}
</div>
