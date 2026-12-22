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

### 어디부터 읽을까?

| 문서 | 읽고 나면 알 수 있는 것 |
| --- | --- |
| [팀이 같은 근거로 일하는 방법](https://github.com/cryscham123/my_llm_wiki/wiki/Team-Overview) | 처음 참여한 팀원이 지금 적용할 기준과 그 기준을 채택한 이유를 찾는 방법을 설명한다. |
| [Wiki 게시 결과 확인 기준](https://github.com/cryscham123/my_llm_wiki/wiki/Team-Requirements) | 팀이 문서를 갱신할 때 확인할 세 가지 동작을 입력과 예상 결과로 정리한다. |
| [지식과 근거를 어떻게 기록할까?](https://github.com/cryscham123/my_llm_wiki/wiki/Team-Domain) | 원자료 한 건에서 확인한 사실이 팀의 판단과 업무로 이어지는 과정을 설명한다. |
| [근거가 바뀌면 어떤 업무를 다시 볼까?](https://github.com/cryscham123/my_llm_wiki/wiki/Team-Design) | 변경된 속성 하나에서 출발해 결정을 거쳐 후속 업무까지 검토 범위가 넓어지는 과정을 설명한다. |
| [새 프로젝트 시작과 변경 영향 확인](https://github.com/cryscham123/my_llm_wiki/wiki/Team-Guide) | 초기화 전에 설치 범위를 살펴보고, 기존 팀 위키에서 구조 검사와 변경 영향 조회를 실행한다. |

<details>
<summary>결정 이력과 근거 PR</summary>

- [PR-13/wiki-guides](https://github.com/cryscham123/my_llm_wiki/pull/13) — 팀원 AI가 독자의 질문에 맞춰 근거가 있는 문서만 작성하고, 자동 게시할 때 목차와 문서별 참조를 갱신한다. 수기 메모는 보존한다.
- [PR-12/objectives](https://github.com/cryscham123/my_llm_wiki/pull/12) — 목표는 Milestone에 두고 검증할 결과가 정해진 업무만 Issue로 관리한다. 업무를 마친 뒤 목표의 성공 기준을 별도로 확인한다.
- [PR-12/suggestions](https://github.com/cryscham123/my_llm_wiki/pull/12) — AI가 제안한 업무는 AI Suggest에 초안으로 남긴다. 팀이 채택하면 같은 항목을 Issue로 전환해 Backlog로 옮긴다.
- [PR-11/wiki-sync](https://github.com/cryscham123/my_llm_wiki/pull/11) — 공개 프로젝트에서 같은 지식을 두 번 작성할 필요가 없도록 검증된 원본으로 그래프와 Wiki를 함께 갱신한다.
- [PR-10/init](https://github.com/cryscham123/my_llm_wiki/pull/10) — 빈 지식 구조에서 시작하고 저장소별 브랜치에 맞게 협업 절차를 설치합니다.
- [PR-10/publishing](https://github.com/cryscham123/my_llm_wiki/pull/10) — 그래프 공개는 별도로 선택합니다. GitHub의 실제 사이트 주소를 확인하고 기존 도메인을 유지합니다.
- [PR-9/contextual-pull](https://github.com/cryscham123/my_llm_wiki/pull/9) — 작업을 재개하거나 근거가 바뀌거나 완료를 처리하기 전에 관련 요청을 다시 확인합니다. 새로운 사실과 해결법은 재사용 가능성과 기존 기록을 확인하고 허용한 범위에서만 기록합니다.
- [PR-8/pull](https://github.com/cryscham123/my_llm_wiki/pull/8) — 검토 요청과 회신은 원래 PR에서 확인하고, 실제 판단과 업무 상태 변경은 권한을 확인한 팀원 AI가 처리합니다.

</details>

_기본 브랜치의 [지식 원본](https://github.com/cryscham123/my_llm_wiki/tree/main/projects/team-wiki/knowledge)과 병합된 결정에서 갱신합니다. 직접 작성하는 내용은 자동 영역 밖에 남겨 주세요._
<!-- team-wiki:end -->
