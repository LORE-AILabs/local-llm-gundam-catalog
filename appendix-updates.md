# 付録：既掲載プロジェクトの動向・差分記録

図鑑に掲載済みのプロジェクトについて、後日の調査で確認した更新・差分を記録する。掲載項目そのものは catalog/ の各表を参照。

## 2026-12-14 既掲載プロジェクトの重要な動向

| プロジェクト | 12月14日確認時点の更新・補足 | 参照先 |
|---|---|---|
| llama.cpp | v1.1.1（12月4日）の公開とローリングビルドの継続を確認。Qwen4-35B-A3B等への対応が進む。安定タグとビルド番号は区別。 | [公式リリース](https://github.com/ggml-org/llama.cpp/releases)・[リリース追跡](https://localmodelwatch.tsuchitsuchi.com/en/engines-en/) |
| vLLM | v0.35.0（12月8日）。サービング基盤の継続更新。旧版との互換性や既定値はリリースノート参照。 | [公式リリース](https://github.com/vllm-project/vllm/releases) |
| SGLang | v1.0.0のリリースを確認。扱えない設定を明示的に拒否する方向の変更など、運用上の互換性に注意。 | [公式リリース](https://github.com/sgl-project/sglang/releases) |
| Magnitude | GPU・RAM・NVMeへの階層配置、機器別のカーネル調整、Expert先読み、投機的デコードが設計の中心。12月14日時点の追跡情報でCLI 0.3.30。複数GPU・メモリ計画の修正が進む一方、環境固有の不具合報告も残る。 | [README](https://github.com/magnitudedev/magnitude)・[Releases](https://github.com/magnitudedev/magnitude/releases)・[FAQ](https://github.com/magnitudedev/magnitude/blob/main/docs/faq.mdx)・[Issue #571](https://github.com/magnitudedev/magnitude/issues/571)・[版追跡](https://localmodelwatch.tsuchitsuchi.com/en/engines-en/) |
| TensorFold | リリース履歴で独自TFQ3重み形式、Inkling 2 MiniのCUDA/Metal対応、サーバーのモデル切替や並列ストリーム改善などを確認。スマートフォン向けは別プロジェクト（tensorfold-iphone）として掲載。 | [公式リリース](https://github.com/ashhart/TensorFold/releases) |
| TandemEngine | 旧称TandemLLMと同一。現行リポジトリに統一。READMEのv0.8系説明ではQwen3.8-Flash-Nextの画像入力・並列スロット・キャッシュ操作等を確認。単一DGX Spark・一度に一モデルという制約も記載。 | [README](https://github.com/TandemLLM/TandemEngine) |
| LocalAI | v5.2.0（12月5日）の公開をリリース追跡で確認。独立エンジンではなく複数バックエンド統合層という分類は維持。 | [公式リリース](https://github.com/mudler/LocalAI/releases)・[リリース追跡](https://localmodelwatch.tsuchitsuchi.com/en/engines-en/) |
| YASAKANI | 開発者発信では温度ありDFlash 2、Looped-Qwen4、Windows安定性・再現性の改善を報告。自由生成速度と編集コピー速度は引き続き区別。対応環境・ビルド条件と独立再現は要確認。 | [公式リポジトリ](https://github.com/yasakani-dev/yasakani) |
| ExLlamaV2 / TGI | 本図鑑では、後継・代替実装の普及を踏まえ歴史的実装として分類している（最新の保守・提供状況は各公式リポジトリを参照）。 | [ExLlamaV2](https://github.com/turboderp-org/exllamav2)・[TGI](https://github.com/huggingface/text-generation-inference) |

## 2026-12-17 既存勢の重要な更新

### 既存勢の重要な更新（確認時点の公式公開情報）

| プロジェクト | 最新の確認内容と選考に与える影響 | 出典 |
|---|---|---|
| llama.cpp | v1.2.0（12月16日UTC）公開。MoEキャッシュのグラフ内管理・直接I/O・prefill作業領域の再使用、投機時のバッファ共有、DFlash/DSpark等の改良。地味だが換装能力・継戦・功労の評価をさらに強化。 | [公式v1.2.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) |
| Magnitude | CLI 0.3.35（12月17日JST）。MoEストリーミング時のVRAM見積り、prefill停止、ドラフタ配置、API互換等の修正。活発な設計進展と不具合修正が続いており、確認時点では利用環境ごとの安定性確認が望ましい。 | [公式リリース](https://github.com/magnitudedev/magnitude/releases) |
| TensorFold | 1.4.4（12月15日UTC）。mlx_tfのMetal 4.1 NAX、vulkan_tfの投機・演算改善、空きメモリに応じた並列受付、Inkling 2 Mini Base等、SealKV/QTIPのホスト参照実装。既定精度の保持は作者の宣言と検証に依存し、全モデル・全機能の保証とはしない。技術革新賞の根拠がさらに強くなった。 | [公式v1.4.4](https://github.com/ashhart/TensorFold/releases/tag/v1.4.4) |
| YASAKANI | 最新確認v0.7.5（12月13日）、12月14日記録を補強。長い生成後のQwen4チェックポイント再利用、プロンプト境界キャッシュ、ツール呼出し計数・診断を改善。READMEにはRTX 5090・温度0.6の日本語説明で210.9→251.0 tok/s、Pythonコード216.3→439.9 tok/sの開発者測定が記載。さらにAMD RDNA4の寄稿者報告もあるが、作者は実機未検証と明記。編集コピー速度を初めて根拠から外し、自由生成・応答性を評価し直した。 | [公式リリース](https://github.com/yasakani-dev/yasakani/releases)、[README](https://github.com/yasakani-dev/yasakani) |
| ExLlamaV3 | v1.7.4（12月13日）はマルチGPU時のQSA/DSAオフロード修正・ホットトークンプール追加。現READMEはCUDAとROCmの対応、EXL3、CPU MoEオフロードを記載。速度・品質・機動力の有力対抗馬。ただしApple等には同条件で対応していない。 | [公式リリース](https://github.com/turboderp-org/exllamav3/releases)、[README](https://github.com/turboderp-org/exllamav3) |
| Strata | 対応モデル・実行基盤・デスクトップ配布を継続拡張する本家に加え、今回複数の派生を発見。巨大MoEの負担をGPU以外にも分散する思想が多数の別実装に波及したことを、限界突破賞の再選考に反映。 | [本家](https://github.com/Niko1221/Strata)、[Landscape](https://github.com/kapojko/llm-engine-list) |

## 2026-12-30 既存機の主な改修・リリース動向

### 既存機の主な改修・リリース動向（12月17日以降）

| エンジン | 公開版・日付（UTC基準。JSTは翌日になる場合あり） | 技術的な差分・選考への反映 |
|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp/releases) | v1.2.0系＋rolling [b13758](https://github.com/ggml-org/llama.cpp/releases/tag/b13758)（12/28）・[b13802](https://github.com/ggml-org/llama.cpp/releases/tag/b13802)（12/29） | b13758のディスク裏付けMoEホストキャッシュにより、デバイスキャッシュmiss時のExpert読出・ホスト配置・direct I/Oを整備。b13802はCUDA/HIPのsmall-K MMVQループの削減。換装能力・歴史的功労評価を補強。GPUメモリ不足がすべて解決するわけではない。 |
| [Magnitude](https://github.com/magnitudedev/magnitude/releases) | CLI 0.3.59（12/29、JST 12/30） | WSL2 CUDAのVRAM計算誤認、複数GPU＋MTP長文OOM、CPU冷起動時のdeadlock、同時モデルロードの排他等を修正。0.3.35からの活発な改善は魅力である一方、安定性は実装・環境ごとに確認。 |
| [TensorFold](https://github.com/ashhart/TensorFold/releases/tag/v1.5.1) | 1.5.1（12/29） | セキュリティ・信頼性・精度検証優先。Volta sm70のQwen4/Flash-Next、Windows HIPネイティブサーバービルド、Metal・CUDA・Vulkan・CPUの修正。bit-exactはリリースの主張・検証条件に基づく。技術革新賞維持。 |
| [Ollama](https://github.com/ollama/ollama/releases/tag/v0.40.26) | 0.40.26（12/24） | Muse Glimmerのtool call処理、MLX runnerでクライアント編集後のprompt cache、Responses APIストリーム、macOS導入を改善。パイロット親和性賞の有力対抗。 |
| [vLLM](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) | 0.36.0（12/25） | Qwen4 MoEをNVIDIA/ROCm/XPUに拡大、Amazon Ergoや各種マルチモーダル、Rust frontend・Anthropic互換、KVイベント等を強化。大規模火力・サービス統合で引き続き有力。 |
| [SGLang](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) | 1.0.1（12/22） | Qwen4、Inkling 2、Amazon Ergo等を追加。特定モデルで中間層を複数回実行するtraining-free-loopを導入し推論計算量と品質の選択肢を広げる。大規模サービング、複数ターンエージェントも強化。 |
| [Basalt](https://github.com/jesdga95/basalt/releases) | 0.12.0（12/28） | 複数モデルでベースを共有するLoRA/コントロールベクトル、Hy4.1-flash、Muse Glimmer/Mistral 5 NanoのK/Vホスト格納、障害修正。Caldera、Nest-LLMなどの系譜も含め、重火力＋編隊運用の進化。 |
| [QEngine](https://github.com/bpx03/QEngine/releases/tag/v2.7.2) | 2.7.2（12/29） | 長文prefill中にも別会話の応答を進める処理、画像キャッシュ、複数会話のドラフト、会話メモリ枯渇やtool callの修正。並行エージェント作業の中心候補として次世代期待賞へ。 |
| [Halogen Flash Server](https://github.com/peonist-ai/halogen-flash-server) | README記載0.27.0 | LoRAを要求単位で選択するLoom、多種の入出力、SSD prompt cache等の方向性。特定SoCにおける会話応答時間の重視は今後の評価軸。 |

この表は確認できた重要差分であり、掲載全件のリリース・最新コミット一覧ではない（2026-12-30時点）。変更版が確認できなかった既存機の説明・選定判断は前回版を引き継ぐ。

## 2026-12-31 既存掲載・公開版の差分

### 既存掲載・公開版の差分

| プロジェクト | 公開版・確認日 | 重要差分 |
|---|---|---|
| llama.cpp | [b13812](https://github.com/ggml-org/llama.cpp/releases/tag/b13812)、[b13833](https://github.com/ggml-org/llama.cpp/releases/tag/b13833)、[b13838](https://github.com/ggml-org/llama.cpp/releases/tag/b13838)、[b13842](https://github.com/ggml-org/llama.cpp/releases/tag/b13842)（12/30 UTC〜12/31 JST、rolling pre-release） | OpenVINO NPUのcache hit時ロック回避・投機修正・CPU offload・NPU vision、SYCL FP32/FP16パッケージ統合、non-causal decision modelのprompt共有修正、投機yield workerをタスク時のみ起床する変更。b13842は確認したビルドであり、この後の全コミットを保証しない。 |
| mofumofu | [v0.4.0](https://github.com/qweqweewqe7-create/mofumofu/releases/tag/v0.4.0)（12/30発表） | RDNA4 INT8/FP8 WMMA prefill、Gemma/Qwen/Inkling/NemoChonk/Museの改善、コンテキスト長選択、thinking level、idle unload、tool callとpin limit等の調整。作者の1枚GPU・投機あり条件でGemma 4 26B A4B 305.6 TG (tok/s)、Qwen4-35B-A3B 226.1 TG。別の量子化・ドラフト・GPUと単純比較しない。 |
| ExLlamaV3 | [v1.7.6](https://github.com/turboderp-org/exllamav3/releases/tag/v1.7.6)（12/25、前回差分補完） | GEMM/autotuner、Inkling-2 TP、Hy4.1 DFly2.1、ROCm prefill、Muse Glimmer 1.5のDFlash2/vision、generator overheadを改善。機動性能賞の対抗候補として引き続き重視。 |
| Magnitude・TensorFold・Ollama・vLLM・SGLang | 前回記載版を引き継ぐ | [Local Model Watch 12/30版](https://localmodelwatch.tsuchitsuchi.com/en/engines-en/) と既存公式リリースを参照。今回の短期間巡回で全プロジェクトの新規変更を否定するものではない。 |
