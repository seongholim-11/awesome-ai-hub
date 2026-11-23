<h1 align="center">🤖 Awesome AI Hub</h1>

<p align="center">
  AI를 더 유용하게 쓰기 위한 <strong>스킬 · 확장 도구 · GitHub 프로젝트</strong> 모음
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Resources-30-2563eb" alt="등록 자료 30개" />
  <img src="https://img.shields.io/badge/Categories-9-7c3aed" alt="카테고리 9개" />
  <img src="https://img.shields.io/badge/Language-한국어-16a34a" alt="한국어" />
</p>

<p align="center">
  바이브 코딩부터 아이디어 검증까지, 필요할 때 꺼내 쓸 수 있는 자료를 사용 목적별로 정리합니다.<br />
  마지막 업데이트: <strong>2026-11-23</strong>
</p>

## 목차

- [📦 스킬 찾기와 설치](#스킬-찾기와-설치)
- [⚖️ 아이디어 검증과 의사결정](#아이디어-검증과-의사결정)
- [🛠️ 개발 워크플로](#개발-워크플로)
- [🎨 AI 디자인 스킬](#ai-디자인-스킬)
- [📝 리서치와 글쓰기](#리서치와-글쓰기)
- [📊 다이어그램과 발표 자료](#다이어그램과-발표-자료)
- [🖥️ 디자인 작업공간](#디자인-작업공간)
- [✨ 웹 인터랙션](#웹-인터랙션)
- [🎬 모션그래픽](#모션그래픽)

<a id="스킬-찾기와-설치"></a>

### 📦 스킬 찾기와 설치

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Anthropic Skills](https://github.com/anthropics/skills) | 문서 작성·디자인·개발 등 Anthropic이 공개한 예제 스킬과 Agent Skills 사양·템플릿 | 공식 스킬 모음 | Claude Code, Claude.ai, API | [사용법](https://github.com/anthropics/skills#try-in-claude-code-claudeai-and-the-api) · [Agent Skills 표준](https://agentskills.io) |
| [skills (skills.sh)](https://github.com/vercel-labs/skills) | `npx skills` 명령으로 GitHub의 스킬을 찾아 여러 코딩 에이전트에 설치·관리하는 Vercel CLI | 스킬 설치 도구 | Node.js · Claude Code, Codex, Cursor 등 | [설치](https://github.com/vercel-labs/skills#install-a-skill) · [skills.sh](https://skills.sh) |
| [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills) | 개발사 공식 스킬과 커뮤니티 스킬 1,000여 개를 직접 골라 분야별로 정리한 목록 | 스킬 디렉터리 | Claude Code, Codex, Cursor 등 | [목차](https://github.com/VoltAgent/awesome-agent-skills#table-of-contents) |

[⬆ 목차로 돌아가기](#목차)

<a id="아이디어-검증과-의사결정"></a>

### ⚖️ 아이디어 검증과 의사결정

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [court-skill](https://github.com/alexyc9381/court-skill) | 검사·변호인·배심원 역할의 AI가 아이디어를 토론하고, 약점과 보완 조건을 판결문으로 정리 | 스킬 / 플러그인 | Claude Code | [설치](https://github.com/alexyc9381/court-skill#install) · [사용법](https://github.com/alexyc9381/court-skill#use) |

<details>
<summary>court-skill 사용 예시 및 참고</summary>

**설치**

```sh
npx skills add alexyc9381/court-skill
```

**사용 예시** — Claude Code에서 아이디어와 현재 조건을 함께 입력합니다.

```text
/court AI 여행 일정 서비스를 만들려고 한다. 주말에 혼자 개발하며, 첫 사용자는 국내 여행을 자주 가는 직장인이다. 차별성과 실패 가능성을 검토해줘.
```

- 기본 12명의 배심원 에이전트가 독립적으로 투표하고, 결과는 `VERDICT.md`로 정리됩니다.
- 무료 배포되지만 실행 시 Claude 사용량이 차감됩니다. `--quick` 옵션은 배심원을 6명으로 줄입니다.
- 판결은 AI가 생성한 검토 의견입니다.
- 라이선스: MIT

</details>

[⬆ 목차로 돌아가기](#목차)

<a id="개발-워크플로"></a>

### 🛠️ 개발 워크플로

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Superpowers](https://github.com/obra/superpowers) | 요구사항 구체화부터 설계·계획·구현·테스트·코드 리뷰까지 개발 과정을 돕는 스킬 모음 | 스킬 모음 / 프레임워크 | Claude Code, Cursor 등 | [설치](https://github.com/obra/superpowers#installation) · [스킬 목록](https://github.com/obra/superpowers#whats-inside) |
| [Matt Pocock Skills](https://github.com/mattpocock/skills) | TDD·디버깅·코드 리뷰·도메인 모델링 등 작고 조합하기 쉬운 실무 엔지니어링 스킬 모음 | 스킬 모음 / 플러그인 | Claude Code, Codex 등 | [설치](https://github.com/mattpocock/skills#installation-30-second-setup) · [공식 사이트](https://aihero.dev/skills) |
| [gstack](https://github.com/garrytan/gstack) | CEO·엔지니어링 매니저·디자이너·QA 등 역할별 명령으로 기획 검토, 코드 리뷰, 브라우저 QA, PR 배포를 진행 | 스킬 모음 / 명령 모음 | Claude Code 등 · Bun | [설치](https://github.com/garrytan/gstack#install--about-30-seconds) · [빠른 시작](https://github.com/garrytan/gstack#quick-start) |
| [Agent Skills (Addy Osmani)](https://github.com/addyosmani/agent-skills) | 스펙·계획·구현·테스트·리뷰·배포 단계별 명령과 품질 기준을 담은 엔지니어링 스킬 모음 | 스킬 모음 | AI 코딩 에이전트 | [빠른 시작](https://github.com/addyosmani/agent-skills#quick-start) · [공식 사이트](https://skills.addy.ie) |
| [Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | 정찰·취약점 탐색·독립 검증·보고서 작성의 6단계로 코드베이스 보안 감사를 진행하는 Cloudflare 스킬 | 보안 스킬 | AI 코딩 에이전트 | [설치](https://github.com/cloudflare/security-audit-skill#installation) · [사용법](https://github.com/cloudflare/security-audit-skill#usage) |

<details>
<summary>Superpowers 활용 예시 및 대표 스킬</summary>

**설치** — 위 설치 가이드에서 사용하는 에이전트에 맞는 방법을 따릅니다. 여러 에이전트에서 사용한다면 각각 설치합니다.

**활용 예시**

```text
로그인 기능을 추가하려고 해. 먼저 요구사항과 설계를 정리하고, 구현 계획을 세운 다음 테스트와 코드 리뷰까지 진행해줘.
```

| 스킬 | 역할 |
| --- | --- |
| `brainstorming` | 만들려는 기능과 요구사항 구체화 |
| `writing-plans` | 구현할 작업을 구체적인 단계로 정리 |
| `test-driven-development` | 테스트를 먼저 작성하는 개발 절차 적용 |
| `systematic-debugging` | 버그의 원인을 단계적으로 조사 |
| `requesting-code-review` | 코드 리뷰 요청 전 점검 |
| `verification-before-completion` | 작업 완료를 선언하기 전 결과 검증 |

라이선스: MIT

</details>

[⬆ 목차로 돌아가기](#목차)

<a id="ai-디자인-스킬"></a>

### 🎨 AI 디자인 스킬

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | 타이포그래피·색상·레이아웃의 방향을 구체화해 개성 있는 프론트엔드 UI를 만드는 Anthropic 스킬 | 디자인 스킬 | Claude | [스킬 지침](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 프로젝트에 맞는 디자인 시스템, 색상 팔레트, 글꼴 조합과 기술 스택별 UI/UX 가이드 제공 | 디자인 스킬 | AI 코딩 에이전트 | [한국어 안내](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/README.ko.md) |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | 디자인 방향, 이미지, 레이아웃과 브라우저 검증을 활용해 웹페이지의 시각적 완성도 개선 | 디자인 스킬 | AI 코딩 에이전트 · Node.js | [설치·사용법](https://github.com/Leonxlnx/taste-skill#install) |
| [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | 실제 웹사이트의 디자인 시스템을 분석한 DESIGN.md 파일 모음으로, 프로젝트에 넣으면 AI 에이전트가 같은 디자인 언어의 UI를 생성 | DESIGN.md 모음 | AI 코딩 에이전트 · Google Stitch | [DESIGN.md 소개](https://github.com/VoltAgent/awesome-design-md#what-is-designmd) |
| [unslop](https://github.com/heydamir/unslop) | 보라색 그라데이션 같은 'AI가 만든 티'가 나는 UI 요소를 찾아 고유한 성격의 디자인으로 다시 만드는 스킬 | 디자인 스킬 / 플러그인 | Claude Code, Codex 등 | [설치](https://github.com/heydamir/unslop#install) |
| [Hallmark](https://github.com/Nutlope/hallmark) | 테마와 디자인 검토 기준을 바탕으로 웹페이지를 제작·리디자인하고 브라우저에서 품질 점검 | 디자인 스킬 | Claude Code, Cursor 등 | [공식 사이트](https://www.usehallmark.com/) |
| [Impeccable](https://github.com/pbakaus/impeccable) | 디자인 비평, 접근성·반응형 점검, 시각적 다듬기 등을 위한 코딩 에이전트 명령 모음 | 디자인 스킬 / 명령 모음 | Claude Code, Cursor 등 | [공식 사이트](https://impeccable.style) · [문서](https://impeccable.style/docs) |

[⬆ 목차로 돌아가기](#목차)

<a id="리서치와-글쓰기"></a>

### 📝 리서치와 글쓰기

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [last30days](https://github.com/mvanhorn/last30days-skill) | Reddit·X·YouTube·Hacker News 등에서 최근 30일간의 반응을 조사해 근거와 함께 요약 | 리서치 스킬 | Claude Code, Codex 등 | [설치](https://github.com/mvanhorn/last30days-skill#install) |
| [Humanizer](https://github.com/blader/humanizer) | 위키백과의 'AI 글쓰기 징후' 26가지 패턴을 기준으로 AI가 쓴 티가 나는 문장을 자연스럽게 다듬기 | 글쓰기 스킬 | Claude Code, Codex, Claude.ai 등 | [설치](https://github.com/blader/humanizer#installation) · [사용법](https://github.com/blader/humanizer#usage) |

[⬆ 목차로 돌아가기](#목차)

<a id="다이어그램과-발표-자료"></a>

### 📊 다이어그램과 발표 자료

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Archify](https://github.com/tt-a1i/archify) | 아이디어·계획·코드베이스를 인터랙티브 다이어그램으로 만들어 구조를 한 페이지로 보여주는 스킬 | 다이어그램 스킬 | Claude Code, Codex, Cursor 등 | [한국어 안내](https://github.com/tt-a1i/archify/blob/main/README_KO.md) · [데모](https://archify.si/gallery.html) |
| [Guizang PPT Skill](https://github.com/op7418/guizang-ppt-skill) | 매거진·스위스 스타일의 단일 HTML 슬라이드와 삽화·표지를 만들고 발표자 모드를 제공 | 발표 자료 스킬 | Claude Code, Codex 등 | [영문 안내](https://github.com/op7418/guizang-ppt-skill/blob/main/README.en.md) |

[⬆ 목차로 돌아가기](#목차)

<a id="디자인-작업공간"></a>

### 🖥️ 디자인 작업공간

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Google Stitch](https://stitch.withgoogle.com) | 아이디어를 입력해 웹·모바일 앱의 UI 디자인을 생성하는 Google 디자인 작업공간 | AI 디자인 서비스 | 브라우저 | [서비스 바로가기](https://stitch.withgoogle.com) |
| [OpenDesign](https://github.com/nexu-io/open-design) | 팀과 AI 에이전트가 웹사이트·앱·프로토타입·모션 등 다양한 결과물을 함께 만드는 디자인 작업공간 | 디자인 앱 / 협업 작업공간 | 로컬 앱 · 클라우드 | [공식 사이트](https://open-design.ai) · [사용 안내](https://github.com/nexu-io/open-design#readme) |

[⬆ 목차로 돌아가기](#목차)

<a id="웹-인터랙션"></a>

### ✨ 웹 인터랙션

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Emil Kowalski Skills](https://github.com/emilkowalski/skills) | UI 애니메이션의 이징·타이밍·제스처·성능을 설계하고 검토하는 디자인 엔지니어링 스킬 모음 | 인터랙션 스킬 모음 | AI 코딩 에이전트 | [설치·스킬 목록](https://github.com/emilkowalski/skills#readme) |
| [React Bits](https://reactbits.dev) | 애니메이션과 인터랙션을 갖춘 React 컴포넌트·배경 효과를 데모와 함께 제공 | UI 컴포넌트 라이브러리 | React · JavaScript / TypeScript | [GitHub](https://github.com/DavidHDev/react-bits) · [설치](https://reactbits.dev/get-started/installation) |
| [Keyframe Gallery](https://keyframe.gallery) | 제품 UI의 애니메이션과 모션 디자인 사례를 모아둔 레퍼런스 갤러리 | 모션 레퍼런스 | 브라우저 | [갤러리 바로가기](https://keyframe.gallery) |

[⬆ 목차로 돌아가기](#목차)

<a id="모션그래픽"></a>

### 🎬 모션그래픽

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Remotion](https://www.remotion.dev) | React와 웹 기술로 영상·모션그래픽을 코드로 만들고 렌더링하는 프레임워크 | 영상 제작 프레임워크 | React · Node.js | [GitHub](https://github.com/remotion-dev/remotion) · [문서](https://www.remotion.dev/docs/) |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML·CSS·미디어·애니메이션을 MP4 영상으로 렌더링하며 코딩 에이전트용 스킬 제공 | 영상 제작 프레임워크 / 스킬 | HTML / CSS · Node.js | [공식 문서](https://hyperframes.heygen.com/introduction) |
| [Claude Motion](https://claude.com/resources/articles/dashboards-and-motion) | 프롬프트로 텍스트·차트·도형 등의 설명용 애니메이션을 만들고 편집·MP4 내보내기 지원 | Claude 기능 / 공식 소개 글 | Claude · Team / Enterprise 베타¹ | [공식 소개](https://claude.com/resources/articles/dashboards-and-motion) |
| [Awesome Opus 5.5 Videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | Claude Opus 5.5로 코딩한 모션그래픽·설명 영상·3D 장면 등의 사례와 공유된 프롬프트 모음 | 영상 사례 / 프롬프트 모음 | 브라우저 · AI 코딩 에이전트 | [사례·프롬프트](https://github.com/yihui-dev/awesome-opus5-5-videos#readme) |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 12가지 제작 파이프라인과 700개 이상의 스킬·제작 지식 파일로 AI 코딩 에이전트를 영상 제작 스튜디오로 만드는 오픈소스 시스템 | 영상 제작 시스템 / 스킬 | AI 코딩 에이전트 · Python · FFmpeg | [빠른 시작](https://github.com/OpenMontageInc/OpenMontage#quick-start) · [공식 사이트](https://www.openmontage.video/) |

¹ Claude Motion의 제공 플랜과 베타 상태는 2026-11-11에 확인한 공식 소개 글 기준입니다.

[⬆ 목차로 돌아가기](#목차)

---

자료는 주된 사용 목적에 따라 분류합니다. 설명은 원본 README와 공식 웹페이지를 기준으로 정리했으며, 설치·실행은 검증하지 않았습니다.
