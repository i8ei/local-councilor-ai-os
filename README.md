# local-councilor-ai-os

<p align="center">
  <img src="docs/assets/local-councilor-ai-os-og-1200x630.png" alt="地方議員AI運用OS" width="900">
</p>

<p align="center">
  <strong>議員の時間を、住民さんのために。</strong><br>
  自分のまちの議事録・条例・予算決算をぜんぶ手元に集め、AIと一緒に「数字と事実で語る議会質問」をつくる道具です。
</p>

<p align="center">
  <a href="https://github.com/i8ei/local-councilor-ai-os/actions/workflows/test.yml"><img src="https://github.com/i8ei/local-councilor-ai-os/actions/workflows/test.yml/badge.svg" alt="test"></a>
  <a href="https://github.com/i8ei/local-councilor-ai-os/releases/latest"><img src="https://img.shields.io/github/v/release/i8ei/local-councilor-ai-os" alt="latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Dependencies-Zero-green.svg" alt="Zero Dependencies">
</p>

---

## なぜこれを作ったか

役場には、何十人もの担当職員と、何十年分もの資料があります。  
一方、地方議員は基本的に**ひとり**です。

執行部と対等に渡り合うには、**「これまでの議会で誰がどう答弁したか」「関連する条例はどうなっているか」「その事業にいくら予算がつき、いくら余っているか」**を、いつでも自分の手元で引ける必要があります。

このリポジトリは、佐賀県太良町の議会実務の中で作った仕組みを、**全国どの自治体の議員・立候補予定者・住民でも無料で使える形**にして公開したものです。

---

## これを使うと、何ができるか

### 1. 過去の議会答弁と条例を、手元で1秒で引ける
使いづらい自治体の検索サイトを行き来する必要はありません。自分のPCに議事録と条例を取り込んでおけば、過去の答弁も最新条文も一瞬で出てきます。

### 2. 決算書から「毎年余っているお金」や「未収金」を自動で見つける
複数年度の決算データを突き合わせ、**不用額が毎年続いている事業・連続繰越・未収金**を自動で洗い出します。歳入歳出の検算も機械が1円単位で確認します。

### 3. 「検討します」で終わらない、数字と根拠のある質問ができる
見つけた課題と過去の答弁を自動で結びつけ、**「事実 → 原因 → 具体的な提案 → 次回チェックする目標」**が揃った質問カードを作れます。

> **実例（佐賀県太良町・実証モデル）**  
> 決算データと過去答弁を突き合わせると、こんな整理がそのまま出てきます（全文: [`templates/examples/ebpm-card-disability-welfare.md`](templates/examples/ebpm-card-disability-welfare.md)）。
>
> - **見つかった事実**：障害福祉費で令和4〜7年度の4年連続、毎年 6,200万〜1.37億円の不用額が発生（**4年間累計 約4.0億円**／不用率 10.5%〜21.4%）。町単独のお金だけでも毎年 1,500万〜3,400万円が使われず残っていた。
> - **過去答弁との照合**：決算審査で担当課長が「見込みと実利用の乖離」と答弁済み。
> - **そこからの提案**：①前年踏襲の見積もりを実績ベースに改め、②浮く町単独財源（約2,000万円）を、国の制度の谷間にある在宅ケア助成や移動支援に回せないか。
> - **次回チェックする指標**：翌年度の不用率を 10% 未満へ／町独自支援の利用件数を年間 20 件以上へ。

---

## 始め方：AIに丸投げするだけ（コマンド不要）

プログラミングが分からなくても大丈夫です。このリポジトリにはAI向けの実行マニュアル（[`AGENTS.md`](AGENTS.md) / [`CLAUDE.md`](CLAUDE.md)）が入っているので、**AIにそのまま話しかけるだけ**で準備が進みます。

1. **このフォルダをPCに置く**  
   画面右上の緑色ボタン **Code → Download ZIP** を押して解凍する（Gitが使える方は `git clone` でもOK）
2. **AIツールでこのフォルダを開く**  
   Claude Code / Antigravity / Codex / Cursor などのAIツールで、解凍したフォルダを開く
3. **次のひとことをそのまま送る**（自治体名はご自身のまちに変えてください）

```text
太良町の行政分析環境を作ってください。コマンドは分からないので、対話で案内しながら進めてください。
```

AIが自動で手順書を読み込み、人口・財政データの取得から、決算チェック、条例・議事録の取り込み、最初の分析まで一歩ずつ案内してくれます。

---

## 全国対応・安心のための設計

- **全国 1,741 自治体に対応**：国勢調査（人口構造）と総務省決算データは、全国すべての自治体で自治体名を入れるだけで自動取得できます。議事録・例規の公式入口カタログ（`source_profiles/`）も全自治体分を内蔵しています（過半数の 2,184 件が即取込可能な `ready` 状態）。
- **自分のPC内だけで完結・無料（MITライセンス）**：必要なのは Python 3.11 以上のみ。外部ライブラリのインストール不要で、自分のPCの中だけで安全に動きます。
- **数字を捏造しない（Fail-closed）**：見つからないURLや数字をAIが推測で埋めない検証ゲートを設けています。
- **住民のプライバシーを守る**：住民相談などの内部メモと、公開用の議事録・決算データは混ぜない設計です（[`principles/safety-boundary.md`](principles/safety-boundary.md)）。
- **最終判断は人間がする**：AIは調査・検算・下書きの道具。何を守り、何を変えるかを決めるのは人間です。

---

## 開発者・CLI派向け（手動セットアップと構造）

<details>
<summary><strong>手動コマンドで進める場合（Step 1〜5）</strong></summary>

DBの保存先は再起動で消えないフォルダ（以下では `~/councilor-data/tara/`）を使うのがおすすめです。

```bash
git clone https://github.com/i8ei/local-councilor-ai-os.git
cd local-councilor-ai-os
mkdir -p ~/councilor-data/tara
```

#### Step 1. 全国基礎データ（人口・財政・決算収支）を取得
```bash
python3 -m bootstrap.cli 太良町 --out-dir ~/councilor-data/tara/bootstrap
```

#### Step 2. 例規・議事録を取り込む
```bash
# 例規の取込コマンドをプロファイルから確認（初回は --limit 3 で疎通確認）
python3 -m source_profiles ingest-command --municipality 太良町 --kind regulations

# 例：太良町例規集を取り込む
python3 -m modules.regulations.vendor_greiki \
  --base-url "https://www1.g-reiki.net/town.tara/" \
  --db ~/councilor-data/tara/regulations.db

# 例：自治体HPのPDF/HTML議事録を取り込む（プリセットをコピーして index_url と council_name を設定）
cp modules/minutes_db/presets/pdf-index-all.json ~/councilor-data/tara/minutes_config.json
python3 -m modules.minutes_db.ingest \
  --adapter static \
  --config ~/councilor-data/tara/minutes_config.json \
  --db ~/councilor-data/tara/minutes.db \
  --limit 2
# 問題なければ --limit 2 を外して全件取得
```

#### Step 3. 複数年度の決算データを取得・検算する
```bash
python3 -m modules.settlement_review.vendor_soumu \
  --municipality "太良町" \
  --years 2022 2023 2024 \
  --db ~/councilor-data/tara/settlement.db

python3 -m modules.settlement_review.verify_totals ~/councilor-data/tara/settlement.db
```

> 全国の自治体予算書・決算書は様式が千差万別です。本OSでは総務省データからマクロの決算DB（款・項）を自動構築し、個別事業（目・節）の最深部データは自動検算ツール（`verify_totals`）を使いながらAIと一緒に手元で育てられる設計にしています。

#### Step 4. EBPM質問カードを自動生成する
```bash
python3 -m modules.settlement_review.bridge \
  --db ~/councilor-data/tara/settlement.db \
  --minutes-db ~/councilor-data/tara/minutes.db \
  --municipality "太良町" \
  --format ebpm-card \
  --ebpm-out-dir ~/councilor-data/tara/EBPM_Cards
```

#### Step 5. 見取り図ノート（MOC）を生成する
```bash
python3 -m lcaios dashboard --vault '/path/to/your/markdown-workspace' --write-vault
```

</details>

<details>
<summary><strong>リポジトリ構成・テスト・技術仕様</strong></summary>

```text
local-councilor-ai-os/
├── AGENTS.md        # AIエージェント向け伴走ガイド（CLAUDE.md から参照）
├── CLAUDE.md        # Claude Code 向け入口
├── source_profiles/ # 全国 1,741 自治体の公式データ入口カタログ
├── bootstrap/       # 国勢調査（e-Stat）・総務省決算データの自動取得
├── modules/         # 議事録（FTS5）・例規・予算・決算の取込／検算／分析
├── workflows/       # 実務ワークフロー（EBPM質問設計・決算審査等）
├── templates/       # 質問設計カード・実例集
├── principles/      # 安全境界・検証原則
├── data-contracts/  # 各種データのスキーマ定義
└── lcaios/          # OS制御層（doctor / status / dashboard / verify）
```

テストと静的解析：
```bash
./run_tests.sh
ruff check .
mypy .
```

</details>

---

## ドキュメント一覧

- [AIエージェント向け伴走ガイド (`AGENTS.md`)](AGENTS.md) / [Claude Code入口 (`CLAUDE.md`)](CLAUDE.md)
- [EBPM質問・政策設計ワークフロー (`workflows/ebpm-policy-design.md`)](workflows/ebpm-policy-design.md)
- [EBPM質問カード公式実例集 (`templates/examples/`)](templates/examples/)
- [安全境界とプライバシー規則 (`principles/safety-boundary.md`)](principles/safety-boundary.md)
- [Obsidian Vault への本格統合ガイド (`setup.md`)](setup.md)
- [自治体プロファイル基盤 (`source_profiles/README.md`)](source_profiles/README.md)
- [決算審査モジュール (`modules/settlement_review/README.md`)](modules/settlement_review/README.md) / [議事録モジュール (`modules/minutes_db/README.md`)](modules/minutes_db/README.md) / [例規モジュール (`modules/regulations/README.md`)](modules/regulations/README.md)
- [コントリビューションガイド (`CONTRIBUTING.md`)](CONTRIBUTING.md)

## ライセンス

[MIT License](LICENSE)
