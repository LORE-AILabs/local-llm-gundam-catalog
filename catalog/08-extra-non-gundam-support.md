# 8. 番外編：ガンダム以外の機体・支援装備

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [llamafile](https://github.com/mozilla-ai/llamafile) | コア・ファイター（番外・支援機） | 単一実行ファイル | 一つで持ち運べる小型中核。単一実行ファイルへのパッケージ化が本質。 |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | ハロ（番外・支援ロボット） | GUI・ローカル | 専門知識がない人も手元で扱えるインターフェース。GUIと配布・運用の価値を、機体そのものではなくパイロットの相棒に例える。 |
| [TabbyAPI](https://github.com/theroyallab/tabbyAPI) | Gディフェンサー（番外・支援機） | ExLlamaのAPI層（非ガンダム） | 本体の能力を拡張する支援装備。ExLlamaの推論機能をAPIとして提供する層で、独自推論エンジンではない。 |
| [Docker Model Runner](https://github.com/docker/model-runner) | ホワイトベース（番外・母艦） | コンテナ運用（非MS） | 機体を搭載・整備して展開する母艦。コンテナで推論エンジンを運用する役割が直接対応。 |
| [TextGen](https://github.com/oobabooga/textgen) | メタス（番外・非ガンダムMS） | 複数バックエンド切替（非ガンダム） | 変形・支援の器用さ。複数バックエンドを扱うWeb UIで、戦闘力は選択したエンジンに依存。 |
| [RamaLama](https://github.com/containers/ramalama) | コア・ブースター（番外・支援機） | コンテナ実行（非MS） | 既存機の中核を支援して展開する機体。コンテナ化した推論環境を動かす実行層。 |
| [exl3-fast-quant](https://github.com/MiaAI-Lab/exl3-fast-quant) | F91用の製造・整備設備（番外・比喩） | 量子化工程支援：ExLlamaV3のtrellis quantizer CUDAカーネル、Python LDLQ、マルチGPU処理の改修パッチ。開発者の限定条件で約1.8〜2.5倍、ビット一致検証あり | F91（ExLlamaV3）の装備を製造する工程を高速化する支援技術。独立推論エンジンや推論速度の改善ではないため番外扱い。v1.1.0には品質改善のための変更もあり、全変更が従来とビット一致するという意味ではない。 |
| [OasisKV](https://arxiv.org/abs/2608.08097) | Gファルコン（番外・支援装備） | 研究・特殊兵装：推論時のKVキャッシュをHBM外に保持し、先読みで必要なブロックを選択・転送する疎なAttentionシステム | 原典研究の外部に保持されたキャッシュを必要な時に連携させる構想を、支援装備として表す。BasinKVのオーキスとは研究・実装の区別。近似Attentionの品質は条件依存。 |
| [BasinKV](https://github.com/zellige-ai/basinkv) | オーキス（番外・外部支援装備） | 特殊兵装・関連実装：OasisKVの先読みアーキテクチャを実装・拡張。RAM/NVMe等を利用するKVキャッシュ管理、llama.cpp・SGLang・vLLM V1への統合 | 巨大な外部装備から必要な資源を供給するオーキスの思想。独立エンジンではなく既存機体に装備される拡張技術。対応機能・実際の性能・品質は統合先と条件ごとに確認。 |
| [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) | アークエンジェル（番外・母艦） | 分散推論オーケストレーション・KV-aware routing・Prefill/Decode分離・複数エンジン統合 | 個別の戦闘機ではなく複数の機体を指揮・配置して全体戦力を高める母艦。データセンター向け支援層として扱う。 |
| [llm-d](https://github.com/llm-d/llm-d) | ネェル・アーガマ（番外・母艦） | Kubernetesベース分散推論・vLLM等と統合・推論ルーティングとスケジューリング | 個々のMSを適切な任務へ割り当てる指揮・運用の価値。推論本体の演算速度とは別の評価軸。 |
| [Mooncake](https://github.com/kvcache-ai/Mooncake) | ミーティアユニット | KV中心の分離サービング・転送エンジン・共有ストア | 複数のガンダムに接続できる大型追加装備。KV転送・分散記憶を本体外で補強し、主要エンジンへ統合する実績に注目。生成精度自体を上げる技術とは限らず、ネットワーク構成の影響が大きい。 |
| [LMCache](https://github.com/LMCache/LMCache) | メガ・ライダー | KVの保存・再利用・配置を管理する外部層 | 追加資源を与える支援プラットフォーム。再計算を避けるKV再利用の価値。Mooncakeとの連携もあり相互排他的ではない。 |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | マグネット・コーティング（機構技術） | GPUカーネルライブラリ／Attention、GEMM、MoE、低精度・複数バックエンド | 機体そのものではなく、複数の機体の反応と動作効率を引き上げる基盤。vLLM等に組み込まれて初めて実行エンジンとして機能する。 |
| [llama-swap](https://github.com/mostlygeek/llama-swap) | アーガマ（発艦管制の比喩） | Go製ローカルモデル・サーバー切替プロキシ、複数API、オンデマンド起動 | 必要な任務ごとに搭載機を呼び出す母艦。モデルの切替と解放を管理し常駐資源を節約する。実際の生成は外部ランタイムが担う。 |
| [Triton Inference Server](https://github.com/triton-inference-server/server) | エターナル | 複数バックエンドの統合サーバー、バッチ、同時実行、モデル配備 | 多数の機体の実行を配備・管制する母艦。クラウドだけでなくエッジ等に配置可能。LLMの演算カーネルそのものではない。 |
| [Resin](https://github.com/ekzhang/resin) | コア・ブロック・システム（構造技術） | Rust製スケジューラ、KV・メトリクス、Python Runnerと専用forwardを組む部品群 | 完成機体ではなく機体を組み立てる中核部品。README自身が独立エンジンではないと明記。専用カーネルを作る開発者に向く。 |
| [Basalt Studio](https://github.com/ProteusFR/Basalt-Studio) | ハロ（番外・支援ロボット） | 番外・運用統合／Windows、Basaltのインストール・モデル管理・チャット | 乗り手が特殊な機体を扱えるよう準備を助ける相棒。エンジン本体はBasalt、作者テスト済みはRTX5090。 |
| [Conduit](https://github.com/christopherkarani/Conduit) | Gディフェンサー（番外・支援機） | 番外・SDK／Swift、型安全schema・tool call、MLX/CoreML/llama.cpp等のprovider抽象 | 既存機に接続して運用を補強する設計。ローカルとクラウドの統一APIであり新規演算エンジンではない。 |
| [ora-vllm](https://github.com/OraLLMCompress/ora-vllm) | ミーティアユニット（番外・支援装備） | 番外・vLLMプラグイン／GGUF exact-wire＋EXL3、CUDA、humming-kernels、packed重み直接利用 | vLLM本体に量子化重みの演算能力を追加する外部装備。重複したVRAM重みを保持しない構想。vLLMの新独立エンジンではない。 |
| [OpenDynamicGGUF](https://github.com/alanyao91168/OpenDynamicGGUF) | ガンダムAGEシステム（番外・開発支援機構） | 番外・量子化工程／tensor group感度を計測、サイズ予算つきmixed precision・レシピ・品質レポート | 目的と資源制約に応じ装備の仕様を設計する。推論核ではなく量子化工程の支援。記載は調査時点のREADMEに基づき、モデル全体に対する実行結果や精度を当方が保証するものではない。 |
| [Tokenburner](https://github.com/yzguy128/tokenburner) | ハロ（番外・支援ロボット） | 番外・Linux運用／Bash起動管理、ローカルモデル/エンジン切替、GPUメモリ確認・更新差分 | 複数のエンジンを保有するパイロットが機体を切り替え、整備状況を理解しやすい。推論本体ではない。2026年12月30日の初回告知および公開READMEに基づく。 |
| [mlx-kquant](https://github.com/asher/mlx-kquant) | Gディフェンサー（番外・支援機） | 番外・MLX拡張／C++/Metal、K/IQ/その他低ビットcodecs、量子化matmul・LoRA | MLX本体にGGUF系の低ビット演算能力を追加する拡張装備。gmlxで利用される。単独の推論サーバーではなく演算・量子化ライブラリ。 |
