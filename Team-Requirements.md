<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/my_llm_wiki/wiki)

# Wiki 게시 요구사항 정의서

| 항목 | 내용 |
| --- | --- |
| **목적** | 검토한 지식을 Wiki에 게시하고 자동 영역 밖의 문장을 보존한다. |
| **사용자** | 문서를 작성하는 팀원과 근거 및 공개 범위를 확인하는 검토자 |
| **선행 조건** | 공개 Wiki의 첫 페이지가 있고 자동 갱신이 활성화된 저장소에서 문서와 근거를 검토한다. |
| **기대 동작** | 기본 브랜치에 병합한 뒤 Home 목차와 문서, 항목별 근거 링크를 갱신한다. |
| **예외 처리** | 참조할 수 없는 지식 ID, 누락된 필수 항목, 손상된 자동 영역이 발견되면 갱신을 중단한다. |
| **인수 기준** | 형식 검사와 수기 영역 보존 시험을 통과하고 인용 문장이 출처와 일치해야 한다. |

## 1. 사용자

팀원은 제안 브랜치에서 설명을 수정하고 근거를 연결한다. 검토자는 어떤 설명이 어떤 자료에서 나왔는지, 공개해도 되는 정보가 어디까지인지 살펴본다. 공개 대상에는 Wiki뿐 아니라 Pages에 포함되는 출처 본문도 들어간다.

## 2. 기대 동작

| 상황 | 확인할 결과 |
| --- | --- |
| 새 프로젝트에 아직 지식이 없다. | Home에 시작 안내가 보이고 빈 문서 여섯 개가 생기지 않는다. |
| 설명의 한 절에 존재하지 않는 지식 ID가 있다. | 검사에서 해당 문서와 근거를 지적한다. |
| 기존 문서에 팀원이 직접 쓴 문장이 있다. | 다시 게시한 뒤에도 자동 영역 밖의 문장이 유지된다. |

## 3. 인수 기준

공유 지식 시스템 저장소에서 다음 명령을 실행한다. 시험은 임시 폴더에서 수행하므로 실제 Wiki 문서를 수정하지 않는다.

```sh
python3 -B -m unittest discover -s tests -p 'test_wiki*.py' -q
```

구조와 보존 동작을 확인한 뒤에는 작성자가 인용한 자료와 문장을 차례로 대조한다. 가설과 미결 질문이 확정된 결론처럼 읽히는 부분이 없는지도 살펴본다.

## 항목별 근거

| 항목 | 관련 지식 및 상태 |
| --- | --- |
| 목적 | [K-201](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-201.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |
| 사용자 | [K-203](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-203.json) · [K-205](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-205.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |
| 선행 조건 | [K-203](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-203.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |
| 기대 동작 | [K-201](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-201.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |
| 예외 처리 | [K-201](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-201.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |
| 인수 기준 | [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |

### 원자료

- [S-201 · 데이터 모델 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-201.md)
- [S-203 · GitHub 연결 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-203.md)
- [S-205 · 프로젝트 초기화 동작](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-205.md)
<!-- team-wiki:end -->
