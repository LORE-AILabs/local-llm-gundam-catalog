# 5. 最小実装・教育・技術試験機

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

特に個人開発の実験実装は、既存の技術情報に基づく暫定対応。機体の固有設定との対応が弱い場合は、学習用原型機という共通の比喩を用いる。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [llama2.c](https://github.com/karpathy/llama2.c) | プロトタイプガンダム（RX-78-1） | 単一Cファイル | 必要最小限の構造を見せる原型機という比喩。単一Cファイルで推論を理解できる教育的実装。 |
| [gemma.cpp](https://github.com/google/gemma.cpp) | ガンダムAGE-1 スパロー | 小型C++・Gemma | 基礎機から軽装・機動性を優先した用途特化型。Gemmaに対象を絞ったコンパクトなC++実装の美学。モデル対応の幅を競う機体ではない。 |
| [Nano-vLLM](https://github.com/GeeeekExplorer/nano-vllm) | 量産型νガンダム（インコム装備） | 軽量vLLM再実装 | νに由来する設計をより限られた構成で実現する比喩。vLLMの主要な機構を小規模コードで再現する教育性。 |
| [Mini-SGLang](https://github.com/sgl-project/mini-sglang) | ガンダムエクシア リペアII | 小型再実装 | SGLang本体の大規模運用に対し、小規模コードで基本機構を理解する再実装。00系の機体思想を残しながら区別する。実装が原作の開発順に従うわけではない。 |
| [tiny-vllm](https://github.com/jmaczan/tiny-vllm) | ガンダムAGE-1 ノーマル | 教育・C++/CUDA | 基本フレームと標準装備が見えやすい。サービングを理解する教育的実装であり、機能範囲の広さより構造の明瞭さ。 |
| [tiny-llm](https://github.com/ricardotk002/tiny-llm-mlx) | ガンダムエクシアリペア | 教育・MLX | 限られた装備で基本性能を発揮する。MLXを使った小さな段階的実装。エクシアとの関係は性能やソフトウェア系譜を意味しない。 |
| [llama3.java](https://github.com/mukel/llama3.java) | ガンダムピクシー | 単一Javaファイル | 小型軽装の近接型。単一JavaファイルでLLMを動かす意外性と構造の見通し。Java一般の速度を評価したものではない。 |
| [gpt-fast](https://github.com/meta-pytorch/gpt-fast) | シャイニングガンダム | PyTorch最適化 | 既存の身体を鍛え、特殊モードで性能を引き出す。PyTorchのコンパイル・最適化機能を最小規模の例に凝縮。 |
| [nanoserve](https://github.com/pjdurden/nanoserve) | ガンダムAGE-1 フラット | 個人・教育：Paged KV・Tritonカーネル・連続バッチを読みやすい規模で実装 | 標準的な構造を維持した見通しのよい機体。主要なサービング機能を読みやすい小規模コードで学ぶことに意義。 |
| [CuInfer](https://github.com/Artemarius/CuInfer) | ガンダムピクシー（フレッド・リーバー機） | 個人・実験：C++17/CUDA・独自カーネル・6GB GPU目標 | 軽装の機体で機動性に特化する。小容量GPUでも独自CUDA実装で動かす挑戦。目標値は実測保証ではない。 |
| [mini-rsllm](https://github.com/obrr-hhx/mini-rsllm) | ガンダムF90（基本機） | 個人・実験：Rust・GGUF・MetalとCPU | 小型フレームから多様な装備へ発展する出発点。RustでGGUFとMetal/CPUの実装を学ぶ実験。Vタイプ固有の機構を割り当てる根拠は不足。 |
| [llm-cpu](https://github.com/lordisrael1/llm-cpu) | 陸戦型ガンダム（地上戦の比喩） | 個人・実験：C++17・CPU・SIMD・投機デコード | CPUという限定された戦場でSIMD・投機デコードを使う。小規模実装の工夫を実用重視の機体に重ねる。 |
| [llm-inference-cpp](https://github.com/fernandojcardenas/llm-inference-cpp) | ガンダムマドロック | 個人・実験：C++20・量子化CPU・文法制約・堅牢なモデル読込 | 実用重視の基礎機に独自の追加装備を組み込む。C++のCPU量子化・文法制約・モデル読込をまとめる。性能の実測は未確認。 |
| [Cheetah](https://github.com/DA3M0/Cheetah) | ガンダムAGE-2 アルティメス | 個人・実験：Rust/C・単一バイナリ・CPU/CUDA/Metal/Vulkan | 環境に応じた装備変更と機動性。Rust/Cの単一バイナリで複数バックエンドを扱う設計。対応の完成度は未確認。 |
| [Tiny-LLM-Inference](https://github.com/wlmrh/Tiny-LLM-Inference) | ガンダム試作0号機 ブロッサム | 個人・実験：C++17/CUDA・Paged KV・スケジューラ | 基本的な機構を組み合わせて検証する試作機。CUDAでPaged KVとスケジューラを学ぶ実験実装。F90 Lタイプの狙撃設定との結び付きは薄い。 |
| [siddhaantxsingh/LLM-INFERENCE-ENGINE](https://github.com/siddhaantxsingh/LLM-INFERENCE-ENGINE) | ガンダムAGE-1 ノーマル（独立実験の比喩） | 個人・実験：Rust CPU・Paged KV・連続バッチ・投機デコード | 標準構成を用いて主要技術を確認する。Rust CPUでKV管理・バッチ・投機を実装すること自体が目的。F90 Dタイプを選ぶ必然性はなかった。 |
| [llama2.rs](https://github.com/gaxler/llama2.rs) | プロトタイプガンダム（RX-78-1） | 教育：単一RustファイルによるLlama 2推論 | llama2.cと同じ単一ソース教育実装の思想をRustで再現するため、同じ原型機に対応。ターンXは高機能な異文明の機体であり簡素な実装の比喩には不適切。 |
| [rustformers/llm](https://github.com/rustformers/llm) | ガンダムMk-IV | 歴史的基盤：Rustの旧LLM実行ライブラリ、メンテナンス終了 | 先行設計から次の世代への実験機。旧Rust実行ライブラリの技術史的価値を評価し、現役推奨や高性能認定とはしない。 |
| [zigllm](https://github.com/local-llm-net/zigllm) | ガンダム試作0号機 ブロッサム | 教育実装／Zig・SIMD、6段階の構造、Tensorから生成へ | 実装の成り立ちを段階ごとに理解できる試作機。調査時点のREADMEでは15アーキテクチャと記載（当方では全構成のビルド可否を未検証）。 |
| [mini-infer](https://github.com/Leotardozc/llm-inference-engine) | ガンダム試作0号機 ブロッサム | 実験／Python・PyTorch・CUDA、Paged KV、連続バッチ、chunk prefill、投機 | 各部品の効果を個別に検証する試作の思想。dry-runやベンチを備え学習・研究に有用。本格運用の成熟度とは別。 |
| [LLM Inference Engine (Kshttij)](https://github.com/Kshttij/llm-inference-engine) | ガンダムAGE-1 ノーマル | 教育・試作／PyTorch、KV、連続バッチ・非同期、GPT-2 124M | 基礎構造を理解して次の機体へ進む。大規模サービングの構成要素を小規模モデルで学ぶ実装。同名のmini-inferとは別。 |
| [bloodemu](https://github.com/rob-berkes/Bloodemu) | ガンダム試作0号機 ブロッサム | 実験／Bloodによるllama.cpp CPUパス再実装、Llama GGUF、M4 Mac mini | 異なる言語で基本回路を再検証する技術実験。同じBlood系列のllama.bloodと別リポジトリ・別実装。 |
| [RustyLLM](https://github.com/nickma80/RustyLLM) | ガンダム試作0号機 ブロッサム | 教育・実験／Rust、GGUF mmap、HTTP API/CLI/WASM、M2 Maxで14モデルを作者確認 | 分かりやすい構造で推論機構を学ぶ試作の美学。製品級の成熟度を認定する趣旨ではなく、コードを読み解ける教育的価値を評価。 |
