# Image Story Video Wizard

> 🌐 **语言 / Languages**: **简体中文** | [English](./docs/i18n/README.en.md) | [日本語](./docs/i18n/README.ja.md) | [한국어](./docs/i18n/README.ko.md)

一个用于 **Codex** 和 **WorkBuddy** 的分步式确认门控（Confirmation-gated）Skill，带用户从选题、对标、文案、配音、分镜、生图一直做到预览和成片。

它的核心不是把一整套流程一次性丢给用户，而是主动引导和推进：Skill 判断当前阶段、完成能自己做的工作，用户只在关键节点提供材料或做确认。

## 它怎么带你往下做

每一轮都会说清楚五件事（定义于 [`SKILL.md`](./SKILL.md)）：

1. `现在进行到：` 当前所处阶段与目标
2. `我现在会做：` Skill 即将执行的具体动作
3. `你现在只需要：` 当前阻塞流程的 1–3 项必需输入或决定
4. `完成后我会交付：` 本步产出的具体文件或预览结果
5. `确认后下一步：` 确认后将进入的下一阶段（绝不提前越界执行）

### 完整 16 阶段状态机

```text
START → BRIEF → BENCHMARKS → WRITING_PACK → SCRIPT → VOICE → STORYBOARD → VISUAL_STYLE → CHARACTER_ANCHORS → IMAGE_PROMPTS → IMAGE_GENERATION → ASSET_QC → MUSIC → PREVIEW → FINAL_RENDER → FEEDBACK
```

阶段状态严格使用：`未开始`、`进行中`、`待确认`、`已确认`、`需要返工`、`已跳过`；交付验收状态严格区分：`未做`、`已做待验`、`已验收`。

### 关键确认点（硬门禁）

- 对标方向没确认，不做写作包。
- 文案没定稿，不生成完整配音。
- 画风、文字风格、3–5 张样图和所需人物锚点没确认，不批量生图。
- 预览没通过，不渲染最终成片。
- 某一步失败时，只标记 `需要返工` 并回到最早受影响的阶段，将下游产物标为 `stale: true` 保留备查，不会把整个项目推倒重来。
- 严守外部动作与密钥边界：绝不在项目文件或对话中保存明文 API Key / Cookie / Token，未经单独授权绝不执行上传、发布或频道变更。

## 适合的项目

- AI 讲书、历史故事、情感故事和有声故事。
- 播客音频加配图的图片联播视频。
- 需要人物一致性、固定画风、字幕和文字卡的静态图叙事视频。

如果你只需要一篇文案、一张图或普通剪辑，不需要调用这个 Skill。

## 一句话安装

把下面这句话完整发给 Codex：

> 请使用 skill-installer 从 https://github.com/zhenghuiyu06/image-story-video-wizard （或上游 https://github.com/aaronyi97/image-story-video-wizard ）安装 Skill。Skill 位于仓库根目录，安装名使用 image-story-video-wizard。安装完成后告诉我下一轮可以直接启动。

Codex 安装 Skill 后会在下一轮对话加载它。然后直接发：

> 使用 $image-story-video-wizard 开始一个新项目。我想做一期【选题】的图片联播视频，请主动带我往下做。

## 终端安装

Codex：

```bash
# 从当前仓库克隆
git clone https://github.com/zhenghuiyu06/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard

# 或从上游仓库克隆
git clone https://github.com/aaronyi97/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard
```

如果 WorkBuddy 也从本地 Skill 目录加载，可以在它的 Skill 目录中安装同一仓库，或软链接到 Codex 中的这份 Skill。

## 开始使用

直接对 Codex 或 WorkBuddy 说：

> 我想做一期【选题】的图片联播视频，请使用 image-story-video-wizard 带我从现在的阶段往下做。你主动推进，每次只让我提供当前必需的材料或做当前确认。

项目会用 `PROJECT_STATE.json` 记录当前阶段、已确认决定、产物路径和下一个需要用户回答的问题（`pending_request`）。换到另一个宿主（如通过 `HANDOFF.md` 在 WorkBuddy 与 Codex 之间切换）后，可直接校验并从当前状态继续，不会重复询问已确认的问题。

### 城事档案专属启动语

```text
使用 $image-story-video-wizard 开始新的城事档案项目。我想做【地区】，请验证适合的人物选题并主动完成流程；样图确认后由你自主生图，每10张自动质检，最后统一让我确认。
```

这个入口会启用 `city-archives-v1`（详见 [`references/city-archives-profile.md`](./references/city-archives-profile.md)）：
- **史实先核验**：优先依据官方出版物、档案馆、地方志、博物馆与学术资料核实人物对城市的具体塑造，未决说法标注 `待考`，不转写为确定性旁白。
- **栏目规格固定**：抖音 9:16 竖屏（`1080 x 1920`）、约 8–12 分钟、固定栏目片头（`欢迎来到今天的城事档案。`）、略快语速（验证豆包权限时试听或复用 `儒雅逸辰` 音色）、字幕下置局部底板、关键时间左侧强调、默认无背景音乐，并只向用户 `Downloads` 目录交付 H.264/AAC 高清母版。
- **分批自主生图与质检**：3–5 张样图和人物锚点仍需确认；正式生图确认后由 Skill 每 10 张生成和自动质检（写入 `review/IMAGE_BATCH_NN_QC.md` 与 `images/GENERATION_LEDGER.md`，严重问题自动重试一次），不逐批打断用户。

## 教程中的默认路线

- **长文案**：先用 Codex 完成对标学习和自包含写作包，再交给 WorkBuddy 中的 **Kimi K3**。当页面确实提供时，选择 **Max 模式**、**最高思考强度**（如 `超高`）和 **1M 上下文**；要求一次成稿，不在残稿上做二次灌水扩写。
- **配音**：使用当前的**豆包 Seed-TTS 2.0**，先用同一段约 20 秒的文字测 5–10 个音色，确认音色后再调语速。
- **生图**：先做 3–5 张样图，然后锁画风、人物母版（面部/全身锚点）和文字样式。通用手动路线默认一个新对话只跑一条提示词、生成一张图；城事档案路线在样图确认后可由 Skill 自主生图并每 10 张自动质检。
- **剪辑**：素材齐全后优先使用 **HyperFrames** 组装，先看预览，人工确认后再渲染最终成片。

豆包语音入口：

- [豆包语音官方产品页](https://www.volcengine.com/products/Audio-editing-and-sound-processing)
- [豆包语音控制台](https://console.volcengine.com/speech/app)
- [豆包语音官方快速入门](https://www.volcengine.com/docs/6561/163043?lang=zh)

## 标准项目产物与辅助脚本

为保证跨宿主无缝续接，项目使用固定文件与目录命名：

| 产物文件 / 目录 | 用途说明 |
| --- | --- |
| `PROJECT_STATE.json` | 唯一工作流状态源：记录当前阶段、宿主能力、已确认决策与 `pending_request` |
| `BRIEF.md` / `BENCHMARKS.md` | 项目制作简报（基于 `assets/brief-template.md`）与对标拆解记录 |
| `writing-pack/` / `SCRIPT.md` | 自包含写作包（`assets/writing-pack-manifest.md`）与定稿口播文案 |
| `audio/` / `STORYBOARD.csv` | 带时间戳的配音音频及按真实时长拆分的分镜表（`assets/storyboard-template.csv`） |
| `VISUAL_STYLE.md` / `characters/` | 锁定的视觉风格规范与常驻人物面部/全身锚点图 |
| `IMAGE_PROMPTS.md` / `images/` | 与分镜号对齐的提示词清单、正式图片、`images/GENERATION_LEDGER.md` 及 `images/revisions/` |
| `review/` / `renders/` | 批次质检报告（`review/IMAGE_BATCH_NN_QC.md`）、预览工程与最终渲染成片 |
| `HANDOFF.md` | 基于 `assets/handoff-template.md` 生成的 Codex / WorkBuddy 跨宿主交接清单 |

内置纯标准库 Python 辅助脚本：

```bash
# 初始化或校验项目状态文件 PROJECT_STATE.json
python3 scripts/project_state.py init --help
python3 scripts/project_state.py validate --help

# 根据 STORYBOARD.csv 生成确定性的每批 10 张生图计划
python3 scripts/image_batch_plan.py STORYBOARD.csv --size 10
```

## 仓库目录结构

```text
.
├── SKILL.md                           # Skill 核心定义、五段式引导契约与生产不变式
├── README.md                          # 简体中文主文档
├── LICENSE                            # MIT 开源许可证
├── agents/
│   └── openai.yaml                    # Agent 界面展示名称、简介与默认启动提示词
├── assets/
│   ├── brief-template.md              # 项目立项简报模板
│   ├── handoff-template.md            # Codex / WorkBuddy 跨宿主交接模板
│   ├── storyboard-template.csv        # 分镜表 CSV 模板
│   └── writing-pack-manifest.md       # 自包含写作包清单模板
├── docs/
│   ├── ARTICLE_ALIGNMENT.md           # 教程要求与 Skill 落点对齐记录
│   └── i18n/                          # 多语言文档目录（en, ja, ko）
├── references/
│   ├── workflow.md                    # 16 阶段详细执行细则与门禁规范
│   ├── state-schema.md                # PROJECT_STATE.json 字段契约、更新与恢复规则
│   ├── host-routing.md                # 基于实测能力的 Codex 与 WorkBuddy 宿主路由规则
│   └── city-archives-profile.md       # 城事档案（city-archives-v1）专属生产配置规范
├── scripts/
│   ├── project_state.py               # PROJECT_STATE.json 初始化与状态校验脚本
│   └── image_batch_plan.py            # 分镜批量生图分批规划脚本
└── tests/
    └── test_article_alignment.py      # Skill 结构、16 阶段、门禁与状态机自动化单元测试
```

## 验证

```bash
python3 -m unittest discover -s tests -v
python3 /path/to/skill-creator/scripts/quick_validate.py .
```

当前自动校验覆盖 Skill 结构、16 个阶段、五段式引导、关键教程要求（[`docs/ARTICLE_ALIGNMENT.md`](./docs/ARTICLE_ALIGNMENT.md)）、状态机一致性，以及项目初始化与恢复所需的状态文件。

WorkBuddy、Kimi、豆包、生图和渲染是实时外部能力，Skill 会在进入对应阶段时先检查当前是否可用，不会在未实际调用时声称已经参与或完成。

## License

[MIT](./LICENSE)
