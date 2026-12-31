# 4. エッジ・モバイル・ブラウザ・汎用演算基盤

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [Modular MAX](https://github.com/modular/modular) | ∀ガンダム | Mojo・コンパイラ | 従来の運用思想を根本から見直すシステム∀構想と、Mojo・コンパイラ中心で計算実行の構造を再考する発想に共通点。外見の簡素さと内部設計の高度さの対照も魅力。万能性・性能を保証する比喩ではない。 |
| [Candle](https://github.com/huggingface/candle) | ガンダム・ルブリス | Rust軽量ML基盤 | 後続のGUND系技術を支える試作機。CandleはLLM専業でなくRustの機械学習基盤。機体よりそのフレームに近い存在。 |
| [Burn](https://github.com/tracel-ai/burn) | ガンダム・ルブリス・ウル | Rust・多バックエンド | 同じRustという言語でも別の基盤設計。複数バックエンドと学習・推論双方の発展性を、別設計のルブリス系へ重ねる。直接のソフトウェア系譜はない。 |
| [ZML](https://github.com/zml/zml) | G-アルケイン | Zig/MLIR/OpenXLA | G系の技術体系と変形機構。Zig/MLIR/OpenXLAを利用するコンパイラ型の独自設計。汎用計算基盤として区別。 |
| [CTranslate2](https://github.com/OpenNMT/CTranslate2) | ガンダムサンドロック | C++・実務向け | 堅実さと継戦能力。C++の効率的な実装で実務向けのモデル推論を支える。華やかな独自量子化より安定した運用。 |
| [WebLLM](https://github.com/mlc-ai/web-llm) | ウイングガンダム | ブラウザWebGPU | MSから飛行形態へ移る可搬性。インストール先を選ばずWebGPU対応ブラウザで動かす発想。ウイングゼロの火力を理由にする必要はない。 |
| [Transformers.js](https://github.com/huggingface/transformers.js) | ウイングガンダム（EW版） | JavaScript | Webという共通環境へモデルを広げる。JavaScriptと既存Web実行基盤による開発者の親和性。同系統の用途だがWebLLMの派生ではない。 |
| [ONNX Runtime GenAI](https://github.com/microsoft/onnxruntime-genai) | G-セルフ パーフェクトパック | 多種アクセラレータ | 複数の機能をまとめた換装装備。ONNXモデルと実行プロバイダーを組み合わせる可搬性。実際の対応機能はプロバイダーごとに異なる。 |
| [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai) | ガンダムヘビーアームズ | Intel向け | 多数の火器を組み合わせる専門機。IntelのCPU/GPU/NPU等の実行機構を利用する設計。異なるアクセラレータへの最適化を火器の構成に重ねる。 |
| [ExecuTorch](https://github.com/pytorch/executorch) | コアガンダムII | 端末組込み | PyTorchのモデルを小さな端末へ適用する共通コアと用途ごとの組込み。「SmallTideの補給機構＝インパルス」と分離。 |
| [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) | クロスボーン・ガンダムX1 | 端末向け | 小型ながら専用装備を持ち、厳しい環境で活動する。モバイル端末の制約下で効率的なLLM推論を目指す。 |
| [MediaPipe LLM](https://github.com/google-ai-edge/mediapipe) | ガンダム試作1号機 ゼフィランサス | 先行モバイル基盤 | 後続の専用運用に先行する基礎機。MediaPipeのモバイル推論を後継基盤との技術史的な位置づけで評価。 |
| [MNN](https://github.com/alibaba/MNN) | シャイニングガンダム（スーパーモード） | C++モバイル | コンパクトな機体の性能を用途ごとに引き出す。MNNのC++・モバイル向け最適化。gpt-fastと同機体系列だが技術系譜ではない。 |
| [Core ML](https://developer.apple.com/documentation/coreml) | Vガンダム | Apple実行基盤 | 小型の中核と交換可能な構成。Apple端末内のCPU・GPU・Neural Engineを使う実行基盤で、MLXとは別系統。V2との対応は世代差でなく駆動思想の対照。 |
| [Cactus](https://github.com/cactus-compute/cactus) | ライジングガンダム | モバイル・ウェアラブル | 小型・軽快な運用と手元で使える道具としての魅力。スマートフォンやウェアラブル志向で日常利用との親和性を重視。 |
| [picoLLM](https://github.com/Picovoice/picollm) | ガンダムAGE-2 ノーマル | 端末量子化 | 小型端末に適した可搬性を、MSと高速形態の機動性に重ねる。独自量子化で限られた計算資源を生かす。 |
| [Qualcomm Genie](https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk) | ガンダムAGE-2 ダブルバレット | SoC専用 | 標準機とは異なる専用火器。Qualcomm SoCのアクセラレータを利用する専用性。端末依存の条件がある。 |
| [1bit-MONSTER engine](https://github.com/1bit-MONSTER/engine) | ナラティブガンダム（A装備） | 統合実行基盤：Strix HaloのiGPUとXDNA2 NPUを統合・独自HIPカーネルも利用 | 外部ブースターで能力を増す。iGPUとNPUを合わせて使う統合設計。個々の演算器の性質・分担が重要で、性能を単純合算しない。 |
| [FastFlowLM](https://github.com/ROCm/FastFlowLM) | スターゲイザー | 専用実行基盤：AMD Ryzen AI NPU/iGPU、省電力志向・GPUバックエンドはプレビュー | 惑星間探査用の推進システムと長期運用思想。NPU/iGPUでの省電力な推論を、戦闘火力とは別の価値に重ねる。 |
| [mllm](https://github.com/UbiquitousLearning/mllm) | ガンダムローズ | エッジ：モバイル向けマルチモーダル・ARM/x86/Qualcomm NPU | 複数の技巧を精密に扱う。マルチモーダル処理を携帯端末に収め、異なる演算器を使う設計の繊細さ。 |
| [ncnn/ncnn_llm](https://github.com/Tencent/ncnn) | ガンダムF90（基本機） | エッジ・汎用基盤：C++・軽量モバイル推論・Vulkan・LLM例 | 小型MSという開発思想を、C++の軽量なモバイル向け汎用推論基盤に対応させる。LLM専用ではない。寒冷地用Cタイプに結びつける根拠はない。 |
| [LlamaEdge](https://github.com/LlamaEdge/LlamaEdge) | ガンダムF90（Pタイプ） | 実行基盤：WasmEdge/WASI-NN経由でローカル/エッジ展開 | 大気圏突入という異なる運用環境への移行を象徴する換装。WasmEdge/WASI-NNによる実行環境の可搬性を評価。推論性能はバックエンドに依存。 |
| [xFasterTransformer](https://github.com/intel/xfastertransformer) | ガンダムヘビーアームズ改（EW版） | サーバー：Intel Xeon・複数ソケット/ノード | 多数の装備を動員する重装構成。Xeonの複数ソケット・ノードを生かすサーバー向け設計。130との系譜は比喩上のもの。 |
| [Neural Speed](https://github.com/intel/neural-speed) | ガンダムF90（Vタイプ） | 歴史的基盤：Intel低ビット推論、後継ライブラリ案内あり | 先進的な機構の試験装備。歴史的な低ビットCPU推論の実験と発展を評価する。 |
| [FasterTransformer](https://github.com/NVIDIA/FasterTransformer) | プロヴィデンスガンダム | 歴史的基盤：NVIDIAのTransformer最適化、開発はTensorRT-LLMに移行 | ドラグーンという高度な火器制御を持つ専用機。NVIDIAの先行Transformer最適化基盤として、後発の専用機との時代の違いを表現。 |
| [Hugging Face Transformers](https://github.com/huggingface/transformers) | ガンダムF90（標準機・ミッションパック体系） | 汎用基盤：PyTorchモデル実装・generate・ローカルserve、推論専業ではない | 多様なモデルを同じ設計基盤に追加できる拡張性。モデル実装・生成・学習も含む汎用ライブラリで、専用推論エンジンとは区別。 |
| [cera](https://github.com/hyeons-lab/cera) | ガンダムAGE-1 ノーマル（換装思想） | Rust・GGUF・CPU/Metal/wgpu・モバイル/ブラウザ・音声機能 | 共通の中核から利用環境に応じた構成へ展開するAGEの思想。単一コアを多くの端末へ持ち込む可搬性を重視。 |
| [Hanzo AI Engine](https://github.com/hanzoai/engine) | G-セルフ（パーフェクトパック） | Rust・複数モダリティとGPUバックエンド・埋め込みや音声も扱う実行環境 | 用途別機能を一つの機体へ集約する多機能装備。LLM専用の独立速度競争とは別評価。各バックエンドの成熟度は要確認。 |
| [Microsoft Foundry Local](https://github.com/microsoft/foundry-local) | ガンダムAGE-1 フルグランサ | SDK・端末実行基盤／ONNX Runtime、WinML、EP、CPU/GPU/NPU、ローカルモデル管理 | 既存フレームを標準装備で運用可能にする実用性。SDKと実行プロバイダーが実機能力を担う。Azure Arc向けAgents and Toolsとは区別。 |
| [TensorRT Edge-LLM](https://github.com/NVIDIA/TensorRT-Edge-LLM) | ジャスティスガンダム | エッジ専用／C++、TensorRT、Jetson等、投機・モデル変換 | 大規模火力とは別に近接・機動任務へ設計を絞る対照。NVIDIA専用エッジ環境での低遅延、モデル別最適化を評価。v0.12.1 READMEではQwen4のDFlash2/DDTreeを告知。 |
| [GenieX（旧Nexa SDKリポジトリ）](https://github.com/qualcomm/GenieX) | ガンダムAGE-2 ダブルバレット | Qualcomm Snapdragon専用SDK／C、CPU/GPU/NPU、CLI/Python/Java等 | Qualcomm Genieのコミュニティ版SDKで、同じ専用駆動系をパイロットが扱いやすくする。旧Nexa URLがGenieXへ転送されることを確認。汎用NPU全対応ではない。Genie本体とSDKを区別する。 |
| [tinygrad](https://github.com/tinygrad/tinygrad) | ガンダムG-セルフ（基本機） | 汎用ML基盤／Tensor、IR、コンパイラ、JIT、演算融合、学習も可能 | 小さくハック可能な中核から多様な計算機へ展開する思想。完成済みLLMサーバーではなく基盤技術。 |
| [IREE](https://github.com/iree-org/iree) | ガンダムAGE-3 オービタル | 汎用コンパイラ/ランタイム／MLIR、統一IR、エッジからDCまで | 異なる実行環境へ設計を落としていくコンパイラの可搬性。LLM専用エンジンではない。 |
| [vLLM Ascend](https://github.com/vllm-project/vllm-ascend) | νガンダム（HWS装備） | ハードウェアプラグイン／Huawei Ascend NPU、vLLM互換 | 主機のサービング思想を保ちながら特定アクセラレータ向け装備を追加。vLLM本体とは独立エンジンとして競わせない。 |
| [MLX Swift LM](https://github.com/ml-explore/mlx-swift-lm) | Vガンダムヘキサ | Swiftパッケージ／Apple端末、LLM・VLM、量子化モデル・LoRA | 基本の技術系統を別の開発言語とアプリ組込みに適応させる。Appleの開発者向け親和性が魅力。 |
