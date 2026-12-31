# 付録：参照資料・調査元

本ページに記載したURLは、対象プロジェクトの探索・一次情報の確認・機体設定の照合のために参照した資料です。本リポジトリの解説文および比喩的対応付けはこれらを参考に独自に作成したものであり、参照元の文章を転載したものではありません。各参照先のコンテンツおよび商標・著作物の権利はそれぞれの権利者に帰属します。

## 参照資料

- https://github.com/ashhart/TensorFold （Metal/CUDA/Vulkanの記載、正確性検証、対応条件）
- https://github.com/antirez/ds4/blob/main/docs/SSD_STREAMING.md （ストレージ利用と常駐推論のトレードオフ）
- https://github.com/karpathy/llama2.c （単一Cファイルの教育的目的）
- https://github.com/vllm-project/vllm （PagedAttention・continuous batching）
- https://github.com/Niko1221/Strata/blob/main/docs/AI_REFERENCE.md （対応バックエンド）
- https://github.com/microsoft/T-MAC （低ビット・ルックアップテーブル）
- https://gundam-official.com/feature/vote2025 （公式機体一覧・機体解説）
- https://gundam-official.com/gundam-x/news/pp7erprbk3ucglelgcsn1x4f/ （サテライトキャノンの外部エネルギー）
- https://gundam-official.com/feature/vote2025?mecha_name=%E3%83%80%E3%83%96%E3%83%AB%E3%82%AA%E3%83%BC%E3%83%A9%E3%82%A4%E3%82%B6%E3%83%BC&series_name=%E6%A9%9F%E5%8B%95%E6%88%A6%E5%A3%AB%E3%82%AC%E3%83%B3%E3%83%80%E3%83%A000 （ツインドライヴの安定稼働）
- https://gundam-official.com/feature/vote2025?mecha_name=%E2%88%80%E3%82%AC%E3%83%B3%E3%83%80%E3%83%A0&series_name=%E2%88%80%E3%82%AC%E3%83%B3%E3%83%80%E3%83%A0 （システム∀構想と月光蝶）
- https://gundam-official.com/seed/stargazer/mecha/detail.php?id=1 （探査・自律運用）
- https://gundam-official.com/witch-from-mercury/mobile-suit/1/6/ （ガンビット）
- https://gundam-official.com/witch-from-mercury/mobile-suit/19/ （改修型）
- https://gundam-official.com/news/i/news/games/news_games_20131113_9672p （Ex-Sの強化装備）
- https://gundam-official.com/feature/vote2025?mecha_name=%E3%82%BB%E3%83%A9%E3%83%B4%E3%82%A3%E3%83%BC%E3%82%AC%E3%83%B3%E3%83%80%E3%83%A0&series_name=%E6%A9%9F%E5%8B%95%E6%88%A6%E5%A3%AB%E3%82%AC%E3%83%B3%E3%83%80%E3%83%A000 （セラヴィーとセラフィムの分離）
- https://en.gundam-official.com/news/i/news/publications/01_15651 （F90 A to Z）

## 既存の調査元

- https://github.com/SJTU-iBDS-Lab/awesome-inference-specialization
- https://github.com/SeraphimSerapis/awesome-local-ai
- https://github.com/xlite-dev/Awesome-LLM-Inference
- https://github.com/ROCm/FastFlowLM/releases
- 各掲載項目の一次資料は各カテゴリ表を参照。
- https://github.com/ashhart/TensorFold
- https://tensorfold.dev/brief
- https://github.com/ashhart/TensorFold/issues/1420
- https://github.com/0xmsu/awesome-inference-engineering
- https://github.devotd.net/en/explore/llm-inference/local-inference-engines/
- https://github.com/rafska/awesome-local-llm
- https://github.com/raytone-lab/awesome-local-inference-recipes
- https://github.com/Niko1221/Strata
- https://github.com/antirez/ds4
- https://github.com/warpfront/hipfire
- https://github.com/Mechres/ocak
- https://github.com/zolotukhin/zinc
- https://github.com/magnitudedev/magnitude
- https://github.com/FlashML-org/FreeToken
- https://github.com/localai-org/vllm.cpp
- https://github.com/prabanta-dev/janas
- https://github.com/nace-ai/kapitsa
- https://github.com/microsoft/BitNet
- https://github.com/karpathy/llama2.c
- https://github.com/b4rtaz/distributed-llama
- https://github.com/pytorch/executorch
- https://gundam-uce.ggame.jp/mobile-suit/
- https://gundam-official.com/feature/vote2025


---

## 重点照合メモ（2026-12-30／12-31）

機体参照：[エアリアル（改修型）公式](https://gundam-official.com/witch-from-mercury/mobile-suit/19/)、[ガンビットライフル](https://gundam-official.com/news/i/news/gunpla/01_10139)、[ブルーフレームセカンドLのタクティカルアームズ](https://gundam-official.com/seed/news/item.php?id=6559)、[ルブリス・ソーン](https://gundam-official.com/witch-from-mercury/mobile-suit/18/)。同じ機体名が複数のエンジンに現れるのは同じ技術思想・機体系列を表すためであり、独立した機体数が321という意味ではない。

重点機体の公式照合：[ΖΖガンダム：3機合体の構造](https://gundam-official.com/news/i/special-series/ms-pb/special-series_ms-pb_20071207_64p)。TriDrakeのCPU/NPU/GPUは物理的に別々の戦闘機ではなく、単一SoC内の役割を比喩にしたもの。Dory関連のAGE機体系列もソフトが互いに派生したことを意味せず、同一モデルを異なる装備で動かす思想に対応する。
