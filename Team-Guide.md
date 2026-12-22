<!-- team-wiki:start -->
<!-- team-wiki:document -->
[문서 목록](https://github.com/cryscham123/my_llm_wiki/wiki)

# 프로젝트 초기화 및 사용 가이드

| 항목 | 내용 |
| --- | --- |
| **목적** | 팀 위키 설치 범위를 검토하고 현재 지식의 변경 영향을 확인한다. |
| **준비 사항** | 로컬 설치에는 Python 3.10 이상, Git, Node.js가 필요하다. GitHub 조회에는 로그인한 GitHub CLI를 사용한다. |
| **입력** | 프로젝트 경로, GitHub 소유자와 저장소 이름, 표시 이름, 조회할 지식 ID |
| **실행 순서** | 설치 미리보기 → 로컬 적용 → 구조 검사 → 변경 영향 조회 |
| **결과 확인** | 구조 검사 결과, 영향받는 기록과 열린 업무를 확인한다. |
| **주의 사항** | 공개 그래프에는 출처 본문이 포함된다. 업무와 개인 자료가 담긴 로컬 결과는 공개 폴더 밖에 보관한다. |

## 1. 실행 순서

공유 지식 시스템 저장소 루트에서 실행한다. 로컬 설치에는 Python 3.10 이상과 Git, Node.js가 필요하다. 아래 예시의 경로와 소유자, 이름을 사용할 프로젝트에 맞춘다.

```sh
python3 team_init.py ../library --repo octo/library --name "동아리 도서관"
```

이 명령은 추가될 파일을 보여 준다. 실제로 로컬에 설치할 때는 같은 명령에 `--apply`를 붙인다. GitHub에 새 저장소를 만들 때는 공개 범위와 Projects 권한을 먼저 확인한다. 공개 프로젝트에서 게시 설정을 적용하면 지식과 출처 본문이 Pages에 포함된다.

## 2. 결과 확인

설치한 프로젝트 루트에서 첫 명령으로 자료의 형식과 근거 연결을 검사한다. 두 번째 명령은 공유 지식 시스템 자체에서 저장 방식이 바뀌었을 때의 영향을 확인하는 예시다. 다른 프로젝트에서는 실제로 등록된 속성 ID를 사용한다.

```sh
python3 -B engine/wiki.py lint
python3 -B engine/wiki.py impact K-201.storage
```

출력에서 변경 대상과 영향받는 기록을 확인한다. GitHub 자료를 제공하지 않으면 업무는 미조회 상태로 남는다.

### GitHub 업무를 포함한 그래프

GitHub CLI에 로그인한 상태에서 아래 명령을 실행한다. 저장소 이름은 조회할 원본으로 바꾸고 결과는 공개 폴더 밖에 둔다.

```sh
TEMP_DIR=$(mktemp -d)
python3 -B viewer/build.py --github cryscham123/my_llm_wiki --output "$TEMP_DIR/graph.html"
```

생성한 HTML을 열고 확인할 지식을 선택한다. **직접 연결**에서 인접한 근거를 살펴본 뒤 **변경 영향**으로 후속 업무를 확인한다. 갱신된 업무 상태가 필요하면 새로 빌드한다.

## 항목별 근거

| 항목 | 관련 지식 및 상태 |
| --- | --- |
| 목적 | [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) · [K-204](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-204.json) |
| 준비 사항 | [K-205](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-205.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |
| 입력 | [K-201](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-201.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |
| 실행 순서 | [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) · [K-202](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-202.json) · [K-204](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-204.json) |
| 결과 확인 | [K-201](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-201.json) · [K-202](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-202.json) · [K-204](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-204.json) · [K-205](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-205.json) · [K-206](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-206.json) |
| 주의 사항 | [K-206](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-206.json) · [K-207](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/knowledge/K-207.json) |

### 원자료

- [S-201 · 데이터 모델 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-201.md)
- [S-202 · 변경 추적 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-202.md)
- [S-203 · GitHub 연결 규칙](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-203.md)
- [S-204 · 뷰어 동작 명세](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-204.md)
- [S-205 · 프로젝트 초기화 동작](https://github.com/cryscham123/my_llm_wiki/blob/main/projects/team-wiki/sources/S-205.md)
<!-- team-wiki:end -->
