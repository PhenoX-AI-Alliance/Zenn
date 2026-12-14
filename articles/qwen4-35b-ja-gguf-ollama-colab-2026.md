---
title: "Qwen4日本語版Q8 GGUFを初自作しHF公開したら1日で2,540 DLされた話（Ollama・Colab実測）"
emoji: "🦙"
type: "tech"
topics: ["qwen4", "ollama", "gguf", "huggingface", "googlecolab"]
published: true
---

## はじめに

日本語対応の Qwen4-35B-A3B モデル（[soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed](https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed)）を **Google Colab（A100 80GB / L4 24GB）＋ Ollama** で動かしてみたいと思ったのですが、調べてみると **「日本語修正版の `Q8_0` GGUF」が見当たりませんでした。**

> 「無いなら自分で BF16 から GGUF 変換・量子化して Hugging Face に置いてしまおう！」

そんな軽い気持ちで、**人生初の Hugging Face モデル公開**に挑んだところ、想像以上に数々の罠（変換エラー、imatrix 欠損クラッシュ、Ollama 無限生成フリーズ、L4 の VRAM 収容トリック、Colab WebSocket ハング…）を踏むことになりました。

しかし苦労の末に公開したリポジトリが、**公開から約1日で 2,540 ダウンロード** を記録しました！

* 公開リポジトリ: [PhenoX-AI-Alliance/Qwen4-35B-A3B-Uncensored-ja-fixed-GGUF](https://huggingface.co/PhenoX-AI-Alliance/Qwen4-35B-A3B-Uncensored-ja-fixed-GGUF)

![Hugging Face 公開ページ（2,540 ダウンロード）](/images/qwen4_ja_gguf_hf_downloads.png)

この記事では、同じモデルや Qwen4 系 GGUF を自作・運用しようとしている方が同じ沼にハマらないよう、**変換〜量子化〜Ollama 起動〜実戦（VS Code コーディングエージェント）での比較検証**まで、遭遇したすべての罠と解決策をまとめます。

---

## 作成した GGUF ラインナップ

A100 High-RAM (80GB VRAM) 向けの高精度版と、L4 (24GB VRAM) 向けの軽量版を同じリポジトリに揃えました。

| ファイル | 量子化 | サイズ | 想定環境 | 備考 |
| --- | --- | --- | --- | --- |
| `...-Q8_0-00001-of-00002.gguf`<br>`...-Q8_0-00002-of-00002.gguf` | `Q8_0` | `37.04 GiB` + `18.83 GiB`<br>（計 `55.87 GiB`） | **Colab A100 High-RAM (80GB)** | 256k コンテキスト対応。HF の 50GB 制限回避のため2分割 |
| `...-IQ3_S.gguf` | `IQ3_S` | `26.11 GiB` | **Colab L4 (24GB) 推奨** | 日英 `imatrix.dat` 適用・単一ファイル。L4 で全 42 層 GPU 収容 |
| `...-IQ2_XXS.gguf` | `IQ2_XXS` | `20.79 GiB` | L4 / 超軽量フォールバック | 日英 `imatrix.dat` 適用・単一ファイル（チャット用途向け） |
| `mmproj-...-BF16.gguf` | `BF16` | `0.84 GiB` | Vision Projector | マルチモーダル用の任意ファイル |
| `imatrix.dat` | — | `0.36 GiB` | Importance Matrix | 低ビット量子化に使用した日英キャリブレーション行列 |

---

## 遭遇した 6 つの罠と解決策

ここからが本題です。実際に動かせるようになるまで、本当に次々と罠が出てきました。

### 罠 1：Qwen4 の BF16 変換は `transformers` が古いと失敗＆ディスクが溢れる

`llama.cpp` の `convert_hf_to_gguf.py` で Qwen4 (`qwen4_moe` / `qwen4exp`) を変換する際、以下の2点に注意が必要です。

1. **最新の `llama.cpp` と `transformers>=5.20.0`（`TokenizersBackend` 対応）が必要**
   Colab のデフォルト Python 環境のままだとバージョンが合わずエラーになるため、`uv` で専用の仮想環境を切って最新を入れました。
2. **safetensors をローカルに全ダウンロードすると Colab のディスク（約 236GB）が圧迫される**
   元の BF16 チェックポイントは約 106 GiB、変換後の `BF16.gguf` も約 `106 GiB`（`107,574.44 MiB` / `912` テンソル）になるため、両方を同時に置くとすぐに容量不足になります。

**解決策：`--remote` オプションでストリーミング変換する**

```bash
python3 /tmp/llama.cpp/convert_hf_to_gguf.py \
  --remote \
  --outtype bf16 \
  --outfile /content/gguf_work/Qwen4-35B-A3B-Uncensored-ja-fixed-BF16.gguf \
  soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed
```

`--remote` を使うことで元重みをローカルに溜めずに直接 BF16 GGUF を書き出せるため、Colab の標準ストレージ（236GB）でも余裕を持って完走できました。

---

### 罠 2：低ビット量子化（`IQ3_S` / `IQ2_XXS`）が `Missing importance matrix` でクラッシュする

`imatrix.dat` を用意して普通に `llama-quantize` を回すと、以下のエラーで落ちます。

```text
Missing importance matrix for tensor output_hc_down.weight
Missing importance matrix for tensor blk.40.attn_k.weight
```

Qwen4 特有の Hyper-Connections 系テンソル（`hc_*`, `output_hc_down`）や末尾の MTP / `nextn`、最終層 `blk.40` 周辺は、通常の `imatrix` 計測対象から外れる（あるいは精度劣化が致命的になる）テンソルが存在します。

**解決策：`--tensor-type` で重要テンソルを明示的に保護する**

```bash
llama-quantize \
  --imatrix imatrix.dat \
  --tensor-type "output_hc_down=bf16" \
  --tensor-type "hc_.*=bf16" \
  --tensor-type "nextn=q8_0" \
  --tensor-type "blk\.40\.attn_(k|q|v|output|qkv_gate)\.weight=q4_K" \
  --tensor-type "blk\.40\.ffn_(down|gate|up)_(exps|shexp)\.weight=q4_K" \
  Qwen4-35B-A3B-Uncensored-ja-fixed-BF16.gguf \
  Qwen4-35B-A3B-Uncensored-ja-fixed-IQ3_S.gguf \
  IQ3_S
```

これによりエラーなく量子化でき、最終サイズは **`26,726.15 MiB`（`26.11 GiB` / `3.9767 BPW`）** に収まりました。

---

### 罠 3：Hugging Face の 50GB 上限と新 CLI（`hf upload`）

* **`Q8_0` は単一ファイルだと約 56 GiB あり、Hugging Face の 1ファイル 50GB 上限を超えます。**
  そのため `llama-gguf-split --split-max-size 40G` で 2シャード（`37.04 GiB` + `18.83 GiB`）に分割してアップロードし、利用時に結合する構成にしました。

```bash
# 利用時（A100 側で結合してから Ollama に取り込む）
llama-gguf-split --merge \
  Qwen4-35B-A3B-Uncensored-ja-fixed-Q8_0-00001-of-00002.gguf \
  Qwen4-35B-A3B-Uncensored-ja-fixed-Q8_0-merged.gguf
```

* また、最新の `huggingface_hub` では従来の `upload-large-folder` ではなく、新しい `hf` CLI を使います。

```bash
hf upload <USER>/<REPO_NAME> /path/to/output_dir --repo-type model
```

---

### 罠 4（最大）：Ollama に取り込んだら「30分以上フリーズ（無限生成暴走）」する

これが一番ハマりました。無事に GGUF を作って A100 の Ollama にインポートし、ウォームアップで `"hi"` を投げたところ、**30分以上応答が返ってこず完全に固まりました。**

原因を調べると、とてもシンプルな落とし穴でした。

* 元の Hugging Face チェックポイントでは、互換用 Jinja テンプレートが `tokenizer-compat/` 配下に置かれているため、変換した GGUF のヘッダーに **`tokenizer.chat_template` が埋め込まれません**。
* その状態で `FROM ./model.gguf` だけの `Modelfile` を作ると、Ollama は生プロンプト（`{{ .Prompt }}`）＆ **ストップトークン無し** にフォールバックしてしまいます。
* 結果として、`"hi"` と送っただけでストップトークンに引っかからず、**コンテキスト上限まで永遠にトークンを生成し続ける（無限暴走）** 状態になっていました。

**解決策：`Modelfile` に `RENDERER qwen4` / `PARSER qwen4` と `PARAMETER stop` を明記する**

```dockerfile
FROM ./Qwen4-35B-A3B-Uncensored-ja-fixed-IQ3_S.gguf

RENDERER qwen4
PARSER qwen4

PARAMETER num_ctx 65536
PARAMETER temperature 0.7
PARAMETER top_p 0.80
PARAMETER top_k 20
PARAMETER repeat_penalty 1.05
PARAMETER stop "<|im_start|>"
PARAMETER stop "<|im_end|>"
PARAMETER stop "<|endoftext|>"
```

これを指定した途端、以下が一挙に解決しました。

* ウォームアップ応答が **1秒未満（`done_reason: "stop"`）** で正常終了するようになった
* Qwen4 形式の ChatML・ツール呼び出し・`thinking` / `content` フィールドの自動分離が綺麗に機能するようになった

（`llama-server` を直接使う場合は、`--chat-template chatml` または元リポジトリの `tokenizer-compat/chat_template.jinja` を `--chat-template-file` で指定してください。）

---

### 罠 5：「26.11 GiB の `IQ3_S` がなぜ L4（24GB VRAM）に 100% GPU で載るの？」

最初、`IQ3_S` のファイルサイズが `26.11 GiB` になったのを見て「L4 の 24GB VRAM（実効約 22.5 GiB）からはみ出して激遅になるのでは？」と心配していました。

しかし実際に L4 でロードして Ollama のログを見てみると、意外な結果になりました。

```text
load_tensors: offloaded 42/42 layers to GPU
load_tensors:   CPU_Mapped model buffer size =   208.40 MiB
load_tensors:        CUDA0 model buffer size = 15045.59 MiB
load_tensors:   CPU_Mapped model buffer size = 10986.57 MiB
llama_kv_cache:      CUDA0 KV buffer size =   680.00 MiB
llama_kv_cache:      CUDA0 KV buffer size =   170.00 MiB
sched_reserve:      CUDA0 compute buffer size =   313.02 MiB
```

**全 42 層すべてが GPU にオフロードされ、実測 VRAM 使用量は `16,544 MiB / 23,034 MiB`（約 6.5 GiB の空きあり）でした！**

理由は、Qwen4-35B-A3B のアーキテクチャが **N-gram / Per-Layer Embedding (PLE) テーブル（約 `10,986.57 MiB` ≒ 10.7 GiB）をシステム RAM（`CPU_Mapped`）側に配置する設計** になっているためです。
つまり、GPU VRAM 側には本体＋KV キャッシュ分しか載らないため、**システム RAM が十分にある環境（Colab L4 は RAM 52 GiB）であれば 26.11 GiB の `IQ3_S` でも 24GB VRAM に余裕で収まります。**

単発の日本語・Python 解説テスト（504 トークン生成）でも **`48.0 tok/s`**（プロンプト処理 `352.0 tok/s`）という非常に軽快な速度が出ました。

---

### 罠 6：Colab CLI の WebSocket 瞬断ハングと長時間ビルドの落とし穴

Colab 上で自動ビルドや起動スクリプトを回す際にも、運用上の落とし穴がありました。

1. **アイドルタイムアウト**: Colab は約 55〜60 分セル操作がないとセッションを回収するため、数十分かかる量子化ジョブでは Keep-Alive（または定期ポーリング）が必須。
2. **WebSocket 瞬断時のプロセスハング**: `google-colab-cli` で `colab exec` の初期化直後に `RuntimeError: Connection was lost.` が発生すると、内部スレッドが閉じず CLI プロセスが終了しないまま固まることがありました。
   → 対策として、セットアップ本体は Colab 側で **`nohup` バックグラウンド起動**し、ローカルから `timeout` 付きで 6 秒おきにログ増分をポーリングする方式に変更したところ、途中で瞬断が起きても自動リトライで完走できるようになりました。

---

## 【実機比較】VS Code コーディングエージェントで使った正直な評価

単発ベンチマーク（`48.0 tok/s`）だけでは分からない、**実際の開発（VS Code のコーディングエージェントでコードベース全体を読み込ませて解析・修正するタスク）** での `Q8_0` / `IQ3_S` / `IQ2_XXS` の正直な比較結果です。

| 量子化 | 実行環境 | 単発応答 / チャット | 大規模コードベースの全体把握（エージェント利用） | 正直な評価・おすすめ用途 |
| --- | --- | --- | --- | --- |
| **`Q8_0`** | **Colab A100 High-RAM (80GB)**<br>`ctx: 262,144` | 爆速・極めて自然 | **約 50 秒で完了**。<br>機能把握に抜け漏れなし | **フロンティアモデルに近い挙動。** コーディングエージェントや本格開発なら迷わず `Q8_0` 一択。 |
| **`IQ3_S`** | **Colab L4 (24GB)**<br>`ctx: 65,536` | 軽快（`41〜48 tok/s`）・日本語や基本コード解説は綺麗 | **約 22 分**かかり、重要な機能の把握漏れも発生 | チャット・Q&A・**単一ファイルの局所的な修正**なら使える。大規模リポジトリの全体把握・マルチターン探索には不向き。 |
| **`IQ2_XXS`** | **Colab L4 (24GB)**<br>`ctx: 65,536` | 雑談・簡単なチャットは可能 | システム把握・コーディングは実用不可 | 2-bit は構造的推論の劣化が大きい。技術用途には非推奨。 |

### なぜ `IQ3_S` は単発 48 tok/s なのに全体把握で 22 分もかかったのか？

単発の応答テストでは `48 tok/s` と非常に快適だったのに、実戦のコーディングエージェントでコードベース全体を読ませると一気に重くなりました。背景には以下が複合的に効いています。

* 長文プロンプト＋マルチターンのツール往復が増えるほど、システム RAM 側（`CPU_Mapped`）に置いた約 10.7 GiB の PLE テーブル参照やコンテキスト処理のオーバーヘッドが積み上がる
* 3-bit 量子化＋64k コンテキスト上限では、A100 `Q8_0`（256k コンテキスト）ほど一発で的確なファイル探索・要約ができず、エージェント側の試行回数（ターン数）が増える

「**単発の tok/s が速い ≠ コーディングエージェントとして実用的**」というのは、実際に自分の開発環境でぶつけてみないと分からない非常に大きな学びでした。

---

## まとめ

* **「日本語修正版 Qwen4 の `Q8_0` GGUF が欲しい！」** という動機だけで初めて Hugging Face に公開してみたら、**約1日で 2,540 ダウンロード**され、同じニーズを持つ人が想像以上に多いことを実感しました。
* Qwen4 GGUF を Ollama で動かすなら、**`RENDERER qwen4` / `PARSER qwen4` / `PARAMETER stop`** の 3点セットは必須です（入れないと無限生成で固まります）。
* 用途別のおすすめは明確に分かれました：
  * **エージェント開発・大規模コードベース解析** → A100 80GB で **`Q8_0`**
  * **低コスト（L4 24GB）で日本語チャット・単一コード修正** → **`IQ3_S`**
  * **どうしても軽量に試したい雑談用途** → **`IQ2_XXS`**

モデルファイルや Modelfile の注意点は Hugging Face にすべて公開していますので、ぜひ試してみてください！

* **Hugging Face**: [PhenoX-AI-Alliance/Qwen4-35B-A3B-Uncensored-ja-fixed-GGUF](https://huggingface.co/PhenoX-AI-Alliance/Qwen4-35B-A3B-Uncensored-ja-fixed-GGUF)
* **元モデル**: [soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed](https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed)
* **GitHub**: [PhenoX-AI-Alliance](https://github.com/PhenoX-AI-Alliance)
* **GitHub Sponsors**: [Sponsor PhenoX-AI-Alliance](https://github.com/sponsors/PhenoX-AI-Alliance)
