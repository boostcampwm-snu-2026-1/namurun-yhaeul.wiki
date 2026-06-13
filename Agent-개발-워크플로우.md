# 🤖 Agent 개발 워크플로우 흐름

## 1. 개요

Claude Code를 활용하여 나무런을 개발하는 과정에서의 AI 협업 패턴을 정리합니다.  
이 문서는 실제 개발을 진행하면서 지속적으로 업데이트됩니다.

---

## 2. 작업 단위 쪼개기 기준

### 기본 원칙

- **기능 단위**로 브랜치와 이슈를 나눔 (`feature/game-timer`, `feature/article-renderer` 등)
- 한 PR에는 하나의 기능만 포함 (리뷰 가능한 크기 유지)
- 컴포넌트가 3개 이상 생기는 기능은 추가로 세분화

### 작업 단위 예시

| 작업 단위 | 설명 |
|----------|------|
| `feature/data-pipeline` | Python 전처리 스크립트 (1회성) |
| `feature/article-renderer` | R2 fetch + namumark 렌더링 |
| `feature/game-core` | 타이머, 클릭 카운트, 도착 판정 |
| `feature/leaderboard` | 결과 저장 + 리더보드 UI |
| `feature/daily-prompt` | 일일 문제 조회 + 메인 화면 |

---

## 3. 개발 사이클

두 가지 워크플로우를 상황에 맞게 선택한다.

### 3-A. 수동 워크플로우 (단계별 사람이 개입)

```
1. /create-issue → 이슈 초안 작성 + 질문으로 구체화 + 생성
      ↓
2. /plan-sprint → 이슈 선택 + 작업 계획 수립 + 이슈 코멘트 추가
      ↓
3. feature 브랜치 생성 (plan-sprint가 명령어 안내)
   → Docs 업데이트 항목이 있으면 첫 커밋으로 docs 먼저 수정
      ↓
4. /implement → 구현 스펙 확인 후 커밋 단위별 구현 + lint/build 검증
      ↓
5. /commit-msg → 커밋 메시지 생성 후 직접 커밋
      ↓
6. /docs-sync → 코드와 docs 불일치 확인 및 수정 → docs: 커밋
      ↓
7. /create-pr → docs: 커밋 확인 후 PR 본문 생성 + 사용자 승인 후 PR 생성
      ↓
8. Squash and merge (feature → dev)
```

> **중단 복구:** 구현 중 대화가 끊기거나 세션이 바뀐 경우 `/status`로 현재 파이프라인 위치를 즉시 확인할 수 있다.

### 3-B. 자동화 워크플로우 (승인 없이 전 단계 자동 실행)

이슈가 완전히 구체화되어 있을 때 사용한다. plan → implement → docs-sync → PR 전 과정을 무승인으로 실행한다.

```
1. /create-issue → 이슈 초안 + 모호한 항목 전부 질문 → 완전히 구체화 후 생성
      ↓
2. /auto-develop <이슈번호>
      ↓  ┌───────────────────────────────────────────────────┐
         │  Phase 1: auto-plan                               │
         │  → 이슈 검증 + 작업 계획 이슈 코멘트 + 브랜치 생성  │
         │  Phase 2: auto-implement                          │
         │  → 커밋 단위별 구현 + lint/build + 커밋 (자동)     │
         │  Phase 3: auto-sync                               │
         │  → 코드↔docs 불일치 수정 + docs: 커밋 (자동)       │
         │  Phase 4: auto-pr                                 │
         │  → push + PR 생성 (자동)                          │
         └───────────────────────────────────────────────────┘
      ↓
3. Squash and merge (feature → dev)
```

> **중단 시 재개:** 파이프라인이 lint 실패 등으로 중단되면 이슈에 🤖 stop comment가 자동 게시된다. 수정 후 `/auto-develop <N>`을 다시 실행하면 완료된 단계는 건너뛰고 재개한다.

---

> **PR 전략:** Squash and merge 사용 — feature 브랜치의 모든 커밋을 하나로 합쳐 dev 히스토리를 이슈 단위로 유지.  
> **default 브랜치:** `dev` — 신규 PR 생성 시 base가 자동으로 dev로 설정됨.

> **Mintlify Agent 동작 방식 (2가지):**
> - **워크플로우 (자동, 머지 후):** feature → dev 머지되면 Mintlify가 docs 수정 PR을 자동 생성 → 별도 검토 후 머지
> - **대시보드 (수동, 아무때나):** Mintlify 대시보드에서 직접 요청
>
> 주 검토 수단은 `/docs-sync`이며, Mintlify 워크플로우는 머지 후 자동 보조 역할. 머지 전에는 PR preview로 렌더링 확인.

---

## 4. 커스텀 Skill 목록

`.claude/commands/`에 저장된 프로젝트 전용 slash command 목록.

### 수동 워크플로우 Skill

| Skill | 명령어 | 설명 |
|-------|--------|------|
| create-issue | `/create-issue <설명>` | 이슈 초안 자동 작성 + 모호한 부분 질문으로 구체화 후 생성 |
| commit-msg | `/commit-msg` | 변경 파일 목록 보여준 뒤 staged 변경사항 분석 후 CLAUDE.md 컨벤션에 맞는 커밋 메시지 제안 |
| plan-sprint | `/plan-sprint` | 열린 이슈 목록 조회 후 사용자가 선택한 이슈의 검토 및 작업 계획 수립 |
| implement | `/implement <이슈번호>` | 이슈 코멘트의 작업 계획을 읽어 커밋 단위별로 구현 진행. lint/build 품질 게이트 포함 |
| create-pr | `/create-pr <이슈번호>` | docs-sync 확인 후 현재 브랜치를 push하고 이슈/작업계획 기반으로 PR 본문 생성. 사용자 승인 시 PR 생성 |
| docs-sync | `/docs-sync` | 구현 결과와 docs 불일치를 찾아 수정. implement 완료 후 또는 설계 변경 시 언제든 독립 실행 가능 |
| status | `/status` | 현재 파이프라인 진행 상태 확인 및 다음 단계 안내. 대화가 끊긴 후 맥락 복구용 |

### 자동화 파이프라인 Skill

| Skill | 명령어 | 설명 |
|-------|--------|------|
| auto-develop | `/auto-develop <이슈번호>` | 오케스트레이터. plan → implement → sync → pr 전 단계를 무승인으로 순차 실행 |
| auto-plan | `/auto-plan <이슈번호>` | 이슈 검증 + 작업 계획 이슈 코멘트 게시 + feature 브랜치 자동 생성 |
| auto-implement | `/auto-implement <이슈번호>` | 작업 계획 기반 커밋 단위별 구현 + lint/build 검증 + 커밋까지 자동 |
| auto-sync | `/auto-sync` | 코드와 docs 불일치를 찾아 자동 수정 후 docs: 커밋 |
| auto-pr | `/auto-pr <이슈번호>` | push + PR 자동 생성 (auto-sync 미실행 시 선행 실행 후 진행) |

### `/create-issue` 동작 방식

1. 자유형 설명에서 이슈 타입(`feat`/`fix`/`refactor`/`chore`/`test`) 자동 판단
2. 코드베이스를 직접 검색해 탐색 시작점 파일 경로를 채움 (사용자에게 묻지 않음)
3. 템플릿 필드를 채운 초안을 출력하고, 모호하거나 구체성이 부족한 항목을 전부 질문
4. 답변 반영 후 최종 이슈 확인 → 승인 시 `gh issue create`로 생성

> `/create-issue`는 자동화 워크플로우의 입구다. 이슈가 모호하면 `auto-implement`가 잘못된 방향으로 구현할 수 있으므로, 질문에 충분히 답변하는 것이 중요하다.

### `/auto-develop` 동작 방식

각 phase는 완료 상태를 자체적으로 감지해 이미 완료된 단계를 건너뛴다 (재개 지원).

1. **Phase 1 — auto-plan**: 이슈 검증(완료 기준/탐색 시작점/범위 확인) → 작업 계획 이슈 코멘트 게시 → `feature/` 브랜치 생성
2. **Phase 2 — auto-implement**: 작업 계획 읽기 → `git log`로 완료 단위 제외 → 남은 단위별 구현 + lint/build + 한글 커밋
3. **Phase 3 — auto-sync**: 코드↔docs 비교 → 불일치 자동 수정 → `docs:` 커밋
4. **Phase 4 — auto-pr**: push → PR 생성

lint/build 실패 또는 스펙 불명확 시 이슈에 🤖 stop comment를 게시하고 중단. 수정 후 `/auto-develop <N>` 재실행으로 해당 단계부터 재개.

### `/commit-msg` 동작 방식

1. `git status`로 변경 파일 전체 확인 후 사용자에게 표시 (staged 여부 포함)
2. 별도 지시 없으면 `git add .` 자동 실행
3. `git diff --staged`로 변경사항 분석
4. `git log --oneline -3`으로 최근 커밋 스타일 참고
5. 커밋 메시지 출력 — 커밋은 사용자가 직접 실행

### `/plan-sprint` 동작 방식

1. `gh issue list`로 열린 이슈 전체 조회
2. 의존관계 파악 후 추천 이슈와 함께 목록 출력
3. 사용자가 이슈 번호 선택
4. `CLAUDE.md`의 docs 목록 확인 후 관련 파일 읽어 컨텍스트 파악
5. 선택 이슈 검토 (크기 적절성, 빠진 작업 여부)
6. 구현 범위 + 커밋 단위 + **Docs 업데이트** + 완료 기준 + 브랜치명 포함한 작업 계획 출력
7. 사용자 승인 시 `gh issue comment`로 작업 계획을 이슈에 추가 (외부 저장소 역할)
8. 브랜치 생성 명령어 안내 — 직접 실행하지 않음
   - Docs 업데이트 항목이 있으면 첫 커밋으로 docs를 먼저 수정할 것을 안내

### `/implement` 동작 방식

1. `git branch --show-current`로 브랜치 확인 — 이슈 작업 계획의 브랜치와 불일치 시 경고
2. `gh issue view <N> --comments`로 이슈 + 작업 계획 코멘트 읽기
3. 관련 docs에서 이번 구현과 직접 연관된 스펙 추출 후 **"구현 스펙 확인"** 출력
   - 구현 중 스펙과 다른 방향이 필요해지면 즉시 작업 중단 → docs 먼저 수정 후 재개
4. 작업 계획의 `### 커밋 단위` 섹션 파악 → **TodoWrite로 체크리스트 생성** → 남은 단위 확인 후 진행
5. 구현 (docs-first 규칙, any 금지, 함수형 컴포넌트 등 CLAUDE.md 규칙 준수)
6. `npm run lint` + `npm run build` 품질 게이트 통과 확인
7. 완료 보고 + **Todo 항목 완료 처리** + `/commit-msg` 안내
   - 마지막 단위 완료 시: 완료 기준 체크리스트 출력 + `/docs-sync` 실행 안내

### `/create-pr` 동작 방식

1. 브랜치 확인 — `dev`, `main`이면 중단
2. `git push -u origin <브랜치명>` 실행
3. **docs-sync 확인** — `git log`에서 `docs:` 커밋 또는 docs/ 변경 없으면 중단하고 `/docs-sync` 먼저 실행 안내
4. `gh issue view <N> --comments` + `git log`로 이슈/커밋 내역 읽기
5. PR 제목(이슈 제목) + 본문(구현 내용 요약, 완료 기준 체크리스트, `Closes #N`) 생성 후 출력
6. 사용자 승인 시 `gh pr create --base dev` 실행 → PR URL 출력

### `/docs-sync` 동작 방식

1. `git diff dev...HEAD`로 이 브랜치에서 변경된 파일 목록 확인
2. 관련 docs 파일을 모두 읽어 코드와 비교
3. 불일치 항목 출력 후 사용자 승인 시 수정
4. 수정 후 `/commit-msg`로 `docs:` 커밋 안내
- implement 완료 후 실행하거나, 설계가 바뀐 경우 언제든 독립 실행 가능

### `/status` 동작 방식

1. 현재 브랜치, git status, git log 확인
2. 브랜치명으로 연결된 이슈를 유추해 작업 계획 코멘트 읽기
3. plan-sprint → implement → docs-sync → commit-msg → create-pr 각 단계 완료 여부 판단
4. 현재 위치와 다음 단계 안내

---

## 5. GitHub 이슈 템플릿

`.github/ISSUE_TEMPLATE/`에 저장된 YAML form 기반 템플릿. 이슈 타입별로 필드가 다르며, **탐색 시작점**은 모든 템플릿에서 필수 항목이다.

| 템플릿 | 라벨 | 필드 |
|--------|------|------|
| feat.yml | feat | 배경, 구현 범위, 완료 기준, 탐색 시작점 |
| fix.yml | fix | 증상, 재현 조건, 관련 코드, 완료 기준, 탐색 시작점 |
| refactor.yml | refactor | 현재 상태, 목표 상태, 범위, 완료 기준, 탐색 시작점 |
| chore.yml | chore | 배경, 변경 범위, 완료 기준, 탐색 시작점 |
| test.yml | test | 테스트 대상, 테스트 케이스, 파일 범위, 탐색 시작점 |

**탐색 시작점**은 AI가 구현 시 바로 읽어야 할 파일 목록이다. 자동화 파이프라인(`auto-implement`)이 코드베이스 탐색 없이 바로 구현을 시작할 수 있도록 최대한 구체적으로 작성한다.

```
탐색 시작점 작성 예시:
- 참조: docs/architecture.md, src/hooks/useGame.ts
- 수정 예상: src/pages/GamePage.tsx
- 신규 예상: src/components/GameHeader.tsx, src/hooks/useTimer.ts
```

> 직접 템플릿을 채우기 어려우면 `/create-issue`를 사용한다. 탐색 시작점은 Claude가 코드베이스를 직접 검색해서 채운다.

---

## 6. 문서 구조 및 관리 전략

### docs는 기술 스펙이다

`docs/`는 기획 문서가 아니라 **기술 스펙 문서**다. "어떻게 만들지"를 명확히 적는 것이 목적이며, 코드보다 먼저 작성되고 코드와 항상 일치해야 한다.

### 각 문서의 역할

| 문서 | 독자 | 역할 | 업데이트 주기 |
|------|------|------|-------------|
| `CLAUDE.md` | Claude Code | 핵심 컨텍스트 + docs/ 문서 목록 포인터 | 아키텍처 변경 시 |
| `docs/` | Claude Code | 상세 기술 스펙 (필요할 때만 읽힘) | 기능 추가/변경 시 |
| Mintlify | 사람 | docs/ 렌더링 사이트 (namurun.mintlify.app) | git push 시 자동 |
| `README.md` | 외부 사람 | 프로젝트 소개, 설치 방법, 라이선스 | 주 1~2회 |
| GitHub Wiki | 사람 | 기획 과정, 회고록, 의사결정 배경 | 주 1~2회 |

### docs 동기화 레이어

| 레이어 | 도구 | 역할 | 시점 |
|--------|------|------|------|
| 작성 기준 | plan-sprint | 구현 전 스펙 확정 | 브랜치 생성 전 |
| 구현 중 | implement | 스펙 확인 + 이탈 즉시 차단 | 커밋 단위마다 |
| 구현 후 | /docs-sync | 불일치 수동 검토·수정 | 커밋 전 |
| 머지 후 | Mintlify Agent (워크플로우) | docs 수정 PR 자동 생성 | 머지 후 자동 |
| 렌더링 | Mintlify | docs를 사이트로 렌더링 | git push 후 자동 |

### CLAUDE.md 설계 원칙

- **간결하게 유지** — 토큰 낭비 방지. 핵심 컨텍스트만 담고 상세 내용은 `docs/`로 분리
- **포인터 역할** — "아키텍처 상세는 `docs/architecture.md` 참고" 식으로 링크
- Claude Code가 새 대화를 시작할 때 자동으로 읽는 유일한 파일
- 세션 시작 시 전체 문서 구조가 필요하면 `https://namurun.mintlify.app/llms.txt` fetch

### docs/ 구조

```
docs/
  ├── architecture.md    ← R2/Supabase 구조, 데이터 흐름 상세
  ├── data-pipeline.md   ← 전처리 스크립트 설계 및 실행 방법
  └── db-schema.md       ← Supabase 테이블 스키마 + 인덱스
```

### 실제 작동 방식

```
새 대화 시작
  → Claude가 CLAUDE.md 자동 읽음
  → 작업 맥락에 따라 필요한 docs/ 파일만 추가로 읽음
  → Wiki/README는 업데이트 요청 시에만 접근 (git clone → 수정 → push)

git push (dev 브랜치)
  → Mintlify 자동 빌드 → namurun.mintlify.app 반영
```

---

## 7. Skill 외 요청 패턴

`/plan-sprint`, `/implement`, `/create-pr`이 커버하지 않는 상황에서 자유형으로 요청하는 패턴.

### 패턴 A — 버그 수정

`/implement` 진행 중 또는 이후에 버그가 발견됐을 때 자유형으로 요청.

```
[증상]
어떤 상황에서 무엇이 잘못됨

[재현 조건]
최소 재현 케이스

[관련 코드]
파일명:라인번호 또는 코드 스니펫

[예상 원인] (선택)
```

### 패턴 B — 리팩토링 / 정리

기능 변경 없이 코드 품질을 개선할 때. 별도 이슈 없이 현재 브랜치에서 처리 가능한 범위.

```
[현재 상태]
무엇이 지저분하거나 비효율적인지

[목표 상태]
어떻게 바꾸고 싶은지

[범위]
건드릴 파일 / 건드리지 않을 파일
```

### 패턴 C — 설계 탐색

구현 전 트레이드오프를 확인할 때. 짧게 물어보고 직접 판단해서 결정.

> "X를 구현할 때 A 방식과 B 방식 중 어떤 게 나을까? 각각의 트레이드오프를 2-3문장으로 정리해줘."

---

## 8. 직접 검증 체크포인트

`/implement` 완료 후 PR 머지 전에 사람이 직접 확인해야 할 항목.

### 🔴 반드시 직접 확인

| 체크포인트 | 이유 |
|-----------|------|
| namumark 렌더링 결과 | 엣지케이스 많음, 눈으로 확인 필수 |
| 리다이렉트 체인 동작 | NASDAQ → 나스닥 같은 실제 데이터로 테스트 |
| 게임 타이머 정확도 | 백그라운드 탭 전환 시 동작 확인 |
| 리더보드 순위 정렬 | 클릭 수 동점 시 시간 기준 정렬 맞는지 |
| 모바일 레이아웃 | 게임 화면 링크 클릭 영역 터치 편의성 |

### 🟡 AI 결과물 검토 후 판단

| 체크포인트 | 확인 방법 |
|-----------|----------|
| Supabase 쿼리 성능 | articles 테이블 인덱스 활용 여부 확인 |
| R2 CORS 설정 | 브라우저 fetch 직접 테스트 |
| 타입 정의 일관성 | 공유 타입이 올바르게 쓰이는지 |
| 에러 처리 범위 | fetch 실패 / 문서 없음 / DB 오류 케이스 |

### 🟢 AI에게 위임 가능

- 보일러플레이트 컴포넌트 구조 생성
- Tailwind 클래스 조합
- 타입 정의 초안
- 유틸 함수 (날짜 포맷, 텍스트 트리밍 등)

---

## 9. 업데이트 이력

| 날짜 | 내용 |
|------|------|
| 2026-05-30 | 초안 작성 |
| 2026-05-30 | 문서 구조 및 관리 전략 섹션 추가 |
| 2026-05-31 | 커스텀 Skill 목록 섹션 추가 (/commit-msg, /plan-sprint) |
| 2026-05-31 | /implement, /create-pr skill 추가 및 개발 사이클 skill 기반으로 업데이트 |
| 2026-06-07 | /docs-sync, /status skill 추가 |
| 2026-06-07 | implement: TodoWrite 체크리스트 + 구현 스펙 확인 단계 추가 |
| 2026-06-07 | plan-sprint: Docs 업데이트 섹션 추가 |
| 2026-06-07 | create-pr: PR 전 docs-sync 확인 단계 추가 |
| 2026-06-07 | docs 관리 전략: docs-as-spec 원칙 + Mintlify 연동 반영 |
| 2026-06-07 | Mintlify Agent 동작 방식 수정 — 머지 후 자동(워크플로우) / 대시보드 구분 |
| 2026-06-14 | 자동화 파이프라인 추가 — auto-develop/plan/implement/sync/pr skill 5종 |
| 2026-06-14 | create-issue skill 추가 — 이슈 초안 자동 작성 + 질문으로 구체화 |
| 2026-06-14 | GitHub 이슈 템플릿 5종 추가 (feat/fix/refactor/chore/test) |
| 2026-06-14 | 개발 사이클을 수동(3-A)과 자동화(3-B) 두 경로로 분리 |