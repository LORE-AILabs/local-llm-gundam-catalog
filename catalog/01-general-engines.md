# 1. 汎用・高性能・新興の独立推論エンジン

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | RX-78-2 ガンダム | C/C++・GGUF・多バックエンド・派生の基礎 | 初代という知名度だけでなく、単独で実用になる基本装備とコア・ブロック式の構造。GGUFと複数バックエンド、膨大な派生機を生んだ母体という文化的な重み。 |
| [vLLM](https://github.com/vllm-project/vllm) | νガンダム | Paged KV・連続バッチ・総合力 | フィン・ファンネルを精密に統制する総合戦闘機。動的バッチングとPagedAttentionで多数の要求・KVを効率的に扱う。単発速度より全体戦闘力。 |
| [SGLang](https://github.com/sgl-project/sglang) | ダブルオークアンタ | RadixAttention・構造化生成・対話 | クアンタムシステムとソードビットが象徴する高度な情報連携。RadixAttentionによる共有と生成制御は対話・複合タスクという設計思想に対応。 |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | ストライクフリーダムガンダム | NVIDIA特化・高性能カーネル | 専用の高性能な駆動・火器・ドラグーンを総動員する豪華な専用設計。NVIDIAの計算資源を引き出すが他社環境で同じ強みは得られない。 |
| [ExLlamaV3](https://github.com/turboderp-org/exllamav3) | ガンダムF91 | EXL3・民生GPU・量子化 | 機体小型化と高性能の両立、V.S.B.R.の特化した設計。EXL3でメモリ容量と推論品質・速度の均衡を追求する。量子化は無損失とは限らない。 |
| [mistral.rs](https://github.com/EricLBuehler/mistral.rs) | Ζガンダム | Rust・ISQ・多様なモデル | MSとウェイブライダーを切り替える機体。Rustの構造化された実装と、モデル・バックエンド・量子化の切替を変形機構に対応させる。 |
| [MLX LM](https://github.com/ml-explore/mlx-lm) | V2ガンダム | Apple Silicon・統合メモリ | ミノフスキー・ドライブという駆動方式そのものの革新。Appleの統合メモリを使うMLXの素直な設計は専用機ならではの美しさ。 |
| [MLC LLM](https://github.com/mlc-ai/mlc-llm) | ガンダムAGE-3 | TVM・対象別コンパイル | ウェアを交換して戦場に適応する大型機。モデルを対象プラットフォーム向けにコンパイルする設計と、対象ごとに装備を組み替える思想。 |
| [Strata](https://github.com/Niko1221/Strata) | ガンダム・バルバトス | モデル特化・民生GPU/CPU・MoE・複数ハードウェア対応 | 露出したフレームと現場改修が象徴。限られた民生資源で巨大MoEを動かすための配置と実装の工夫。多数の派生機の起点となったことも、改修を重ねるバルバトスの機体系列に重なる。 |
| [ds4](https://github.com/antirez/ds4) | ガンダムX | C・DeepSeek V4系等に対応・SSDストリーミング（常駐推論の方が速い場合あり） | 月から外部エネルギーを受けるサテライトキャノン。SSDストリーミングで内蔵メモリの容量制約を越える発想。低メモリで巨大モデルを扱えるがストレージは速度との交換条件。 |
| [hipfire](https://github.com/warpfront/hipfire) | ガンダムエクシア | Rust・RDNA/HIP専用カーネル | セブンソードによる近接戦特化。RDNA/HIP向けの手書き演算で対象ハードに深く切り込む専門性。AMD一般の性能保証ではない。 |
| [Ocak](https://github.com/Mechres/ocak) | ガンダムアストレイ レッドフレーム | Rust・独自Vulkan・HIP | 独自の改修とガーベラ・ストレートを象徴する職人の機体。自らVulkanカーネルを組む設計の個性、低レイヤーからの独立性。 |
| [ZINC](https://github.com/zolotukhin/zinc) | ガンダムアストレイ ブルーフレーム | Zig・Vulkan/HIP/Metal | 任務ごとの換装と異なる装備への適応。Zigを用いた複数バックエンド設計を、用途ごとに姿を変える機体へ対応。 |
| [Magnitude](https://github.com/magnitudedev/magnitude) | ガンダムAGE-FX | カーネル自動調整・異種資源 | AGEシステムの発展を経た設計とCファンネルによる精密制御。環境に応じてカーネルを調整する仕組みを学習・適応の思想に重ねる。 |
| [vllm.cpp](https://github.com/localai-org/vllm.cpp) | ガンダム試作1号機フルバーニアン | 独自C++20・Paged KV・バッチ | 宇宙戦向け推進機構を強化した試作機。vLLM的な機能をC++で再構成し、ネイティブ実行の軽快さを狙う。vLLMの公式派生と断定しない。 |
| [Janas](https://github.com/prabanta-dev/janas) | クロスボーン・ガンダムX1 フルクロス | Pure C・NVMe・巨大MoE | 小型の本体に複数の追加装備を集約。Cの簡潔さとNVMeを活用して大きなモデルを扱う、資源制約に抗う独立設計。 |
| [Kapitsa](https://github.com/nace-ai/kapitsa) | ガンダムキュリオス | C++20・Metal/Neural Engine | 高速移動用の変形を持つ機体。Appleの専用演算器を使い分け、応答性を追求する機動性重視の設計。 |
| [FastLLM](https://github.com/ztxz16/fastllm) | ΖΖガンダム | C++・GPU/CPU/ディスク | 大型火力と複合機構を併せ持つ。CPU・GPU・ストレージを組み合わせる幅広い運用、ネイティブ設計の重厚さ。 |
| [LMDeploy/TurboMind](https://github.com/InternLM/lmdeploy) | インフィニットジャスティスガンダム | 量子化・高性能推論 | 量子化・サービングを組み合わせる専用高性能機。FullTideの開発系譜と無関係なデスティニー重複を解消。ジャスティスとも技術系譜ではなく専門性の比喩。 |
| [LightLLM](https://github.com/ModelTC/LightLLM) | ガンダムデュナメス | トークン単位KV管理 | 精密射撃の専門家。トークン単位のKV管理で細かな資源配分を行う。高スループットと管理精度の両立に注目。 |
| [ExLlamaV2](https://github.com/turboderp-org/exllamav2) | ガンダムF90 | EXL2・前世代 | F91につながる小型化時代の試作機。EXL2で効率を追求した先行世代としての技術的価値。 |
| [TGI](https://github.com/huggingface/text-generation-inference) | ガンダムMk-II | 歴史的サービング基盤 | 後続機へ機体構造の思想を伝えた名機。TGIのサービング技術の歴史的位置。現行最先端性能の評価ではない。 |
| [DeepInfer](https://github.com/deepseek-ai/DeepInfer) | マイティーストライクフリーダムガンダム | 大規模推論・専用最適化 | 支援装備を統合した高性能専用機の存在感。大規模モデル向けの専用最適化を象徴するが、他方式より常に最速とはしない。 |
| [TokenSpeed](https://github.com/lightseekorg/tokenspeed) | ガンダムシュピーゲル | エージェント向け制御・実行分離 | 直接火力の大きさより身軽さと技巧を重視。制御と実行の分離を、エージェント要求への素早い対応に重ねる。 |
| [TensorFold](https://github.com/ashhart/TensorFold) | ダブルオーライザー | Zigネイティブ・Metal/CUDA/Vulkan（対応モデル・成熟度はバックエンド別）・投機的デコードの正確性検証・プロンプト再利用。HIPは対応状況を個別確認 | ドラフトと本体による検証を安定稼働させる、という協調の美学。ツインドライヴと支援機の合体を比喩にする。機体が数学的に出力を検証するという意味ではない。 |
| [goinfer](https://github.com/townsendmerino/goinfer) | ガンダムアストレイ レッドドラゴン | 独立：Go・cgo不要・単一バイナリ・幅広いモデル実装、Inkling 2 Mini CPU対応 | 手作りの追加装備と柔軟な改造。Goで多数のモデルアーキテクチャを独自に実装する職人性。レッドフレームとのソフトウェア系譜はない。 |
| [minfer](https://github.com/yusiwen/minfer) | ガンダムデルタカイ | 独立：Rust・独自計算グラフ、演算融合、CUDA/Metal/CPU | デルタ系の流麗な変形機構と試験的な機体制御。Rustの計算グラフ、演算融合、複数バックエンド分配を構造上の美しさとして評価。デルタプラスよりガンダムの条件に適合。 |
| [Ferrum](https://github.com/sizzlecar/ferrum-infer-rs) | ガンダム・グシオンリベイク | 独立：Rust・単一バイナリ・スケジューラ/KV/サンプラー分離 | 既存の機体構造を見直し用途に合わせる。Rustの独立したモジュールと単一バイナリの実用性を、再構成された内部構造に重ねる。Strataの派生という意味ではない。 |
| [strata-inference](https://github.com/stratalab/strata-inference) | ガンダム・マルコシアス | 独立・別系統：同名別プロジェクト、Rust・GGUF・独自CPU/GPUスタック構想 | 独自のフレームを持つ試作機の存在感。RustのCPU/GPUスタックを構想する同名別系統。実装成熟度は未確認。 |
| [TandemEngine（旧称TandemLLM）](https://github.com/TandemLLM/TandemEngine) | ダブルオーガンダム | 独立：DGX Spark専用・ドラフトと検証・会話キャッシュ | 二つの機構を協調させる発想。ドラフトと検証を組み合わせるDGX Spark向け実装。TensorFoldと設計原理の共通性を機体系列に反映するが技術系譜ではない。 |
| [RAI](https://github.com/Classevelabs/rai) | ガンダムマックスター | 独立：Rust・CPU専用・手書きAVX2・4bit・投機デコード | 手書きのAVX2低ビット演算でCPUの力を引き出す技巧。GPUを主武装にしないCPU特化の個性。ボクシングによる戦闘の比喩。 |
| [InferLLM](https://github.com/MegEngine/InferLLM) | 陸戦型ガンダム | 軽量エンジン：CPU・量子化・llama.cppを参考にした構造 | 限られた装備を用いて日常的な運用を成立させる。小型・CPU中心の量子化実装に実用性を重ねる。 |
| [Inferflow](https://github.com/inferflow/inferflow) | ガンダムAGE-1 レイザー | 独立・混合：C++・設定ファイル中心のモデル追加、CPU部はggml/llama.cpp由来 | 特定の役割に適した軽装備の試作機。設定によるモデル追加やCPU実装の再利用が魅力。小型であることだけを評価しない。 |
| [YASAKANI](https://github.com/yasakani-dev/yasakani) | ガンダムF91（最大稼働モード・MEPE） | 個人開発・Windows/NVIDIA RTX単一GPU・独自CUDAカーネルと重み形式・多分岐の投機的デコード（ωモード）・編集コピー検証・低ビット量子化・OpenAI互換API。Qwen3.8-27B中心、Inkling-2 Miniは実験対応。開発者の測定は条件付き。 | F91の小型高性能設計と最大稼働時の質量を持った残像（MEPE）を、多数の先読み候補を本体モデルで検証する高速化に重ねる。残像が実際に並列演算するという意味ではない。ExLlamaV3と機体は共通だが、こちらは特に先読み・機動性・精密な検証を評価する。編集タスクでの速度と自由生成速度は区別する。 |
| [TideLM](https://github.com/raspy135/tideLM) | コアガンダム（プラネッツシステム） | 独立：DGX Spark 1〜2台・MoEの適応的Expert常駐・NVMeからの非同期読込 | コア機を軸に、状況に合う外部アーマーを選んで組み合わせるプラネッツシステム。TideLMは過去のルーティングから常駐Expertを入れ替え、大きなモデルを限られたメモリで運用する。生成中は非常駐Expertを常駐候補で代替する場合があり、全Expertを使う推論との出力一致は保証しない。 |
| [SmallTide](https://github.com/raspy135/SmallTide) | インパルスガンダム | 独立：Inkling-2-Miniのネイティブ重み（NVFP4/MXFP8）・マルチモーダルMoE・適応的Expert配置・CUDA/AMD RDNA4・Windows/Linux・DFlash 2 | TideLMの適応的常駐設計をInkling-2-Mini向けに応用。必要なExpertをGPUに置き、必要時にRAM等から補給する仕組みを、分離・合体や交換部品による補給を持つインパルスに重ねる。低容量の環境でネイティブ重みを活用する思想を評価。機体とソフトの動作は一対一ではない。 |
| [tqllm](https://github.com/turbo-tan/tqllm) | ガンダムF90II（専用高性能機の比喩） | C++・CUDA/Metal・TurboQuant GGUF・投機的デコード・HTTPサーバー | TurboQuant重みと精密な投機検証に特化する別設計。ExLlamaV3のF91と区別する。量子化の品質と投機の正確性は別評価。 |
| [Kinetic](https://github.com/dmore/kinetic-rust-ai-local-inference-engine) | ガンダムMk-III | Rust独自実装・GGUF・CPU/CUDA/Vulkan・投機的デコード・プロンプトキャッシュ | 既存の運用体系との接続性を残しつつ内部を新設計するという思想を、Mk-II以降の独自の発展機に重ねる。llama.cpp互換CLIはフォークを意味しない。 |
| [FLYX](https://github.com/enwove/flyx) | ガンダムAGE-2 ノーマル | 小型配布バイナリ・GPU別最適化・GGUF/NVFP4・投機的デコード・Web UI | 軽快な機体を運用環境に合わせて展開する設計。配布の簡潔さと実用装備を一体化している点を評価。開発者測定は条件付き。 |
| [Herbert (herbert-rs)](https://github.com/xigh/herbert-rs) | ガンダムアストレイ レッドフレーム改 | Rust・手書きAVX-512/SIMD・Metal/Vulkan・Q4/INT8/BF16 | 手書きSIMDと複数GPU駆動を盛り込む職人の改修機。Ocakに割り当てた素のレッドフレームとは区別する。現在のリポジトリ構成や対応範囲は公式README参照。 |
| [PegaInfer](https://github.com/pegainfer-project/pegainfer) | ガンダムサバーニャ | Rust/CUDA・独自推論基盤・PagedAttention・MoE・OpenAI互換API | 多数の演算資源と要求を整理して運用する機体として、複数のビットを制御するサバーニャを選定。高い同時処理能力そのものは別途計測が必要。 |
| [BaseRT](https://github.com/basecompute/baseRT) | ガンダムF90（ミッションパック体系） | ネイティブ実行ランタイム・Metal/CUDA/ROCm・独自GPUカーネル・.base形式・C API等。公開リポジトリはCLI/形式/API/バインディング等の周辺エコシステム | 共通の機体設計を異なる環境の装備に展開する発想。ランタイム本体と公開周辺コードは区別し、全実装が公開されているとは断定しない。 |
| [tinycoder-inference](https://github.com/mgorshkov/tinycoder-inference) | ガンダムデュナメス | C++/CUDA・複数世代のNVIDIA GPU・TinyCoder向け推論 | コーディングという用途に焦点を絞る精密射撃型。専用設計と実務との結びつきを評価。 |
| [RustingStrata](https://github.com/RustingStudio/RustingStrata) | ガンダム・アスタロトオリジン | Rust・GGUF・CUDA/Vulkan・VRAM超過モデル・MTP・APIサーバー | 同じガンダムフレーム文化に通じる、限られた資源を使う再設計のロマン。Strataとの厳密なソース派生関係は未確認のため独立実装として暫定分類。 |
| [loopy](https://github.com/itsthecsguy/loopy) | ガンダムAGE-2 ダークハウンド | 独立／Rust・CUDA・Metal、GGUF mmap、投機、連続バッチ、Web UI | 変形を伴う俊敏な機体に、単一要求と複数ユーザーを切り替えて扱う演算設計を重ねる。RTX 5090・Mac双方の作者ベンチがあり、同一GGUF比較を多く公開する姿勢も優秀。ドラフト条件差は残る。 |
| [vkllm](https://github.com/Topurrra/vkllm) | ガンダム・アスタロトリナシメント | 独立／C11・Vulkan、CPU SIMD、独自VKLM形式、MoEのCPU/GPU分担・ホットExpert | 限られた装備で現場に合わせ機能を組み上げる改修機の美学。小さな実行ファイルに演算とサーバーを集約。変換が必要なモデルや対応外GPUにも注意。 |
| [TriPi](https://github.com/visorcraft/tripi) | ガンダムTR-6［ウーンドウォート］ | 独立・SoC特化／C11・Vulkan SPIR-V、Orange Pi 6 PlusのNPU/CPU/GPU/VPU、NVMe | 小さな素体が複合装備を活用する発想。五つの演算複合体を役割別に使い切る設計は、巨大GPUの火力と違う究極の機体造形美。全モデルで全演算器が同時稼働する意味ではない。 |
| [pi-infer](https://github.com/mfranzon/pi-infer) | ΖΖガンダム（Gフォートレス形態） | 独立・分散試作／C++20、AArch64、4台のRaspberry Pi 5、PIM独自形式 | 小さな独立した計算機を束ね一つの系として運用するロマン。初期対象LFM3-1.7B、参照実装とのロジット比較・量子化品質検証を重視。4台と機体の構成数を厳密に対応させない。 |
| [laoyaoInfer](https://github.com/laoyao0822/laoyaoInfer) | ガンダムサバーニャ（最終決戦仕様） | 独立・大規模／C++20制御面、Python GPUワーカー、階層KV、MoE、PD分離 | 多数の遠隔装備を統制する機体に、全GPUのキャッシュ・実行・通信を一元制御する設計を対応。大規模向け実験で、一般消費者PCでの動作は別評価。 |
| [FerrumLM](https://github.com/n0man-ch0wdhury/FerrumLM) | ガンダムアストレイ ブルーフレーム セカンドL | 独立・学習も含む／Rust・wgpu/WGSL、Vulkan/Metal/DX12、自作Tensor・Tokenizer・Paged KV | 自前の構成部品を組み上げる技術者の機体。推論だけでなく小規模モデルの学習・量子化・サービングまで自作する一貫性が魅力。Ferrumと別物。 |
| [Splash](https://github.com/incoai/splash) | ダブルオークアンタ フルセイバー | 独立・Apple特化／モデル別Metalカーネル、DFlash 2、メモリ計画、Vision・ツール呼出し、デスクトップ/CLI | 高度な追加装備を一体運用する華やかさ。対象モデル専用カーネル、投機・検証と操作性を統合。公式版はM3以降など条件あり。 |
| [colibri](https://github.com/JustVugg/colibri) | ガンダムX（外部供給を象徴） | 独立・巨大MoE／C、モデル系列別の小実装、RAM・ディスク階層、GPU不要の経路 | 外部条件の制約下で新しい運用を可能にする発想。ds4とは独立の実装だが外部記憶を使う思想は共通。モデルごとの小さな機体で数百B級を扱う方向性は、速度より容量制約を越えるロマン。作者READMEの対応表に依存する。 |
| [Project Maya](https://github.com/mw00/project-maya) | ガンダムTR-6［ハイゼンスレイII・ラー］ | 巨大MoE・モデル別エンジン（Strata系一覧でも発見）／複数GPU、VRAM/RAM/SSD、複数要求、API | 各任務に応じた複合装備を重ねる姿。モデル別エンジンと複数の民生GPU環境を統合する運用思想を評価。Strataとの直接の技術系譜は断定しない。 |
| [TurboFieldfare](https://github.com/drumih/turbo-fieldfare) | ガンダムF97（クロスボーン・ガンダムX2） | 独立・Apple特化／Swift・Metal、Gemma 4 26B-A4B、低RAM設計 | 小型機として資源の限界を徹底的に意識した専用設計。約2GBのRAM予算を掲げる野心が魅力。ストレージ使用量・速度・品質・測定対象RAMの定義は別に確認する。 |
| [llm.asm](https://github.com/alesha-pro/llm.asm) | ガンダム・バルバトス（初期形態を象徴） | 独立・裸のハードウェア実験／x86-64 NASM・Ampere SASS、UEFI、専用RTX 3090、GPUドライバなしの実行を目指す | 既存のOS・CUDAランタイムまで外し、剥き出しの機構から演算を立ち上げるロマン。作者報告の機能・安全性・一般PCでの動作は本カタログでは未検証であり、通常の日常運用を前提としたものではない。 |
| [Shimmy](https://github.com/Michael-A-Kuykendall/shimmy) | ガンダムAGE-1 レイザー | 独立／Rust・WGSL・WebGPU、ローカルGPU、OpenAI互換API | シンプルな外形と特定任務に集中した軽快な実装。単体バイナリと標準APIを中心に導入の負担を減らす。対応モデル・GPUは公式互換性表で確認。 |
| [openset-llm](https://github.com/opensetlabs/openset-llm) | ガンダムピクシー | 独立・CPU特化／x86-64 AVX2/AVX-512、GPU不要、API | 大型の外部演算器を前提としない身軽な機体。CPUだけのPCを戦力化する対象の明快さを評価。専用GPUと単純速度比較しない。 |
| [NInfer](https://github.com/Neroued/ninfer) | ガンダムハルート | 独立・専用モデル／C++/CUDA、RTX 5090・DGX Spark、投機、CUDA Graph、2台並列 | 変形機構と複合運用に対応。対象機種に合わせて厳密に作り込む実装と、異なる役割を担う複数デバイス構成に重ねる。 |
| [MTPLX](https://github.com/youssofal/MTPLX) | V2ガンダム（光の翼を象徴） | 独立・Apple特化／v3はC++/Metal、MTP・DFlash2、精度モード、Macアプリ | 高速な駆動の華やかさと、追加推進に相当する先読み・検証。旧MLX中心版とv3の実装を区別。高速なopt-inモードと既定の精度維持モードも区別。 |
| [Gufo](https://github.com/gufo-org/gufo) | ガンダムAGE-3 ノーマル | 独立・AMD Strix Halo特化／単一実行ファイル、テキスト・画像・音声等、拡張API | 統合メモリを活用し一機に多機能を集約する役割。対象SoCに合わせた完成度を評価し、他ハードへの汎用性は別問題とする。 |
| [Hyperflare](https://github.com/NVIDIA/hyperflare-inference) | ガンダム試作4号機 ガーベラ | 研究試作／NVIDIA SM103/120/121、PyTorchで準備・Rustでサーブ、CUDA Graph、長文・反復ツール | 先進機の特定機構を検証する試作機。モデル準備と本番推論を分離し、専用ハードに焼き付ける設計の鮮明さ。公式に研究プロトタイプと明記。 |
| [FlashRT](https://github.com/flashrt-project/FlashRT) | ガンダムアリオス | 独立・リアルタイム／CUDA・HIP・AscendC、手書き融合カーネル、VLA/VLM/LLM、少バッチ | 低遅延を優先する俊敏な特化機。ロボット制御から音声・LLMまで小バッチのリアルタイム用途を共通の最適化思想で扱う。 |
| [QuarkStar（q36）](https://github.com/Ninnix/q36) | ガンダムX（外部エネルギー利用とは別の機体特化の比喩） | 独立・モデル特化／Vulkan・Metal、専用GGUF、モデル別グラフ、API | DwarfStar等に刺激を受けた狭く深い実装。汎用GGUFランナーを目指さない潔さ。ds4と同一機名は思想上の言及で直接フォークとは断定しない。 |
| [Nib](https://github.com/Chromadera/nib) | ガンダムエクシア リペアIII | 独立・Inkling 2 Mini専用／C++17・HIP、RDNA3〜4、NVFP4・多様な量子化、DSpark/DFlash2 | 特定の機体構成に合わせて武装と内部機構を研ぎ澄ます姿。専用モデル・GPUに特化した手作りのカーネルを評価。疎なAttentionと量子化の品質は投機の正確性と別。 |
| [gr8](https://github.com/kindlingai/gr8) | ガンダムトライオン3 | 独立・DGX Spark専用／CUDA、1〜6台、推論時vLLM/PyTorch/NCCL不要、複数LLM | 独立機を結合して巨大モデルを動かす設計。Distributed Llamaと合体思想は共通だが、専用機群と汎用家庭PCという相違を明記。ベータ。 |
| [Camelid](https://github.com/timtoole02/Camelid) | ガンダムダブルオーダイバー | 独立／Rust、Metal/CUDA/CPU、GGUF、デスクトップ/Web/CLI/API、参照互換性検証 | パイロットと一緒に成長する可搬性と親しみやすさ。動作確認済みモデル・量子化を明示して品質の根拠を限定する方針が好ましい。 |
| [Pulsar](https://github.com/giannisanni/pulsar) | ガンダムダブルエックス | 独立／Rust＋CUDA、NVMeからMoE Expertを逐次読み出し、判断系VRAM常駐 | 外部から大きな資源を供給して巨大な仕事を行う構造。NeutronStar後継で独自実装。NVMe帯域が鍵で、巨大モデルを高速実行できるとは限らない。 |
| [Paddock](https://github.com/truespar/paddock) | ガンダムアストレイ レッドフレーム フライトユニット装備 | 独立／Rust・CUDA/Metal、独自スケジューラ・Paged KV・カーネル、Studio | 自作の中核と、任務を支える外付けの運用装備。推論ランナーと管理アプリを分離して設計している点に造形上の魅力。 |
| [QEngine](https://github.com/bpx03/QEngine) | **ガンダム・エアリアル（改修型）** | 独立／C++・CUDA、Pythonサーバー、RTX 30/40/50、マルチGPU、複数会話・ホストRAMキャッシュ、OpenAI/Anthropic API | 個別展開と一体運用を使い分けるガンビットのように、複数会話を走らせつつ単発生成にも集中できる。ローカルエージェントの実用運用に特化した設計が魅力。v2.7.2、対応モデル・OSに差がある。 |
| [Caldera](https://github.com/yassinsolim/caldera) | ガンダムレオパルド | Basalt派生（独自カーネル主体のため独立エンジンに分類）／ROCm・HIP、RDNA 2/3/3.5/4、Windows/Linux、WMMA・NVFP4・STQ | Basaltのレオパルドデストロイと同じ重火力系の意匠を残し、異なる駆動系に合わせて再設計。複数世代のRadeonを対象にする独自カーネルは単なる移植以上。機体の改修順とソフトの派生順は逆。 |
| [Krasis](https://github.com/brontoguana/krasis) | ガンダム・グシオンリベイクフルシティ | MoEランタイム／Rust・CUDA、Pythonは起動・ロード、GPU prefill/decode、HCS expert配置、INT4/8キャッシュ | 追加の腕と装備を使い分けるように、巨大MoEの必要ExpertをGPUへ配備し容量制約に挑む。古いCPU decode中心の説明は現行READMEと異なる。 |
| [Halogen Flash Server](https://github.com/peonist-ai/halogen-flash-server) | ガンダムAGE-3 オービタル | Strix Halo専用・配布エンジン／専用カーネル、会話キャッシュ、OpenAI/Anthropic API、Loomプログラム | 限られた運用環境を熟知して俊敏性を引き出す専用機。長時間のエージェント会話の応答開始を改善。公開サーバー資料と配布イメージを確認、全カーネルのソース公開範囲には留保。 |
| [Inferrax](https://github.com/erfanzar/inferrax) | ガンダムダブルエックス | 独立／Rust・Metal、MLX SafeTensors/.rax、SSD永続prefix KV、MoE・投機 | 大型機構と蓄積した資源を活用する発想。巨大MoEへの挑戦に加え、再起動をまたいでプロンプト処理の成果を保持するロマン。主な実機検証はM5 Max、旧チップの全対応は未確定。 |
| [konyok](https://github.com/oy-ai/konyok) | ガンダムサバーニャ | Rust・CubeCL/Burn・一部llama.cpp移植、GGUF/SafeTensors、複数要求、プラグイン | 多数の独立ビットによる同時対処に、Macでの多数同時要求を重ねる。M5 Ultraの64要求合計1,036 tok/sは作者値、1要求は172 tok/s（双方prompt込み）。CUDA/Vulkan/Windowsは開発中。 |
| [Hako / pocketrs](https://github.com/varien199x/hako) | コアガンダムII | 独立／Rust、GGUF mmap、Androidアプリ＋マルチOS TUI | 小さな本体で携行性と拡張運用を成り立たせる造形美。アプリの小ささと重み・KVを含む実使用メモリは別。実測は特定スマートフォン。 |
| [zLLM](https://github.com/MuhammadSadiyev/zllm) | ガンダムF91 | 独立／C・CUDA、単一Cファイルを中心とする実行機構、独自.zllm形式、CPU/GPU | 小型・軽量化の思想。限られたノートPCの資源で7Bを動かすことを主眼に置いた機体。ドラフトの有無、独自重み形式と対応条件に注意。 |
| [spark.cu](https://github.com/andginja/spark.cu) | ガンダムレオパルドデストロイ | 独立・特化／C++17・CUDA13、DGX Spark GB10、NVFP4/MXFP4 | 一つの装備系統に徹底的に照準を合わせる火力特化。メモリ帯域と専用Tensor Coreを絞り切るv12.0の挑戦。SparkModelBenchの順位は作者報告・特定プロトコル。 |
| [llama.blood](https://github.com/Traves-Theberge/llama.blood) | ガンダム・ルブリス | 独立・試作／Blood言語、GGUF、x86-64 CPU・NVIDIA・ブラウザー | 新しい機体の根幹を検証する試作機。メモリ安全性を重視する言語からモデルローダーを再考する着眼点。開発初期の試作であり、本カタログでは安全性や本番利用への適合性を検証していない。 |
| [HDLab Lightning](https://github.com/pora1245/hdlab-Lightning) | ライトニングガンダム | 独立／Rust・CUDA、FITQ 1/2、INT8、W4A8、DFlash2/DSpark、起動時GPUメモリ確保 | 余裕のある資源を無駄にせず精密に性能を引き出す機体。カーネルのレジスタspillや実行中の確保を抑える工学的な美学。v0.92.2、実機検証は限定。 |
| [EdgeNG](https://github.com/iori2333/EdgeNG) | ガンダムF90（ミッションパック体系） | 独立／C++20・CUDA・Rust、プラグイン型モデル・カーネル・通信、NCCL不要 | 交換装備を明確な境界で接続する設計。GPU・モデルの追加を実行本体の変更から分離する思想が機体に合う。全構成の実用性は未検証。 |
| [zlama](https://github.com/dbrrt/zlama) | ガンダムF90（基本機） | Zig 0.16／GGUF、Linux AVX2、Macはmlx-c、Qwen3/Ministral 3 | 軽量で素直な構成と実行の美しさ。Linuxでは追加ライブラリ不要、MacはMLX経由なので独立Metalカーネルとは言わない。 |
| [Ulmium](https://github.com/Ulmium/ulmium) | ガンダムAGE-2 アルティメス | 独立／Apple Silicon独自Metal、スケジューラ、複数要求、JSON schema、Python API | 同一用途に閉じずLLM・画像・動画まで異なる運用を試みる多用途機。Apple専用で他環境を含む汎用最速とは区別。 |
| [LaJiLao](https://github.com/HeisenbergUwU/LaJiLao) | ガンダム・アスタロト | 特化／C++17・CUDA、2枚の改造RTX 2080 Ti 22GB、Turing sm75、GGUF | 手持ちの旧世代装備を工夫して実戦に戻す個人のロマン。現代モデルへ対応するFP16/INT8/INT4核の制約が設計に表れる。特殊カード容量の実測を一般の2080 Tiに転用しない。 |
| [MoNaiZi-170HX](https://github.com/ZackO2o/MoNaiZi-170HX) | ガンダムヘビーアームズ改 | 特化／Rust・CUDA sm80、4枚の改造CMP 170HX、DeepSeek-V4.1-Flash、長文・LoRA | 同系の装備を増強して演算・容量を総動員する外観と実装。作者の4枚構成は特殊で、一般家庭で同条件を再現できるとは限らない。 |
| [Glyd](https://github.com/surya-koritala/Glyd) | ガンダムアストレイブルーフレーム セカンドL | 独立・アルファ／Rust、独自CUDAカーネル、重み圧縮、GPU/RAM/ディスク計画、複数API | タクティカルアームズの形態を変える発想と、環境に合わせ圧縮・配置・運用を選ぶ設計が一致。NVIDIA Linux中心、Windowsはpreview等、各バックエンドの成熟度に差。 |
| [qe](https://github.com/haschka/qe) | ガンダム・バルバトスルプス | 独立・CPU特化／Qwen3.8-Flash-Next、GGUF、量子化カーネル・ルーター・画像 | GPUなしで大きな仕事に挑む実装。あるCore Ultra 7 265に集中した道具の磨き込みが魅力。作者の同一CPU比較を全CPUへ一般化しない。QEngineとは別物。 |
| [Project Zero](https://github.com/shifulegend/project-zero) | プロトタイプガンダム（RX-78-1） | 独立／C, CPUのみ、三値モデル・MoE・GGUF、単一バイナリ | シンプルな構造で地道に演算を成立させる。外部ライブラリを減らし三値・通常のGGUFを扱う点が造形美。小規模CPUベンチを大型モデルへ外挿しない。 |
| [NTransformer](https://github.com/xaskasdf/ntransformer) | ガンダム試作3号機 デンドロビウム | 独立／C++・CUDA、PCIe・RAM/NVMe重みストリーム、Metal、実験ANE prefill | 追加資源を本体に結びつけて巨体を運用する好例。320B MoEのディスク経由実行は作者測定で約0.45–0.5 tok/s、動くことと速さは切り分ける。 |
| [Ignis](https://github.com/gpillon/ignis) | ガンダムヴァーチェ | Rustコア・C++/CUDAカーネル、単一RTX、Qwen4/Qwen3.8・画像、独自量子化 | 厚い装備を内部の演算設計で生かす。密・MoE・画像を単一GPU資源で実用化しようとする方向性。モデル別の実装差を考慮。 |
| [rec](https://github.com/recursive-oss/rec) | ガンダム・キマリスヴィダール | モデル専用ランタイム／Recursive Flint、Apple Silicon M4/M5 Pro/Max・DGX Spark、pi/OpenCode | 専用操縦系と機体を組み合わせる配備の美しさ。特定モデルとハーネスの相性を評価。単一セッション向け、比較モデルと実機条件を限定し、公開コードの全範囲は未監査。 |
| [quant.cpp](https://github.com/quantumaikr/quant.cpp) | ガンダム・ナドレ | C実装／CPU、GGUF、KV量子化・長文、Python API、WASM | 装備の量より内部表現の工夫で機能を残す。長文向けKV圧縮は容量対品質の挑戦。特定PPLと長文課題の結果は普遍的な無劣化保証ではない。 |
| [Swama](https://github.com/Trans-N-ai/swama) | ガンダムダブルオーダイバー | ランタイム／Swift・MLX Swift、Mac、CLI・メニューバー・API、音声/画像 | 操縦者が導入しやすいAppleネイティブ運用、複数モダリティの扱いやすさ。実演算はMLXに依存する。 |
| [Flide](https://github.com/OmniJev/Flide) | ガンダムデュナメス | 特化・研究／Jev型decision model、exact state forking、CUDA/ROCm/MLX | 自由生成の連射速度ではなく、多数の判断課題を正確に狙い分ける。共有状態から質問を分岐する特化技術。vLLM/SGLang比較はdecision inferenceに限る。 |
| [RSInfer](https://github.com/open-agent-infra/RSInfer) | ガンダムAGE-1（AGEシステムの比喩） | 研究・サービング／マイクロカーネル、Logic/State分離、ライブ再構成、プラグイン、形式検証 | 稼働中に部品と演算方式を改良する発想。状態を保持しながらカーネル・モデル・スケジューラを差し替える試みは次世代の強力候補。安全性・本番品質を全構成で保証するものではない。 |
| [Hierarchos Native](https://github.com/necat101/Hierarchos-Native) | ガンダムTR-6［ウーンドウォート］ | 研究・汎用／Vulkan、ネイティブ実行、推論・学習、複数アーキテクチャ | 基礎フレームに異なる要素を組み合わせる。異種アーキテクチャの検証表と内部機構が魅力。登録上のモデル型と実機での検証済み構成は別。 |
| [TueriLLM](https://github.com/MicroHealthLLC/tuerillm) | ガンダムF90（ミッションパック体系） | Rust・汎用マルチモーダル／GGUF/SafeTensors/ONNX、各種GPU/CPU、デスクトップとサーバー | 多数の演算器・形式・モダリティを単一設計で扱う換装思想。対応表は広いが全構成の速度・品質が同等という意味ではない。 |
| [Stoker](https://github.com/TimGasch/stoker) | ガンダム・ルブリス・ウル | 独立・アルファ／C++20・Vulkan、GGUF、RDNA3、動的hot expert | 太い装備に必要な部分を集中させる専門機。生成に応じてGPU上のExpert選択を変える構造が魅力。0.2 alpha、作者の7800 XT一台で検証。 |
| [scallama](https://github.com/ksteverding/scallama) | ガンダムAGE-FX | 独立／Scala 3・CUDA、GGUF、ロード時カーネル測定、MoE配置 | 運用環境に応じて装備選択をする適応思想。珍しいScala駆動と測定ベースの最適化が個性。作者がAI生成コードを活用して指揮した実験である旨を公表しており、検証範囲は限定。 |
| [Cascade-Inference](https://github.com/washedbucket/Cascade-Inference) | ガンダムF90（基本機） | 独立／Rust、GGUF/HF、Windows/macOS/Linux/BSD | OSをまたいだ運用のしやすさと自前のforward passを評価。各環境・モデルでの実動作、GPU性能は追加確認が必要。 |
| [velox-serve](https://github.com/iam-dev-Adarsh/velox-serve) | ガンダム試作1号機フルバーニアン | 独立・試作／Rust、CUDA Graph、Qwen2 GGUF、投機、連続バッチ・認証 | 小型GPUでも素早い応答と運用制御を磨く専用の試作。現状1モデル系列・1GPU、TPなし。 |
| [Ai00-X Engine](https://github.com/cgisky1980/ai00-x-engine) | ガンダムダブルエックス（Gファルコン連携の比喩） | Rust／RWKV-7、MoE、GGUF、NVRTC CUDA/Vulkan/CPU、画像・音声、API | もともとの得意な再帰型モデルの運用に追加の入出力・演算手段を組み合わせる。別のAi00関連プロジェクトとのソース系譜は未確認。 |
| [TileGGUF](https://github.com/mhmdeve/TileGGUF) | ガンダム・グシオンリベイクフルシティ | 実験／FFN neuron-cluster tiles、Vulkan+AVX2、CPU/GPU同時計算、SSD | 多腕で役割を分担するように、CPUとGPUが別のタイルを計算する。単なる層offloadではないアイデア。タイル化・省略による品質と実用速度は別途検証。 |
| [llama.rattle](https://github.com/V3sr/llama.rattle) | ガンダム・キャリバーン | 試作／Rattle言語、GGUF、CUDA C++カーネル、CPUとGPUホストコードをRattle化 | 新たな駆動言語で既存型の使い方を再構築する尖った挑戦。個々のCUDAカーネルが形式的に証明済みとは作者も主張していない。 |
| [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) | ガンダム・ファラクト | 特化・試作／Blood＋Metal4、Muse Glimmer 1.5、DFlash2、低ビットKV、VLM | 特化した高速機構を多彩に積み込む実験機。新言語とMetal、投機の組合せが面白い。作者の同一モデル比較は条件つき、成熟度は未監査。 |
| [Ada / ada-rust-8g](https://github.com/jrush-vj/ada-rust-8g) | ガンダム・バルバトス | 特化／Rust・CUDA、Qwen4-35B-A3B、元GGUF shard直読、8GBノートGPUとRAM/NVMe | 最小装備で大きな目標へ到達する個人の挑戦。具体のノートPCに合わせた設計はロマンそのもの。すべての8 GB GPUの性能を代表しない。 |
| [mofumofu](https://github.com/qweqweewqe7-create/mofumofu) | ガンダム・ルブリス・ウル | 特化／GGUF/FITQ、Windows AMD RDNA4 ROCm、qwen4exp、ドラフト、内蔵WebUI | 対象ハードに合った意匠と専用の演算・使いやすさの両立。v0.3.6、同一GGUFの比較公開は歓迎するがドラフト等条件差は残る。上流系譜は継続確認。 |
| [TriDrake](https://github.com/kylezhu88/TriDrake) | **ΖΖガンダム** | 独立・実験／Windows ARM64、Snapdragon X2 Elite、NPU/GPU/CPU協調、Qwen4-35B-A3B、DFlash2、512Kを志向 | コア・トップ、コア・ベース、コア・ファイターが合体するように、一つのSoC内の三種の演算器が重みと会話状態を共有して働く。独立したPCを結合するDistributed Llamaとは別の「三位一体」。作者の実測は48GBのX2 Elite Extreme一台。12題・温度1.0の生成はquiet/long-context modeで平均75/65 tok/s、最大値と平均値を区別。GPU生成には出力差の留保、NPU/GPU同時利用にドライバ制約。 |
| [gecko.cpp](https://github.com/loftytechlabs-dev/gecko.cpp) | ガンダムF90（基本機） | 独立／C++20、GGUF mmap、AVX2/FMA/NEON、Apple Accelerate/Metal、C ABI・Node/Python・HTTP | SDKとして組み込みやすい基礎機の美学。READMEにはCPU fallback計数・対応表があり、NVIDIA/AMD用ネイティブGPUバックエンドを実装済みとはしない（MacのMetal対応とは別）。 |
| [warp34](https://github.com/nchapman/warp34) | ガンダムキュリオス | 独立・特化／Rust・CUDA、RTX 30/40、Qwen hybrid Gated DeltaNet＋attention、Bonsai、連続バッチ、API | 高度な状況に合わせて迅速に動く特化機。長文・エージェント要求・並行性へ焦点を絞る。画像生成も扱うが、汎用GGUFランナーとは異なる。 |
| [Zwaan Inference](https://github.com/zwaan-labs/zwaan-inference) | ガンダム・アスタロトリナシメント | 独立／Rust・C++17・CUDA、GGMLを直接利用、GGUF、異種メモリ計画・MoE Expert分担 | 手持ち部品の個性を生かす改修思想と、VRAM/RAM/PCIeを計測する資源計画。GGML利用とlibllama依存を区別。作者の比較は特定モデル・機器・cold/warm条件に限定。 |
| [Oktin](https://github.com/oktin-labs/oktin) | コアガンダムII | 独立／純Rust・独自GPU核、CPU/CUDA、SafeTensors mmap、KV圧縮、単体小型バイナリ | 小さな本体で推論能力と展開性を備える。GGUF変換を前提とせず、KV/メモリ制御・同梱機能を磨く。READMEの測定はv0.1.4.4。モデル互換性、量子化形式・機能別成熟度に注意。 |
| [Extensa](https://github.com/dialectmaterial/extensa) | ダブルオーライザー | 独立・特化／C++20/CUDA、HF safetensors直読、Qwen4-35B-A3B、専用Coding LoRA＋DFlash2、階層メモリ | 本体だけでなくアダプタとドラフタを組み合わせた統合設計。協調機構の存在が魅力。v1.0.0の大きな速度表示は投機・ワークロード・並列条件等を確認して読む。次世代期待賞の新候補。 |
| [Atlas](https://github.com/Atlas-Inf/atlas) | ガンダムF90（ミッションパック体系） | 独立／Rust、DGX Spark/GB10・AMD Strix Halo、プリコンパイル済みカーネル、Qwen・Inkling等、MoE・投機 | 異種の演算環境で共有の実行基盤を提供する換装思想。モデル・バックエンド・対応版で性能差があり、同一バイナリの全機能が両ハードで同等とは限らない。 |
| [Tierfall](https://github.com/re-obscura/tierfall-engine) | ガンダム・グシオンリベイクフルシティ | 独立／Rust・Vulkan 1.3、DP4A、AVX2並行、Qwen4-35B-A3B、RAM KV、MoE、MTP | GPU、CPU、記憶層へ役割を割る多腕の機体。6GB GPUで長文MoEを動かす作者の挑戦。252Kで55.2 tok/sはwarm decode・個別プロファイルの測定、全ハード保証ではない。 |
| [pulsar（slandis）](https://github.com/slandis/pulsar) | ガンダム・バルバトス第4形態 | 特化／Rust・HIP、Vega gfx900（MI25/WX 9100）、複数GPU、Engram/ExpertホストRAM | 旧世代の実機でも現代モデルを扱うため装備を工夫する。rocBLASを用いない専用核とメモリ分担が個性。giannisanni/pulsar・pulsarlmとは別。 |
| [llama.goose](https://github.com/da-z/llama.goose) | ガンダム・キャリバーン | 独立・実験／Goose言語、GGUF、Vulkan 1.4・Metal、honk/goose-antt、形式検証 | 新しい言語体系で推論基盤を再構成する異端性。形式契約と演算器を組み合わせる設計が魅力。証明の対象・前提に限界があり、プログラム全体の無欠陥保証ではない。 |
| [AXM.cpp](https://github.com/hackoilll000/axm.cpp) | ガンダムF91 | 独立・実験／AXM-LANG、GGUF、AVX512/VNNI・AVX2・NEON、paged RAM/SSD prefix KV、投機、API | 小型化した機構に多くの機能を凝縮する。v0.5.1の396KB stripped binaryという作者主張はモデル重みを除く。Linux x86_64実機と他OSの生成可能性・機能検証を分ける。 |
| [XiaoLong](https://github.com/volvo007/XiaoLong) | ガンダムダブルエックス | 独立・特化／C++17/CUDA、SM120、Hy4.1-flash、NVFP4・FP8 Engram、DFly2.1、512K | 巨大な専用機構を複数資源で駆動し、一つのモデルの長文・推論に集中する一撃のロマン。作者実測は2枚のRTX 6000D＋ホストRAM。 |
| [DeepSeek-V4.1-Flash-1214 Rust Blackwell（ombori）](https://github.com/ombori/deepseek-v4.1-flash-1214-rust-blackwell) | フルアーマーZZガンダム | 独立・特化／Rust・CUDA、SM120、複数GPU・P2P、MXFP4/MXFP8、1M文脈 | 大火力を複合装備で支える専門実装。2〜4枚のRTX PRO 6000 Max-Qで作者検証、RTX5090は設計対象であって実機未検証。カード数の理論対応と実績を区別。 |
| [qwen4-engine（goldengod503）](https://github.com/goldengod503/qwen4-engine) | ガンダムデュナメス | 独立・個人特化／C++/CUDA＋Python API、Qwen4-35B-A3B UD-IQ2_S、RTX5080 16GB・131K | 一機種・一モデルへ照準を絞る専門性。作者は同一GGUF・同じPCのllama.cpp比較を記載するが、特化条件以外へ外挿しない。 |
| [muse-engine（wcAmon）](https://github.com/wcAmon/muse-engine) | ガンダムデスサイズヘル | 特化／C++17/CUDA、RTX PRO 6000 Blackwell Max-Q、Muse Glimmer 1.5/DFlash2、DGX Spark版から作者が移植 | 狭い任務に合わせて演算・記憶・先読みまで磨いた機体。公式Meta muse-inferenceとは別。個人開発の特化実装として掲載。 |
| [dory2-metal](https://github.com/maralski/dory2-metal) | ガンダムAGE-1（換装の比喩） | 独立・特化／Swift/Metal、Dory2.0 4B、要求単位のelastic loops 1〜4、同じ重みの共有、DoryKit | 問題の難しさに応じ推論のループ回数を変える同じ基本機。Apple SDK以外の推論依存を減らし、CLI/API/SDKを備える。ループ回数増加は計算時間増と品質改善のトレードオフ。 |
| [d2c / dory2-cuda](https://github.com/horiuchinobuyuki/dory2-cuda) | ガンダムAGE-1 タイタス | 特化／C++20/CUDA、Dory2.0、Q5Hロード時量子化・FP8 last-loop KV、連続バッチ、LoRA学習 | 同じ基礎モデルの反復計算をCUDA向けの力強い専門装備で駆動。K値を揃えない性能比較は不可。d2sとの同作者・対応実装。 |
| [d2s / dory2-strix-halo](https://github.com/horiuchinobuyuki/dory2-strix-halo) | ガンダムAGE-1 スパロー | 特化／C++20/HIP、Strix Halo、Q5H・Q8 last-loop KV、連続バッチ、LoRA学習 | 同系の思想を異なるシリコンの装備へ適用。d2cと同じモデルをAMD向けに運用する兄弟実装。ハード間で量子化・KV形式が異なる点に留意。 |
| [Dory2.0 on Snapdragon X2（JLuethe）](https://github.com/JLuethe/X2-NVIDIA-Nemotron-Labs-Dory2.0) | ガンダムAGE-1 ノーマル | 実験・特化／Linux ARM64、Snapdragon X2/CDSP、モデル校正・グラフ再利用 | 小さな基本機を異なる運用環境で成立させる試行。v0.6-preview、source-only実験と配布版を分ける。NPU対応一般の保証ではない。 |
| [Dory Chat + Ouro Fast Inference](https://github.com/LatentHorizonAI/dory-ouro-fast-inference) | ガンダムAGE-2 ノーマル | 特化／CUDA・Rattle PTX、Turing RTX2060 6GB Windows、Ouro 1.4B/2.6B Universal Transformer、Dory対応 | 反復回数を持つ小〜中モデルへの狭く深い専用機。CUDA Graphに演算を集約する実装とTuringへのこだわり。DoryとOuroのモデル・バックエンドを分けて読む。 |
| [gmlx](https://github.com/asher/gmlx) | パーフェクトストライクガンダム | MLX統合ランタイム／Apple Silicon・GGUF直接利用・mlx-kquant、融合attention、KV量子化、SSD stream、LoRA | 一つの操縦系から多数のモデル処理・API・音声・画像へ展開できる統合装備。MLX上の独自拡張であり、MLXを使わない独立Metal基盤ではない。 |
| [ForgeLLM](https://github.com/TECHBITFORGE-office/ForgeLLM) | ガンダム・アスタロト | 独立・実験／Python制御＋C AVX2/FMA3/F16C、CPU、Zigでビルド、GGUF、投機 | 低メモリノートPCのCPUで役割を果たす現場志向。小モデルで実行するシンプルな機体。GPU向け独立エンジンとは性能軸を分ける。 |
| [uzu](https://github.com/trymirai/uzu) | ガンダムF91 | 独自ランタイム／Apple Silicon、Mirai専用量子化・uzu形式、Miraiアプリ、CLI | 量子化フォーマットをハード親和性から設計し、decode速度と品質のバランスを選ぶ小型高性能機。専用形式・macOS条件・品質のトレードオフを明記。 |
| [1CatRT（旧1Cat-vLLM）](https://github.com/1CatAI/1CatRT) | ガンダム・バルバトスルプス | 独立／Rust 2024・CUDA、Volta SM70／Ampere SM86、単一〜複数GPU、API | 古い高性能GPUを現代のモデル・エージェントへ対応させる再設計。v2.1.0でRTX3090向けを追加、旧称にvLLMがあっても現ランタイムはvLLM非依存。 |
| [Citri for Muse Glimmer 1.5](https://github.com/kazuho/citri-museglimmer15-rx7900xtx) | ガンダムアストレイ レッドフレーム改 | 専用／Ruby gemで配布・C/C++・Vulkan、RX7900 XTX/XT、INT4、DFlash2・vision | 言語・配布系・専用カーネルを組み合わせ、特定GPUで長文モデルに挑む職人性。作者値は英語／Pythonの差、温度1、ドラフト有無を明記。 |
| [Shelf](https://github.com/kusuriya-labs/shelf) | ガンダムケルディム | 独立・RDNA4専用／HIP・ゼロから設計・最小依存、EXL3-INT8独自形式、WMMAカーネルと永続メガカーネル、RotG4 KVのホストRAM退避、VRAM／ホストRAM／NVMe 3階層のプレフィックスキャッシュ、MTP・DFlash2投機、TP・データ並列、OpenAI互換サーバー・画像入力。作者公開ベンチ（2026-12-15、R9700・ROCm 10.2）でQwen4-35B-A3B 4bpw decode 222.9 tok/s（c=1、MTP K=2） | GNシールドビットを複数保持し、必要なものを必要な場所へ展開・回収する機体。KVをVRAM・ホストRAM・NVMeの「棚」に階層保管し、必要なページを取り出して使う設計に重ねる。RDNA4専用にゼロから設計された専用機の性格も対応する。RX 9060 XT（gfx1200）は実験対応・実機未検証で、数値は作者公開ベンチの条件付き測定として扱う。 |
