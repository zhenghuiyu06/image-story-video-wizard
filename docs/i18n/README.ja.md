# Image Story Video Wizard

> 🌐 **言語 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | **日本語** | [한국어](./README.ko.md)

**Codex** および **WorkBuddy** 向けの確認ゲート付き・ステップバイステップ型 Skill です。企画・テーマ選定、ベンチマーク分析、台本執筆、音声合成（TTS）、絵コンテ作成、画像生成、プレビュー組み立てから最終マスター書き出しまで、音声ファーストの静止画ストーリー動画（紙芝居・スライドショー動画）制作を能動的にリードします。

ワークフロー全体を一度にユーザーへ丸投げするのではなく、Skill 側が現在のステージを判断し、自力で実行できる作業を完了させたうえで、素材提供や承認が必要な重要ゲートでのみユーザーに確認を求めます。

## 進行ガイドの仕組み

毎ターン、Skill は以下の 5 項目を明確に提示します（[`SKILL.md`](../../SKILL.md) で規定）：

1. `现在进行到：`（**現在のステージ**）— 現在の工程とその目的
2. `我现在会做：`（**これから行う作業**）— Skill が実行する具体的なアクション
3. `你现在只需要：`（**今お願いしたいこと**）— 現時点で必要な 1〜3 個の入力または判断のみ
4. `完成后我会交付：`（**完了時の成果物**）— 具体的な成果物ファイルまたはプレビュー
5. `确认后下一步：`（**承認後の次ステップ**）— 次のステージ（承認前にフライング実行しない）

### 全16ステージのステートマシン

```text
START → BRIEF → BENCHMARKS → WRITING_PACK → SCRIPT → VOICE → STORYBOARD → VISUAL_STYLE → CHARACTER_ANCHORS → IMAGE_PROMPTS → IMAGE_GENERATION → ASSET_QC → MUSIC → PREVIEW → FINAL_RENDER → FEEDBACK
```

ステージ状態は `未开始`（未開始）、`进行中`（進行中）、`待确认`（確認待ち）、`已确认`（確認済み）、`需要返工`（手戻り・修正要）、`已跳过`（スキップ済み）の 6 種類で厳密に管理され、納品ステータスは `未做`（未作成）、`已做待验`（作成済み・検収待ち）、`已验收`（検収完了）で追跡されます。

### 重要な確認ゲート（ハードゲート）

- **ベンチマークの方向性と役割が承認されるまで**、ライティングパック（写作包）は作成しません。
- **台本が最終確定するまで**、本編のフル音声合成は実行しません。
- **画風・テキストスタイル・3〜5枚のテスト画像（パイロット）・必要なキャラクターアンカーが承認されるまで**、画像の一括生成は行いません。
- **プレビューが承認されるまで**、最終動画のレンダリングは行いません。
- **失敗時の局所ロールバック**：途中で問題が発生した場合、プロジェクト全体を最初からやり直すのではなく、影響を受ける最初のステージ（`需要返工`）にのみ戻り、後続の成果物は削除せず `stale: true` として保持します。
- **外部操作とシークレット保護**：平文の API キー・Cookie・トークンをファイルに保存せず、別途の明示的な許可なしに公開チャンネルへのアップロードや投稿を行うことはありません。

## 適しているプロジェクト

- AI ブックガイド（本解説）、歴史ストーリー、ヒューマンドラマ、朗読・音声ストーリー動画。
- ポッドキャスト音声にイラストや図解を合わせたスライドショー（画像連播）動画。
- 登場人物の一貫性、統一された画風、字幕、テキストカードが求められる静止画ナラティブ動画。

単発の原稿作成、1枚だけの画像生成、または一般的な動画編集のみが必要な場合は、この Skill を呼び出す必要はありません。

## ワンフレーズインストール

以下のメッセージをそのまま Codex に送信してください：

> `skill-installer` を使用して `https://github.com/zhenghuiyu06/image-story-video-wizard`（または上流リポジトリ `https://github.com/aaronyi97/image-story-video-wizard`）から Skill をインストールしてください。Skill はリポジトリのルートにあり、インストール名は `image-story-video-wizard` にしてください。インストールが完了したら、次のターンから直接起動できることを教えてください。

（中国語プロンプト原文）：

> 请使用 skill-installer 从 https://github.com/zhenghuiyu06/image-story-video-wizard （或上游 https://github.com/aaronyi97/image-story-video-wizard ）安装 Skill。Skill 位于仓库根目录，安装名使用 image-story-video-wizard。安装完成后告诉我下一轮可以直接启动。

Codex が Skill をインストールすると、次の会話ターンから読み込まれます。続けて次のように送信してください：

> `$image-story-video-wizard` を使って新しいプロジェクトを開始してください。【テーマ】の画像ストーリー動画を作りたいので、主導してステップごとに進めてください。

## ターミナルからのインストール

Codex の場合：

```bash
# 本リポジトリからクローン
git clone https://github.com/zhenghuiyu06/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard

# または上流リポジトリからクローン
git clone https://github.com/aaronyi97/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard
```

WorkBuddy もローカルの Skill ディレクトリから読み込む場合は、WorkBuddy 側の Skill ディレクトリに同じリポジトリをインストールするか、Codex 側のディレクトリへシンボリックリンクを作成してください。

## 使い方

Codex または WorkBuddy に直接次のように話しかけます：

> 【テーマ】の画像ストーリー動画を作りたいです。`image-story-video-wizard` を使って現在のステージから進めてください。あなたが主導して進行し、毎回いま必要な素材提供や確認だけを私に求めてください。

プロジェクトは `PROJECT_STATE.json` に現在のステージ、確定済みの意思決定、成果物のパス、次にユーザーへ確認すべき 1 つの質問（`pending_request`）を記録します。別のホスト環境（WorkBuddy ⇄ Codex など）へ切り替えた場合でも、`HANDOFF.md` とこの状態ファイルから重複質問なしで再開できます。

### 「城事档案（都市歴史アーカイブ）」専用起動プロンプト

```text
使用 $image-story-video-wizard 开始新的城事档案项目。我想做【地区】，请验证适合的人物选题并主动完成流程；样图确认后由你自主生图，每10张自动质检，最后统一让我确认。
```

（日本語訳：*「`$image-story-video-wizard` を使って新しい『城事档案』プロジェクトを開始してください。【地域】をテーマにしたいので、適切な歴史人物の企画を検証し、能動的にフローを進めてください。テスト画像の承認後はあなたが自律的に画像生成を行い、10枚ごとに自動品質チェック（QC）を実施して、最後にまとめて私に確認させてください。」*）

この入り口を使うと `city-archives-v1` プロファイル（[`references/city-archives-profile.md`](../../references/city-archives-profile.md)）が有効になります：
- **史実検証ファースト**：公的出版物・アーカイブ・地方志・博物館・学術資料で事実関係を先に検証し、未確定の説には `待考` ラベルを付与して断定的なナレーションを避けます。
- **番組フォーマット**：9:16 縦型（`1080 x 1920`）、約 8〜12 分、固定オープニング（`欢迎来到今天的城事档案。`）、やや速めのテンポ（Doubao 利用可能時は `儒雅逸辰` ボイスを試聴・再利用）、画面下部の局所プレート付き字幕、左側の重要年号強調、デフォルト BGM なし、ユーザーの `Downloads` フォルダへ H.264/AAC 高画質マスターのみを納品。
- **10枚単位の自律画像生成と自動QC**：テスト画像（3〜5枚）と人物アンカーはユーザー承認が必須ですが、本番生成の承認後は Skill が 10 枚ずつ自律生成と自動品質検査（`review/IMAGE_BATCH_NN_QC.md` および `images/GENERATION_LEDGER.md` 更新、重大エラー時は1回自動リトライ）を行い、バッチごとにユーザーを中断させません。

## チュートリアルのデフォルト構成ルート

- **長文台本**：まず Codex でベンチマーク分析と自己完結型のライティングパック作成を行い、その後 WorkBuddy 内の **Kimi K3** に引き継ぎます。画面上で選択可能な場合は **Max モード**・**最高思考強度（`超高` など）**・**1M コンテキスト** を選択し、薄い原稿への二段階水増しではなく「一発での完全初稿作成」を求めます。
- **音声合成（TTS）**：**Doubao Seed-TTS 2.0（豆包音声）** を使用し、約 20 秒の同一サンプルテキストで 5〜10 種類のボイスを比較試聴します。先にボイスを確定してから話速を調整します。
- **画像生成**：まず 3〜5 枚のテスト画像を作成し、画風・キャラクターアンカー（顔／全身）・文字スタイルを固定します。汎用マニュアルルートでは原則「1つの新規チャットにつき1プロンプト・1枚生成」で進め、`city-archives-v1` ルートではテスト画像承認後に Skill が自律生成し 10 枚ごとに自動 QC を行います。
- **編集・組み立て**：素材が揃ったら **HyperFrames** を優先して組み立て、まずプレビューを確認し、人間による承認後に最終マスターをレンダリングします。

豆包音声（Doubao Speech）公式リンク：

- [豆包音声 公式製品ページ](https://www.volcengine.com/products/Audio-editing-and-sound-processing)
- [豆包音声 コンソール](https://console.volcengine.com/speech/app)
- [豆包音声 公式クイックスタート](https://www.volcengine.com/docs/6561/163043?lang=zh)

## 標準成果物と補助スクリプト

ホスト間（Codex / WorkBuddy）で確実にプロジェクトを再開できるよう、固定のファイル・ディレクトリ構成を採用しています：

| ファイル / ディレクトリ | 役割 |
| --- | --- |
| `PROJECT_STATE.json` | 進行ステージ、ホスト機能判定、確定事項、`pending_request` を管理する単一の状態ソース |
| `BRIEF.md` / `BENCHMARKS.md` | 制作ブリーフ（`assets/brief-template.md` 準拠）およびベンチマーク構造分析 |
| `writing-pack/` / `SCRIPT.md` | 自己完結型ライティングパック（`assets/writing-pack-manifest.md`）と確定ナレーション台本 |
| `audio/` / `STORYBOARD.csv` | タイムスタンプ付き合成音声および音声尺に基づく絵コンテ（`assets/storyboard-template.csv`） |
| `VISUAL_STYLE.md` / `characters/` | 固定された画風ルールと再登場人物の顔・全身アンカー画像 |
| `IMAGE_PROMPTS.md` / `images/` | カット番号対応プロンプト一覧、生成画像、`images/GENERATION_LEDGER.md`、`images/revisions/` |
| `review/` / `renders/` | バッチ別 QC レポート（`review/IMAGE_BATCH_NN_QC.md`）、プレビュー、最終レンダリング映像 |
| `HANDOFF.md` | `assets/handoff-template.md` に基づくホスト間引き継ぎパッケージ |

同梱の Python 補助スクリプト（標準ライブラリのみ）：

```bash
# PROJECT_STATE.json の初期化およびスキーマ検証
python3 scripts/project_state.py init --help
python3 scripts/project_state.py validate --help

# STORYBOARD.csv から決定論的な10枚単位の画像生成バッチ計画を出力
python3 scripts/image_batch_plan.py STORYBOARD.csv --size 10
```

## リポジトリ構成

```text
.
├── SKILL.md                           # Skill 本体定義、5段階対話契約、制作不変条件
├── README.md                          # 簡体字中国語メインドキュメント
├── LICENSE                            # MIT ライセンス
├── agents/
│   └── openai.yaml                    # エージェント UI 向け表示名・説明・デフォルトプロンプト
├── assets/
│   ├── brief-template.md              # 制作ブリーフテンプレート
│   ├── handoff-template.md            # Codex / WorkBuddy ホスト間引き継ぎテンプレート
│   ├── storyboard-template.csv        # 絵コンテ CSV テンプレート
│   └── writing-pack-manifest.md       # ライティングパック構成マニフェストテンプレート
├── docs/
│   ├── ARTICLE_ALIGNMENT.md           # チュートリアル要件と Skill 実装の対応記録
│   └── i18n/                          # 多言語 README（en, ja, ko）
├── references/
│   ├── workflow.md                    # 全16ステージの詳細実行ルールと確認ゲート定義
│   ├── state-schema.md                # PROJECT_STATE.json スキーマ・更新・再開仕様
│   ├── host-routing.md                # 実機能検証に基づく Codex / WorkBuddy ルーティング規約
│   └── city-archives-profile.md       # city-archives-v1（城事档案）専用制作プロファイル
├── scripts/
│   ├── project_state.py               # PROJECT_STATE.json 初期化・バリデーション CLI
│   └── image_batch_plan.py            # 絵コンテ画像バッチ計画 CLI
└── tests/
    └── test_article_alignment.py      # Skill 構造・全ステージ・ゲート・状態機械の自動テスト
```

## 検証・テスト

```bash
python3 -m unittest discover -s tests -v
python3 /path/to/skill-creator/scripts/quick_validate.py .
```

現在の自動テストは、Skill 構造、全 16 ステージ、5 項目ガイド形式、チュートリアル要件との整合性（[`docs/ARTICLE_ALIGNMENT.md`](../../docs/ARTICLE_ALIGNMENT.md)）、ステートマシンの一貫性、およびプロジェクトの初期化・再開に必要な状態ファイルを網羅しています。

WorkBuddy、Kimi、豆包（Doubao）、画像生成、および動画レンダリングはリアルタイムの外部機能です。Skill は該当ステージに入る際に現在のセッションで利用可能かどうかを先に確認し、実際に呼び出していない機能を「実行済み」と偽ることはありません。

## ライセンス

[MIT](../../LICENSE)
