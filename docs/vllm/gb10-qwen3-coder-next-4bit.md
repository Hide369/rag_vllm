# GB10 の Qwen3-Coder-Next を FP8 から4ビット版へ替える

推論用の GB10-B で vLLM に載せている Qwen3-Coder-Next を、FP8 版から4ビット量子化版へ
替えるときに、何を決めて何を測るかをまとめる。決めることは2つある。

1. `--gpu-memory-utilization` をどうするか（KV キャッシュを測って決める）
2. 4ビットの形式を AWQ と NVFP4 のどちらにするか（AWQ を先に試す）

> **実測はしていない。** 2026-11-29 時点の検討の記録である。現在の構成（FP8 版、
> `--gpu-memory-utilization 0.8`）は利用者からの聞き取りで、GB10 の実機で以下の手順を
> 通した記録はまだ無い。速度の数値はどれも外部のコミュニティの報告で、こちらでは
> 確かめていない。手順の「成功の目安」で確かめながら進めること。

## 目次

- [1. 結論](#1-結論)
- [2. gpu-memory-utilization が決めているもの](#2-gpu-memory-utilization-が決めているもの)
- [3. GB10 で値を下げる理由](#3-gb10-で値を下げる理由)
- [4. KV キャッシュを測って値を決める](#4-kv-キャッシュを測って値を決める)
- [5. AWQ と NVFP4 のどちらにするか](#5-awq-と-nvfp4-のどちらにするか)
- [6. 切り替えの手順](#6-切り替えの手順)
- [7. 困ったとき](#7-困ったとき)
- [8. 出典](#8-出典)

## 1. 結論

| 項目 | 決めたこと |
|---|---|
| `--gpu-memory-utilization` | 0.8 のままでも起動はする。今と同じ KV キャッシュ容量になる値まで下げ、空いた分は OS 側へ返す。見込みは 0.5〜0.6 前後で、起動ログの値で確定する |
| 4ビットの形式 | AWQ（または同じ INT4 形式の AutoRound 版）を先に試す。NVFP4 は、使う vLLM の版で速いと確かめられたときだけ選ぶ |
| `--kv-cache-dtype` | 重みの量子化とは別の設定なので、今の値のまま変えない |
| FP8 版のモデル | 4ビット版で問題ないと確かめるまで消さない |

## 2. gpu-memory-utilization が決めているもの

`--gpu-memory-utilization` は、その vLLM のプロセス全体が使ってよいメモリの割合である。
モデルの大きさに合わせる値ではない。vLLM は起動時にこの割合の枠を確保し、その中を
次のように分ける。

```text
全メモリ × gpu-memory-utilization
  ├─ 重み                  … 量子化で小さくなるのはここだけ
  ├─ 活性値・CUDA グラフ    … 重みの形式ではほぼ変わらない
  └─ KV キャッシュ          … 残りが全部ここに回る
```

Qwen3-Coder-Next は総パラメータ約 80B の MoE で、重みは FP8 で約 80GB、4ビットで
約 45GB になる（見込み）。値を 0.8 のまま替えると、重みが小さくなって空いた約 35GB が
そのまま KV キャッシュに回る。起動に失敗することはなく、同時に受けられるリクエスト数と
長い文脈の余裕が増えるだけである。

## 3. GB10 で値を下げる理由

0.8 のままでも動くが、次の2つの理由で下げる。

1. **GB10 は 128GB の統合メモリを CPU と GPU で分け合う。** 0.8 だと約 95GB を vLLM が
   握り、OS・Docker・LiteLLM などに残るのは 20GB 台になる。NVIDIA の vLLM コンテナの
   リリースノートにも、DGX Spark のような統合メモリでは `--gpu-memory-utilization` を
   下げるようにという注意がある（[deploy/gb10/compose.yaml](../../deploy/gb10/compose.yaml) の冒頭にも記録してある）。
2. **増えた KV キャッシュは使い切れない可能性が高い。** Qwen3-Coder-Next は DeltaNet と
   通常のアテンションを組み合わせた構成で、KV キャッシュを持つ通常のアテンション層は
   全層の一部だけである。そのため1トークンあたりの KV キャッシュはもともと小さい。
   `--max-model-len` と同時接続数が今と同じなら、増えた分はほとんど使われないまま
   確保されることになる。

並列セッションを増やす、長い文脈を多く使う、といった予定があるなら 0.8 のまま残し、
空いた分を KV キャッシュに使ってよい。0.8 より上げることは GB10 では勧めない。

| これからの使い方 | 設定 |
|---|---|
| 今と同じ文脈長・同時接続数で使う | 今と同じ KV キャッシュ容量になる値へ下げる（推奨） |
| 並列セッションを増やす、長い文脈を多く使う | 0.8 のまま |
| 0.8 より上げる | 勧めない |

## 4. KV キャッシュを測って値を決める

推測ではなく、起動ログの値で決める。

### 4.1 今の FP8 版の値を控える

切り替える前に、今動いている FP8 版のコンテナの起動ログから次の行を探す。コンテナ名は
実機の名前に置き換えること。

```bash
docker logs <FP8版のコンテナ名> 2>&1 \
  | grep -E "Model loading took|Available KV cache memory|GPU KV cache size|Maximum concurrency"
```

| ログの行 | 意味 | 控える値 |
|---|---|---|
| `Model loading took X GiB` | 重みに使った量 | W_fp8 |
| `Available KV cache memory: X GiB` | KV キャッシュに回った量 | KV_fp8 |
| `GPU KV cache size: N tokens` | KV キャッシュに入るトークン数 | |
| `Maximum concurrency for N tokens per request: Y x` | `--max-model-len` いっぱいのリクエストを何本同時に持てるか | |

あわせて、FP8 版が動いている状態での OS 側の空きを見ておく。GB10 では `nvidia-smi` の
メモリ欄が当てにならないため、`free -h` を使う。

```bash
free -h
```

### 4.2 4ビット版を 0.8 のまま一度起動する

[6節](#6-切り替えの手順)の手順でモデルだけを替え、`--gpu-memory-utilization` は 0.8 の
まま起動する。同じ grep で `Model loading took`（W_4bit）と `Available KV cache memory` を
控える。KV キャッシュが FP8 版より大きくなっていれば、2節のとおりに動いている。

### 4.3 新しい値を計算する

KV キャッシュを FP8 版と同じ容量に保つ値は、次の式で求める。T は vLLM から見た全メモリ
（GiB）である。

```text
新しい値 ≒ 0.8 − (W_fp8 − W_4bit) ÷ T
```

見込みの数値（W_fp8 約 80GB、W_4bit 約 45GB、T 約 120GiB）を入れると 0.8 − 0.29 となり、
**0.5〜0.55 前後**になる。実際にはログの W_fp8・W_4bit を使い、少し余裕をみて小数第2位を
切り上げる。

### 4.4 新しい値で起動し直して確かめる

**成功の目安:**

- `Available KV cache memory` が KV_fp8 と同じ程度になる
- `Maximum concurrency` が FP8 版と同じ程度になる
- `free -h` の空きが、FP8 版のときより重みの差の分だけ増えている

## 5. AWQ と NVFP4 のどちらにするか

### 5.1 GB10 での報告

| | AWQ（INT4、重みだけ4ビット） | NVFP4（FP4、Blackwell 向けの形式） |
|---|---|---|
| 1リクエストの生成速度 | 約 34 tok/s。32並列で合計約 540 tok/s | 14〜72 tok/s と大きくばらつく |
| FP8（約 43 tok/s）との比較 | 少し遅い〜同程度 | FP8 より遅いという報告と、速いという報告の両方がある |
| 安定性 | 実績の長い Marlin カーネルで動き、版による差が小さい | 版やバックエンドの指定次第。「GB10 ではまだ成熟していない」という声が複数ある |
| 比較の報告 | DGX Spark で AWQ が NVFP4 より約 32% 速かったという報告がある（別のモデル） | 新しめの vLLM と EAGLE3（投機的デコード）の組み合わせで 72 tok/s という報告がある |

同じ INT4 系の候補として、Intel の `Qwen3-Coder-Next-int4-AutoRound` で約 69 tok/s という
報告もある。数値はどれもコミュニティの報告で、vLLM の版も条件もばらばらである。

### 5.2 理屈のうえでの違い

- **生成（デコード）:** 速さはメモリの読み出しで決まる。どちらも重みは4ビットなので、
  本来は差が出にくい。報告の差はカーネルの出来によるものと見られる。
- **プロンプトの読み込み（prefill）:** NVFP4 は活性値まで4ビットで計算できるので、
  カーネルが正しく効けばここで有利になりやすい。Claude Code は長いプロンプトを送るので
  効く場面はあるが、vLLM のプレフィックスキャッシュで繰り返しの部分はかなり吸収される。
- **メモリ:** 重みはどちらも 45GB 前後なので、4節の見積もりはどちらにも当てはまる。

### 5.3 決め方

測る時間を取れないなら、AWQ（または AutoRound の INT4 版）を選ぶ。NVFP4 も試すなら、
GB10-B で使っている vLLM の版のまま、両方を同じ条件で比べる。

1. 短い文脈と 32K 前後の文脈で、生成速度と最初のトークンまでの時間を測る
2. NVFP4 は起動ログで、どのカーネルで動いているか（ネイティブの FP4 か、Marlin での
   代替か）を確かめる
3. FP8 版で通していたコーディングの依頼をそのまま流し、品質が落ちていないか見る

どちらの形式もコミュニティが量子化したチェックポイントが中心なので、配布元を確かめて
から使うこと（NVFP4 版には RedHatAI のものがある）。

## 6. 切り替えの手順

1. FP8 版の起動ログの値を控える（[4.1](#41-今の-fp8-版の値を控える)）。
2. 4ビット版のチェックポイントを取得する。FP8 版のモデルは消さない。
3. vLLM の起動引数のモデル名だけを4ビット版に替える。量子化の形式はチェックポイントの
   設定から読み取られるので、`--quantization` は通常は要らない。`--kv-cache-dtype`・
   `--max-model-len`・道具呼び出しの指定は今のまま残す。
4. `--gpu-memory-utilization 0.8` のまま起動し、値を控える（[4.2](#42-4ビット版を-08-のまま一度起動する)）。
5. 新しい値を計算して起動し直す（[4.3](#43-新しい値を計算する)、[4.4](#44-新しい値で起動し直して確かめる)）。
6. LiteLLM 経由で Claude Code から使い、FP8 版で通していた依頼が同じように通るか確かめる。
7. 問題なければ、しばらく運用してから FP8 版のモデルを消す（任意）。

元に戻すときは、起動引数のモデル名と `--gpu-memory-utilization` を FP8 版の値に戻して
起動し直す。

## 7. 困ったとき

| 症状 | 考えられる原因 | 対処 |
|---|---|---|
| 起動時に「空きメモリが gpu memory utilization に足りない」という旨のエラーで落ちる | 統合メモリの空きが、全メモリ × 割合 に届いていない | 値を下げる。他のプロセスや古いコンテナが残っていないか `docker ps` と `free -h` で見る |
| KV キャッシュ不足で起動に失敗する | 値を下げすぎて、`--max-model-len` 1本分が入らない | 値を少し戻すか、`--max-model-len` を下げる |
| NVFP4 版が FP8 版より遅い | ネイティブの FP4 カーネルが使われず、代替の経路で動いている | 起動ログのカーネルを確かめる。直らなければ AWQ 版に替える |
| 生成の品質が落ちた | 4ビット量子化による劣化 | 別の配布元の4ビット版を試す。許容できなければ FP8 版に戻す |

## 8. 出典

- [saricles/Qwen3-Coder-Next-NVFP4-GB10 · Hugging Face](https://huggingface.co/saricles/Qwen3-Coder-Next-NVFP4-GB10)
- [Slow performance for RedHatAI/Qwen3-Coder-Next-NVFP4 - NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/slow-performance-for-redhatai-qwen3-coder-next-nvfp4/363129)
- [Qwen3-next-coder-nvfp4 error - NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/qwen3-next-coder-nvfp4-error/362589)
- [Got RedHatAI/Qwen3-Coder-Next-NVFP4 running on DGX Spark GB10 - NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/got-redhatai-qwen3-coder-next-nvfp4-running-on-dgx-spark-gb10/362773)
- [HOW-TO: Run Qwen3-Coder-Next on Spark - NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/how-to-run-qwen3-coder-next-on-spark/359571)
- [Qwen3-Coder-Next NVFP4 — Recipes · How To Spark](https://howtospark.com/recipes/qwen3-coder-next-nvfp4)
- [shamily/vllm-gb10 · GitHub](https://github.com/shamily/vllm-gb10)
- [Coding models on DGX-Spark, state of the art of September 2026](https://vitorallo.github.io/blog/2026/dgx-spark-coding-models/)
- [DGX Spark Multi-Node LLM Inference Report for Qwen3-235B model - NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/dgx-spark-multi-node-llm-inference-report-for-qwen3-235b-model/355126)
- [NVIDIA vLLM コンテナのリリースノート](https://docs.nvidia.com/deeplearning/frameworks/vllm-release-notes/)
