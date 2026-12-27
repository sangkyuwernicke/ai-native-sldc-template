# CLAUDE.md

이 레포는 AI 네이티브 SDLC 플레이북을 GitHub Actions로 구현한 템플릿이다.

## 검증 명령 (완료 전에 반드시 모두 통과)
- `make lint`
- `make test`
- `make build`
- `make evals`

## 워크플로 규칙
1. 구현 전에 `docs/plans/<이슈번호>-plan.md` 를 작성하고 승인을 받는다.
2. 요구사항은 `docs/specs/` 의 spec 을 따른다. spec 에 없는 동작은 추가하지 말고 질문한다.
3. 브랜치 `claude/<이슈번호>-<slug>` 에서 작업하고 PR 로만 반영한다. main 에 직접 push 하지 않는다.
4. 인증/결제/DB 마이그레이션/시크릿/`.github/` 변경은 PR 본문에 `risk:high` 로 명시한다.
5. 프로덕션 배포는 사람의 Environment 승인 후에만 진행된다. 우회하지 않는다.

## 설계 문서 규칙
- `docs/architecture.md`: 전체 틀과 단위별 완성도(L0~L3). 상세 요구사항은 적지 않는다.
- `docs/specs/<단위>.md`: 단위의 현재 기준. 파일명은 이슈 번호가 아니라 단위 이름이며, 단위마다 하나만 둔다.
- `docs/plans/<이슈번호>-plan.md`: 이번 작업의 계획. 머지된 뒤에는 기록일 뿐 기준이 아니다.

1. 스펙은 새로 만들지 말고 기존 파일을 고친다. 새 파일은 새 단위일 때만 `docs/specs/spec-template.md` 를 복사해 만들고, 양식 자체는 고치지 않는다.
2. 연동 규격은 제공하는 단위의 스펙에만 적고, 사용하는 쪽은 링크한다.
3. 새 단위의 스펙을 처음 쓰거나(L0→L1) 연동 규격을 바꿀 때는 스펙 PR 을 따로 올린다. 순서는 스펙 PR(`Refs #이슈`) → 사람이 머지 → 이슈에서 `@claude` 재요청 → plan 승인 → 구현 PR(`Closes #이슈`) 이다.
   - `docs/architecture.md` 표에 L0 단위를 추가하는 것은 스펙 PR 대상이 아니다.
4. 그 밖의 작은 동작 변경은 스펙과 구현을 한 PR 에서 함께 고치되, plan 에 스펙 변경 내용을 적어 먼저 승인받는다. 어느 쪽인지 애매하면 스펙 PR 을 나눈다.
5. 완성도가 바뀌면 그 변경을 구현한 PR 에서 `docs/architecture.md` 도 고친다.
6. plan 과 spec 이 다르면 spec 이 맞다.

## 학습 기록 (반복되는 실수는 여기에 추가)
- (비어 있음)
