# 6. 番外編：新興・探索候補（当カタログにおける調査情報不足・暫定収録）

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

以下は暫定的な機体対応であり、固有機体の性能・装備と一対一で対応するほどの根拠がない項目も含む。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [xolotl](https://github.com/indras-mirror/xolotl) | ガンダムTR-6 インレ | VRAM/RAM/NVMe階層化 | 段階的に構成要素を重ねる巨大システム。VRAM/RAM/NVMeの階層配置を、拡張装備の構造に重ねる。 |
| [Basalt](https://github.com/jesdga95/basalt) | ガンダムレオパルドデストロイ | Blackwell特化・Strata由来・複数モデル（Qwen、DeepSeek、Inkling、Gemma、GLM等）・MoE Expert RAM配置・複数GPU・DGX Spark・OpenAI/Anthropic API | 専用の重火力を集中的に強化した機体。Blackwell専用演算と複数資源を利用する専門性を評価。Strata由来だが機体の系譜は技術系譜と一対一ではない。2026年12月時点のREADME記載に基づく。 |
| [capy-flash](https://github.com/valeriodolci/capy-flash) | ガンダムハルート | 2GPU・NVFP4 | 複合機構と複数の能力の協調。2 GPU・NVFP4に特化した運用を、複数のシステムを連携する機体に見立てる。 |
| [strixite](https://github.com/shawnshekari/strixite) | ガンダムアリオス | Strix Halo専用 | 高速形態へ変形する特化型。Strix Halo向けの統合メモリ活用と機動性の追求。特定環境での実用性が本質。 |
| [lithos-metal](https://github.com/lithos-ai/lithos-metal) | ガンダムナドレ | Metal megakernel・投機 | 外装より内部機構の機能が重要な機体。Metal megakernelで演算をまとめ、投機的デコードで処理を工夫する内部設計。 |
| [coachwhip](https://github.com/1picassoai/coachwhip) | ガンダムサバーニャ | Apple MoE | 多数のライフルビットを統制する。MoEの複数エキスパートをApple環境で処理する専門性。個々のビットと演算は厳密には別物。 |
| [reflex](https://github.com/lateos-ai/reflex) | ガンダムスローネアイン | Rust/CUDA・エージェント応答 | 独自構造を持つ小規模開発の専門機。Rust/CUDAによる低遅延を重視する設計を、特定任務を担う機体に重ねる。 |
| [jitllm](https://github.com/jitllm/jitllm) | ガンダムAGE-1 ノーマル（AGEシステムを象徴） | Go・JITカーネル | AGEシステムが戦闘データから必要な装備を生み出す思想。Goから必要な演算カーネルをJIT生成する発想に対応。自動生成の方式は異なる。 |
| [mdma](https://github.com/seuros/mdma) | ガンダムF90（ミッションパック体系） | Rust・多数バックエンド | 共通本体に目的ごとの装備を付ける。複数バックエンドを持つRust実装に対応。後段の汎用基盤にも同機体を使うが設計の比喩であり派生関係ではない。 |
| [sonicboom](https://github.com/hardenedlinux/sonicboom) | ガンダムベルフェゴール | C++/CUDA・C ABI | 特定用途に特化した試作機としての独自性。C ABIで独自CUDA実装を接続できる設計。当方で性能・成熟度未確認のため暫定対応。 |
| [pulsarlm](https://github.com/cosmonomic/pulsarlm) | ガンダムヴァサーゴ | 古い低注意トークン削減 | 伸縮する機構を象徴に、必要な情報を残し古い低注意トークンを省く可変的な扱いを重ねる。品質への影響は要検証。 |
| [opentpu](https://github.com/fesens/opentpu) | ガンダムTR-1 ヘイズル | FPGA実装 | 技術試験機にふさわしい設計。FPGAによる計算ハードウェアそのものの試作であり、完成した汎用エンジンとは区別。 |
| [hyperqwen](https://github.com/syv-ai/hyperqwen) | ガンダムレオパルド | 単GPU向けvLLM改修 | 火力を限定した構成の中で最大化する。単GPU向けのvLLM改修を、一つの戦場に特化した実装に重ねる。 |
| [xLLM](https://github.com/xLLM-AI/xllm) | ガンダムスローネツヴァイ | 中国系アクセラレータ | 特定の駆動・装備体系を使う専用機。中国系アクセラレータを対象に推論基盤の選択肢を広げる。出自を善悪に結びつけない。 |
| [FastDeploy](https://github.com/PaddlePaddle/FastDeploy) | ガンダムスローネドライ | Paddle・多ハード | 電子的な支援と連携を得意とする機体。Paddle系の実行技術を複数のハードウェアへ展開する基盤。 |
| [Chitu](https://github.com/thu-pacman/chitu) | ガンダム・グシオンリベイクフルシティ | 混合・分散 | 複数の腕・火器による多方向対応。CPU/GPU混合と分散処理の多資源活用を重ねる。 |
| [ATOM](https://github.com/efeslab/Atom) | ガンダムグリープ | AMD Instinct・AITER | 高出力な専用設計。InstinctとAITERを利用したサーバー最適化は、適合する機材での能力を追求する姿勢に対応。 |
| [mehbul/strata](https://github.com/mehbul/strata) | ガンダムEz8（地上運用の比喩） | 実行・最適化層：同名別プロジェクト、Windows ROCm・llama.cppの重み配置と計測最適化 | 同名の別プロジェクト。llama.cppの重み配置・計測を対象環境に合わせて調整する設計を、現地改修機に重ねる。 |
| [mlxcel](https://github.com/lablup/mlxcel) | G-セルフ（宇宙用パック） | 実行基盤：Apple/NVIDIA/AMDを対象とする多モーダルサービング、対応条件要確認 | 用途に応じた構成と多様な環境への展開。多モーダルサービングと対応バックエンドの広さを換装思想に重ねる。対応条件は要確認。 |
