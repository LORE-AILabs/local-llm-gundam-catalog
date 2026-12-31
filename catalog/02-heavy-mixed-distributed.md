# 2. 重装・混合・分散・特殊演算

> **注記（非公式・非商用）**: 本ページはローカルLLM推論プロジェクトの特徴を「ガンダム」シリーズの機体・装備名に独自に見立てた、個人による非公式・非商用のファンカタログです。「ガンダム」および各機体名・用語等の権利は創通・サンライズ／バンダイナムコグループ等の各権利者に、記載の各プロジェクト名・製品名・サービス名は各権利者・開発者に帰属します。いずれの公式・提携・推奨を示すものではありません。
> **出典・免責**: 技術的記載や数値は各調査時点（主に2026年12月時点）における各プロジェクトの公開情報に基づく要約であり、作成者による独自の実測検証や、正確性・最新性・動作・性能・安全性の保証ではありません。最新情報は各公式リポジトリをご確認ください。詳細は [README](../README.md) の免責事項・ライセンスを参照してください。

| エンジン・プロジェクト | 対応機体 | 技術的特徴 | 対応理由 |
|---|---|---|---|
| [FreeToken](https://github.com/FlashML-org/FreeToken) | ガンダム試作3号機 デンドロビウム | MoE・GPU/CPU/メモリ | 小型ステイメンを巨大なオーキスで補強。GPUの容量をCPU・ホストメモリ等で補う構造が直接的に対応。速度や可搬性とは別の価値。 |
| [KTransformers](https://github.com/kvcache-ai/ktransformers) | フルアーマーZZガンダム | CPU/GPU混合MoE | 大型機に追加装甲と火力を重ねる構成。CPU・GPUにMoE処理を分けて大規模モデルを運用する。 |
| [PowerInfer](https://github.com/Tiiny-AI/PowerInfer) | ガンダムヴァーチェ | 活性化疎性・CPU/GPU | 巨大な外装の内に異なる機体構造を持つ。疎性を利用して必要な演算を選び、重いモデルの負担を減らす発想。 |
| [AirLLM](https://github.com/lyogavin/airllm) | Sガンダム ディープ・ストライカー | 低VRAM・巨大モデル | 速度より巨大な仕事を完走する外部資源への依存と重装備を象徴。単発の破壊力を中心にしたサイサリスより、ストレージから層を逐次扱う構造に合う。 |
| [FlexGen](https://github.com/FMInference/FlexGen) | ガンダム試作3号機 ステイメン | 資源配置最適化・研究 | 外部装備の力を取り込む中核機。GPU・CPU・ディスク間の最適配置を研究するFlexGenは、単体の火力ではなく装備計画が本質。 |
| [DeepSpeed-MII](https://github.com/deepspeedai/DeepSpeed-MII) | Ex-Sガンダム | 分散・最適化 | 複合構造の機体に強化装備を加える。DeepSpeedの複数の最適化技術・分散資源を統合して運用する設計に重ねる。 |
| [bitnet.cpp](https://github.com/microsoft/BitNet) | ゴッドガンダム | 三値重み | モビルファイターという別の戦闘体系。三値重みを前提にした演算は従来の高精度行列演算とは発想が異なる。対応モデルは限定される。 |
| [RWKV.cpp](https://github.com/RWKV/rwkv.cpp) | ガンダムデスサイズ | RWKV専用 | 独自の戦い方を持つ機体。RWKVの状態更新方式をTransformer系の主流と異なる戦闘体系に重ねる。 |
| [web-rwkv](https://github.com/cryscan/web-rwkv) | ガンダムデスサイズヘル | Rust/WebGPU | 同じRWKVを別の環境へ発展させる。Rust/WebGPUの可搬性を、デスサイズの発展機に対応。 |
| [exo](https://github.com/exo-explore/exo) | ガンダム・エアリアル | 複数機器連携 | 分離して働くガンビットと一体運用する本体。複数端末の計算資源を連携させる設計を象徴する。ビット制御と分散推論の実装は同じではない。 |
| [Distributed Llama](https://github.com/b4rtaz/distributed-llama) | ガンダムトライオン3 | 家庭内分散 | 複数の独立した機体を合体させて一つの機体として運用する設計。家庭内の複数PCを束ね、単体では難しい推論を成立させる発想と直接対応。台数が3台に限定されるという意味ではない。 |
| [Petals](https://github.com/bigscience-workshop/petals) | ガンダムX（Gビット運用） | ネットワーク分散 | 複数の外部機体と連携する構想を、ネットワーク越しのモデル層分担に対応。Gビットの制御とP2Pの通信方式が同じという意味ではない。 |
| [pooled](https://github.com/Nehanth/pooled) | ガンダムキャリバーン | ブラウザP2P・WebGPU分散（旧称SwarmLLM-P2P-AI。同一リポジトリの旧名と現行名で二重計上されていたものを統合） | 通常と異なる条件下で能力を引き出す実験機。ブラウザ間で計算資源を分離・再接続して束ねるP2P推論という、新しい実行場所と通信制約への挑戦。成熟度は未検証。 |
| [T-MAC](https://github.com/microsoft/T-MAC) | マスターガンダム | 研究・演算基盤：CPU/NPU低ビット演算・ルックアップテーブル | 重火器でなく流派固有の技巧で戦う。ルックアップテーブルによる低ビット演算の独自技法。bitnet.cppとの対照が面白い。 |
| [OmniServe/QServe/LServe](https://github.com/mit-han-lab/omniserve) | ガンダムレギルス | 研究サーバー：W4A8KV4・長文疎性Attention | ビットと特化した機構を持つ異なる技術体系。量子化と疎性Attentionの組合せによる研究設計。出力品質は評価条件次第。 |
| [Sarathi-Serve](https://github.com/microsoft/sarathi-serve) | ガンダムセラヴィー | 研究サーバー：低遅延と高スループットを両立するサービング | 重火力を備えつつ他の機構と組み合わせて運用する。低遅延と高スループットを同時に狙うスケジューリング。 |
| [DistServe](https://github.com/LLMServe/DistServe) | ガンダムセラフィム | 研究サーバー：PrefillとDecodeの分離 | セラヴィーから分離して独立動作する構成。PrefillとDecodeの分離という明確な構造対応。136とは別研究である。 |
| [FlexFlow Serve](https://github.com/flexflow/flexflow-serve) | ガンダムプルトーネ | 研究サーバー：分散・投機的推論・トークン木検証 | 先行するGN技術の試験機という存在価値。分散・投機・トークン木検証の研究を評価。現在の実運用機とは区別。 |
| [NanoFlow](https://github.com/efeslab/Nanoflow) | ガンダムハルート（最終決戦仕様） | 研究サーバー：nano-batchとデバイス内パイプライン | 複数の能力を同時に駆使する運用。nano-batchとデバイス内パイプラインによる処理の重なり。capy-flashとは同系譜ではない。 |
| [Punica](https://github.com/punica-ai/punica) | ガンダムF90（ミッションパック体系） | 研究サーバー：複数LoRAを共有基盤で処理 | 共通の機体に複数の任務装備を用意する。多数のLoRAを一つの基盤で処理する発想。 |
