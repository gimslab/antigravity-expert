# Antigravity 프로젝트 지침 및 프롬프트 가이드

Antigravity 코딩 어시스턴트는 Claude Code나 Cursor와 같이 하나의 단일 파일(CLAUDE.md 등)에 모든 지침을 넣는 대신, 기능의 성격에 따라 세 가지 계층으로 지침을 관리하는 **'에이전틱 지능(Agentic Intelligence)'** 체계를 따릅니다.

기존 도구와 비교하여 이해하면 더욱 효과적으로 프로젝트 규칙을 설정할 수 있습니다.

---

## 1. Workflows (사용자 명시적 실행)
사용자가 슬래시 명령어(`/`)를 통해 명시적으로 호출하는 작업 시나리오입니다. Claude Code의 **명령어(Commands)**나 **매뉴얼 로딩 스킬**과 그 역할이 거의 같습니다.

**경로 (택 1):**
- `.agents/workflows/` (표준)
- `.agent/workflows/` (하위 호환)

**특징:**
- **호출 방식:** 사용자가 직접 슬래시 명령어를 입력할 때만 로드됩니다.
- **주 용도:** 테스트 실행, 빌드, 배포와 같은 **확정된 절차적 작업**에 적합합니다.
- **지능형 매크로:** 단순 스크립트가 아니라 AI에게 상황에 따른 판단을 맡기는 자연어 지침을 포함할 수 있습니다.

---

## 2. GEMINI.md (항상 활성화된 헌법)
전체 프로젝트에서 준수해야 할 '기본 원칙'을 정의하며, Claude Code의 **`CLAUDE.md`**나 Cursor의 **`.cursorrules`**와 그 역할이 100% 일치합니다.

**경로 및 우선순위:**
- **Global:** `~/.gemini/GEMINI.md`
- **Project Root:** `{project-root}/GEMINI.md` 또는 `{project-root}/.gemini/GEMINI.md`

**특징:**
- **호출 방식:** 세션 시작 시 **항상 자동으로 로드**되어 에이전트의 사고를 지배합니다.
- **주 용도:** 코딩 컨벤션, 사용 라이브러리 제한, 답변 스타일 등 **모든 대화에 적용될 핵심 원칙**을 작성합니다.

---

## 3. Skills (지능형 자동 발견)
특정 도구 사용법이나 복잡한 데이터 구조 가이드라인 등, **필요할 때만 에이전트가 스스로 발견**하여 꺼내 쓰는 도구 상자입니다. Claude Code의 **서브에이전트(Subagent)** 설정과 매우 유사한 역할을 합니다.

**경로:** 
- **Workspace:** `{project-root}/.agents/skills/<스킬이름>/SKILL.md`
- **Global:** `~/.gemini/antigravity/skills/<스킬이름>/SKILL.md`

**특징:**
- **호출 방식 (Discovery):** 평상시에는 `SKILL.md` 상단의 **설명(Description)** 요약 정보만 인지하고 있다가, 작업 맥락이 관련 있다고 판단될 때만 전체 내용을 로딩하여 전문가처럼 행동합니다.
- **주 용도:** 방대한 외부 라이브러리 가이드, 테크니컬 스택 상세 규정 등 **특정 도메인에 특화된 프롬프트(Sub-Prompt)**를 관리합니다.

---

## 4. 내장 서브에이전트 (Built-in Subagents)
사용자가 정의하는 계층 외에도, Antigravity는 특정 도메인 작업을 위해 독립적인 **'Subagent'** 도구를 내장하고 있습니다.

- **`browser_subagent`**: 웹 검색 및 브라우저 제어 작업을 전담하여 실행하는 독립 AI 인스턴스입니다.
- **`KNOWLEDGE SUBAGENT`**: 대화 내에서 지식을 추출하고 관리하는 내부 지능형 루틴입니다.

---

## 💡 종합 비교 및 추천 전략

| 구분 | Claude/Cursor 유사 기능 | 활성화 시점 | 주요 이점 |
| :--- | :--- | :--- | :--- |
| **GEMINI.md** | `CLAUDE.md`, `.cursorrules` | **Always (자동)** | 일관된 코딩 원칙 준수 보장 |
| **Workflows** | **Commands, CLI Manuals** | **User Call (수동)** | 단축키처럼 빠른 작업 실행 |
| **Skills** | **Subagents**, Context Tools | **Relevant Task (자동)** | 컨텍스트 절약 및 정밀한 지식 로딩 |

**💡 팁:** 
Claude Code에서 개별 서브에이전트로 정의하던 기능들을 Antigravity에서는 **Skills**(`SKILL.md`)로 구현해 보세요. 에이전트가 상황에 맞춰 적절한 전문가 지침을 스스로 찾아내어 적용하게 됩니다.

