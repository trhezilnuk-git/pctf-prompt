# pctf-prompt 스킬 저장소

이 저장소는 `pctf-prompt` 스킬의 원본이다. 이 저장소에서 일할 때도 [skills/pctf-prompt/SKILL.md](skills/pctf-prompt/SKILL.md)를 먼저 읽고 그 규칙대로 한다.

## 구조

| 경로 | 내용 |
|---|---|
| [skills/pctf-prompt/SKILL.md](skills/pctf-prompt/SKILL.md) | 스킬 본문. 작업 분류, 질문 기준, 자율 진행, 모델 배정, 응답 형식 |
| [skills/dashboard-ui/SKILL.md](skills/dashboard-ui/SKILL.md) | 대시보드·웹 화면 요청에 넣을 기능 이름. 목록은 같은 폴더의 `catalog.md` |
| [skills/document-writing/SKILL.md](skills/document-writing/SKILL.md) | 보고서·메일·회의록 같은 문서 요청에 넣을 구성 요소 이름. 목록은 같은 폴더의 `catalog.md` |
| [skills/pctf-prompt/references/workflow.md](skills/pctf-prompt/references/workflow.md) | 계획 작업 절차. 12개 단계와 단계를 고르는 규칙 |
| [skills/pctf-prompt/references/stages.md](skills/pctf-prompt/references/stages.md) | 생애주기 단계별 PCTF 기본값 |
| [skills/pctf-prompt/references/templates/](skills/pctf-prompt/references/templates/) | 계획 파일, 산출물, 태스크 설명, 완료 리포트의 틀 |
| `pctf-prompt-sample.md`, `references/` | 이전 버전이다. 위 스킬이 대체한다. 고치지 않는다 |

## 스킬을 고칠 때

- 한 내용은 한 곳에만 적는다. 규칙은 `SKILL.md`, 절차는 `workflow.md`, 형식은 템플릿이 가진다.
- 단계 번호(01~12), 태스크 ID(`S08`, `S08-1`, `X01`), 계획 파일의 절 제목과 표의 열은 `agent-harness`가 읽는 계약이다. 바꾸면 `agent-harness` 쪽도 같이 바꿔야 한다.
- 고친 뒤 확인한다: 스킬 폴더 안의 상대 링크가 모두 열리는가, 번호가 `workflow.md`의 단계 표와 같은가.
- 다른 저장소(openskill, agent-harness)는 여기서 직접 고치지 않는다. 그 저장소의 작업 에이전트에게 프롬프트를 써서 넘긴다.
