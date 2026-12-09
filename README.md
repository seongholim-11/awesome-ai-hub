<h1 align="center">🤖 Awesome AI Hub</h1>

<p align="center">
  AI를 더 유용하게 쓰기 위한 <strong>스킬 · 확장 도구 · GitHub 프로젝트</strong> 모음
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Resources-100-2563eb" alt="등록 자료 100개" />
  <img src="https://img.shields.io/badge/Categories-14-7c3aed" alt="카테고리 14개" />
  <img src="https://img.shields.io/badge/Language-한국어-16a34a" alt="한국어" />
</p>

<p align="center">
  바이브 코딩부터 아이디어 검증까지, 필요할 때 꺼내 쓸 수 있는 자료를 사용 목적별로 정리합니다.<br />
  마지막 업데이트: <strong>2026-12-09</strong>
</p>

## 목차

- [📦 스킬 찾기와 설치](#스킬-찾기와-설치)
- [⚖️ 아이디어 검증과 의사결정](#아이디어-검증과-의사결정)
- [🛠️ 개발 워크플로](#개발-워크플로)
- [🌐 브라우저 자동화와 QA](#브라우저-자동화와-qa)
- [☁️ 공식 플랫폼·AI 스택 스킬](#공식-플랫폼-ai-스택-스킬)
- [🧠 모델 학습과 튜닝](#모델-학습과-튜닝)
- [📈 마케팅과 제품 기획](#마케팅과-제품-기획)
- [🎨 AI 디자인 스킬](#ai-디자인-스킬)
- [📝 리서치와 글쓰기](#리서치와-글쓰기)
- [📊 다이어그램과 발표 자료](#다이어그램과-발표-자료)
- [🖥️ 디자인 작업공간](#디자인-작업공간)
- [🖼️ UI 디자인 레퍼런스](#ui-디자인-레퍼런스)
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
| [ECC (Everything Claude Code)](https://github.com/affaan-m/ECC) | 스킬·인스팅트·메모리·보안·리서치 중심 개발을 통합한 에이전트 하네스 성능 최적화 시스템 | 스킬 모음 / 하네스 시스템 | Claude Code, Codex, Cursor 등 | [설치](https://github.com/affaan-m/ECC#install-ecc) · [공식 사이트](https://ecc.tools) |
| [Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills) | Andrej Karpathy의 LLM 코딩 주의사항을 '생각 후 코딩·단순함·국소 수정·목표 검증' 4원칙으로 담은 행동 지침 | 코딩 원칙 스킬 | Claude Code, Cursor 등 | [설치](https://github.com/multica-ai/andrej-karpathy-skills#install) · [4가지 원칙](https://github.com/multica-ai/andrej-karpathy-skills#the-four-principles-in-detail) |
| [Graphify](https://github.com/Graphify-Labs/graphify) | 코드베이스·문서·SQL 스키마·설정·PDF를 로컬 AST 파싱 기반의 질의 가능한 지식 그래프로 변환 | 코드 분석 스킬 | Claude Code, Cursor, Codex, Gemini CLI | [설치](https://github.com/Graphify-Labs/graphify#install) · [기능 소개](https://github.com/Graphify-Labs/graphify#what-it-does) |
| [tstack](https://github.com/t3dotgg/tstack) | 다중 모델 코드 리뷰(`council`), PR 작성, CI 모니터링(`babysit-pr`), 자동 병합(`full-send`) 등 PR 중심 워크플로 스킬 모음 | PR 자동화 스킬 모음 | Claude Code, Codex · GitHub CLI | [설치](https://github.com/t3dotgg/tstack#install) · [스킬 목록](https://github.com/t3dotgg/tstack#skills) |
| [Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | 정찰·취약점 탐색·독립 검증·보고서 작성의 6단계로 코드베이스 보안 감사를 진행하는 Cloudflare 스킬 | 보안 스킬 | AI 코딩 에이전트 | [설치](https://github.com/cloudflare/security-audit-skill#installation) · [사용법](https://github.com/cloudflare/security-audit-skill#usage) |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | 보안 연구·취약점 탐지·스마트 컨트랙트 및 코드 감사 워크플로를 담은 Trail of Bits 보안 스킬 마켓플레이스 | 보안 스킬 모음 | Claude Code, Codex 등 | [설치](https://github.com/trailofbits/skills#installation) · [플러그인 목록](https://github.com/trailofbits/skills#available-plugins) |
| [Orca](https://github.com/stablyai/orca) | 기존 Claude Code·Codex 등의 구독을 활용해 데스크톱·모바일·원격 환경에서 여러 AI 코딩 봇을 일괄 실행·관리 | 에이전트 실행 앱 | 데스크톱 · 모바일 · 원격 | [GitHub](https://github.com/stablyai/orca#readme) · [공식 사이트](https://orca.dev) |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 85개 스킬·16개 명령·24종 취약점 클래스를 묶어 웹·API·SaaS 대상 버그 헌팅과 외부 레드팀 점검을 지원하는 도구 모음 | 보안 스킬 모음 | Claude Code | [GitHub](https://github.com/elementalsouls/Claude-BugHunter#readme) · [문서](https://elementalsouls.github.io/Claude-BugHunter/) |
| [Vibe Security](https://github.com/raroque/vibe-security-skill) | 시크릿 하드코딩·RLS 누락·클라이언트 가격 신뢰 등 바이브 코딩 앱에서 자주 발생하는 보안 취약점을 기술 스택별로 점검하는 스킬 | 보안 스킬 | Claude Code, Codex 등 | [설치](https://github.com/raroque/vibe-security-skill#installing-vibe-security) · [점검 항목](https://github.com/raroque/vibe-security-skill#what-it-checks) |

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

<a id="브라우저-자동화와-qa"></a>

### 🌐 브라우저 자동화와 QA

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | AI 에이전트가 토큰 효율적으로 웹페이지를 탐색·조작하고 테스트할 수 있게 만든 Vercel Labs의 브라우저 자동화 CLI·스킬 | 브라우저 자동화 CLI / 스킬 | AI 코딩 에이전트 | [설치](https://github.com/vercel-labs/agent-browser#install) · [공식 사이트](https://agent-browser.dev) |
| [playwright-cli](https://github.com/microsoft/playwright-cli) | Playwright 액션 실행, 코드 생성, 셀렉터 검사, 스크린샷 캡처를 에이전트 친화적 CLI와 스킬로 제공하는 Microsoft 공식 도구 | 브라우저 자동화 CLI / 스킬 | AI 코딩 에이전트 · Node.js | [스킬 설치](https://github.com/microsoft/playwright-cli#installing-skills) · [Playwright](https://playwright.dev) |
| [Browser Use](https://github.com/browser-use/browser-use) | 사람처럼 웹을 탐색·조작하는 오픈소스 브라우저 에이전트 인프라로, CLI·Python 라이브러리와 에이전트 스킬 제공 | 브라우저 에이전트 / 스킬 | AI 코딩 에이전트 · Python | [빠른 시작](https://github.com/browser-use/browser-use#quickstart) · [공식 사이트](https://browser-use.com) |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 웹사이트 URL을 AI 에이전트가 읽기 쉬운 Markdown·구조화 데이터로 크롤링·추출하는 오픈소스 웹 지식 인프라 | 웹 크롤링 / 에이전트 인프라 | API · 오픈소스 · 클라우드 | [GitHub](https://github.com/firecrawl/firecrawl#readme) · [공식 사이트](https://firecrawl.dev) |
| [nod](https://github.com/n8n-io/nod) | 전용 컴퓨터 환경에서 실제 웹사이트의 청구 관리·체험 해지 같은 반복 업무를 승인 기반으로 처리하는 n8n의 오픈소스 개인 에이전트 | 개인용 웹 에이전트 | 로컬 머신 · 사용자 지정 모델 | [GitHub](https://github.com/n8n-io/nod#readme) · [공식 사이트](https://nod.n8n.io/) |

[⬆ 목차로 돌아가기](#목차)

<a id="공식-플랫폼-ai-스택-스킬"></a>

### ☁️ 공식 플랫폼·AI 스택 스킬

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) | React·Next.js 베스트 프랙티스, 웹 디자인 가이드, 성능 최적화, Vercel 배포 등 Vercel 공식 에이전트 스킬 모음 | 공식 스킬 모음 | AI 코딩 에이전트 | [스킬 목록](https://github.com/vercel-labs/agent-skills#available-skills) · [skills.sh](https://skills.sh/vercel-labs/agent-skills) |
| [Supabase Agent Skills](https://github.com/supabase/agent-skills) | Postgres·RLS·인증·Edge Functions 등 Supabase 개발 시 최신 베스트 프랙티스를 따르게 돕는 공식 스킬 모음 | 공식 스킬 모음 | AI 코딩 에이전트 | [설치](https://github.com/supabase/agent-skills#installation) · [공식 문서](https://supabase.com/docs/guides/getting-started/ai-skills) |
| [Cloudflare Skills](https://github.com/cloudflare/skills) | Workers·Pages 등 Cloudflare 개발 플랫폼에서 앱을 구축·설정하도록 안내하는 공식 에이전트 스킬 모음 | 공식 스킬 모음 | Claude Code, Codex, Cursor, VS Code 등 | [설치](https://github.com/cloudflare/skills#installing) · [스킬 목록](https://github.com/cloudflare/skills#skills) |
| [Hugging Face Skills](https://github.com/huggingface/skills) | 데이터셋 관리, Hub CLI 작업, LLM 파인튜닝 등 Hugging Face 생태계 작업을 에이전트에 연결하는 공식 스킬 모음 | 공식 AI/ML 스킬 모음 | Claude Code, Codex, Gemini CLI, Cursor | [설치](https://github.com/huggingface/skills#installation) · [스킬 목록](https://github.com/huggingface/skills#skills) |
| [NVIDIA Skills](https://github.com/NVIDIA/skills) | 피지컬 AI·로보틱스·시뮬레이션·CUDA·RAG 등 NVIDIA 소프트웨어 스택 워크플로를 실행하는 공식 스킬·플러그인 모음 | 공식 AI/인프라 스킬 모음 | Claude Code, Codex 등 | [빠른 시작](https://github.com/NVIDIA/skills#quickstart) · [공식 문서](https://docs.nvidia.com/skills) |

[⬆ 목차로 돌아가기](#목차)

<a id="모델-학습과-튜닝"></a>

### 🧠 모델 학습과 튜닝

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [MiniMind](https://github.com/jingyaogong/minimind) | 단일 GPU로 약 2시간 만에 64M 소형 LLM을 처음부터 직접 학습하며 언어 모델 구조를 익히는 오픈소스 학습 저장소 | LLM 학습 프레임워크 | Python · PyTorch · GPU | [GitHub](https://github.com/jingyaogong/minimind#readme) · [문서](https://jingyaogong.github.io/minimind) |
| [Heretic](https://github.com/p-e-w/heretic) | 재학습 없이 로컬 오픈 웨이트 언어 모델의 검열 완화·상투적 표현 억제·과도한 동조 감소 등을 조정하는 모델 수정 도구 | 로컬 LLM 수정 도구 | Python · 로컬 모델 | [GitHub](https://github.com/p-e-w/heretic#readme) · [공식 사이트](https://heretic-project.org) |

[⬆ 목차로 돌아가기](#목차)

<a id="마케팅과-제품-기획"></a>

### 📈 마케팅과 제품 기획

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | 전환율 최적화(CRO)·카피라이팅·SEO·애널리틱스·그로스 엔지니어링 등 실무 마케팅 작업을 돕는 스킬 모음 | 마케팅 스킬 모음 | Claude Code 등 AI 에이전트 | [설치](https://github.com/coreyhaines31/marketingskills#installation) · [공식 사이트](https://marketing-skills.com) |
| [PM Skills Marketplace](https://github.com/phuryn/pm-skills) | 디스커버리·전략·실행·런칭·그로스까지 제품 의사결정을 돕는 100개 이상의 PM 스킬·명령·플러그인 모음 | 제품 기획 스킬 모음 | Claude Cowork, Claude Code 등 | [설치](https://github.com/phuryn/pm-skills#installation) · [소개 글](https://www.productcompass.pm/p/pm-skills-2-red-team-ship) |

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
| [Stageshow](https://github.com/benjitaylor/skills/tree/main/stageshow) | 실제 제품처럼 보이는 React 기반 제품 UI 일러스트·기능 카드·커서 데모·벤토 그리드를 만들고, 결과를 촬영해 스스로 점검하는 디자인·모션 스킬 | 디자인·모션 스킬 | AI 코딩 에이전트 · React · Node.js | [소개 글](https://benji.org/stageshow) · [스킬 지침](https://github.com/benjitaylor/skills/blob/main/stageshow/SKILL.md) |
| [Logo Design Skill](https://github.com/kaankiziltug/logo-design-skill) | 디자인 원칙·SVG 크래프트·검증 도구와 1,400개 이상의 로고 레퍼런스 라이브러리를 바탕으로 SVG 로고 컨셉과 브랜드 키트를 제작 | 디자인 스킬 | Claude, Gemini CLI, Codex 등 | [설치](https://github.com/kaankiziltug/logo-design-skill#install) · [작동 방식](https://github.com/kaankiziltug/logo-design-skill#how-it-works) |
| [pixelfx](https://github.com/patch-gg/pixelfx) | 244개의 코드 기반 픽셀 아트 이펙트·애니메이션 라이브러리와, 에이전트가 새 픽셀 이펙트를 직접 만들고 시각적으로 점검·개선하는 스킬 제공 | 픽셀 이펙트 라이브러리 / 스킬 | Claude Code 등 · Node.js · JavaScript | [스킬 안내](https://github.com/patch-gg/pixelfx#the-skill) · [라이브 데모](https://patch-gg.github.io/pixelfx/) |
| [Brand Identity Poster](https://github.com/hackeryisus/brand-identity-poster) | 브랜드의 실제 로고와 에셋을 자동 레이아웃 점검이 포함된 HTML·PNG·PDF 브랜드 가이드라인 보드로 제작 | 브랜딩 스킬 | Claude | [GitHub](https://github.com/hackeryisus/brand-identity-poster#readme) |
| [Graphic Design](https://github.com/Ledsav/graphic-design) | 18가지 포스터 스타일을 바탕으로 포스터·전단·소셜 이미지·로고·인쇄용 PDF를 제작하는 그래픽 디자인 스튜디오 프로젝트 | 그래픽 디자인 스킬 | Claude Code | [GitHub](https://github.com/Ledsav/graphic-design#readme) |
| [Visual Identity Designer](https://github.com/ali4o/visual-identity-designer) | 전략적 인터뷰를 먼저 거친 뒤 로고 방향·색상·타이포그래피와 브랜드 아이덴티티 가이드·디자인 언어 문서를 구축 | 브랜딩 스킬 | Claude | [GitHub](https://github.com/ali4o/visual-identity-designer#readme) |
| [Design Language Skill](https://github.com/sciboyrocks/design-language-skill) | 근거와 테스트를 바탕으로 제품의 로고·앱 아이콘·색상·테마 등 브랜드 아이덴티티와 디자인 언어를 결정 | 브랜딩 스킬 | Claude | [GitHub](https://github.com/sciboyrocks/design-language-skill#readme) |
| [DesignSkills](https://github.com/ArnavPuri/designskills) | 포스터·썸네일·광고 등 시각 에셋 제작을 돕는 Gemini 이미지 모델 기반 AI 디자인 스킬 모음 | 그래픽 디자인 스킬 | Claude Code 등 AI 에이전트 | [GitHub](https://github.com/ArnavPuri/designskills#readme) |
| [RampStack Claude Skills](https://github.com/rampstackco/claude-skills) | 브랜드·아이덴티티 시스템·디자인·콘텐츠·SEO·개발·그로스까지 웹사이트 전 과정을 다루는 스킬 모음 | 브랜딩·웹 스킬 모음 | Claude Code 등 | [GitHub](https://github.com/rampstackco/claude-skills#readme) · [공식 사이트](https://rampstack.co) |
| [Claude Design Skills (khushinpatel1)](https://github.com/khushinpatel1/claude-skills) | 스튜디오급 브랜드 키트와 AI 보조 디자인·구축 작업을 위한 커스텀 Claude Code 스킬 모음 | 브랜딩·디자인 스킬 모음 | Claude Code | [GitHub](https://github.com/khushinpatel1/claude-skills#readme) |

[⬆ 목차로 돌아가기](#목차)

<a id="리서치와-글쓰기"></a>

### 📝 리서치와 글쓰기

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [last30days](https://github.com/mvanhorn/last30days-skill) | Reddit·X·YouTube·Hacker News 등에서 최근 30일간의 반응을 조사해 근거와 함께 요약 | 리서치 스킬 | Claude Code, Codex 등 | [설치](https://github.com/mvanhorn/last30days-skill#install) |
| [Humanizer](https://github.com/blader/humanizer) | 위키백과의 'AI 글쓰기 징후' 26가지 패턴을 기준으로 AI가 쓴 티가 나는 문장을 자연스럽게 다듬기 | 글쓰기 스킬 | Claude Code, Codex, Claude.ai 등 | [설치](https://github.com/blader/humanizer#installation) · [사용법](https://github.com/blader/humanizer#usage) |
| [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) | Markdown·Bases·JSON Canvas 등 Obsidian 볼트와 개방형 지식 포맷을 에이전트가 다루도록 돕는 공식 스킬 모음 | 지식 관리 스킬 모음 | Claude, Cursor, ChatGPT, Antigravity 등 | [설치](https://github.com/obsidianmd/obsidian-skills#installation) |
| [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 생물학·화학·의학·신약 개발 등 과학 연구용 검증 스킬 170여 개와 100개 이상의 과학 데이터베이스 연동을 제공 | 과학 리서치 스킬 모음 | Claude Code, Cursor, Codex, Antigravity 등 | [README](https://github.com/K-Dense-AI/scientific-agent-skills#readme) · [논문(arXiv)](https://arxiv.org/abs/2609.00065) |
| [baoyu-skills](https://github.com/JimLiu/baoyu-skills) | 기사 표지·삽화·인포그래픽 생성, Markdown 포맷팅, 콘텐츠 발행 등 일상 콘텐츠 제작 효율을 높이는 20여 개 스킬 모음 | 콘텐츠·생산성 스킬 모음 | Claude Code, Codex 등 · Node.js | [설치](https://github.com/JimLiu/baoyu-skills#installation) |

[⬆ 목차로 돌아가기](#목차)

<a id="다이어그램과-발표-자료"></a>

### 📊 다이어그램과 발표 자료

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Archify](https://github.com/tt-a1i/archify) | 아이디어·계획·코드베이스를 인터랙티브 다이어그램으로 만들어 구조를 한 페이지로 보여주는 스킬 | 다이어그램 스킬 | Claude Code, Codex, Cursor 등 | [한국어 안내](https://github.com/tt-a1i/archify/blob/main/README_KO.md) · [데모](https://archify.si/gallery.html) |
| [Guizang PPT Skill](https://github.com/op7418/guizang-ppt-skill) | 매거진·스위스 스타일의 단일 HTML 슬라이드와 삽화·표지를 만들고 발표자 모드를 제공 | 발표 자료 스킬 | Claude Code, Codex 등 | [영문 안내](https://github.com/op7418/guizang-ppt-skill/blob/main/README.en.md) |
| [Slidshift](https://slidshift.com) | Figma·Shopify·Spotify·Netflix 등의 최신 IR·트렌드 리포트·브랜드 가이드라인 덱 150여 개를 열람하고 PDF로 다운로드하는 발표 자료 갤러리 | 발표 자료 레퍼런스 | 브라우저 | [갤러리 바로가기](https://slidshift.com) |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | 54종의 편집 디자인 스타일 도표를 단일 HTML+SVG 파일로 생성하는 Claude Code·Codex·Cursor용 다이어그램 스킬 | 다이어그램 스킬 | Claude Code, Codex, Cursor, Copilot 등 | [GitHub](https://github.com/cathrynlavery/diagram-design#readme) · [공식 사이트](https://diagramdesign.dev) |

[⬆ 목차로 돌아가기](#목차)

<a id="디자인-작업공간"></a>

### 🖥️ 디자인 작업공간

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Google Stitch](https://stitch.withgoogle.com) | 아이디어를 입력해 웹·모바일 앱의 UI 디자인을 생성하는 Google 디자인 작업공간 | AI 디자인 서비스 | 브라우저 | [서비스 바로가기](https://stitch.withgoogle.com) |
| [OpenDesign](https://github.com/nexu-io/open-design) | 팀과 AI 에이전트가 웹사이트·앱·프로토타입·모션 등 다양한 결과물을 함께 만드는 디자인 작업공간 | 디자인 앱 / 협업 작업공간 | 로컬 앱 · 클라우드 | [공식 사이트](https://open-design.ai) · [사용 안내](https://github.com/nexu-io/open-design#readme) |
| [Modulify](https://modulify.ai) | 프롬프트로 레이아웃·카피·이미지·CMS·DB·호스팅까지 갖춘 웹사이트·웹 앱을 만들고 템플릿 기반으로 편집·배포하는 AI 빌더 | AI 웹 빌더 / 템플릿 | 브라우저 | [공식 사이트](https://modulify.ai) · [템플릿](https://modulify.ai/templates) |

[⬆ 목차로 돌아가기](#목차)

<a id="ui-디자인-레퍼런스"></a>

### 🖼️ UI 디자인 레퍼런스

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Mobbin](https://mobbin.com) | 모바일(iOS·Android)과 웹 앱의 실제 화면·유저 플로우·UI 패턴을 검색할 수 있는 글로벌 대표 레퍼런스 | 앱·웹 UI 레퍼런스 | 브라우저 | [사이트 바로가기](https://mobbin.com) |
| [Refero](https://refero.design) | 실제 서비스 중인 웹·iOS 제품의 화면과 UI 컴포넌트·패턴을 태그별로 탐색하는 레퍼런스 | 앱·웹 UI 레퍼런스 | 브라우저 | [사이트 바로가기](https://refero.design) |
| [Page Flows](https://pageflows.com) | 인기 앱·웹의 온보딩·결제·구독·설정 등 전체 유저 플로우를 녹화 영상과 스크린샷으로 제공 | 유저 플로우 레퍼런스 | 브라우저 | [사이트 바로가기](https://pageflows.com) |
| [Recent (구 Godly)](https://recent.design) | 타이포그래피·모션·레이아웃이 돋보이는 최신 감각의 웹사이트 디자인 큐레이션 | 웹 디자인 레퍼런스 | 브라우저 | [사이트 바로가기](https://recent.design) |
| [Awwwards](https://www.awwwards.com) | 전 세계 우수 웹사이트의 디자인·인터랙션·크리에이티브 트렌드를 심사·선정하는 글로벌 어워드 갤러리 | 웹 디자인 어워드 | 브라우저 | [사이트 바로가기](https://www.awwwards.com) |
| [Minimal Gallery](https://minimal.gallery) | 미니멀하고 깔끔한 레이아웃 중심의 웹사이트 디자인을 엄선해 모아둔 갤러리 | 미니멀 웹 레퍼런스 | 브라우저 | [사이트 바로가기](https://minimal.gallery) |
| [SaaS Landing Page](https://saaslandingpage.com) | SaaS 제품의 랜딩 페이지·가격표·기능 소개 등 섹션별 전환 중심 디자인 레퍼런스 | SaaS 랜딩 레퍼런스 | 브라우저 | [사이트 바로가기](https://saaslandingpage.com) |
| [Dark Mode Design](https://www.darkmodedesign.com) | 다크 모드 기반 웹사이트 디자인과 컬러 대비·분위기 사례를 모아둔 큐레이션 갤러리 | 다크 모드 레퍼런스 | 브라우저 | [사이트 바로가기](https://www.darkmodedesign.com) |
| [The Component Gallery](https://component.gallery) | 주요 공개 디자인 시스템의 UI 컴포넌트(버튼·모달·탭 등) 구현 사례를 한곳에서 비교·탐색 | 디자인 시스템 레퍼런스 | 브라우저 | [사이트 바로가기](https://component.gallery) |
| [유아이볼 (UI Bowl)](https://uibowl.io) | 국내 앱·웹 서비스의 실제 화면을 업종·UI 패턴·컴포넌트·컬러별로 필터링해 볼 수 있는 한국어 레퍼런스 | 국내 앱·웹 레퍼런스 | 브라우저 | [사이트 바로가기](https://uibowl.io) |
| [WWIT (What Was IT)](https://wwit.design) | 국내 모바일 앱 서비스의 주요 화면과 유저 플로우를 카테고리·패턴별로 정리한 한국어 아카이브 | 국내 앱 UI 레퍼런스 | 브라우저 | [사이트 바로가기](https://wwit.design) |
| [GDWEB (지디웹)](https://www.gdweb.co.kr) | 국내 기업·브랜드·캠페인 웹사이트 디자인 우수작을 업종별로 모아보는 국내 대표 웹 디자인 갤러리 | 국내 웹 디자인 갤러리 | 브라우저 | [사이트 바로가기](https://www.gdweb.co.kr) |
| [Refero Styles](https://styles.refero.design) | 실제 웹사이트 스타일과 AI가 읽을 수 있는 DESIGN.md 파일을 모아 스크린샷·색상·타이포그래피·간격을 비교·탐색 | 스타일·DESIGN.md 레퍼런스 | 브라우저 · AI 코딩 에이전트 | [사이트 바로가기](https://styles.refero.design) |
| [Navbar Gallery](https://navbar.gallery) | 다양한 웹사이트의 내비게이션 바·상단 메뉴 디자인 사례를 모아둔 UI 레퍼런스 갤러리 | 내비게이션 레퍼런스 | 브라우저 | [사이트 바로가기](https://navbar.gallery) |
| [Backgrounds Supply](https://backgrounds.supply) | 디자인·앱·웹 프로젝트에 바로 활용할 수 있는 배경·월페이퍼·그라데이션 에셋 컬렉션 | 배경·그라데이션 컬렉션 | 브라우저 | [사이트 바로가기](https://backgrounds.supply) |
| [Neat Icons](https://neaticons.com) | 24px 그리드 기반 6가지 스타일(Line·Solid·Duotone·Twotone 등)의 아이콘 8,500여 개를 Figma·SVG·React로 제공 | 아이콘 라이브러리 | Figma · SVG · React | [사이트 바로가기](https://neaticons.com) |
| [Wedoflow](https://www.wedoflow.com) | 포트폴리오·에이전시·SaaS·비즈니스 등 카테고리별 210개 이상의 Webflow 웹사이트 템플릿 디자인 컬렉션 | 웹 템플릿 라이브러리 | 브라우저 · Webflow | [사이트 바로가기](https://www.wedoflow.com) |
| [Landdding](https://landdding.com) | 웹 디자이너 커뮤니티가 매일 올리고 추천하는 최신 웹사이트 디자인 쇼케이스 갤러리 | 웹 디자인 레퍼런스 | 브라우저 | [사이트 바로가기](https://landdding.com) |
| [Wonderlist](https://wonderlist.design) | SaaS·에이전시·포트폴리오·컨설팅 등 다양한 카테고리의 Figma 웹사이트 디자인 템플릿 컬렉션 | Figma 템플릿 모음 | 브라우저 · Figma | [사이트 바로가기](https://wonderlist.design) |
| [The Internet Designs](https://theinternetdesigns.com) | X와 Pinterest에서 엄선한 랜딩 페이지·인터페이스·모션·브랜딩·로고·일러스트 UI 영감 큐레이션 | UI·브랜딩 레퍼런스 | 브라우저 | [사이트 바로가기](https://theinternetdesigns.com) |
| [CTA.gallery](https://www.cta.gallery) | 전환을 이끄는 웹사이트 CTA(Call-to-Action) 섹션과 버튼 디자인 사례를 모아둔 레퍼런스 갤러리 | CTA 섹션 레퍼런스 | 브라우저 | [사이트 바로가기](https://www.cta.gallery) |

[⬆ 목차로 돌아가기](#목차)

<a id="웹-인터랙션"></a>

### ✨ 웹 인터랙션

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Emil Kowalski Skills](https://github.com/emilkowalski/skills) | UI 애니메이션의 이징·타이밍·제스처·성능을 설계하고 검토하는 디자인 엔지니어링 스킬 모음 | 인터랙션 스킬 모음 | AI 코딩 에이전트 | [설치·스킬 목록](https://github.com/emilkowalski/skills#readme) |
| [React Bits](https://reactbits.dev) | 애니메이션과 인터랙션을 갖춘 React 컴포넌트·배경 효과를 데모와 함께 제공 | UI 컴포넌트 라이브러리 | React · JavaScript / TypeScript | [GitHub](https://github.com/DavidHDev/react-bits) · [설치](https://reactbits.dev/get-started/installation) |
| [ObsidianUI](https://www.obsidianui.dev) | React·Tailwind CSS·Motion 기반의 애니메이션 UI 컴포넌트·섹션 블록·랜딩 페이지 템플릿을 제공하며 shadcn CLI로 설치 가능 | UI 컴포넌트 라이브러리 | React · Tailwind CSS · shadcn CLI | [GitHub](https://github.com/Atharvsinh-codez/ObsidianUI) · [공식 사이트](https://www.obsidianui.dev) |
| [beUI](https://beui.dev) | Framer Motion·Tailwind CSS·Reanimated 기반의 무료 오픈소스 React·Next.js·React Native 애니메이션 컴포넌트를 shadcn CLI로 제공 | UI 컴포넌트 라이브러리 | React · Next.js · React Native · shadcn CLI | [공식 사이트](https://beui.dev) |
| [Motion in Design](https://motionin.design) | 물리 기반·커서 반응형 인터랙티브 웹 섹션 컬렉션으로, 프롬프트를 복사해 AI 코딩 도구에 바로 적용 | 인터랙션 프롬프트 모음 | 브라우저 · AI 코딩 에이전트 | [사이트 바로가기](https://motionin.design) |
| [Scroll Shaders](https://scrollshaders.com) | 메시·그레인·디더·리퀴드 메탈·글래스 등 끊김 없이 반복되는 WebGL 셰이더 배경을 React/HTML 코드 복사나 MP4 다운로드로 제공 | WebGL 셰이더 라이브러리 | React · HTML · MP4 | [사이트 바로가기](https://scrollshaders.com) |
| [MotionSites](https://motionsites.ai) | 1,000개 이상의 3D 웹사이트·비디오 배경·웹 템플릿을 AI 코딩 도구에 복사해 쓸 수 있는 프롬프트 형태로 제공 | 3D·웹 프롬프트 라이브러리 | 브라우저 · AI 코딩 에이전트 | [사이트 바로가기](https://motionsites.ai) |
| [DesignBookmark Motion](https://designbookmark.com/motion) | 페이지에서 자체 실행되는 무료 애니메이션 UI 컴포넌트를 Claude·Codex에 붙여넣을 수 있는 프롬프트와 함께 제공 | 인터랙션 프롬프트 모음 | 브라우저 · AI 코딩 에이전트 | [사이트 바로가기](https://designbookmark.com/motion) |
| [Scrolltide](https://www.scrolltide.co) | 스크롤 기반 시네마틱 웹사이트 템플릿과 AI 프롬프트를 복사·적용할 수 있는 큐레이션 라이브러리 | 스크롤 인터랙션 프롬프트 | 브라우저 · AI 코딩 에이전트 | [사이트 바로가기](https://www.scrolltide.co) |
| [ThreeUI](https://threeui.com) | 복사 가능한 Three.js 컴포넌트·웹사이트 템플릿·WebGL 배경·인터랙티브 셰이더와 제작용 에이전트 스킬을 제공 | 3D·Three.js 라이브러리 / 스킬 | 브라우저 · Three.js · AI 코딩 에이전트 | [사이트 바로가기](https://threeui.com) |
| [Keyframe Gallery](https://keyframe.gallery) | 제품 UI의 애니메이션과 모션 디자인 사례를 모아둔 레퍼런스 갤러리 | 모션 레퍼런스 | 브라우저 | [갤러리 바로가기](https://keyframe.gallery) |

[⬆ 목차로 돌아가기](#목차)

<a id="모션그래픽"></a>

### 🎬 모션그래픽

| 프로젝트 | 설명 | 유형 | 사용 환경 | 가이드 |
| --- | --- | --- | --- | --- |
| [Remotion](https://www.remotion.dev) | React와 웹 기술로 영상·모션그래픽을 코드로 만들고 렌더링하는 프레임워크 | 영상 제작 프레임워크 | React · Node.js | [GitHub](https://github.com/remotion-dev/remotion) · [문서](https://www.remotion.dev/docs/) |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML·CSS·미디어·애니메이션을 MP4 영상으로 렌더링하며 코딩 에이전트용 스킬 제공 | 영상 제작 프레임워크 / 스킬 | HTML / CSS · Node.js | [공식 문서](https://hyperframes.heygen.com/introduction) |
| [givemotion](https://github.com/givemotion/givemotion) | AI 에이전트가 HTML·CSS로 모션그래픽·설명 영상·차트·쇼츠를 만들고 스스로 프레임을 점검해 MP4로 렌더링하는 무료 오픈소스(MIT) 영상 엔진·스킬 | 영상 제작 엔진 / 스킬 | Claude Code, Codex, Cursor 등 · HTML / CSS | [빠른 시작](https://github.com/givemotion/givemotion#try-it-in-1-minute) · [공식 사이트](https://givemotion.org) |
| [Claude Motion](https://claude.com/resources/articles/dashboards-and-motion) | 프롬프트로 텍스트·차트·도형 등의 설명용 애니메이션을 만들고 편집·MP4 내보내기 지원 | Claude 기능 / 공식 소개 글 | Claude · Team / Enterprise 베타¹ | [공식 소개](https://claude.com/resources/articles/dashboards-and-motion) |
| [Awesome Opus 5.5 Videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | Claude Opus 5.5로 코딩한 모션그래픽·설명 영상·3D 장면 등의 사례와 공유된 프롬프트 모음 | 영상 사례 / 프롬프트 모음 | 브라우저 · AI 코딩 에이전트 | [사례·프롬프트](https://github.com/yihui-dev/awesome-opus5-5-videos#readme) |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 12가지 제작 파이프라인과 700개 이상의 스킬·제작 지식 파일로 AI 코딩 에이전트를 영상 제작 스튜디오로 만드는 오픈소스 시스템 | 영상 제작 시스템 / 스킬 | AI 코딩 에이전트 · Python · FFmpeg | [빠른 시작](https://github.com/OpenMontageInc/OpenMontage#quick-start) · [공식 사이트](https://www.openmontage.video/) |
| [Shotreel](https://shotreel.app) | 이미지나 클립을 160여 개 모션 템플릿으로 끊김 없는 루프 MP4·WebM 쇼케이스 영상으로 만드는 브라우저 도구 | 모션 쇼케이스 도구 | 브라우저 | [사이트 바로가기](https://shotreel.app) |
| [AutoClip](https://github.com/zhouxiaoka/autoclip) | 팟캐스트·인터뷰·강의 등 긴 영상을 로컬에서 자막·썸네일·제목이 포함된 숏폼 클립으로 자동 편집하는 오픈소스 도구·MCP 서버 | AI 영상 클리핑 도구 / MCP | 데스크톱 · 로컬 실행 | [GitHub](https://github.com/zhouxiaoka/autoclip#readme) · [공식 사이트](https://autoclip.tv/) |

¹ Claude Motion의 제공 플랜과 베타 상태는 2026-11-11에 확인한 공식 소개 글 기준입니다.

[⬆ 목차로 돌아가기](#목차)

---

자료는 주된 사용 목적에 따라 분류합니다. 설명은 원본 README와 공식 웹페이지를 기준으로 정리했으며, 설치·실행은 검증하지 않았습니다.
