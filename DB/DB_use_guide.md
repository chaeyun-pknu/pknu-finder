# PKNU Finder Supabase 사용 가이드

> **작성 기준일:** 2026-12-03  
> **대상:** PKNU Finder 팀원 및 외부 오픈소스 기여자  
>
> 이 문서는 Python 코드에서 DB, Auth, Storage를 사용하는 방법을 설명합니다. 실제 운영 DB에 직접 접속하거나 스키마를 변경하는 안내가 아닙니다. 새 개발 환경은 [database.md](database.md)를 참고하세요. 병합 후의 통합 구현을 기준으로 작성했으며, 실제 병합 결과 및 별도 Supabase 환경에서의 실행 검증은 릴리스 전에 확인해야 합니다.

## 목차

1. [Supabase란?](#1-supabase란)
2. [Supabase 연결하기](#2-supabase-연결하기)
3. [데이터베이스 구조 이해하기](#3-데이터베이스-구조-이해하기)
4. [데이터베이스 기본 사용법](#4-데이터베이스-기본-사용법)
5. [분실물 게시글 관리하기](#5-분실물-게시글-관리하기)
6. [채팅 메시지 관리하기](#6-채팅-메시지-관리하기)
7. [북마크 및 마이페이지 관리하기](#7-북마크-및-마이페이지-관리하기)
8. [이미지 관리하기](#8-이미지-관리하기)
9. [데이터 수정 및 삭제하기](#9-데이터-수정-및-삭제하기)
10. [자주 발생하는 오류](#10-자주-발생하는-오류)
11. [팀원들이 기억해야 할 사항](#11-팀원들이-기억해야-할-사항)
12. [참고 자료](#12-참고-자료)

## 1. Supabase란?

Supabase는 PostgreSQL 데이터베이스, 사용자 인증, 파일 저장소 및 데이터 접근 API를 제공하는 서비스입니다. PKNU Finder는 Streamlit으로 화면을 구성하고 Supabase로 데이터를 관리합니다.

| 기능 | PKNU Finder 활용 |
|---|---|
| Database | 사용자 프로필, 게시글, 이미지 경로, 북마크, 채팅방 및 메시지 |
| Authentication | 이메일·비밀번호 및 Google/GitHub OAuth 로그인 |
| Storage | 분실물·습득물 사진 저장 |
| Data API | Python에서 데이터 조회·등록·수정·삭제 |

테이블(Table)은 데이터를 저장하는 표, 행(Row)은 개별 데이터, 컬럼(Column)은 각 데이터의 속성입니다. 기본 키(PK)는 행을 구분하고 외래 키(FK)는 다른 테이블의 행을 연결합니다. 사진 파일 자체는 Storage에, 파일 경로는 DB에 저장합니다.

## 2. Supabase 연결하기

### 2-1. 프로젝트 구조 및 실행

```text
pknu-finder/
├── DB/
│   ├── database.py
│   ├── database.md
│   └── DB_use_guide.md
├── views/
│   ├── common/           # util.py, item_card.py
│   ├── home/
│   ├── register/         # 등록, 상세, 수정
│   ├── search/           # search.py, search_service.py
│   ├── chat/
│   └── mypage/           # auth.py, bookmark.py, mypage.py
├── .streamlit/
│   ├── secrets.toml.example
│   └── secrets.toml      # 로컬 전용, Git에 올리지 않음
├── requirements.txt
└── main.py
```

Python 3.12 이상을 권장합니다. 저장소 루트에서 다음 명령을 실행합니다.

```bash
python -m pip install -r requirements.txt
streamlit run main.py
```

`.streamlit/secrets.toml.example`을 복사해 `.streamlit/secrets.toml`을 만들고 본인의 독립 개발 프로젝트 정보를 입력합니다.

```toml
SUPABASE_URL = "https://<project-ref>.supabase.co"
SUPABASE_ANON_KEY = "<anon 키>"
SUPABASE_SERVICE_ROLE_KEY = "<service_role 키>"
SUPABASE_REDIRECT_URL = "http://localhost:8501"
```

실제 키를 커밋하거나 공유하지 않습니다. Streamlit Community Cloud에서는 앱의 Secrets 설정에 입력합니다. `database.py`는 `[supabase]` 섹션, 최상위 secrets, 환경변수 순서로 접속 정보를 확인합니다.

### 2-2. 클라이언트 종류와 재사용

| 함수 (`DB/database.py`) | 용도 |
|---|---|
| `get_supabase_client()` | anon 키와 로그인 사용자 세션으로 일반 DB 및 Storage 요청; RLS 적용 |
| `create_auth_client()` | 로그인·회원가입 및 로그인 전 연결 확인 |
| `get_supabase_admin_client()` | 서버 측 제한된 관리자 작업; service_role 키, RLS 우회 |
| `clear_supabase_client()` | 사용자별 클라이언트 캐시 제거 |
| `init_db()` | `lost_items`에서 `id`를 `limit(0)`으로 조회해 연결 확인 |
| `get_username(user_id)` | 사용자 닉네임 조회; 일반 사용자 권한에서는 자기 프로필만 조회 가능 |
| `get_user_by_id(user_id)` | 사용자 상세 정보 조회; 현재 전체 컬럼을 반환하는 보조 함수 |

```python
from DB.database import get_supabase_client

supabase = get_supabase_client()  # 앱에서 로그인한 이후 호출
```

`get_supabase_client()`는 access token, refresh token, 사용자 UUID를 요구합니다. 최초 생성 시 `set_session()`과 `get_user()`로 사용자 일치를 검증하고, 이후 같은 Streamlit 세션의 클라이언트를 재사용합니다. 토큰 갱신 시 세션을 동기화하며 사용자 변경·로그아웃·탈퇴 시 캐시를 비웁니다. 사용자 인증 클라이언트를 전역 `st.cache_resource`로 공유하지 않습니다. 관리자 클라이언트는 서버에서만 캐싱하며 일반 CRUD에는 사용하지 않습니다.

`main.py`의 연결 확인은 `@st.cache_resource(ttl=600)`으로 캐싱됩니다. 이는 연결 확인 결과의 재사용이며 사용자별 인증 또는 실제 CRUD 성공을 보장하지 않습니다.

### 2-3. 로그인과 사용자 정보

```python
import streamlit as st
from DB.database import get_supabase_client

user_id = st.session_state.get("user_id")
if not st.session_state.get("logged_in") or not user_id:
    st.warning("로그인이 필요합니다.")
    st.stop()
supabase = get_supabase_client()
```

로그인 성공 시 `views/mypage/auth.py`의 `_save_auth_user()`에서 `public.users`의 탈퇴 여부를 확인하고 사용자 프로필을 upsert한 뒤 사용자 객체, UUID, 인증 토큰을 세션에 저장합니다. `get_current_user_profile()`은 세션 사용자 객체에서 화면 표시용 이메일과 닉네임 등을 읽습니다. 세션에 저장한 UUID나 사용자 메타데이터는 권한의 근거가 아니며 실제 권한은 인증 토큰의 `auth.uid()`와 RLS로 확인합니다.

로그아웃은 현재 코드에서 앱 세션, 사용자 클라이언트 및 토큰을 제거합니다. 서버 측 토큰 폐기까지 수행한다고 가정하지 않습니다.

### 2-4. 로컬과 배포 환경

- 로컬: `http://localhost:8501`에서 개발·테스트하며 Google/GitHub OAuth 및 이메일 로그인 사용 가능(공급자 설정 필요).
- 배포: [pknu-finder.streamlit.app](https://pknu-finder.streamlit.app). 현재 프로젝트 운영 방침에 따라 이메일 로그인·회원가입을 먼저 사용합니다. 배포는 `main` 변경을 반영하도록 안내되어 있습니다.

## 3. 데이터베이스 구조 이해하기

다음은 [DB 구축 가이드](database.md)에 기록된 최신 스키마입니다. 신규 환경은 해당 문서의 통합 설치 SQL 및 검증 절차를 따릅니다.

| 테이블 | 컬럼 (주요 타입) |
|---|---|
| `users` | `id UUID`, `username TEXT`, `created_at TIMESTAMPTZ`, `is_deleted BOOLEAN`, `deleted_at TIMESTAMPTZ` |
| `lost_items` | `id BIGINT`, `title TEXT`, `description TEXT`, `category TEXT`, `location TEXT`, `lost_date TEXT`, `status TEXT`, `created_at TIMESTAMPTZ`, `user_id UUID`, `tags TEXT[]`, `submission_id UUID` |
| `lost_item_images` | `id BIGINT`, `lost_item_id BIGINT`, `image_path TEXT`, `created_at TIMESTAMPTZ` |
| `bookmarks` | `id BIGINT`, `user_id UUID`, `item_id BIGINT` |
| `chat_rooms` | `id BIGINT`, `item_id BIGINT`, `user1_id UUID`, `user2_id UUID`, `created_at TIMESTAMPTZ` |
| `chats` | `id BIGINT`, `user_id UUID`, `message TEXT`, `timestamp TIMESTAMPTZ`, `room_id BIGINT`, `receiver_id UUID` |

```mermaid
erDiagram
    AUTH_USERS ||--|| USERS : id
    USERS ||--o{ LOST_ITEMS : user_id
    LOST_ITEMS ||--o{ LOST_ITEM_IMAGES : lost_item_id
    USERS ||--o{ BOOKMARKS : user_id
    LOST_ITEMS ||--o{ BOOKMARKS : item_id
    LOST_ITEMS ||--o{ CHAT_ROOMS : item_id
    USERS ||--o{ CHAT_ROOMS : "user1_id / user2_id"
    CHAT_ROOMS ||--o{ CHATS : room_id
    USERS ||--o{ CHATS : "user_id / receiver_id"
```

- `users.id`는 `auth.users.id`와 같은 UUID입니다. 나머지 다섯 테이블의 `id`는 BIGINT IDENTITY입니다.
- `lost_date`는 DATE 타입이 아닌 TEXT이며 앱에서는 `YYYY-MM-DD` 형태를 사용합니다.
- `status`는 앱에서 `분실` 또는 `습득`을 사용합니다. `tags`는 문자열 배열입니다.
- `submission_id`는 동일한 게시글 등록 요청의 재시도를 식별하는 UUID입니다. `(user_id, submission_id)` UNIQUE 인덱스가 중복 등록을 방지합니다.
- `(lost_item_id, image_path)` UNIQUE 인덱스는 동일 이미지 경로의 중복 기록을 방지합니다.
- `(user_id, item_id)` UNIQUE 제약은 중복 북마크를 방지합니다.
- 채팅방은 같은 게시글 및 동일한 두 참여자 조합을 순서와 무관하게 UNIQUE 인덱스로 제한합니다. 자기 자신과의 채팅은 CHECK 제약으로 제한합니다.
- **최신 `chats`에는 `item_id` 컬럼이 없습니다.** 게시글은 `chats.room_id → chat_rooms.id → chat_rooms.item_id`로 찾습니다.

### RLS 접근 권한 요약

| 테이블 | SELECT | INSERT | UPDATE | DELETE |
|---|---|---|---|---|
| `users` | 본인 | 관리자 처리 | 본인 | 일반 사용자 불가 |
| `lost_items` | anon/authenticated 공개 조회 | 본인 | 본인 | 본인 |
| `lost_item_images` | anon/authenticated 공개 조회 | 게시글 소유자 | 불가 | 게시글 소유자 |
| `bookmarks` | 본인 | 본인 | 불가 | 본인 |
| `chat_rooms` | 참여자 | 참여자 | 불가 | 불가 |
| `chats` | 채팅방 참여자 | 발신자 본인 및 상대 참여자 조건 | 불가 | 불가 |

최신 구축 문서 기준 여섯 테이블에 RLS가 적용됩니다. 위 표는 정책과 앱 사용 범위를 요약한 것으로 실제 요청은 GRANT, FK, UNIQUE, 인증 상태의 영향도 받습니다. Storage는 Private 버킷이지만 이미지 SELECT 정책은 anon/authenticated에 허용되어 있으며 업로드·삭제는 게시글 소유자로 제한됩니다. Private 설정만으로 모든 사용자의 이미지 접근이 제한된다고 해석하지 않습니다.

## 4. 데이터베이스 기본 사용법

예제는 로그인한 Streamlit 화면에서 2-3절의 `supabase`, `user_id`가 준비된 상태를 전제로 합니다. `item_id`, `room_id` 등은 실제 선택한 데이터의 ID를 사용합니다. 데이터 변경 예제는 본인의 테스트 환경에서만 실행하세요.

| SQL | Python SDK | 역할 |
|---|---|---|
| SELECT | `.select()` | 조회 |
| INSERT | `.insert()` | 등록 |
| UPDATE | `.update()` | 수정 |
| DELETE | `.delete()` | 삭제 |
| INSERT ON CONFLICT | `.upsert()` | 중복 처리 또는 갱신 |

### 4-1. 필요한 컬럼 및 행만 조회

```python
response = (
    supabase.table("lost_items")
    .select("id,title,status,category,location,lost_date", count="exact")
    .eq("status", "분실")
    .order("created_at", desc=True)
    .order("id", desc=True)
    .range(0, 8)
    .execute()
)
items = response.data or []
total = response.count or 0
```

`range()`는 시작과 끝 인덱스를 포함하므로 위 예제는 최대 9행을 반환합니다. `count="exact"`는 전체 조건 일치 건수를 제공하지만 데이터가 많으면 계산 비용이 발생합니다. `created_at`처럼 필터·정렬에만 사용하는 컬럼은 반드시 SELECT에 넣을 필요가 없습니다. 응답의 컬럼을 제한하는 것이 DB 내부의 모든 스캔 비용을 제거하는 것은 아닙니다.

### 4-2. 한 행 조회

```python
response = (
    supabase.table("users")
    .select("username,created_at")
    .eq("id", str(user_id))
    .maybe_single()
    .execute()
)
profile = response.data if response else None
```

`maybe_single()`은 0행 또는 1행 조회에 적합합니다. 반환 결과가 없는 경우를 처리합니다.

### 4-3. 수정과 삭제

```python
response = (
    supabase.table("lost_items")
    .update({"title": "수정한 제목"})
    .eq("id", item_id)
    .eq("user_id", str(user_id))
    .execute()
)
if not response.data:
    st.warning("수정된 게시글을 확인하지 못했습니다.")
```

수정·삭제는 대상 ID 및 소유자 조건을 함께 지정합니다. 필터 자체가 권한 검증을 대체하지 않습니다. 삭제 예제는 9절을 참고하세요. 등록 예제는 5절에 있습니다.

## 5. 분실물 게시글 관리하기

### 5-1. 등록 및 중복 제출 방지

실제 `views/register/register.py`는 제출별 UUID를 유지하고 upsert의 충돌 무시 옵션을 사용합니다. 같은 요청의 재시도에는 같은 `submission_id`를 재사용합니다.

```python
# submission_id는 등록 화면에서 생성하고 해당 제출이 끝날 때까지 유지한 UUID
item_data = {
    "title": "검은색 지갑",
    "status": "분실",
    "category": "지갑·카드·신분증",
    "location": "E14 학술정보관",
    "lost_date": "2026-12-03",
    "description": "학술정보관에서 분실했습니다.",
    "user_id": str(user_id),
    "tags": ["지갑"],
    "submission_id": str(submission_id),
}
response = (
    supabase.table("lost_items")
    .upsert(item_data, on_conflict="user_id,submission_id",
            ignore_duplicates=True, returning="representation")
    .execute()
)
if response.data:
    saved_item = response.data[0]
else:
    existing = (
        supabase.table("lost_items").select("id")
        .eq("user_id", str(user_id))
        .eq("submission_id", str(submission_id))
        .limit(1).execute()
    )
    if not existing.data:
        raise RuntimeError("게시글 저장 결과를 확인하지 못했습니다.")
    saved_item = existing.data[0]
item_id = saved_item["id"]
```

등록 사진은 실제 `save_submission_images()`로 처리합니다. 본문 저장 이후 동일 제출의 사진 ID로 고정 경로를 만들고 이미 기록된 경로는 건너뛰며, DB의 이미지 경로 upsert로 중복을 방지합니다. 본문과 Storage 업로드는 하나의 DB 트랜잭션이 아니므로 실패·재시도 처리가 필요합니다.

### 5-2. 홈과 내 게시글 목록

홈 및 마이페이지는 공통 `newest_items_query()` 및 `load_item_page()`를 사용합니다.

```python
from views.common.util import newest_items_query, load_item_page
from datetime import datetime, timedelta, timezone

one_week_ago = (datetime.now(timezone.utc) - timedelta(days=7)).isoformat()
query = newest_items_query(supabase).gte("created_at", one_week_ago)
items, total, load_error = load_item_page(
    query, f"home_recent_items_page_{user_id}", page_size=6
)
```

내가 등록한 게시글 목록은 `newest_items_query(supabase).eq("user_id", str(user_id))`를 사용하며 마이페이지의 해당 페이지 키로 6개씩 조회합니다. `ITEM_CARD_FIELDS`는 카드에 필요한 컬럼과 `lost_item_images(image_path)`만 지정합니다. 하위 이미지 정렬과 `limit(1, foreign_table="lost_item_images")`로 대표 이미지 최대 한 장을 반환합니다. 공통 페이지 로더는 페이지가 사라진 경우 보정 재조회하며 오류 시 `([], None, True)`를 반환합니다.

### 5-3. 검색

```python
from views.search.search_service import search_items

items, total = search_items(keyword="지갑", search_type="전체",
                           category="전체", location="전체", area="전체",
                           page=1, page_size=9)
```

검색어는 제목·설명·카테고리·장소에 적용하며 분실/습득 유형, 카테고리, 구역·장소, 시작·종료 날짜를 DB에서 필터링합니다. 날짜 인자는 `date` 객체 또는 `None`을 사용합니다. 태그는 저장되지만 현재 검색어 필터에는 포함되지 않습니다.

검색 서비스에서는 다음 SELECT 형태를 사용합니다.

```python
query = (
    supabase.table("lost_items")
    .select("id,title,status,category,location,lost_date,description,"
            "lost_item_images(image_path)", count="exact")
    .order("id", foreign_table="lost_item_images")
    .limit(1, foreign_table="lost_item_images")
)
# 검색 조건을 적용한 뒤
response = (query.order("created_at", desc=True).order("id", desc=True)
            .range(0, 8).execute())
```

이미지 관계에 `!inner`를 사용하지 않으므로 이미지가 없는 게시글도 반환됩니다. 대표 이미지 경로를 게시글과 함께 조회하므로 별도 이미지 경로 요청이 필요하지 않습니다.

### 5-4. 게시글 상세 조회

```python
from views.common.util import get_item_detail, get_item_images

item = get_item_detail(item_id, supabase)
if item:
    image_paths = get_item_images(item_id, supabase)
```

`get_item_detail()`은 `id,title,description,category,location,lost_date,status,user_id,tags`만 반환합니다. 상세·수정 화면에서는 대표 이미지 한 장이 아닌 전체 이미지 경로를 조회합니다.

## 6. 채팅 메시지 관리하기

### 6-1. 채팅방 생성 또는 재사용

```python
from views.chat.chat import get_or_create_chat_room

room_id = get_or_create_chat_room(item_id, owner_id)
```

`owner_id`는 상세 조회에서 얻은 게시글 작성자 UUID입니다. 함수는 본인과의 채팅을 차단하고 기존 채팅방을 확인합니다. 두 참여자의 순서를 모두 포함하는 DB 필터와 `select("id").limit(1)`로 불필요한 행을 줄입니다. 동시 생성 경쟁 시 UNIQUE 제약 위반이 발생할 수 있으므로 자동 복구까지 구현되었다고 가정하지 않습니다.

### 6-2. 메시지 전송

```python
from views.chat.chat import send_message

send_message(room_id, "지갑을 찾고 있습니다.")
```

실제 함수는 참여 여부를 검사하고 상대방 UUID를 계산합니다. 저장 데이터는 다음 네 항목입니다.

```python
chat_data = {
    "room_id": room_id,
    "user_id": str(user_id),
    "receiver_id": receiver_id,
    "message": message.strip(),
}
# receiver_id는 검증된 채팅방의 다른 참여자, message는 비어 있지 않은 입력값
response = supabase.table("chats").insert(chat_data).execute()
```

`timestamp`는 DB 기본값을 사용합니다.

### 6-3. 메시지 조회

```python
from views.chat.chat import get_room_messages

messages = get_room_messages(room_id)
for chat in messages:
    st.write(chat["message"])
```

`get_room_messages()`는 `id,user_id,message,timestamp`만 조회하고 timestamp와 id 오름차순으로 정렬합니다. 채팅 화면은 3초 간격 자동 갱신을 사용합니다.

### 6-4. 채팅방 목록과 최근 메시지

```python
response = (
    supabase.table("chat_rooms")
    .select("id,item_id,created_at,lost_items(title),chats(message,timestamp)")
    .or_(f"user1_id.eq.{user_id},user2_id.eq.{user_id}")
    .order("created_at", desc=True)
    .order("timestamp", desc=True, foreign_table="chats")
    .order("id", desc=True, foreign_table="chats")
    .limit(1, foreign_table="chats")
    .execute()
)
for room in response.data or []:
    item = room.get("lost_items") or {}
    chats = room.get("chats") or []
    last_chat = chats[0] if chats else None
```

`get_my_chat_rooms()`에서 제공하는 방식입니다. 게시글 제목과 최근 메시지를 채팅방 목록에 포함하여 한 번의 Data API 요청으로 조회합니다(인증, 상세 화면 요청 제외). 기존 개별 조회 구조의 `1 + 2N`회 요청을 줄이는 방식입니다.

## 7. 북마크 및 마이페이지 관리하기

### 7-1. 등록, 확인, 해제

```python
from views.mypage.bookmark import register_bookmark, is_bookmarked, delete_bookmark

success, message = register_bookmark(item_id)
bookmarked = is_bookmarked(item_id)
# 해제 버튼을 누른 경우에만:
# success = delete_bookmark(item_id)
```

등록은 `(user_id,item_id)` 충돌 무시 upsert를 사용합니다. 존재 여부 확인은 `id` 한 컬럼 및 `limit(1)`을 사용합니다. 해제는 사용자 ID와 게시글 ID를 모두 조건으로 지정합니다. 관리자 클라이언트로 대신 처리하지 않습니다.

### 7-2. 북마크 목록 조회

```python
from views.common.util import ITEM_CARD_FIELDS, load_item_page

query = (
    supabase.table("bookmarks")
    .select(f"lost_items!inner({ITEM_CARD_FIELDS})", count="exact")
    .eq("user_id", str(user_id))
    .order("id", desc=True)
    .order("id", foreign_table="lost_items.lost_item_images")
    .limit(1, foreign_table="lost_items.lost_item_images")
)
rows, total, error = load_item_page(
    query, f"mypage_bookmarks_page_{user_id}", page_size=6
)
bookmarked_items = [row["lost_items"] for row in rows]
```

북마크 자체의 `id`는 정렬에만 사용하고 응답에는 포함하지 않습니다. 목록은 위 관계형 조회와 공통 페이지 로더를 사용합니다.

### 7-3. 사용자 프로필 조회

마이페이지는 `users`에서 `username,created_at`만 조회하고, 이메일은 `get_current_user_profile()`을 통해 세션에서 가져옵니다. 화면 표시를 위한 별도의 인증 서버 요청은 제거하되, 최초 인증 클라이언트 검증은 유지합니다.

## 8. 이미지 관리하기

### 8-1. Storage 업로드 및 DB 경로

버킷 이름은 `lost-item-images`입니다. 게시글을 먼저 생성한 후 `{item_id}/{파일명}` 형태로 업로드합니다. 앱 공통 상수는 JPG/JPEG/PNG, 사진 최대 10장, 한 장당 최대 5MiB를 사용합니다. 앱 입력 제한은 Storage 버킷 자체의 설정과 구분합니다.

```python
from views.common.util import upload_item_image

# photo는 {"name": 파일명, "bytes": 파일 내용} 형식
image_path = upload_item_image(supabase, item_id, photo)
```

공통 함수는 UUID 파일명을 사용해 업로드하고 `lost_item_images`에 경로를 등록합니다. DB 저장이 실패하면 업로드 파일 제거를 시도합니다. 실제 신규 등록의 재시도 대응은 5-1절의 `save_submission_images()`를 따릅니다. 이미지 수정 시에는 `upload_item_image()`를 사용합니다.

### 8-2. 전체 이미지 경로 및 단일 Signed URL

```python
from views.common.util import get_item_images, get_signed_image_url

paths = get_item_images(item_id, supabase)
if paths:
    url = get_signed_image_url(supabase, paths[0])
    if url:
        st.image(url)
```

`get_item_images()`는 DB에서 전체 경로를 id 오름차순으로 조회합니다. `get_signed_image_url()`은 Private 버킷의 임시 URL을 3600초 유효기간으로 생성합니다. 상세·수정 화면의 개별 URL 생성은 현재 유지됩니다. URL과 토큰을 로그 또는 공개 문서에 남기지 않습니다.

### 8-3. 대표 이미지 Signed URL 일괄 생성

```python
from views.common.util import (
    get_representative_image_path,
    get_signed_image_urls,
)

paths = [get_representative_image_path(item) for item in items]
signed_url_map = get_signed_image_urls(supabase, paths)
for item in items:
    path = get_representative_image_path(item)
    url = signed_url_map.get(path)
    if url:
        st.image(url)
```

`get_signed_image_urls()`는 빈 경로와 중복 경로를 제거하고 `create_signed_urls(paths, 3600)`을 한 번 호출합니다. 성공한 경로와 URL의 딕셔너리를 반환하며 전체 실패 또는 입력이 비어 있는 경우 `{}`를 반환합니다. 부분 실패 항목은 제외합니다. 카드 함수는 `image_url`을 직접 전달받으므로 다시 URL을 생성하지 않습니다.

공통 `render_paginated_item_cards()`는 URL 맵을 전달하지 않으면 현재 목록을 일괄 처리합니다. 마이페이지는 두 목록의 이미지 경로를 합쳐 같은 맵을 전달합니다. `None`은 내부 일괄 생성, `{}`는 추가 요청 없이 이미지 없음으로 처리한다는 차이가 있습니다.

| 화면 | 기존 URL 발급 요청 최대 | 최적화 후 최대 |
|---|---:|---:|
| 홈 (6개 카드) | 6 | 1 |
| 검색 (9개 결과) | 9 | 1 |
| 마이페이지 (6+6개 카드) | 12 | 1 |

위 수치는 각 카드에 이미지가 있는 정상 렌더링 기준의 이론적 Storage API 요청 횟수입니다. 이미지 파일 다운로드, DB 조회, 인증 및 재시도는 포함하지 않습니다. 이미지가 없으면 일괄 요청도 발생하지 않습니다. 현재 URL 전역 캐싱은 적용하지 않습니다.

## 9. 데이터 수정 및 삭제하기

### 9-1. 게시글 수정

`views/register/edit.py`의 `save_edited_item(item_id, item_data, removed_paths, new_files)`를 사용합니다. 작성자 확인 및 입력 검증 후 새 사진 추가 → 본문 UPDATE → 기존 사진 삭제 순서로 처리합니다. 본문 저장 실패 시 새 사진 정리를 시도하며, 기존 사진 정리 일부 실패는 경고로 반환합니다. DB와 Storage 간 작업이 원자적인 단일 트랜잭션은 아닙니다.

### 9-2. 게시글 삭제

DB의 소유자 DELETE 정책은 존재하지만 이 정책이 앱에서 게시글 삭제 UI까지 구현되었다는 뜻은 아닙니다. 채팅방이 연결된 게시글은 FK의 NO ACTION 때문에 삭제가 실패할 수 있습니다. 이미지 메타데이터·북마크의 CASCADE는 Storage 실제 파일을 제거하지 않습니다. 삭제 기능을 추가할 때는 관련 채팅 데이터 보존 정책과 파일 정리 순서를 먼저 검토합니다.

### 9-3. 북마크 삭제

```python
from views.mypage.bookmark import delete_bookmark

# 사용자가 해제를 요청한 경우에만 호출
success = delete_bookmark(item_id)
```

### 9-4. 채팅 삭제 및 회원 탈퇴

`chat_rooms`, `chats`에는 일반 사용자의 UPDATE/DELETE 정책이 없습니다. 메시지 삭제 예제를 일반 기능처럼 사용하지 않습니다.

`auth.py`의 `delete_user()`는 서버 관리자 권한으로 프로필을 탈퇴 상태로 변경하고(`is_deleted`, `deleted_at`, `탈퇴한 유저_<UUID 앞 8자리>`), 북마크를 삭제하며 Auth 계정을 Soft Delete합니다. 게시글과 채팅 기록은 유지합니다. 이 함수는 신뢰할 수 있는 로그인 사용자에 대한 탈퇴 처리에서만 호출해야 합니다. 관리자 권한 사용과 여러 요청의 부분 실패, 기존 발급 토큰의 잔여 유효기간에 유의합니다.

## 10. 자주 발생하는 오류

| 증상 | 확인할 사항 |
|---|---|
| `ModuleNotFoundError` | 저장소 루트, 가상환경, `pip install -r requirements.txt` 확인 |
| Supabase 연결 실패 | URL 및 키, Data API 권한, `lost_items` 존재 여부 확인 |
| 로그인 세션 없음 / 사용자 불일치 | 로그인 상태, access/refresh token, UUID 확인 후 재로그인 |
| `42501` 또는 RLS 오류 | 인증 사용자, GRANT, RLS의 소유자/참여자 조건 확인. service_role로 우회하지 않음 |
| `23503` FK 오류 | 참조 대상 게시글, 사용자, 채팅방 ID 존재 여부 및 삭제 관계 확인 |
| `23505` UNIQUE 오류 | 제출 UUID 재사용, 북마크/채팅방/이미지 중복 조건 확인 |
| `PGRST103` | 페이지 범위와 전체 건수 확인; 홈·마이페이지 공통 페이지 로더는 보정 재조회 |
| 컬럼 없음 (`chats.item_id`, `lost_items.submission_id`) | 최신 구축 문서와 실제 스키마 비교. 운영 DB에 신규 설치 SQL을 재실행하지 않음 |
| `NameError: get_signed_image_urls` | `util.py`의 함수 정의와 검색 화면 import 확인 |
| `TypeError: unexpected keyword argument 'image_url'` | `util.py`와 `item_card.py`의 호출·정의가 같은 버전인지 확인 |
| 사진 URL 생성 실패 | 경로, 버킷, Storage SELECT 정책, SDK 응답, URL 유효기간 확인 |
| OAuth 리디렉션 실패 | 로컬/배포 주소, 공급자 callback, Supabase redirect 허용 목록 및 secrets 확인 |

## 11. 팀원들이 기억해야 할 사항

### 11-1. 공통 함수 사용 기준

| 기능 | 사용 함수 및 모듈 |
|---|---|
| 인증 및 DB 연결 | `DB/database.py`의 `get_supabase_client()` |
| 홈·내 게시글 목록 | `util.py`의 `newest_items_query()`, `load_item_page()` |
| 검색 | `search_service.py`의 `search_items()` |
| 게시글 상세 및 이미지 전체 조회 | `util.py`의 `get_item_detail()`, `get_item_images()` |
| 대표 이미지 경로 및 URL 발급 | `util.py`의 `get_representative_image_path()`, `get_signed_image_urls()` |
| 단일 이미지 URL 발급 | `util.py`의 `get_signed_image_url()` |
| 이미지 업로드 | `util.py`의 `upload_item_image()`; 신규 등록 재시도는 `register.py`의 `save_submission_images()` |
| 게시글 카드 및 페이지 이동 | `util.py`의 `render_paginated_item_cards()`, `item_card.py`의 `render_item_card()` |
| 북마크 등록·확인·해제 | `bookmark.py`의 `register_bookmark()`, `is_bookmarked()`, `delete_bookmark()` |
| 채팅방 및 메시지 | `chat.py`의 `get_or_create_chat_room()`, `get_my_chat_rooms()`, `get_room_messages()`, `send_message()` |

목록 전용 대표 이미지 조회와 상세 화면의 전체 이미지 조회는 목적이 다릅니다. 삭제된 `get_first_item_images()` 및 `get_bookmarks()` 대신 관계형 조회와 페이지네이션을 사용합니다. 사용자 클라이언트 재사용, 컬럼 제한, 관계형 조회와 URL 일괄 생성은 기존 기능을 유지하며 네트워크 요청을 줄이기 위한 방식입니다.

### 11-2. 개발 원칙

- DB 조회는 필요한 컬럼, 조건, 정렬, 행 범위를 명시합니다. 목록에는 대표 이미지 한 장, 상세에는 필요한 전체 이미지를 사용합니다.
- 반복문에서 동일 종류의 Data API 또는 Storage API를 호출하기 전에 관계형 조회 및 일괄 처리를 검토합니다.
- 사용자별 인증 클라이언트와 민감한 데이터는 다른 사용자 세션과 공유하지 않습니다.
- 공통 기능은 `views/common/util.py` 및 기존 기능 모듈을 재사용하고 함수 정의와 호출부의 import 및 매개변수를 일치시킵니다.
- DB 제약, RLS 또는 GRANT를 변경하기 전에 팀과 합의하고 독립 개발 환경에서 검증합니다. 기능 동결 기간에는 신규 기능보다 오류 수정과 안정성 검증을 우선합니다.

### 11-3. 변경 후 검증 체크리스트

- [ ] 새 개발 프로젝트에서 최신 [database.md](database.md)의 설치 및 검증 절차 수행
- [ ] 이메일 로그인·회원가입, 로그아웃 및 로컬 OAuth 확인
- [ ] 게시글 등록 재시도 시 중복 방지 및 사진 저장 확인
- [ ] 홈, 검색, 마이페이지 목록과 페이지 이동 확인
- [ ] 이미지 없는 게시글 및 다중 이미지 게시글의 대표 이미지 확인
- [ ] 상세·수정 화면 전체 이미지 표시 및 저장 실패 처리 확인
- [ ] 북마크 등록·해제 및 중복 방지 확인
- [ ] 두 계정으로 채팅방 생성·재사용, 메시지 전송·갱신 및 비참여자 접근 제한 확인
- [ ] 다른 사용자 게시글 수정 제한 및 자기 프로필 조회 제한 확인
- [ ] 일괄 Signed URL 응답 및 부분 실패 처리 확인
- [ ] 배포 페이지 이메일 로그인·회원가입 및 `main` 반영 상태 확인

## 12. 참고 자료

- [Supabase 구축 가이드](database.md) — 프로젝트, 스키마, RLS, Storage 및 Auth 설정
- [PKNU Finder 저장소](https://github.com/chaeyun-pknu/pknu-finder)
- [main 브랜치](https://github.com/chaeyun-pknu/pknu-finder/tree/main)
- [Supabase Python API](https://supabase.com/docs/reference/python/introduction)
- [Select](https://supabase.com/docs/reference/python/select), [Range](https://supabase.com/docs/reference/python/range), [Upsert](https://supabase.com/docs/reference/python/upsert)
- [Auth 세션](https://supabase.com/docs/reference/python/auth-setsession)
- [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Storage 접근 제어](https://supabase.com/docs/guides/storage/security/access-control)
- [Create Signed URL](https://supabase.com/docs/reference/python/storage-from-createsignedurl), [Create Signed URLs](https://supabase.com/docs/reference/python/storage-from-createsignedurls)
- [Streamlit Session State](https://docs.streamlit.io/develop/api-reference/caching-and-state/st.session_state)
- [Streamlit Caching](https://docs.streamlit.io/develop/concepts/architecture/caching)

모든 예제는 권한을 가진 본인의 테스트 환경에서 검증한 뒤 적용하세요. 코드와 DB 구축 문서가 달라지는 경우 변경 사항을 함께 문서화합니다.
