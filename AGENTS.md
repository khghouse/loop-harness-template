# loop-harness-template

하네스를 고치는 저장소입니다. `template/`의 파일은 프로젝트에 들어가는 제품이고, 이 저장소에서 일하는 규칙은 이 파일입니다. `template/AGENTS.md.jinja`와 `template/CLAUDE.md`의 규칙은 여기에 적용하지 않습니다.

## 일하는 규칙

- 새 세션과 압축 뒤의 세션은 `progress.md`부터 읽습니다. 하네스를 고치면 `progress.md`도 같은 PR에서 갱신합니다.
- 한국어로 쓰는 글은 모두 존댓말(합니다체)로 씁니다. 사용자에게 보이는 글(중간 진행 메시지, 질문, 최종 보고)과 저장소 문서(가이드, 명세, 로그, ADR, 스킬과 서브에이전트 지시문)가 모두 해당합니다. 한 줄짜리 진행 메시지도 같습니다. 표 칸과 목록 항목처럼 문장이 아닌 글은 명사로 끝내도 됩니다. 커밋 메시지는 아래 커밋 메시지 규칙을 따릅니다. 조사 자료(`research_notes/`, `reports/`)와 인용한 원문은 그대로 둡니다. 코드, 명령, 경로, 오류 메시지도 원문 그대로 둡니다.
- 하네스의 규칙이나 구조를 바꾸는 결정은 `template/harness/decisions/README.md`에 따라 ADR로 남깁니다.
- 스택이나 프로젝트의 값(명령, 포트, 이름)은 `template/`에 쓰지 않습니다(ADR-0027).
- 다른 템플릿이 만드는 경로를 `template/`에 만들지 않습니다. 한쪽의 `copier update`가 다른 쪽 파일을 지웁니다(ADR-0030).
- main은 PR로만 받습니다. `harness/<주제>` 브랜치에 커밋하고 PR로 올립니다. main에 직접 커밋하거나 push하지 않습니다.
- 커밋, push, PR 생성, 태그는 사용자가 지시할 때만 합니다. 머지와 GitHub 설정은 사용자가 합니다.
- 컨텍스트 관리: 커밋한 직후 컨텍스트 사용량을 확인합니다. 60%를 넘었으면 인계 내용을 복사하기 쉽게 코드 블록 하나로 출력하고, 사용자에게 `/compact` 입력을 요청합니다. 인계 내용: 하던 작업과 다음 할 일, 문서에 아직 없는 판단. `/compact` 명령 문구를 만들어 주지 않습니다. 긴 문구는 붙여 넣으면 명령으로 실행되지 않습니다. 사용량은 도구가 주는 기능으로 확인합니다(예: Claude 데스크톱 앱의 `mcp__ccd_session_mgmt__get_usage`. 도구 목록에 바로 없으면 도구 검색으로 불러옵니다). 그런 기능이 없을 때만 사용자에게 묻습니다.
- 커밋 메시지: Conventional Commits 타입은 쓰되 scope는 붙이지 않습니다(`feat:`, `docs:`). 제목은 한국어로 씁니다. 본문 리스트는 한 단계로만 씁니다. 가운뎃점(·)을 쓰지 않습니다.

## 배포

- `copier copy`와 `copier update`는 가장 최근 태그를 씁니다. `template/`이나 `copier.yml`을 바꾼 PR은 머지 뒤 main에 태그를 달아야 프로젝트에 갑니다.
- 태그는 `v1.0.1` 형식의 annotated 태그입니다. 번호는 에이전트가 추천하고 사용자가 정합니다.
- 태그를 단 뒤 프로젝트에서 `copier update --answers-file .copier-answers.harness.yml`로 받아 PR을 엽니다.

## 확인 명령

- 스택과 프로젝트의 값이 들어갔는지 봅니다. 출력이 없으면(exit 1) 통과입니다.

  ```bash
  git grep -nE 'community|CB-|3100|8180' -- template ':!template/harness/decisions'
  ```

- 스택 킷과 함께 적용해 `scripts/check.sh`까지 돌립니다. 이 저장소 옆에 `go-nextjs-template`이 있어야 하고, Docker 데몬이 필요합니다. 커밋한 뒤 실행합니다. exit 0이면 통과입니다.

  ```bash
  ../go-nextjs-template/scripts/test.sh "$PWD"
  ```
