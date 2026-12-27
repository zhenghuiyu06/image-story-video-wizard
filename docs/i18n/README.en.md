# Image Story Video Wizard

> 🌐 **Languages**: [简体中文](../../README.md) | **English** | [日本語](./README.ja.md) | [한국어](./README.ko.md)

A confirmation-gated, step-by-step Skill for **Codex** and **WorkBuddy** that proactively guides users through audio-first image-story video production—from topic selection, benchmark analysis, scriptwriting, and voice synthesis to storyboarding, image generation, preview assembly, and final master rendering.

Instead of dumping an entire workflow onto the user all at once, the Skill actively drives the process forward: it detects the current stage, executes everything it can perform autonomously, and pauses only at key confirmation gates where user materials or approvals are required.

## How It Guides You Step by Step

At every turn, the Skill clearly communicates five items (defined in [`SKILL.md`](../../SKILL.md)):

1. `现在进行到：` (*Current Stage*) — current workflow stage and its purpose
2. `我现在会做：` (*What I Will Do Now*) — concrete actions the Skill is about to take
3. `你现在只需要：` (*What You Need to Provide*) — 1 to 3 essential inputs or decisions needed right now
4. `完成后我会交付：` (*What I Will Deliver*) — concrete artifact or preview produced by this step
5. `确认后下一步：` (*Next Step After Confirmation*) — upcoming stage (never started prematurely)

### 16-Stage State Machine

```text
START → BRIEF → BENCHMARKS → WRITING_PACK → SCRIPT → VOICE → STORYBOARD → VISUAL_STYLE → CHARACTER_ANCHORS → IMAGE_PROMPTS → IMAGE_GENERATION → ASSET_QC → MUSIC → PREVIEW → FINAL_RENDER → FEEDBACK
```

Stage statuses strictly follow: `未开始` (*Not Started*), `进行中` (*In Progress*), `待确认` (*Pending Confirmation*), `已确认` (*Confirmed*), `需要返工` (*Needs Rework*), and `已跳过` (*Skipped*). Delivery statuses track `未做` (*Not Done*), `已做待验` (*Done, Pending Verification*), and `已验收` (*Accepted*).

### Hard Confirmation Gates

- **No writing pack** is generated until benchmark direction and benchmark roles are confirmed.
- **No full narration** is synthesized until the final script is confirmed.
- **No batch image generation** starts until the visual style, text treatment, 3–5 pilot images, and any required character anchors are confirmed.
- **No final video** is rendered until the preview has been reviewed and approved.
- **Scoped rollback on failure**: if a gate fails, the workflow returns only to the earliest affected stage (`需要返工`) and marks downstream artifacts as `stale: true` rather than wiping out the entire project.
- **Explicit external authorization**: the Skill never publishes, uploads, modifies live channels, or stores plaintext API keys/cookies/tokens in project files.

## What Projects Fit Best

- AI book summaries, historical narratives, emotional stories, and audio-driven storytelling.
- Podcast audio paired with illustrated slideshow visuals.
- Still-image narrative videos requiring recurring character continuity, locked visual styles, subtitles, and text cards.

If you only need a standalone script, a single image, or ordinary video editing, you do not need to invoke this Skill.

## One-Sentence Installation

Send the following prompt directly to Codex:

> Please use `skill-installer` to install the Skill from `https://github.com/zhenghuiyu06/image-story-video-wizard` (upstream: `https://github.com/aaronyi97/image-story-video-wizard`). The Skill lives at the repository root, and the installation name should be `image-story-video-wizard`. Let me know once installation is complete so I can launch it in the next turn.

*(Original Chinese prompt for Codex)*:

> 请使用 skill-installer 从 https://github.com/zhenghuiyu06/image-story-video-wizard （或上游 https://github.com/aaronyi97/image-story-video-wizard ）安装 Skill。Skill 位于仓库根目录，安装名使用 image-story-video-wizard。安装完成后告诉我下一轮可以直接启动。

Codex will load the installed Skill in the next conversation turn. Then send:

> Use `$image-story-video-wizard` to start a new project. I want to make an image-story video about **[TOPIC]**—please proactively guide me step by step.

## Terminal Installation

For Codex:

```bash
# Clone from this repository
git clone https://github.com/zhenghuiyu06/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard

# Or clone from upstream
git clone https://github.com/aaronyi97/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard
```

If WorkBuddy also loads Skills from a local directory, install the same repository into its Skill folder or symlink it to the Codex installation path.

## Getting Started

Tell Codex or WorkBuddy directly:

> I want to produce an image-story video on **[TOPIC]**. Please use `image-story-video-wizard` to guide me forward from the current stage. Drive the workflow proactively and only ask me for the materials or confirmation required right now.

The project records the current stage, confirmed decisions, artifact paths, and the single pending user request inside `PROJECT_STATE.json`. When switching between hosts (e.g., between WorkBuddy and Codex via `HANDOFF.md`), the destination host validates `PROJECT_STATE.json` and resumes seamlessly without repeating confirmed questions.

### Dedicated Launch Prompt for "City Archives" (`城事档案`)

```text
使用 $image-story-video-wizard 开始新的城事档案项目。我想做【地区】，请验证适合的人物选题并主动完成流程；样图确认后由你自主生图，每10张自动质检，最后统一让我确认。
```

*(English meaning: "Use `$image-story-video-wizard` to start a new City Archives (`城事档案`) project on **[REGION]**. Validate a suitable historical figure topic and drive the workflow proactively; after pilot image confirmation, generate the production images autonomously with automatic QC every 10 images, and present the final summary for my confirmation.")*

This entry point activates the `city-archives-v1` production profile ([`references/city-archives-profile.md`](../../references/city-archives-profile.md)):
- **Fact-checked historical focus**: verifies sources via archives, local chronicles, museums, and academic publications first (unresolved claims are labeled `待考`).
- **Format & pacing**: 9:16 vertical (`1080 x 1920`), ~8–12 minutes, fixed channel opening (`欢迎来到今天的城事档案。`), slightly brisk speaking rate (auditioning or reusing the `儒雅逸辰` voice when Doubao access is verified), lower-half subtitles on a local backing plate, key dates highlighted on the upper/middle left, no background music by default, and delivery of the HD H.264/AAC master to the user's `Downloads` folder.
- **Autonomous batched production**: 3–5 pilot images and character anchors still require user confirmation; once approved, the Skill generates images autonomously in batches of 10 with automatic per-batch QC (`review/IMAGE_BATCH_NN_QC.md` & `images/GENERATION_LEDGER.md`) and a single retry on critical failures without interrupting the user after every batch.

## Default Route in the Tutorial

- **Long-form Script**: Use Codex first to complete benchmark analysis and build a self-contained writing pack, then hand off to **Kimi K3** inside WorkBuddy. When the UI provides those controls, select **Max mode**, the **highest thinking strength** (e.g., `超高`), and the **1M context window**; produce one complete first draft rather than padding a weak draft in a second round.
- **Voice Synthesis**: Use **Doubao Seed-TTS 2.0** (豆包语音). Audition 5–10 voices using the same ~20-second sample text; lock the voice first, then fine-tune the speaking rate.
- **Image Generation**: Produce a 3–5 image pilot first, then freeze the visual style, face/full-body character anchors, and text styling. In the generic manual route, run one prompt per fresh conversation to generate one image at a time; in the `city-archives-v1` route, after pilot approval the Skill generates images autonomously and runs automatic QC every 10 images.
- **Assembly & Editing**: Once assets are ready, assemble the project preferably with **HyperFrames**, inspect a browser/video preview first, and render the final master only after human approval.

Doubao Speech Resources:

- [Doubao Speech Official Product Page](https://www.volcengine.com/products/Audio-editing-and-sound-processing)
- [Doubao Speech Console](https://console.volcengine.com/speech/app)
- [Doubao Speech Official Quickstart](https://www.volcengine.com/docs/6561/163043?lang=zh)

## Standard Project Artifacts & Helper Scripts

To ensure cross-host resumability between Codex and WorkBuddy, projects maintain standardized artifact filenames:

| Artifact / Directory | Purpose |
| --- | --- |
| `PROJECT_STATE.json` | Single source of truth for workflow stage, host capabilities, confirmed decisions, and `pending_request` |
| `BRIEF.md` / `BENCHMARKS.md` | Production brief (from `assets/brief-template.md`) and benchmark structure analysis |
| `writing-pack/` / `SCRIPT.md` | Self-contained writing package (`assets/writing-pack-manifest.md`) and confirmed spoken script |
| `audio/` / `STORYBOARD.csv` | Synthesized narration audio (with timestamps) and duration-aligned storyboard (`assets/storyboard-template.csv`) |
| `VISUAL_STYLE.md` / `characters/` | Frozen visual style rules and recurring character face/full-body anchors |
| `IMAGE_PROMPTS.md` / `images/` | Shot-aligned image prompts, generated images, `images/GENERATION_LEDGER.md`, and `images/revisions/` |
| `review/` / `renders/` | Per-batch QC logs (`review/IMAGE_BATCH_NN_QC.md`), preview builds, and final master renders |
| `HANDOFF.md` | Structured cross-host transfer package generated from `assets/handoff-template.md` |

Built-in Python helper utilities (standard library only):

```bash
# Initialize or validate PROJECT_STATE.json
python3 scripts/project_state.py init --help
python3 scripts/project_state.py validate --help

# Deterministically plan 10-image production batches from STORYBOARD.csv
python3 scripts/image_batch_plan.py STORYBOARD.csv --size 10
```

## Repository Structure

```text
.
├── SKILL.md                           # Core Skill definition, 5-part guided contract & production invariants
├── README.md                          # Simplified Chinese documentation (primary)
├── LICENSE                            # MIT License
├── agents/
│   └── openai.yaml                    # Display metadata & default invocation prompt for agent UIs
├── assets/
│   ├── brief-template.md              # Production brief template
│   ├── handoff-template.md            # Cross-host Codex/WorkBuddy handoff template
│   ├── storyboard-template.csv        # Storyboard CSV header & column template
│   └── writing-pack-manifest.md       # Self-contained writing pack manifest template
├── docs/
│   ├── ARTICLE_ALIGNMENT.md           # Tutorial-to-Skill requirement alignment matrix
│   └── i18n/                          # Multi-language README translations (en, ja, ko)
├── references/
│   ├── workflow.md                    # Detailed stage-by-stage execution & gate rules
│   ├── state-schema.md                # PROJECT_STATE.json schema, update & resume contract
│   ├── host-routing.md                # Capability-verified routing between Codex and WorkBuddy
│   └── city-archives-profile.md       # Editorial, visual & delivery spec for city-archives-v1
├── scripts/
│   ├── project_state.py               # CLI for initializing and validating PROJECT_STATE.json
│   └── image_batch_plan.py            # CLI for deterministic storyboard image batch planning
└── tests/
    └── test_article_alignment.py      # Automated unit tests for Skill structure, gates & state machine
```

## Verification

```bash
python3 -m unittest discover -s tests -v
python3 /path/to/skill-creator/scripts/quick_validate.py .
```

Automated tests cover the Skill directory structure, all 16 stages, the five-part guided interaction contract, tutorial alignment requirements ([`docs/ARTICLE_ALIGNMENT.md`](../../docs/ARTICLE_ALIGNMENT.md)), state machine consistency, and `PROJECT_STATE.json` initialization and validation.

WorkBuddy, Kimi, Doubao TTS, image generation, and rendering are live external capabilities. The Skill verifies their availability in the current session before entering the corresponding stage and never claims an external service participated without an actual verified call.

## License

[MIT](../../LICENSE)
