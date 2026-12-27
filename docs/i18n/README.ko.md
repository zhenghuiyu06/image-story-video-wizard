# Image Story Video Wizard

> 🌐 **언어 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | **한국어**

**Codex**와 **WorkBuddy**를 위한 단계별 확인 게이트(Confirmation-gated) 기반 Skill입니다. 주제 선정, 벤치마킹 분석, 대본 작성, 음성 합성(TTS), 스토리보드 구성, 이미지 생성부터 프리뷰 조립과 최종 마스터 렌더링까지 오디오 중심의 이미지 스토리 영상(슬라이드쇼 내레이션 비디오) 제작 전 과정을 능동적으로 안내합니다.

전체 워크플로를 한꺼번에 사용자에게 떠넘기는 대신 Skill이 직접 현재 단계를 판단하고 스스로 수행할 수 있는 작업을 완료한 뒤, 핵심 확인 지점(Gate)에서만 사용자에게 필요한 자료나 승인을 요청합니다.

## 단계별 진행 안내 방식

매 턴마다 Skill은 다음 다섯 가지 항목을 명확히 안내합니다([`SKILL.md`](../../SKILL.md) 기준):

1. `现在进行到：` (**현재 진행 단계**) — 현재 워크플로 단계와 목적
2. `我现在会做：` (**지금 수행할 작업**) — Skill이 즉시 실행할 구체적인 행동
3. `你现在只需要：` (**사용자가 해야 할 일**) — 현재 단계에서 필요한 1~3가지 입력 또는 결정
4. `完成后我会交付：` (**완료 후 전달할 결과물**) — 구체적인 산출물 파일 또는 프리뷰
5. `确认后下一步：` (**승인 후 다음 단계**) — 다음 예정 단계 (승인 전 절대 조기 실행하지 않음)

### 16단계 상태 머신(State Machine)

```text
START → BRIEF → BENCHMARKS → WRITING_PACK → SCRIPT → VOICE → STORYBOARD → VISUAL_STYLE → CHARACTER_ANCHORS → IMAGE_PROMPTS → IMAGE_GENERATION → ASSET_QC → MUSIC → PREVIEW → FINAL_RENDER → FEEDBACK
```

단계 상태는 `未开始`(시작 전), `进行中`(진행 중), `待确认`(확인 대기), `已确认`(확인 완료), `需要返工`(재작업 필요), `已跳过`(건너뜀)으로 엄격히 관리되며, 납품 상태는 `未做`(미작업), `已做待验`(작업 완료·검수 대기), `已验收`(검수 완료)로 기록됩니다.

### 핵심 확인 게이트(Hard Gates)

- **벤치마킹 방향과 역할이 확정되기 전에는** 라이팅 팩(写作包)을 생성하지 않습니다.
- **대본 최종본이 확정되기 전에는** 전체 내레이션 음성을 생성하지 않습니다.
- **화풍, 텍스트 스타일, 3~5장의 샘플(파일럿) 이미지 및 필수 캐릭터 앵커가 확정되기 전에는** 이미지를 일괄 생성하지 않습니다.
- **프리뷰가 통과되기 전에는** 최종 본편 영상을 렌더링하지 않습니다.
- **실패 시 최소 범위 롤백**: 특정 단계가 실패하더라도 프로젝트를 처음부터 다시 시작하지 않고, 영향을 받은 가장 앞선 단계(`需要返工`)로만 돌아가며 이후 산출물은 삭제하지 않고 `stale: true`로 보존합니다.
- **외부 작업 및 보안 원칙**: 평문 API 키·쿠키·토큰을 프로젝트 파일에 저장하지 않으며, 별도의 명시적 승인 없이는 외부 채널 업로드나 게시를 수행하지 않습니다.

## 적합한 프로젝트

- AI 도서 리뷰/책 소개, 역사 스토리, 감성 스토리 및 오디오북형 내레이션 영상.
- 팟캐스트 오디오에 일러스트/장면을 결합한 이미지 연속 재생 영상.
- 등장인물의 외형 일관성, 고정된 화풍, 자막 및 텍스트 카드가 필요한 정지 이미지 내러티브 영상.

단순히 원고 한 편, 이미지 한 장, 또는 일반적인 컷 편집만 필요한 경우에는 이 Skill을 호출할 필요가 없습니다.

## 한 줄 설치

아래 문장을 그대로 Codex에게 보내세요:

> `skill-installer`를 사용하여 `https://github.com/zhenghuiyu06/image-story-video-wizard` (또는 업스트림 `https://github.com/aaronyi97/image-story-video-wizard`)에서 Skill을 설치해 주세요. Skill은 저장소 루트에 위치하며 설치 이름은 `image-story-video-wizard`를 사용합니다. 설치가 완료되면 다음 턴에서 바로 시작할 수 있다고 알려주세요.

*(중국어 원문 프롬프트)*:

> 请使用 skill-installer 从 https://github.com/zhenghuiyu06/image-story-video-wizard （或上游 https://github.com/aaronyi97/image-story-video-wizard ）安装 Skill。Skill 位于仓库根目录，安装名使用 image-story-video-wizard。安装完成后告诉我下一轮可以直接启动。

Codex가 Skill을 설치하면 다음 대화 턴부터 로드됩니다. 그다음 아래와 같이 입력하세요:

> `$image-story-video-wizard`를 사용해 새 프로젝트를 시작해 줘. 【주제】에 대한 이미지 스토리 영상을 만들고 싶으니 네가 주도적으로 단계별 진행을 이끌어 줘.

## 터미널 설치

Codex:

```bash
# 현재 저장소에서 클론
git clone https://github.com/zhenghuiyu06/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard

# 또는 업스트림 저장소에서 클론
git clone https://github.com/aaronyi97/image-story-video-wizard.git ~/.codex/skills/image-story-video-wizard
```

WorkBuddy 역시 로컬 Skill 디렉터리에서 로드하는 경우, WorkBuddy의 Skill 디렉터리에 동일한 저장소를 설치하거나 Codex에 설치된 Skill 경로로 심볼릭 링크를 연결하면 됩니다.

## 시작하기

Codex 또는 WorkBuddy에게 직접 다음과 같이 말하세요:

> 【주제】로 이미지 스토리 영상을 한 편 만들고 싶습니다. `image-story-video-wizard`를 사용해 현재 단계부터 안내해 주세요. 당신이 능동적으로 진행하고, 매번 지금 당장 필요한 자료나 확인만 요청해 주세요.

프로젝트는 `PROJECT_STATE.json`을 통해 현재 단계, 확정된 결정 사항, 산출물 경로, 그리고 사용자에게 물어봐야 할 다음 단일 질문(`pending_request`)을 기록합니다. 호스트 환경을 전환하더라도(예: WorkBuddy ⇄ Codex 간 `HANDOFF.md` 전달) 이 상태 파일을 검증해 이미 확인된 질문을 반복하지 않고 이어서 작업할 수 있습니다.

### '성사당안(城事档案 · 도시 역사 아카이브)' 전용 시작 프롬프트

```text
使用 $image-story-video-wizard 开始新的城事档案项目。我想做【地区】，请验证适合的人物选题并主动完成流程；样图确认后由你自主生图，每10张自动质检，最后统一让我确认。
```

*(한국어 의미: "`$image-story-video-wizard`를 사용해 새로운 성사당안(`城事档案`) 프로젝트를 시작해 줘. 【지역】을 다루고 싶으니 적합한 역사 인물 주제를 검증하고 능동적으로 프로세스를 진행해 줘. 샘플 이미지 확인 후에는 네가 자율적으로 이미지를 생성하고, 10장마다 자동 품질 검수(QC)를 수행한 뒤 마지막에 한 번에 확인받도록 해 줘.")*

이 진입점은 `city-archives-v1` 프로덕션 프로필([`references/city-archives-profile.md`](../../references/city-archives-profile.md))을 활성화합니다:
- **사료 검증 우선**: 공식 출판물, 기록보관소, 지방지, 박물관, 학술 자료를 통해 역사적 사실을 먼저 교차 검증하며, 미확인 주장은 `待考`(고증 필요)로 표기해 단정적인 내레이션으로 바꾸지 않습니다.
- **포맷 및 연출 규격**: 9:16 세로형(`1080 x 1920`), 약 8~12분 분량, 고정 오프닝 멘트(`欢迎来到今天的城事档案。`), 약간 빠른 호흡의 내레이션(Doubao 권한 확인 시 `儒雅逸辰` 음색 시연·재사용), 하단 부분 배경판 자막, 좌측 상단/중단 핵심 연도 강조, 기본 배경음악 없음, 사용자 `Downloads` 폴더에 H.264/AAC 고화질 마스터본만 단독 납품.
- **10장 단위 자율 이미지 생성 및 자동 QC**: 샘플 이미지(3~5장)와 인물 앵커는 여전히 사용자 확인이 필요하지만, 본 생성 승인 후에는 Skill이 10장 단위로 생성 및 자동 품질 검수(`review/IMAGE_BATCH_NN_QC.md` 및 `images/GENERATION_LEDGER.md` 기록, 치명적 오류 시 1회 자동 재시도)를 수행하여 배치마다 사용자를 방해하지 않습니다.

## 튜토리얼 기본 추천 경로

- **장문 대본**: 먼저 Codex로 벤치마킹 분석과 자체 완결형 라이팅 팩을 완성한 뒤, WorkBuddy 내의 **Kimi K3**에 전달합니다. 화면에서 해당 옵션을 실제로 제공하는 경우 **Max 모드**, **최고 사고 강도(`超高` 등)**, **1M 컨텍스트**를 선택하며, 부실한 초고를 2차로 늘려 채우지 않고 한 번에 완성도 높은 초고를 작성하도록 합니다.
- **음성 합성(TTS)**: **Doubao Seed-TTS 2.0(豆包语音)**을 사용하여 약 20초 분량의 동일한 샘플 문장으로 5~10개 음색을 비교 청취하고, 음색을 먼저 확정한 뒤 말하기 속도를 조절합니다.
- **이미지 생성**: 먼저 3~5장의 샘플 이미지를 제작한 후 화풍, 캐릭터 마스터(얼굴/전신 앵커), 텍스트 스타일을 고정합니다. 일반 수동 경로에서는 새 대화창 하나당 프롬프트 1개로 이미지 1장만 생성하는 것을 기본으로 하며, `city-archives-v1` 경로에서는 샘플 확인 후 Skill이 자율 생성하고 10장마다 자동 QC를 수행합니다.
- **편집 및 조립**: 소재가 모두 준비되면 **HyperFrames**를 우선 사용하여 조립하고, 먼저 프리뷰를 확인한 뒤 최종 승인을 거쳐 마스터 영상을 렌더링합니다.

Doubao 음성(豆包语音) 공식 링크:

- [Doubao 음성 공식 제품 페이지](https://www.volcengine.com/products/Audio-editing-and-sound-processing)
- [Doubao 음성 콘솔](https://console.volcengine.com/speech/app)
- [Doubao 음성 공식 빠른 시작 가이드](https://www.volcengine.com/docs/6561/163043?lang=zh)

## 표준 산출물 및 보조 스크립트

Codex와 WorkBuddy 간 호스트 전환 시에도 중단 없이 이어서 작업할 수 있도록 고정된 산출물 파일명을 사용합니다:

| 산출물 / 디렉터리 | 설명 |
| --- | --- |
| `PROJECT_STATE.json` | 현재 워크플로 단계, 호스트 기능 지원 여부, 확정된 결정, `pending_request`를 담는 단일 상태 원본 |
| `BRIEF.md` / `BENCHMARKS.md` | 제작 브리프(`assets/brief-template.md`) 및 벤치마킹 구조 분석 문서 |
| `writing-pack/` / `SCRIPT.md` | 자체 완결형 라이팅 팩(`assets/writing-pack-manifest.md`) 및 확정 내레이션 대본 |
| `audio/` / `STORYBOARD.csv` | 타임스탬프 포함 내레이션 오디오 및 오디오 길이 기반 스토리보드(`assets/storyboard-template.csv`) |
| `VISUAL_STYLE.md` / `characters/` | 고정된 비주얼 스타일 규칙 및 반복 등장인물의 얼굴·전신 앵커 |
| `IMAGE_PROMPTS.md` / `images/` | 컷 ID와 정렬된 프롬프트 목록, 생성 이미지, `images/GENERATION_LEDGER.md`, `images/revisions/` |
| `review/` / `renders/` | 배치별 QC 리포트(`review/IMAGE_BATCH_NN_QC.md`), 프리뷰 빌드 및 최종 렌더링 영상 |
| `HANDOFF.md` | `assets/handoff-template.md` 기반 호스트 간 인계 패키지 문서 |

내장 Python 보조 스크립트(표준 라이브러리만 사용):

```bash
# PROJECT_STATE.json 초기화 및 스키마 유효성 검증
python3 scripts/project_state.py init --help
python3 scripts/project_state.py validate --help

# STORYBOARD.csv 기반 10장 단위 결정론적 이미지 배치 계획 생성
python3 scripts/image_batch_plan.py STORYBOARD.csv --size 10
```

## 저장소 디렉터리 구조

```text
.
├── SKILL.md                           # 핵심 Skill 정의, 5단계 안내 계약 및 제작 불변 규칙
├── README.md                          # 간체 중국어 메인 문서
├── LICENSE                            # MIT 라이선스
├── agents/
│   └── openai.yaml                    # 에이전트 UI 표시 이름, 요약 설명 및 기본 호출 프롬프트
├── assets/
│   ├── brief-template.md              # 프로덕션 브리프 템플릿
│   ├── handoff-template.md            # Codex / WorkBuddy 호스트 간 인계 템플릿
│   ├── storyboard-template.csv        # 스토리보드 CSV 템플릿
│   └── writing-pack-manifest.md       # 라이팅 팩 매니페스트 템플릿
├── docs/
│   ├── ARTICLE_ALIGNMENT.md           # 튜토리얼 요구사항과 Skill 구현 정합성 기록표
│   └── i18n/                          # 다국어 README 문서 (en, ja, ko)
├── references/
│   ├── workflow.md                    # 16개 단계별 상세 실행 규칙 및 게이트 정의
│   ├── state-schema.md                # PROJECT_STATE.json 스키마, 업데이트 및 재개 규약
│   ├── host-routing.md                # 실제 기능 검증 기반 Codex / WorkBuddy 호스트 라우팅 규칙
│   └── city-archives-profile.md       # city-archives-v1(성사당안) 전용 제작 프로필
├── scripts/
│   ├── project_state.py               # PROJECT_STATE.json 초기화 및 검증 CLI 도구
│   └── image_batch_plan.py            # 스토리보드 이미지 배치 분할 계획 CLI 도구
└── tests/
    └── test_article_alignment.py      # Skill 구조, 16단계, 게이트 및 상태 머신 자동 단위 테스트
```

## 검증 및 테스트

```bash
python3 -m unittest discover -s tests -v
python3 /path/to/skill-creator/scripts/quick_validate.py .
```

현재 자동 테스트는 Skill 디렉터리 구조, 전체 16개 단계, 5단 구성 안내 규약, 핵심 튜토리얼 요구사항 정렬([`docs/ARTICLE_ALIGNMENT.md`](../../docs/ARTICLE_ALIGNMENT.md)), 상태 머신 일관성, 그리고 프로젝트 초기화 및 재개에 필요한 상태 파일을 검증합니다.

WorkBuddy, Kimi, Doubao(豆包), 이미지 생성 및 렌더링은 실시간 외부 역량이므로 Skill은 해당 단계 진입 시 현재 사용 가능 여부를 먼저 확인하며, 실제 호출이 이루어지지 않은 상태에서 참여했거나 완료되었다고 주장하지 않습니다.

## 라이선스

[MIT](../../LICENSE)
