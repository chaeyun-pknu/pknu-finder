# 기여 가이드

## 준비
1. Python 3.12 이상 설치(3.13에서도 테스트) → 저장소 클론 → `pip install -r requirements.txt`
2. `.streamlit/secrets.toml.example`을 복사해 `.streamlit/secrets.toml`을 만들고 Supabase 접속 정보 입력 (자세한 방법은 [README.md](README.md) 참고)
3. 실행: `streamlit run main.py` (Streamlit 앱이므로 `python main.py`로는 실행되지 않음) → `http://localhost:8501` 접속

## 작업 흐름 (팀원)
1. 작업 전에 이슈를 먼저 만들거나 기존 이슈에 댓글로 배정 요청 (제목은 `[기능]`·`[버그]`·`[문서]`·`[질문]`으로 시작하고, 본문에 목적·할 일·완료 조건을 적은 뒤 Assignees와 Labels 지정)
2. `main`에서 담당 기능의 `feature/기능이름` 브랜치(`feature/chat`, `feature/mypage`, `feature/register`, `feature/search`, `feature/docs`)를 만들어 작업. 한 브랜치에는 한 명만 커밋 (main은 브랜치 보호로 직접 Push 불가)
3. 커밋 메시지: 기본 형식은 `접두어: 기능설명`이며, (#이슈번호)를 덧붙일 수 있다. 우리 팀은 앞에 접두어를 붙여 사용 — `feat`(새 기능), `fix`(버그 수정), `docs`(문서), `style`(코드 스타일), `design`(디자인), `test`(테스트), `refactor`(구조 개선), `chore`(자잘한 수정·설정), `perf`(성능 개선), `rename`(파일·폴더명 수정), `remove`(파일 삭제) / 예: `feat: 검색 결과 페이지네이션 추가 (#120)`
4. 작업 전 최신 `main`을 받아 오고, 올리기 전에 `streamlit run main.py`로 실행해 확인
5. 풀 리퀘스트는 템플릿(무엇을/왜(`Closes #이슈`)/어떻게 확인했나/스크린샷/AI 도구 사용)에 맞춰 작성하고 리뷰어 1명 지정. 리뷰는 24시간 이내에 작성하며, 수정 요청이 없으면 동작 확인 여부와 좋은 점을 남김
6. 승인 1개 이상 받은 뒤 작성자가 `Merge pull request`
7. 현재 기능 동결(Feature Freeze) 상태이므로 새 기능은 추가하지 않고, 버그는 `🚨버그 리포트` 이슈 템플릿으로 등록한 뒤 수정

## 타 팀·외부 기여자
1. `good first issue` 라벨 이슈에 댓글로 배정을 요청하고, 담당자로 지정된 뒤 시작
2. 이 저장소를 `Fork` → 소스트리로 클론 → 브랜치를 만들어 작업
3. 수정 → 커밋 → Push → fork 페이지의 `Contribute` → `Open pull request` (base는 이 저장소의 `main`)
4. 리뷰·질문 응답은 48시간 이내

## 행동 수칙
- 모든 참여자는 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) 를 따릅니다

## 코드 규칙
- PEP 8 스타일, 기능마다 파일 1개, 파일 입출력은 `encoding="utf-8"`
- 여러 화면에서 쓰는 함수·상수(장소 목록, 이미지 처리, CSS 불러오기 등)는 `views/common/util.py`에 두고 import 해서 사용
- 화면 공통 색상은 `.streamlit/config.toml` 테마를 따름
- 새 라이브러리는 requirements.txt 에 추가
- 토큰·비밀번호·개인정보는 절대 올리지 않음 (`.streamlit/secrets.toml`은 커밋하지 않음)

## AI 도구
- 사용 가능. 직접 실행해 확인한 코드만 올리고, 풀 리퀘스트 설명에 사용 여부를 적음