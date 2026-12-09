# Stylish Code

🌐 **한국어** | [English](./README.md)

맵시나는 에이전트 스킬·플러그인 모음.

## 설치

### Codex

Codex 플러그인을 설치합니다.

```shell
codex plugin marketplace add StyleList94/agent-plugins
codex plugin add stylish-git@stylish-code
codex plugin add stylish-docs@stylish-code
codex plugin add stylish-frontend@stylish-code
codex plugin add stylish-review@stylish-code
codex plugin add stylish-packages@stylish-code

# 또는 Skills CLI로 스킬만 설치
npx skills add StyleList94/agent-plugins -a codex
```

업데이트는 `codex plugin marketplace upgrade` 실행 후 새 세션을 시작하면 됩니다.

로컬 개발 시 저장소 이름 대신 로컬 경로를 등록하고, 수정 후 `codex plugin add`를 다시 실행하세요.

아래 슬래시 명령은 Claude Code 문법입니다. Codex에서는 스킬 이름으로 호출하며, 리뷰 에이전트와 출력 스타일은 Claude Code 기능입니다. `stylish-teammates`는 Claude Code mod라서 Codex에는 제공되지 않습니다.

### Claude Code

Claude Code 플러그인을 설치합니다.

```shell
/plugin marketplace add stylelist94/agent-plugins
/plugin install stylish-git@stylish-code
/plugin install stylish-docs@stylish-code
/plugin install stylish-frontend@stylish-code
/plugin install stylish-review@stylish-code
/plugin install stylish-packages@stylish-code
/plugin install stylish-teammates@stylish-code

# 또는 Skills CLI로 스킬만 설치
npx skills add StyleList94/agent-plugins -a claude-code
```

## 사용 가능한 플러그인

### stylish-git

Git 워크플로우 도구 모음.

의외로 귀찮은 것들만 있습니다.

**스킬:**

- `/stylish-git:commit` - 레포 히스토리에서 측정한 그 레포다운 커밋 메시지
- `/stylish-git:pr-summary` - diff가 아니라 세션이 아는 것으로 PR 본문 작성
- `/stylish-git:squash` - 브랜치를 한 커밋으로 합치기, 커밋 목록 body 없음
- `/stylish-git:rebase` - 지능형 충돌 해결 리베이스
- `/stylish-git:cleanup-branch` - 브랜치 정리 및 관리
- `/stylish-git:create-worktree` - 격리된 워크트리 생성

---

### stylish-docs

각종 문서 생성하기

**스킬:**

- `/stylish-docs:readme` - README 파일 생성기
- `/stylish-docs:react-tsdoc` - React 컴포넌트 TSDoc 생성기

**에이전트:**

- `doc-reviewer` - 문서 품질, 완성도, 코드-문서 일관성 검토

**출력 스타일:**

- `doc-review-report` - 문서 리뷰 결과 구조화 포맷

---

### stylish-frontend

주특기 강화하기

**스킬:**

- `/stylish-frontend:figma-to-code` - Figma 디자인을 코드로 변환 (Figma MCP 필요)
- `/stylish-frontend:vitest-browser` - Vitest 브라우저 테스트 작성
- `/stylish-frontend:component-workflow` - 컴포넌트 개발 워크플로우

**에이전트:**

- `component-reviewer` - 컴포넌트 패턴 일관성, 접근성, 모범 사례 검토

**출력 스타일:**

- `component-review-report` - 컴포넌트 리뷰 결과 구조화 포맷

> **참고:** `/stylish-frontend:figma-to-code`는 [Figma MCP Server](https://github.com/figma/mcp-server-guide) 설정이 필요합니다.

---

### stylish-review

번들된 기준표(rubric)의 11개 관점(의도, 완결성, 버그, 테스트, 지침 준수, 아키텍처, 의미, 보안, 유지보수, UX, 디자인)으로 리뷰합니다. 관점마다 판정을 내고, 적용되지 않거나 돌리지 못한 관점은 이유를 밝힙니다. 그다음 finding을 한 건씩 직접 결정하거나, 판정표만 보고 끝낼 수 있습니다.

**스킬:**

- `/stylish-review:code-review` - 관점별 판정표와 인터랙티브 워크스루 (PR 또는 로컬 diff, finding마다 적용/수정/대기/오탐 종결; `--report`는 판정표만, `--base <rev>`는 기준 커밋 지정)

---

### stylish-packages

의존성 일괄 업데이트. 프레임워크나 자체 업그레이드 CLI가 있는 패키지는 함부로 건드리지 않고, `@types/node`는 머신에 설치된 Node 최신 메이저에 맞춰서 정렬합니다.

**스킬:**

- `/stylish-packages:update` - npm/pnpm/yarn/bun 전부 지원. 패치/마이너 안전한 것은 한 번에 일괄 업데이트, 메이저는 한 건씩 확인, 프레임워크(TypeScript, Next.js, React 등)와 자체 업그레이드 도구가 있는 패키지(Storybook, Prisma, shadcn 등)는 보류하고 적절한 CLI 명령어를 안내합니다.

---

### stylish-teammates

에이전트 팀 팀메이트와 태스크 진행 상황을 실시간으로 보여주는 보드. Claude Code 전용입니다. 훅이 Claude Code 엔진 안에서 실행되는 플러그인(mod)입니다.

- **입력창 위 띠** - 상태별 팀메이트 수와 태스크 진행률(`tasks 2/5 done · 1 active · 1 blocked`), 태스크 목록(`✓` 완료, `▸` 진행 중, `⊘` 막힘, `◌` 대기), 메인과 실행 중인 에이전트마다 지금 쓰는 도구 칩
- **`/teammates` 패널** - 에이전트별 상태, 턴 수, 현재 도구, 태스크 목록, 그리고 메인의 최근 도구 호출과 수정 내용(Prev / Next로 넘겨보기)
- **`task` 도구** (`mcp__stylish-teammates__task`) - 여러 단계 작업이면 Claude가 혼자서도 쓰고, 팀에서는 리드와 팀메이트가 함께 쓰는 태스크 목록. 생성·수정·삭제·조회, 담당자와 선행 태스크 지정. 팀별로 `~/.claude/stylish-teammates/boards/<team>.json`에 저장됩니다
- **다른 Rex 패널의 세션** - Rex 터미널에서 이 패널이 별도 패널로 띄운 Claude Code 세션의 상태와 현재 단계
- **토스트** - 팀메이트가 끝났을 때, 태스크가 완료됐을 때, 다른 패널의 세션이 입력을 기다리기 시작할 때

> **참고:** mod를 지원하는 Claude Code 빌드가 필요합니다. 도구는 플러그인이 로드된 다음 프롬프트부터 제공됩니다. 별도 tmux 패널에서 도는 팀메이트는 리드에게 상태만 보고되고, 도구 단위 상세는 in-process 에이전트만 보입니다.

## 라이선스

MIT

## 검증

```shell
bun scripts/validate.mjs
npx skills add . --list
claude plugin validate .
```
