# 3. フォーク・改修機・派生実装

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) | G-3ガンダム（RX-78-3） | 独自量子化・混合推論 | RX-78系の基本構造を維持し、マグネット・コーティング等で機体反応を高める発展機。llama.cppの独自量子化・混合処理を追求する改修という直接の系譜に対応。vLLMのνガンダムとは別系統である点を重視。 |
| [Atomic llama.cpp TurboQuant](https://github.com/AtomicBot-ai/atomic-llama-cpp-turboquant) | ガンダムNT-1 アレックス（チョバム・アーマーなし） | KV圧縮・派生改修 | 内部機構を追求する高反応試作機。KV圧縮で長文運用の余裕を作るフォーク。外装より内側の改修に価値。 |
| [Sonar/旧Aphrodite](https://github.com/dphnAI/sonar) | フリーダムガンダム | vLLM派生・量子化・サンプラー | 多数の装備を一機にまとめたバランス。既存サービング基盤を使いながら量子化・サンプラー等の運用選択肢を広げる。 |
| [PrismML llama.cpp fork](https://github.com/PrismML-Eng/llama.cpp) | ガンダムXディバイダー | 特殊量子化向け改修 | 既存の基礎機から主兵装を変更する改修思想。llama.cppを特殊量子化へ合わせた派生。ds4とは技術系譜が異なる。 |
| [Talus](https://github.com/nsbradley88/talus-public) | ガンダム・バルバトス第6形態 | 派生：Strata派生・Strix Halo gfx1151向けHIP | Strata由来のフレームを別環境向けに改修。特定ハード向けのHIP調整を、現場の装備変更として評価。 |
| [ROCmFPX](https://github.com/ROCmFPX/ROCmFPX) | ガンダムアストレイ ゴールドフレーム天ミナ | 派生：llama.cpp・AMD向け独自重み形式とカーネル | 専用の装備と改修技術によって独自の能力を伸ばす機体。AMD向け量子化・演算カーネルへの特化。 |
| [PolyStrata](https://github.com/simplexai-labs/PolyStrata) | ガンダム・バルバトスルプス | 派生・独自追加：Strataに別の多モデルエンジンを追加 | バルバトスの再設計・発展型。Strataの上に別の多モデルエンジンを加える拡張を系譜として表現。 |
| [HyperStrata](https://github.com/theacidblack/HyperStrata) | ガンダム・バルバトスルプスレクス | 派生：PolyStrataから8GB VRAM・長文KVに特化 | ルプスをさらに特化した形態。PolyStrataを基に低VRAMと長文処理へ特化。一般的な最上位性能という評価ではない。 |
| [M-Strata](https://github.com/shift-f10/m-strata) | ガンダムフラウロス | 派生：単一GPU巨大MoE・セキュリティ重視サーバー | フレームを特定の大きな仕事に適応させる。巨大MoEの運用とサーバーの安全設計を重視。機体の防御性能とは別の比喩。 |
| [UnbiasedStrata](https://github.com/robertkarl/UnbiasedStrata) | ガンダム・端白星 | 派生・実行層：PolyStrataのエンジンを維持し周辺をC++で再構築 | 元のフレームを維持しながら周辺を再構成。エンジンを保持し実行層をC++で書き直す点に対応。 |
| [strata-local](https://github.com/UltimateBoomer/strata-local) | ガンダム・アスタロト | 派生：PolyStrata改修・ローカル運用 | 装備を寄せ集め、現場で自分の運用に合わせる機体。PolyStrataのローカル向け改修の小回り。 |
| [strix-llama.cpp](https://github.com/Strix-Halo/strix-llama.cpp) | スーパーガンダム | 派生：Strix Halo Vulkan・適応的投機デコード | 既存機と補助装備の組合せ。適応的な投機デコードとStrix Halo向けVulkan改修を、目的別の強化として評価。 |
| [llama.cpp-rdna](https://github.com/SelfRef/llama.cpp-rdna) | ガンダムMk-II（ティターンズ仕様） | 派生：RDNA3/3.5 Vulkan・ROCmFPx、RDNA4対応は未確認 | 基礎フレームを共用しながら運用環境に合わせる。RDNA向けllama.cpp改修。対応世代は個別確認。 |
| [llama-cpp-turboquant](https://github.com/min23asdw/llama-cpp-turboquant) | ガンダムNT-1 アレックス（チョバム・アーマー装備） | 派生：min23asdw系、TurboQuant+・KVおよび重み圧縮 | 本体の周囲に追加の機構を取り付ける比喩。重み・KV圧縮の改修によるメモリ運用の余裕。21とは異なる実装であり派生関係は未確認。 |
| [IPEX-LLM](https://github.com/intel/ipex-llm) | ガンダムヘビーアームズ改 | 最適化基盤：Intel XPU/CPU、既存エンジンと統合 | ヘビーアームズと同じIntel向け最適化領域で、既存のエンジンを強化する役割。OpenVINOとの直接の派生関係は意味しない。 |
| [FullTide](https://github.com/42Eoghan/FullTide) | デスティニーガンダム | 派生：SmallTideの直接のMITフォーク・Rust・ネイティブRDNA4 HIPカーネル・GGUF低ビットMoE・全Expert VRAM常駐・DFlash 2・Paged KV・Windows | インパルス系の運用思想から発展し、装備を一体化したデスティニーに重ねる。ネイティブ重みの動的補給を主とするSmallTideから、量子化して全Expertを常駐させPCIe補給依存を減らす方向に改修。量子化による品質差は別途評価する。 |
| [Splash for M1/M2](https://github.com/paperniuk/splash) | ダブルオークアンタ フルセイバー（旧世代環境へ移植した設計の比喩） | 非公式Splash移植、旧Apple GPU向けMetal、ANE prefill | 同じ機体の駆動系を旧世代でも使えるように仕立て直す工夫。公式M3以降では本家推奨。 |
| [Splash M1 Turbo](https://github.com/Audrey-cn/splash-m1-turbo) | ダブルオークアンタ フルセイバー（同系統のさらなる個別調整） | 上記の派生／M1 Maxタイル調整、KV、任意ANE prefill | 機体の部品一つひとつを調律する職人性。作者自身が比較条件差と生ログ不足を明記しており、構造化JSONピークと自由生成を混同しない。 |
| [strata-nvfp4](https://github.com/sergqwer/strata-nvfp4) | ガンダム・グシオンリベイク（系統的な換装の比喩） | Strataフォーク／NVFP4 Expert、RTX 20〜50、Geode q4i GPTQ | 重量配分を工夫して扱える装備の幅を広げる。量子化形式とGPU世代の制約が明瞭。別の同機体割当ては直接の系譜ではない。 |
| [Speedy](https://github.com/DevDock-AI/Speedy) | ガンダム・キマリストルーパー | Strata系・民生向け、NVIDIA・Apple、Qwen4等、CLI/エージェント運用 | 実用域に合わせた性能と長文時の運用の両立。損失ありの設定も説明している。READMEの個人・非商用ライセンス表記に注意し、OSSとは一律に呼ばない。 |
| [strata-mlx](https://github.com/yibie/strata-mlx) | ガンダム・バルバトス（異種駆動系へ再実装する比喩） | 非公式互換・独立実験／MLX・Metal、Strata GGUF・ラインプロトコル互換、SSD Expert | 本家の機体を別の駆動思想で動かすような面白さ。直接フォークとは断定せず、作者は一台での実験と明記。 |
| [RedStrata](https://github.com/0FL01/RedStrata) | ガンダム・バルバトス 第4形態 | PolyStrata派生／HIP、RDNA2/RDNA3・Hybrid CPU/GPU | 既存世代のGPUを生かす改修。新世代専用の速さではなく旧資源を活かす工夫。対応モデルとコンテキストの条件に注意。 |
| [PolyStrata-Inkling2](https://github.com/KurrynDev13/PolyStrata-Inkling2) | ガンダム・バルバトスルプスレクス（任務特化の比喩） | PolyStrata非公式派生／Inkling-2-Mini、CUDA、mixed KV、CPU Vision、DSpark | ループ型MoEを限られたメモリへ合わせる改修。HyperStrataと同じ最終形態の比喩だが独立の枝。作者の一台による測定。 |
| [llama-cpp-rdna-boosts](https://github.com/stew675/llama-cpp-rdna-boosts) | ガンダムMk-II（改修部品の比喩） | llama.cpp向けパッチセット／RDNA2〜4 HIP、prefill/decode、MoE・KV | 本体を新造せず、上流に再適用する複数の性能改修。独立エンジンではない。RDNA2はbest effort。 |
| [llamAmpere](https://github.com/JakeATX/llamAmpere) | ガンダムEz8 | llama.cppフォーク／Ampere専用CUDA、低ビットKV・ホスト退避 | 一世代前のハードウェアを現地改修で使い切る設計。RTX 30世代への具体的な最適化に価値。KoboldCpp等との共通機体の比喩は系譜を意味しない。 |
| [nari-llama.cpp](https://github.com/nari-labs/nari-llama.cpp) | ガンダムNT-1 アレックス（開発試験機としての比喩） | llama.cppフォーク／NariQ trellis-coded低bit GGUF | 外側でなく内部の重量・演算構造を改変する技術試験。2〜3bpwのモデル品質比較が公開されている。標準エンジン非互換の形式に注意。 |
| [llama.cpp-ridgefill](https://github.com/Approximate-Science/llama.cpp-ridgefill) | ガンダムデルタカイ | 研究フォーク／上位層入力の近似推定によるprefill高速化 | 高度な機体制御を試す研究的な発想。上層を近似して長文TTFTを短縮する。生成計算が厳密でもprefill近似を含む出力は上流と同一ではない。 |
| [kaiLLM](https://github.com/the-kaitchup/kaiLLM) | ガンダムアメイジングレッドウォーリア | 実験的複合実装／vLLMのバッチ、llama.cpp/ggml、独自CUDA、GGUF・kaiPTQ | 別系統の優れた部品を組み合わせるビルドの美学。exact/balanced/fast等の運用プランは速度と品質の交換条件を顕在化する。 |
| [Kyojin](https://github.com/Yamz-Labs/kyojin) | ガンダムF91（ハリソン・マディン専用機） | ExLlamaV3等を基盤に巨大モデルの運用を拡張、AMD/NVIDIA/Apple向け | ExLlamaV3と同系列の小型高性能機へ大任務を合わせる発想。モデル別に実行手順が異なるため全環境・全モデル対応と見なさない。 |
| [tandem.cpp](https://github.com/ewhacc/tandem.cpp) | フルアーマーガンダム（FA-78-1） | llama.cppフォーク／MoE ExpertのVRAMキャッシュ・CPU演算・RAM/SSD、単一利用者 | 基礎機に追加の資源運用能力を重ねる。自機のVRAM/RAMを超えるMoEに応用し、同一モデルファイルで品質・速度の比較を公開。12月15日v0.7.2。TandemEngineとは別プロジェクト。 |
| [MLX-VLM](https://github.com/Neywa-Labs/mlx-vlm) | V2アサルトバスターガンダム | MLX派生ライブラリ／画像・音声・動画等を扱うマルチモーダル推論・学習 | MLX系列の基本駆動と認識能力の追加装備。テキスト専用MLX LMとは役割が異なる。 |
| [mlx-dspark](https://github.com/ARahim3/mlx-dspark) | V2ガンダム（投機装備運用の比喩） | MLX上の投機生成／DSpark、DFlash/2、DSpine、複数モデル、API | 既存機の駆動能力を先読み装備で拡張するMLX系。ドラフタの適合・サンプリング条件により受理率・性能が変わる。 |
| [Tundra](https://github.com/alesha-pro/Tundra) | ガンダム・バルバトスルプスレクス | Strata派生／CUDA 12.8、Ampere sm80/86、GGUF、RAM/NVMe、1/2/4 GPU | 基礎機から特定の環境に合わせて駆動・武装を徹底改修。Ampere世代の資源を活かすロマン。作者ベンチは投機・コード生成・モデル条件に依存。 |
| [T-Engine](https://github.com/Adamyno/T-Engine) | ガンダム・ルブリス・ソーン | QEngine 2.7.1派生／Turing sm75・CUDA13、RTX 2080 Ti 22GB・NVLink | 上流と別のハードで運用する改修機。旧世代で利用可能な演算を選び直す個人の工夫が、単なる同型フォークとの違い。実機は特殊VRAM容量。 |
| [Krater](https://github.com/syntstar/krater) | ガンダムレオパルド（局地改修の比喩） | Caldera派生／RDNA3、Windows RX 7900 XTX特化、WMMA、投機・画像 | AMD版からさらに一機種の装備を磨く。Caldera→Kraterの系譜を同系機体で表現。作者が積極保守終了を明記、歴史的枠。 |
| [Nest-LLM](https://github.com/ouroborosofficial/Nest-LLM) | ガンダムレオパルドデストロイ | Basalt v0.12.0派生／Blackwell CUDA/C++、16GB向けレシピ・ロード時量子化・EXL3改修 | 上流の重火力装備を容量の限られたカード向けに再調整。設定集にとどまらないカーネル変更を評価。上流とは別の成熟度。 |
| [NInfer-3090](https://github.com/Don-Chad/ninfer-3090) | ガンダムハルート（最終決戦仕様） | NInfer系／C++20・CUDA、SM86、DFlash2、ReplaySSM、Windows | 同系の設計を別世代GPUへ合わせた専用改修。状態管理と投機で応答を狙う。作者値140 tok/sは指定のドラフト・モデル条件。 |
| [Infernix](https://github.com/Wallawalla47/Infernix) | ガンダムハルート | NInfer派生／C++・CUDA、Windows RTX5090、.ninfer/.infernix、エージェント向け | 同じ設計から別の運用方針に調整した個人機。多数モデルとエージェント実行を志向。作者がAI実装と不完全性を明記。 |
| [squid5090](https://github.com/tensorfish/squid5090) | ガンダム・ファラクト | 特化派生・再実装／Zig・Blackwell CUDA、Inkling 2 Mini、既存カーネルへの帰属明示 | 特定機器の演算を詰め、専用構成を軽快に操作する。既存実装由来の技術と新規実装を混同しない。 |
| [Splish](https://github.com/publicExcess/splish) | ガンダムキュリオス | Splash 1.1.0派生／M5 Max Metalカーネル最適化、Qwen3.8-27B | 機体・OSに合わせた機動性の磨き込み。作者が休止を明記し、現行Splashとの差が縮小・逆転した測定も公開。歴史的・参考枠。 |
| [Delta Inference Engine](https://github.com/musicurgy/delta-inference-engine) | ガンダム・バルバトス第6形態 | Strata系Windows移植／DeepSeek-V4.1-Flash、1GPU、CPU/RAM活用、複数会話 | 基礎機に環境依存の装備を追加して巨大モデルを扱う。移植・配布と実装範囲は上流と区別。 |
| [chonk.cpp](https://github.com/V3sr/chonk.cpp) | フルアーマーガンダム（FA-78-1） | llama.cpp派生／MoEのRAM/NVMe offload、95B〜560B、投機、GGUF | 標準機に容量拡張の装備を積む。巨大MoEをRAMだけでなくストレージから動かすロマン。作者報告の速度はGPU・量子化・SSD・文脈に依存。 |
| [RustyStrata](https://github.com/codename-zen/RustyStrata) | ガンダム・アスタロトリナシメント | RustingStrata派生／Rust、CUDA/Vulkan、hot expert GPUとCPU並行 | 上流のRustingStrataを別作者が改修した構造を同系機で表現。前身作者による公式版ではない。実測は特定Radeon構成。 |
| [actual-cpp](https://github.com/actual-computer/actual-cpp) | ガンダムNT-1 アレックス | llama.cpp派生／Actualクライアント用、Mac・DGX Spark・NVIDIA、モデル管理とAPI | 共通機構を保ちながら操縦系と統合した運用機。上流コミット追従を明示する派生、独立カーネル本体とは数えない。 |
| [AirLLM GGUF](https://github.com/truemiller/airllm-gguf) | ガンダム試作2号機 サイサリス | AirLLM派生／GGUF重み逐次ロード、低VRAM、PyTorch系 | 一度の大仕事に特化する比喩。Qwen3-VL 30Bを低い追加GPUメモリで扱う一方、作者の比較では大幅な速度低下がある。 |
| [MoE-Turbo](https://github.com/appergb/MoE-Turbo) | ガンダム・グシオンリベイク | 特化システム／Windows、上流エンジン固定＋改修、hot/cold experts・階層KV・NVMe・DFlash2 | 部品を階層に配備して稼働させる設計と、機能単位で分かれたコード構造を評価。上流の厳密な系譜・モデルごとの長文品質は未監査。 |
| [Perlia](https://github.com/ulrikadam/perlia) | ダブルオーダイバーエース | Extensa派生／Windows・Vulkan discrete GPU向けカーネル、hot/cold Expert、RAM/SSD、GUI/API | 基礎の設計を異なる駆動系と操縦環境へ改修した機体。Extensaの単なるUIではなくVulkanを追加。作者の8GB/12GB試験は16GBカードの制限を変えた測定であって別カード実測ではない。現状単一GPU、実験段階。 |
| [SparkChonk](https://github.com/Enntity/sparkchonk) | ガンダムヘビーアームズ改 | Atlas派生・モデル専用運用／DGX Spark、Mistral NemoChonk 95B、Spark/Strictモード、最大32 lanes | 強力な専門装備を一機に統合し、複数要求を扱う。README v0.8.3。StrictとSparkで精度・KV設定が違うためSparkModelBenchの記録を混同しない。Atlasエンジンを用いる別プロジェクトとして分類。 |
| [llama.blood-dory2](https://github.com/m0vs7n3/llama.blood-dory2) | ガンダム・ルブリス（試験改修の比喩） | llama.blood系派生／Blood 0.0.22、Vulkan、Dory2.0、elastic loops/per-loop/last-loop KV | 前身llama.bloodの新言語構想に反復型モデル対応を追加した改修。CPU/Metal/CUDA各経路の実験段階を混同しない。 |
| [PolyStrata-EXL3](https://github.com/vivekpokale21/polystrata-exl3) | ガンダム・バルバトスルプスレクス（量子化装備の比喩） | PolyStrata派生、EXL3 trellis量子化、GGUFから利用・変換、MoE VRAM/RAM配置 | 上流の骨格に重み表現の異なる装備を取り付け、収容可能なExpertを増やす。既存EXL3重みの利用・変換と、新しい量子化技術創出を混同しない。 |
| [Strata Hetero](https://github.com/marcelromano/strata-hetero) | ガンダム・バルバトス（異種装備の比喩） | Strataコミュニティ派生、CPU/NVIDIA/AMD、異種デバイス実装 | 基礎機の発想を異なる計算資源へ広げる改修。CPUテスト手順があるが、全GPU経路の完成・性能を確認していない。初期・参考枠。 |
