Welcome to the my_llm_wiki wiki!

## 협업 시작하기

이 페이지는 길잡이입니다. 원자료·지식·결정은 [Code의 README](https://github.com/cryscham123/my_llm_wiki#readme)에서 관리합니다.

| 하고 싶은 일 | 이동 |
| --- | --- |
| 가설이나 아이디어 논의 | [Ideas](https://github.com/cryscham123/my_llm_wiki/discussions/categories/ideas) |
| 할 일과 완료 조건 확인 | [업무 목록](https://github.com/cryscham123/my_llm_wiki/issues) |
| 상태와 일정 확인 | [칸반](https://github.com/users/cryscham123/projects/4/views/2) · [로드맵](https://github.com/users/cryscham123/projects/4/views/3) |
| 근거 변경과 검토 결과 확인 | [변경안](https://github.com/cryscham123/my_llm_wiki/pulls?q=is%3Apr) · [자동 검사](https://github.com/cryscham123/my_llm_wiki/actions) |
| AI에 검토 요청 | [작업 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/AGENTS.md) · [검토자 프로필](https://github.com/cryscham123/my_llm_wiki/blob/main/.github/agents/wiki-reviewer.agent.md) |

## 스마트팩토리 실습 시험

[토론 4번](https://github.com/cryscham123/my_llm_wiki/discussions/4)에서 시작해 [등록표 대조](https://github.com/cryscham123/my_llm_wiki/issues/1), [집계](https://github.com/cryscham123/my_llm_wiki/issues/2), [팔레트 사양](https://github.com/cryscham123/my_llm_wiki/issues/3)을 확인하세요. 등록표만 바뀌었을 때 어떤 작업을 다시 확인해야 하는지 추적하는 실험입니다.


<!-- team-wiki:start -->
## 공유 지식 시스템

[3D 지식 그래프](https://cryscham123.github.io/my_llm_wiki/) · [저장소](https://github.com/cryscham123/my_llm_wiki) · [목표](https://github.com/cryscham123/my_llm_wiki/milestones) · [업무](https://github.com/cryscham123/my_llm_wiki/issues) · [변경 제안](https://github.com/cryscham123/my_llm_wiki/pulls)

### 프로젝트 지식

#### 지식 그래프

프로젝트의 출처와 지식을 연결하고, 개별 속성에서 관련 결정과 업무까지 추적한다.

[K-201](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-201.json) · 2026-12-22 · [데이터 모델 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-201.md)

#### 도메인 스키마

프로젝트별로 객체의 속성과 단위, 연결할 수 있는 대상의 유형을 정한다.

[K-202](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-202.json) · 2026-12-22 · [데이터 모델 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-201.md)

#### 근거 자료

지식이 어떤 자료에서 나왔는지, 자료를 어디까지 신뢰할 수 있는지 기록한다.

[K-203](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-203.json) · 2026-12-22 · [데이터 모델 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-201.md)

#### 영향 분석

바뀐 속성에 의존하는 객체와 결정을 찾아 관련 업무와 후속 업무를 검토 후보로 표시한다.

[K-204](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-204.json) · 2026-12-22 · [변경 추적 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-202.md)

#### GitHub 연동

목표의 성공 기준과 근거는 Milestone에 둔다. 팀원 AI는 검토 요청과 목표를 조회하고 빠진 업무를 칸반의 AI Suggest에 초안으로 제안한다. 채택한 업무를 Issue로 전환해 목표에 연결한다. 업무가 끝나면 성공 기준을 검증해 목표 달성 여부를 판단한다.

[K-205](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-205.json) · 2026-12-23 · [GitHub 연결 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-203.md)

#### 그래프 뷰어

원본에서 생성한 그래프를 회전하고, 노드의 직접 연결과 변경 영향을 탐색한다.

[K-206](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-206.json) · 2026-12-22 · [뷰어 동작 명세](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-204.md)

#### 프로젝트 초기화

team\_init.py로 팀 위키를 설치한다. GitHub 협업 설정 시 연결된 보드가 없으면 여섯 상태의 칸반을 만들고 저장소에 연결한다. 공개 저장소의 GitHub 설정을 적용하면 Pages에 그래프를 게시하고 Wiki Home의 자동 영역에 지식과 결정 근거를 정리한다. 로컬 설치와 비공개 저장소는 자동 공개 대상에서 제외한다.

[K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) · 2026-12-23 · [프로젝트 초기화 동작](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-205.md)

### 채택한 결정

- [PR-10/init](https://github.com/cryscham123/my_llm_wiki/pull/10) — 빈 지식 구조에서 시작하고 저장소별 브랜치에 맞게 협업 절차를 설치합니다.
- [PR-10/publishing](https://github.com/cryscham123/my_llm_wiki/pull/10) — 그래프 공개는 별도로 선택합니다. GitHub의 실제 사이트 주소를 확인하고 기존 도메인을 유지합니다.
- [PR-11/wiki-sync](https://github.com/cryscham123/my_llm_wiki/pull/11) — 공개 프로젝트에서 같은 지식을 두 번 작성할 필요가 없도록 검증된 원본으로 그래프와 Wiki를 함께 갱신한다.
- [PR-12/objectives](https://github.com/cryscham123/my_llm_wiki/pull/12) — 목표는 Milestone에 두고 검증할 결과가 정해진 업무만 Issue로 관리한다. 업무를 마친 뒤 목표의 성공 기준을 별도로 확인한다.
- [PR-12/suggestions](https://github.com/cryscham123/my_llm_wiki/pull/12) — AI가 제안한 업무는 AI Suggest에 초안으로 남긴다. 팀이 채택하면 같은 항목을 Issue로 전환해 Backlog로 옮긴다.
- [PR-8/pull](https://github.com/cryscham123/my_llm_wiki/pull/8) — 검토 요청과 회신은 원래 PR에서 확인하고, 실제 판단과 업무 상태 변경은 권한을 확인한 팀원 AI가 처리합니다.
- [PR-9/contextual-pull](https://github.com/cryscham123/my_llm_wiki/pull/9) — 작업을 재개하거나 근거가 바뀌거나 완료를 처리하기 전에 관련 요청을 다시 확인합니다. 새로운 사실과 해결법은 재사용 가능성과 기존 기록을 확인하고 허용한 범위에서만 기록합니다.

_기본 브랜치의 [지식 원본](https://github.com/cryscham123/my_llm_wiki/tree/main/projects/team-wiki/knowledge)과 병합된 결정에서 갱신합니다. 직접 작성하는 내용은 자동 영역 밖에 남겨 주세요._
<!-- team-wiki:end -->
