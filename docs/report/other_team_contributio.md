# 6. 타 팀 기여

기여 매칭은 1팀 → 2팀(우리 팀) → 3팀 순서였다. 우리 팀은 3팀 저장소의 이슈 1개를 풀 리퀘스트로 해결해 병합했고, 1팀이 우리 저장소에 보낸 풀 리퀘스트 1개를 리뷰해 병합했다.

## 6.1 우리 팀이 한 기여 (3팀)

| 항목 | 내용 |
|---|---|
| 대상 저장소 | 3팀 [Nimp04/do-it-codex](https://github.com/Nimp04/do-it-codex) (pygame 게임) |
| 맡은 이슈 | [#20 [기능] 발판 종류 추가: 스프링 발판 1종](https://github.com/Nimp04/do-it-codex/issues/20) |
| 작업 저장소 | 우리 팀 fork [chaeyun-pknu/do-it-codex-fork](https://github.com/chaeyun-pknu/do-it-codex-fork) |
| fork 내부 PR | [#1 스프링 발판 생성·시각화](https://github.com/chaeyun-pknu/do-it-codex-fork/pull/1) (윤한희), [#2 스프링 발판 점프·테스트](https://github.com/chaeyun-pknu/do-it-codex-fork/pull/2) (이민범) |
| 원본 저장소 PR | [#66 발판 종류 추가: 스프링 발판 1종](https://github.com/Nimp04/do-it-codex/pull/66) |
| 병합 여부 | 병합 완료 (2026-11-25, 3팀 yeomin04 병합) |

**진행 과정**

1. 11주차에 3팀의 good first issue 중 #20을 골라 배정을 요청하고(김채윤), 담당자로 지정된 뒤 fork를 만들어 팀원을 협력자로 등록했다.
2. 역할은 구현(이민범, 윤한희), 실행 확인(김채윤), PR 설명·회의록 기록(박유진)으로 나눴다([11/12 회의록](../meetings/2026-11-12.md)).
3. 각자 작업 브랜치에서 개발한 뒤 fork 안에서 PR로 리뷰·병합했다.
   - PR #1: `level_design.py`에서 고정 발판의 30%를 스프링 발판으로 만들고, `render.py`에서 스프링 발판을 다른 색으로 그린다.
   - PR #2: `player.py`에서 스프링 발판에 착지하면 점프 속도를 800에서 1600으로 2배 올리고, `tests/test_player.py`에 생성 비율·색·착지 후 속도·재시작 초기화를 확인하는 테스트 3개를 추가했다.
4. 두 작업을 공통 브랜치 `feature/spring-platform`에 모아 동작을 확인한 뒤(Windows PowerShell, Python 3.11.9, pygame-ce 2.5.7), 3팀 원본 저장소에 PR #66 하나로 제출해 병합됐다([11/26 회의록](../meetings/2026-11-26.md)).
5. 병합 뒤 3팀이 스프링 발판을 바탕으로 "밟았을 때 일정 시간 충돌 무시" 기능(#70)을 이어서 구현했다.

## 6.2 우리 팀이 받은 기여 (1팀)

| 항목 | 내용 |
|---|---|
| 우리 이슈 | [#23 [문서] 문서 파일 개선](https://github.com/chaeyun-pknu/pknu-finder/issues/23) (good first issue) |
| 기여자 | 1팀 maylily17-web, VrynMN (fork: MinseoKim01) |
| 받은 PR | [#125 docs 폴더 및 DB 문서 오탈자·내용 오류 수정](https://github.com/chaeyun-pknu/pknu-finder/pull/125) |
| 리뷰 | 윤한희 Approve (2026-11-22) |
| 병합 여부 | 병합 완료 (2026-11-24) |

**진행 과정**

1. #23에 배경·할 일·완료 조건·관련 파일(`docs/meetings`, `docs/members`, `team-agreement.md`, `DB/*.md`)을 적어 good first issue로 등록했다.
2. 11/13 1팀의 배정 요청 댓글에 답하고 담당자로 지정했으며, 질문 창구(question 라벨, 이메일, DB 문서는 이민범 디스코드)를 안내했다.
3. 1팀이 PR #125로 문서 11개 파일의 오탈자와 표기를 고쳤고, 윤한희가 변경 내용을 확인해 승인한 뒤 병합했다.
4. PR 본문에 `Closes #109`로 적혀 있어 #23이 자동으로 닫히지 않았다. 1팀이 댓글로 알려 줘서 11/25 이민범이 #23을 직접 닫았다.

## 6.3 배운 점

- **통합 후 제출:** 두 명이 각자 브랜치에서 작업한 뒤 fork의 공통 브랜치에서 먼저 합쳐 확인하니, 원본 저장소에는 충돌 없는 PR 하나만 보내면 됐고 상대 팀의 리뷰 부담도 줄었다.
- **낯선 코드 읽기:** pygame 게임의 착지 판정 구조를 먼저 읽고, 기존 일반·이동 발판 동작은 그대로 둔 채 필요한 부분만 바꿨다. 상대 팀의 PR 양식과 테스트 방식을 따르는 것도 기여의 일부라는 점을 배웠다.
- **좋은 이슈의 조건:** 받는 쪽에서는 이슈에 할 일·완료 조건·관련 파일을 구체적으로 적어 두니 1팀이 추가 질문 없이 바로 작업을 시작할 수 있었다.
- **아쉬운 점:** `Closes #번호`가 정확해야 이슈가 자동으로 닫힌다는 점을 직접 확인했다.
