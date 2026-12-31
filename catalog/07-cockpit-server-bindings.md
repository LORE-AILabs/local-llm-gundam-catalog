# 7. 操縦席・サーバー・実行管理・バインディング（エンジン本体と区別）

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | ストライクガンダム | ランタイム管理・換装 | ストライカーパックの換装で用途を変える。モデルや実行ランタイムの管理を使いやすくし、操縦者を選びにくくする。エンジン本体とは区別。 |
| [LM Studio](https://lmstudio.ai) | ビルドストライクガンダム フルパッケージ | GUI・操作性・複数ランタイム | 操縦者が自分の好みに組み上げる操作・カスタマイズ性。複数ランタイムと通常／高度UIの切り替えで、運用を自分に合わせて調整できる。 |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | ガンダムEz8 | 実用改修・創作UI | 現場で調達できる部材から実用的に改修。llama.cpp系を創作・ロールプレイに合わせて独自調整した運用環境。 |
| [LocalAI](https://github.com/mudler/LocalAI) | パーフェクトストライクガンダム | 多種バックエンド統合 | 複数のストライカーパックを同時搭載する。多様な実行バックエンドを一つのAPIで扱う統合運用。Ollamaと同系統の運用思想だが派生関係ではない。 |
| [Jan](https://github.com/janhq/jan) | ガンダムAGE-1 フルグランサ | デスクトップ運用 | 扱いやすい基礎機に運用上必要な装備を補う。デスクトップ向けの統合環境として評価。 |
| [Lemonade](https://github.com/lemonade-sdk/lemonade) | ガンダムアストレイ ゴールドフレーム | AMDハード向け | 実行環境に適した専用装備を活用する。AMD向けのアクセラレータ統合を評価し、特定製品の優遇はしない。 |
| [oMLX](https://github.com/jundot/omlx) | V2アサルトガンダム | MLXサーバー・キャッシュ | V2の中核に用途別の追加装備を載せる。MLXの推論基盤をキャッシュ・サーバー機能で補強する派生的運用。 |
| [Rapid-MLX](https://github.com/raullenchai/Rapid-MLX) | V2バスターガンダム | MLX APIサーバー | V2の中核に別の装備を追加。MLXの能力をAPIサービングへ展開する。同じMLX系でもoMLXと機能の重点が異なる。 |
| [MLX-Serve](https://github.com/ddalcu/mlx-serve) | V2アサルトバスターガンダム | MLX系実行基盤：Zig/Swift・Python不要・複数メディア機能 | V2に複数の機能を統合した装備。MLXの推論能力にZig/Swiftの実行層とメディア機能を加える。 |
| [vllm-mlx](https://github.com/waybarrios/vllm-mlx) | 量産型νガンダム（フィン・ファンネル装備） | MLX系実行基盤：Apple Silicon・連続バッチ・マルチモーダル | vLLM的なバッチ処理をApple環境で扱う。νの運用思想を別の構成に展開する比喩。vLLM本体とは別環境・別実装であり、同一の性能を示すものではない。 |
| [Mullama](https://github.com/cognisoc/mullama) | ガンダムTR-1 ヘイズル改 | 実行・バインディング：llama.cpp利用・Rustおよび多言語バインディング | 既存の機体を拡張する改修機。llama.cpp本体へRust・多言語バインディングを接続する役割。独立推論カーネルではない。 |
| [tensorfold-iphone](https://github.com/ThinkOffApp/tensorfold-iphone) | ダブルオーガンダム（携行運用の比喩） | TensorFold派生アプリ・iOS・オンデバイス音声/テキスト・Qwen4 MoE・ストレージ利用の実験 | TensorFoldの協調推論を小型端末に持ち込む挑戦。既存機の運用拡張であって別の独立推論カーネルとしては数えない。プレビュー段階。 |
| [vLLM Metal](https://github.com/vllm-project/vllm-metal) | 量産型νガンダム（別環境対応の比喩） | vLLM用Apple Siliconプラグイン・MLXを主計算基盤とする・Paged KV/スケジューラ | νの基本設計を異なる環境へ展開する追加装備。vllm-mlxとは別リポジトリ。独立エンジンではない。 |
| [SwiftLM](https://github.com/SharpAI/SwiftLM) | V2バスターガンダム | MLXサーバー／Swift、単一実行ファイル、OpenAI API | 同じApple系MLXの能力をSwiftの実用サーバーへ凝縮。Python不要の操作親和性が魅力。 |
| [vLLM-Omni](https://github.com/vllm-project/vllm-omni) | Hi-νガンダム | vLLM系オムニモダリティ・サービング、段階別実行や複数入出力 | ν系列の高性能な運用を別種の任務へ拡張する華やかさ。画像・音声・動画などを含み、単純なテキスト性能比較の対象ではない。 |
| [Lithium](https://github.com/badirj/lithium) | ガンダムTR-6［ウーンドウォート］ | 実行管理基盤・実験／Rust、llama.cppの演算核、メモリ予算、一元ledger・Expert stream | 最小フレームに相応しい資源配分を設計する。v0.2時点の公開情報ではデスクトップCPU動作・モバイルCIあり、実機スマートフォンでの検証記載なし。独自カーネルとは区別。 |
| [PHP-LLM](https://github.com/zaber-dev/phpllm) | ガンダムF90（基本機・番外運用） | バインディング・補助実装／PHP、通常llama.cpp、純PHP小モデルfallback | PHPの運用環境から小さなモデルを使う互換性のロマン。純PHP fallbackの教育的価値とllama.cpp経由の実用を分ける。 |
| [Kun AI Server](https://github.com/0x0021/kun-ai-server) | ハロ（番外・支援ロボット） | 運用基盤（サーバー・実行管理として本カテゴリに分類。対応機体が番外扱いの支援ロボットであることは分類と別）／Android Termux・llama.cpp、Turnip Vulkan/OpenCL/CPU、管理App | スマートフォンをLANの推論サーバーとして運用する操縦補助。独立演算核ではなく、利用時はREADMEの環境要件およびスマートフォン端末での長時間稼働に伴う一般的リスクに注意。 |
