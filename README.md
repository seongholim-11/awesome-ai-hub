<h1 align="center">🤖 Awesome AI Hub</h1>

<p align="center">
  AI를 더 유용하게 쓰기 위한 <strong>스킬 · 확장 도구 · GitHub 프로젝트</strong> 모음
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Resources-2-2563eb" alt="등록 자료 2개" />
  <img src="https://img.shields.io/badge/Categories-2-7c3aed" alt="카테고리 2개" />
  <img src="https://img.shields.io/badge/Language-한국어-16a34a" alt="한국어" />
</p>

<p align="center">
  바이브 코딩부터 아이디어 검증까지, 필요할 때 꺼내 쓸 수 있는 자료를 사용 목적별로 정리합니다.<br />
  마지막 정보 확인: <strong>2026-11-06</strong>
</p>

## 목차

- [⚖️ 아이디어 검증과 의사결정](#아이디어-검증과-의사결정)
- [🛠️ 개발 워크플로](#개발-워크플로)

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

---

자료는 주된 사용 목적에 따라 분류합니다. 설명은 각 원본 README를 기준으로 정리했으며, 설치·실행은 검증하지 않았습니다.
