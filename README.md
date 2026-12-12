# 감정 일기 — React + Supabase

하루의 감정과 생각을 기록하는 반응형 감정 일기 웹앱입니다.
Vite와 React로 화면을 만들고, Supabase `diaries` 테이블에 일기를 저장합니다.

## 주요 기능

- 감정 5종 선택: 기쁨(`joy`), 평온(`calm`), 슬픔(`sad`), 화남(`angry`), 불안(`anxious`)
- 일기 본문 작성 및 저장
- 작성일시 기준 최신순 목록 표시
- 전체 보기 및 감정별 필터
- 일기 삭제
- 조회·저장·삭제 중 상태와 오류 안내
- 모바일과 데스크톱에 대응하는 반응형 카드 디자인
- 저장·삭제 후 목록을 다시 조회하는 기본 CRUD 방식

Supabase Realtime 웹소켓 구독은 사용하지 않습니다.

## 기술 스택

- React 19
- Vite 8
- Tailwind CSS 4
- `@supabase/supabase-js`
- Supabase Postgres

## 프로젝트 구조

```text
src/
├── api/
│   └── diaries.js       # diaries 테이블 조회·추가·삭제
├── lib/
│   └── supabase.js      # Supabase 클라이언트 단일 초기화
├── App.jsx              # 감정 일기 화면 및 상태 관리
├── index.css            # Tailwind CSS와 기본 스타일
└── main.jsx             # React 엔트리 포인트
```

Supabase 클라이언트는 `src/lib/supabase.js`에서만 생성합니다.
데이터베이스 요청 함수는 `src/api/diaries.js`에 분리했습니다.

## 데이터 저장 방식

Supabase 프로젝트의 `public.diaries` 테이블을 사용합니다.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| `id` | `bigint` | 자동 생성되는 기본 키 |
| `content` | `text` | 일기 본문 |
| `emotion` | `text` | `joy`, `calm`, `sad`, `angry`, `anxious` 중 하나 |
| `created_at` | `timestamptz` | 작성 일시, 데이터베이스 기본값 |

조회는 `created_at` 내림차순으로 실행합니다.
일기 저장 또는 삭제가 성공하면 목록을 다시 조회해 서버의 최신 상태를 화면에 반영합니다.

### 이전 To-Do 앱의 localStorage와 차이

- 8주차 To-Do 앱은 브라우저의 `localStorage`에 데이터를 저장하므로 브라우저와 기기별로 기록이 분리됩니다.
- 이 감정 일기는 Supabase 중앙 데이터베이스에 저장됩니다.
- 같은 Supabase 프로젝트와 테이블을 사용하는 브라우저나 스마트폰에서 열면 동일한 기록을 확인할 수 있습니다.
- 다른 프로젝트의 환경변수를 사용하거나 데이터베이스 권한이 맞지 않으면 기록이 공유되지 않거나 조회가 실패할 수 있습니다.

## 환경변수 설정

프로젝트 루트에 `.env.local` 파일을 만들고 Supabase 프로젝트의 값을 입력합니다.

```env
VITE_SUPABASE_URL=https://xxxxxxxx.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxxxxxxx
```

`.env.example`의 형식을 참고할 수 있습니다.
`.env.local`은 `.gitignore`에 등록되어 Git 저장소에 커밋되지 않습니다.

## 로컬 실행

```bash
npm install
npm run dev
```

브라우저에서 Vite가 출력한 주소로 접속합니다.

## 검증 및 빌드

```bash
npm run lint
npm run build
npm run preview
```

`npm run build` 결과는 `dist` 폴더에 생성됩니다.

## 보안 및 Supabase 키 확인

### 환경변수와 브라우저 공개

- Supabase URL과 Publishable Key는 `.env.local`에 보관하고 Git에 올리지 않습니다.
- 하지만 Vite의 `VITE_` 환경변수는 빌드 결과에 포함되며 브라우저가 읽을 수 있습니다.
- 브라우저 개발자 도구의 Network 탭이나 배포된 JavaScript에서 URL과 Publishable Key를 확인할 수 있습니다.
- 따라서 Publishable Key는 비밀키가 아니며, 이 키 자체가 데이터를 보호하는 수단이 아닙니다.

### 데이터 보호의 핵심

실질적인 데이터 보호는 Supabase의 Row Level Security(RLS) 정책과 데이터베이스 권한에 의해 결정됩니다.
현재 학습용 설정이 `using (true)` 정책을 사용한다면, anon 사용자에게도 조회·추가·삭제가 허용됩니다.

이 설정은 다음 위험이 있습니다.

- 프로젝트 URL과 Publishable Key를 알고 있는 누구나 일기 데이터를 조회할 수 있습니다.
- 누구나 일기를 추가하거나 삭제할 수 있습니다.
- 사용자별 데이터 분리나 로그인 기반 소유권 확인이 없습니다.
- 실제 서비스에서는 인증 사용자만 자신의 데이터에 접근하도록 RLS 정책을 세분화해야 합니다.

배포 전에는 최소 권한 원칙에 따라 필요한 작업만 허용하고,
사용자 인증과 사용자별 RLS 정책을 적용해야 합니다.

## 구현 흐름

1. Copilot Plan 모드에서 화면·데이터·보안 요구사항을 정리했습니다.
2. Tailwind CSS와 Vite 플러그인을 설정했습니다.
3. `src/lib/supabase.js`에 Supabase 클라이언트 초기화를 구성했습니다.
4. `src/api/diaries.js`에 조회·추가·삭제 함수를 분리했습니다.
5. `src/App.jsx`에 감정 선택, 입력, 필터, 목록, 상태 처리를 구현했습니다.
6. 기본 Vite 예시 화면과 이미지 의존성을 제거했습니다.
7. 린트와 프로덕션 빌드로 검증했습니다.

## 배포 링크

- Netlify 배포 URL:
- GitHub Pages 배포 URL:

배포 후 위 링크를 채워 넣으면 됩니다.

## 커스터마이징

- Tailwind CSS를 이용해 모바일과 데스크톱 모두 대응하는 카드 레이아웃을 적용했습니다.
- 저장 중에는 중복 제출을 막고 버튼에 `저장 중...` 상태를 표시합니다.
- 삭제 중인 카드에만 `삭제 중...` 상태를 표시합니다.
- 조회 실패, 저장 실패, 삭제 실패를 화면의 오류 메시지로 안내합니다.
- 필터 결과가 없거나 전체 기록이 없을 때 친절한 빈 상태를 표시합니다.
