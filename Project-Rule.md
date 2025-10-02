# 📋 프로젝트 컨벤션

## 📑 목차

1. [Git 컨벤션](#1-git-컨벤션)
   - [Commit Message](#11-commit-message)
   - [Branch 전략](#12-branch-전략)
2. [코딩 컨벤션](#2-코딩-컨벤션)
   - [기본 스타일](#21-기본-스타일)
   - [네이밍 규칙](#22-네이밍-규칙)
3. [TypeScript/JavaScript 컨벤션](#3-typescriptjavascript-컨벤션)
   - [변수/함수 선언](#31-변수함수-선언)
4. [API 파일](#4-api-파일)
   - [API 연동](#41-api-연동)

---

## 1. Git 컨벤션

### 1.1 Commit Message

커밋 메시지는 **타입: 설명** 형식으로 작성

#### 📌 커밋 타입

| 타입 | 설명 | 예시 |
|------|------|------|
| `init` | 프로젝트 초기 설정 | `init: 프로젝트 세팅 완료` |
| `feat` | 새로운 기능 추가 | `feat: 챌린지 생성 페이지 추가` |
| `fix` | 버그 수정 | `fix: 로그인 버튼 클릭 오류 해결` |
| `style` | UI/CSS 변경 (코드 동작 변경 포함) | `style: 메인 페이지 레이아웃 수정` |
| `refactor` | 코드 리팩터링 | `refactor: 챌린지 카드 컴포넌트 분리` |
| `docs` | 문서 수정 (README, 주석 등) | `docs: API 명세 문서 작성` |
| `test` | 테스트 코드 추가/수정 | `test: 챌린지 생성 유닛 테스트 추가` |
| `chore` | 빌드/설정 관련 작업 | `chore: next.config.js PWA 설정` |
| `ci` | CI/CD 관련 작업 | `ci: Vercel 배포 스크립트 추가` |
| `perf` | 성능 개선 | `perf: 이미지 레이지 로딩 적용` |
| `remove` | 파일/코드 삭제 | `remove: 미사용 컴포넌트 삭제` |
| `rename` | 파일/폴더명 변경 | `rename: challenge-card → ChallengeCard` |
| `assets` | 에셋 추가 (이미지, 폰트 등) | `assets: 챌린지 아이콘 추가` |

#### ✍️ 작성 예시

```bash
# 기능 추가
feat: 챌린지 상세 페이지 구현

# 버그 수정
fix: 프로필 이미지 업로드 오류 해결

# 파일 삭제
remove: 로그인 페이지 파일 삭제

# 스타일 변경
style: 메인 페이지 반응형 디자인 적용
```

---

### 1.2 Branch 전략

#### 🌿 브랜치 타입

| 브랜치명 | 용도 | 예시 |
|----------|------|------|
| `main` | 🔒 **최종 배포 브랜치** (직접 작업 금지 🚫) | - |
| `develop` | 개발용 통합 브랜치 | - |
| `feature/기능명` | 기능 개발 브랜치 | `feature/challenge-create` |
| `hotfix/버그명` | 긴급 버그 수정 브랜치 | `hotfix/login-error` |
| `docs/문서명` | 문서 작성/관리 브랜치 | `docs/api-spec` |

#### 🔄 브랜치 워크플로우

```bash
main (배포)
↑
└── develop (개발 통합)
↑
├── feature/challenge-list
├── feature/user-profile
└── hotfix/image-upload-bug
```

#### 📝 브랜치 생성 예시

```bash
# 새 기능 개발
git checkout -b feature/challenge-feed

# 긴급 버그 수정
git checkout -b hotfix/auth-error

# 문서 작성
git checkout -b docs/readme-update
```

---

## 2. 코딩 컨벤션

### 2.1 기본 스타일

#### 📏 들여쓰기
- **2칸 들여쓰기** 사용

```tsx
function MyComponent() {
  return (
    <div>
      <h1>Title</h1>
    </div>
  );
}
```

#### 🪆 중첩(Nesting)
- 최대 **2depth** 까지만 허용

```scss
// ✅ Good
.card {
  .card-header {
    // 1depth
  }
}

// ❌ Bad
.card {
  .card-body {
    .card-content {
      .card-text {
        // 3depth 초과
      }
    }
  }
}
```

#### 📐 단위 사용
- **폰트**: `rem` 사용 (1rem = 16px)
- **간격**: `px`, `vw`, `vh` 상황에 맞게 사용
- **CSS 논리속성** 사용 지향
- **큰따옴표(`"`)** 사용 지향

```css
/* ✅ Good */
.text {
  font-size: 1rem;        /* 16px */
  margin-block-start: 16px;
  padding-inline: 1vw;
}

/* ❌ Bad */
.text {
  font-size: 16px;
  margin-top: 16px;
  padding-left: 10px;
  padding-right: 10px;
}
```

---

### 2.2 네이밍 규칙

| 대상 | 규칙 | 예시 |
|------|------|------|
| **파일명** | `kebab-case` | `challenge-card.tsx` |
| **이미지명** | `kebab-case` | `profile-icon.png` |
| **클래스명** | `camelCase` | `.challengeCard` |
| **컴포넌트명** | `PascalCase` | `ChallengeCard.tsx` |

```tsx
// ✅ Good
// 파일: challenge-card.tsx
export default function ChallengeCard() {
  return <div className="challengeCard">...</div>;
}

// ❌ Bad
// 파일: ChallengeCard.tsx
export default function challenge_card() {
  return <div className="challenge-card">...</div>;
}
```

---

## 3. TypeScript/JavaScript 컨벤션

### 3.1 변수/함수 선언

#### 📦 변수명
- **camelCase** 사용
- 의미 있는 이름 작성

```ts
// ✅ Good
const userName = "홍길동";
const challengeList = [];
const isPublic = true;

// ❌ Bad
const user_name = "홍길동";
const data = [];
const flag = true;
```

#### 🔧 함수명
- **camelCase** 사용
- **동사구**로 의미 있게 작성

```ts
// ✅ Good
function getChallengeList() { }
function updateUserProfile() { }
function handleSubmit() { }

// ❌ Bad
function list() { }
function user() { }
function submit() { }
```

#### 🔒 상수명
- **대문자 + SNAKE_CASE** 사용

```ts
// ✅ Good
const API_BASE_URL = "https://api.minomo.com";
const MAX_UPLOAD_SIZE = 5 * 1024 * 1024;
const DEFAULT_CATEGORY = "전체";

// ❌ Bad
const apiUrl = "https://api.minomo.com";
const maxSize = 5 * 1024 * 1024;
```

#### 📝 함수 선언 규칙

**1️⃣ 일반 함수: 함수 선언문 사용**

```ts
// ✅ Good
function fetchChallengeData() {
  // ...
}

// ❌ Bad
const fetchChallengeData = function() {
  // ...
};
```

**2️⃣ 콜백 함수: 화살표 함수 사용**

```ts
// ✅ Good
button.addEventListener('click', () => {
  console.log('클릭!');
});

array.map((item) => item.id);

// ❌ Bad
button.addEventListener('click', function() {
  console.log('클릭!');
});
```

---

## 4. API 파일

### 4.1 API 연동

#### 📂 API 파일 구조

`lib/api/` 폴더에 API 연동 파일을 모아 관리.

```bash
lib/
└── api/
    ├── challenges.ts    # 챌린지 관련 API
    ├── users.ts         # 사용자 관련 API
    ├── posts.ts         # 포스트 관련 API
    └── auth.ts          # 인증 관련 API
```

#### 📝 API 파일 예시

```ts
// lib/api/challenges.ts

import { createClient } from '@/lib/supabase/client';

/**
 * 챌린지 목록 조회
 * @param category - 카테고리 필터 (옵션)
 * @returns 챌린지 목록
 */
export async function fetchChallengeList(category?: string) {
  const supabase = createClient();
  
  let query = supabase
    .from('challenges')
    .select('*')
    .eq('is_public', true)
    .order('created_at', { ascending: false });

  if (category) {
    query = query.eq('category', category);
  }

  const { data, error } = await query;

  if (error) {
    throw new Error(`챌린지 목록 조회 실패: ${error.message}`);
  }

  return data;
}

/**
 * 챌린지 상세 조회
 * @param challengeId - 챌린지 ID
 * @returns 챌린지 상세 정보
 */
export async function fetchChallengeDetail(challengeId: string) {
  const supabase = createClient();

  const { data, error } = await supabase
    .from('challenges')
    .select(`
      *,
      creator:users!created_by_id(username, avatar_url),
      participants:challenge_participants(count)
    `)
    .eq('id', challengeId)
    .single();

  if (error) {
    throw new Error(`챌린지 상세 조회 실패: ${error.message}`);
  }

  return data;
}
```

#### 🔌 페이지에서 사용

```tsx
// app/challenge/page.tsx

import { fetchChallengeList } from '@/lib/api/challenges';

export default async function ChallengePage() {
  const challenges = await fetchChallengeList();

  return (
    <div>
      {challenges.map((challenge) => (
        <ChallengeCard key={challenge.id} challenge={challenge} />
      ))}
    </div>
  );
}
```

---

## 🔗 유용한 링크

- [Next.js 공식 문서](https://nextjs.org/docs)
- [Supabase 공식 문서](https://supabase.com/docs)
- [TypeScript 공식 문서](https://www.typescriptlang.org/docs)
- [Vercel 배포 가이드](https://vercel.com/docs)

---

> **💡 Tip**: 이 컨벤션은 팀의 합의에 따라 언제든 수정될 수 있습니다.  
> 개선 사항이 있다면 이슈를 생성하거나 팀원과 논의해주세요!