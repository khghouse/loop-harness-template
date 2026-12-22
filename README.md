# loop-harness-template

AI 코딩 에이전트와 일하는 방식(하네스)을 담은 [Copier](https://copier.readthedocs.io/) 템플릿입니다. 기술 스택과 상관없이 씁니다. 기획서에서 스펙, 기능 명세, 구현, 리뷰, QA까지의 가이드와 역할(PM, 구현, QA), 스킬, 서브에이전트가 들어 있습니다.

적용한 예는 [loop-harness](https://github.com/khghouse/loop-harness)에 있습니다. Go, Next.js, PostgreSQL 프로젝트의 뼈대는 [go-nextjs-template](https://github.com/khghouse/go-nextjs-template)에서 가져옵니다.

## 쓰는 법

Copier 9.19.1 이상이 필요합니다(`brew install copier`).

새 프로젝트의 저장소 루트에서 실행합니다.

```bash
copier copy https://github.com/khghouse/loop-harness-template .
```

템플릿의 개선을 받을 때는 변경을 모두 커밋한 뒤 실행합니다.

```bash
copier update --answers-file .copier-answers.harness.yml
```

프로젝트에서 고친 줄과 겹치면 충돌 표시가 남습니다. 템플릿 주소로 상대 경로를 주면 update가 실패합니다. git URL이나 절대 경로를 씁니다.

## 이 저장소의 구조

- `template/`: 프로젝트에 들어가는 파일. `.jinja`로 끝나는 파일만 빈칸을 채웁니다.
- `copier.yml`: 질문과 설정
- `AGENTS.md`, `CLAUDE.md`, `.claude/`: 이 저장소에서 일하는 에이전트의 규칙. 프로젝트에는 들어가지 않습니다.
- `progress.md`: 하네스 설계의 진행 기록과 남은 일
- `reports/`, `research_notes/`: 하네스 설계를 위한 업계 조사 보고서와 원자료
- 버전은 git 태그입니다. `copier copy`와 `copier update`는 가장 최근 태그를 씁니다. 태그를 달지 않은 변경은 프로젝트에 가지 않습니다.
- 스택이나 프로젝트의 값(명령, 포트, 이름)은 `template/`에 쓰지 않습니다(`template/harness/decisions/0027-keep-stack-and-project-values-out-of-harness.md`).
