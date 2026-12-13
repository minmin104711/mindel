# MINDEL 포트폴리오 사이트 — 인수인계서

> 작성: 2026-12-13 · 다음 작업은 Claude Code에서 이어서 진행
> Claude Code에게: **이 파일을 먼저 끝까지 읽고** 작업을 시작해 주세요.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 사이트 | https://mindel.pages.dev |
| 저장소 | https://github.com/minmin104711/mindel (기본 브랜치 `main`) |
| 콘텐츠 관리 | Pages CMS — https://app.pagescms.org (`main` 브랜치를 읽고 씀) |
| 배포 | Cloudflare Pages (GitHub 연동). `main`에 push → 1~2분 뒤 자동 배포 |
| 미리보기 | `main` 외 브랜치에 push하면 `https://<브랜치명>.mindel.pages.dev` 자동 생성 |
| 스택 | Astro 5 (정적 빌드) + Pretendard 폰트 (npm `pretendard`) |
| 비용 | GitHub · Cloudflare Pages · Pages CMS 모두 무료 |
| 사용자용 안내서 | `작업물-올리는-방법.md` (CMS 사용법 — 기능 바꾸면 같이 고칠 것) |

### 사용자(소유자) 정보와 취향
- 표기 이름 **MINDEL**, 연락처 mindanderlion@gmail.com
- 디자이너. 웹 개발은 처음이라 **설명은 쉬운 한국어로**, 코드 주석도 한국어로 달아 둠
- 서체는 **Pretendard 고정** (다른 폰트 쓰지 않기)
- **거의 전부 블랙** 사이트를 원함 (예외: 모바일 소개 섹션만 흰 바탕)
- **모바일 위주**로 확인함. 화려하지 않게, 적당한 모션
- 작업물은 블로그 글 올리듯 CMS로 추가하는 방식을 유지해야 함 (코드 수정 없이 운영 가능해야 함)

---

## 2. 디자인 방향

레퍼런스: https://studiobold.co.kr/works 의 **레이아웃 구조**만 참고 (로고·문구·서체·이미지는 가져오지 않음).

### 메인 (`/`)
1. **위쪽 메뉴**: 왼쪽 SVG 로고 / 오른쪽 HOME · WORKS · CONTACT (WORKS에 마우스 올리면 종류 드롭다운)
   - 모바일: 왼쪽 ☰ 버튼, 로고 가운데, 메뉴는 왼쪽에서 슬라이드
2. **히어로(블랙)**: 민들레 선 그림 + 그려지는 모션 + 영문 큰 글씨 `Adapt. / Spread. / Thrive.` (굵기 800) + 작은 글씨 `MINDEL ARCHIVING`
   - 영문은 화면 폭을 거의 채우는 크기: 모바일 `25vw`(390px 화면에서 약 97px, 가장 긴 줄이 폭의 약 85%), PC `10.5vw` 최대 150px
   - 민들레 그림: 모바일은 히어로 높이의 46%로 줄여 그림 전체가 화면 폭 안에 들어오게 함 (사용자가 "너무 잘린다"고 해서 72% → 46%)
   - 모바일: **한 화면 가득** (`100svh - 헤더`)
   - PC: `88svh - 헤더`
   - 맨 아래 가운데 **SCROLL ↓** 안내 (회색 45%, 11/12px): 1.4초 뒤 나타나고, 화살표가 위아래로 천천히 움직이며 글씨가 살짝 깜빡임. 누르면 소개 섹션(`#next`)으로 부드럽게 이동 (헤더 높이만큼 보정)
3. **소개 섹션**: 타이포 위계 (studiobold 모바일 소개 화면 참고)
   - 작은 영문 라벨 `About Mindel` (회색, 600) → 큰 한글 타이틀 (보통 400 + `**굵게**` 800 섞기) → 본문 (`**굵게**` 700 강조)
   - 크기: 라벨 15/17px · 타이틀 34/52px · 본문 16/19px (모바일/PC), 간격 라벨→타이틀 22/28px, 타이틀→본문 44/56px
   - CMS에서 `**이렇게**` 감싸면 굵게 — `index.astro`의 `rich()`가 HTML을 이스케이프한 뒤 `<strong>`으로 바꿈
   - 모바일: **한 화면 가득 + 흰 바탕 + 검정 글씨**
   - PC: 블랙 바탕 그대로 (사용자는 모바일만 요청함 — PC도 흰 바탕으로 할지는 아직 안 물어봄)
4. **작업물(블랙)**: 가운데 정렬 종류 필터(ALL · BRANDING · PHOTO · PACKAGE · GRAPHIC · LOGO · WEB) → 정사각형 그리드 (필터 위 굵은 흰 선은 사용자 요청으로 삭제)
   - PC 3열 / 모바일 1열, 간격 10px
   - PC: 마우스 올리면 어두워지며 왼쪽 아래에 `클라이언트(없으면 종류 · 연도)` + 제목
   - 터치 기기: 글자가 항상 보임
5. **푸터**: 아주 살짝 밝은 검정(#0c0c0c) + 위 얇은 선, MINDEL / 이메일 / Copyright

### 상세 (`/works/<id>/`)
1. **상단 이미지 16:9** (화면 너비 가득, 최대 높이 = 화면 높이 - 헤더). CMS `banner`가 비면 썸네일(`cover`)을 16:9로 잘라서 보여줌
2. PC 2단 레이아웃 (왼쪽 1 : 오른쪽 1.9)
   - 오른쪽 위: 작은 글씨(클라이언트, 없으면 종류) → 제목 → 종류 태그 → 설명
   - 왼쪽: 정보 표 (스크롤 따라옴 / sticky) — Client · Category · Period · Contribution · Tools · Model (빈 칸은 숨김). **Year는 사용자 요청으로 상세에서 제거함** (정렬에만 사용)
   - 오른쪽: 상세 이미지들, **간격 없이** 세로로 이어 붙임
   - 모바일: 위 → 아래 한 줄 (제목 → 정보 표 → 이미지)
3. **OTHER PROJECTS**: 다음 순서 작업물 최대 10개, 옆으로 넘기는 정사각형 줄

### 색 (`src/styles/global.css`의 `:root`)
| 변수 | 값 | 용도 |
|---|---|---|
| `--bg` | `#000` | 배경 |
| `--fg` | `#fff` | 기본 글자 |
| `--text2` | 흰색 78% | 설명 글자 |
| `--muted` | 흰색 45% | 흐린 글자, 꺼진 필터 |
| `--line` / `--row` | 흰색 14% / 22% | 얇은 선 / 정보 표 줄 |
| `--rule` | `#fff` | 굵은 선 |
| `--footer` | `#0c0c0c` | 푸터 |
| `--chip` | 흰색 12% | 태그 배경 |
| `--ph` | `#111` | 이미지 로딩 전 자리 |

모바일 소개 섹션만 `#fff` 배경 / `#111` 글씨 / 본문 `#333` (`src/pages/index.astro`의 `@media (max-width: 767px)` 안).

### 크기 · 여백
- 반응형 기준: **768px**(PC 레이아웃 시작), 상세 2단은 **1024px**부터
- `--gutter`: 모바일 20px / PC 48px, `--max`: 1340px, `--header-h`: 모바일 64px / PC 70px
- 로고 높이: PC 34px / 모바일 28px

### 모션
- 히어로 글씨: 한 줄씩 아래에서 올라옴 (`.line`, `--i`로 순서)
- 스크롤 시 올라오기: `.reveal` + IntersectionObserver (`Base.astro`)
- 민들레 선: 새로 열거나 새로고침할 때만 그려짐, 같은 창에서 돌아오면 완성 상태 (`sessionStorage` `mindel-drawn`)
- 페이지 이동: `@view-transition`
- `prefers-reduced-motion`이면 전부 끔

---

## 3. 파일 구조

```
.pages.yml                    Pages CMS 설정 (CMS 칸 정의 — 스키마와 반드시 같이 수정)
작업물-올리는-방법.md          사용자용 CMS 안내서
HANDOFF.md                    이 문서
astro.config.mjs              site: https://mindel.pages.dev
public/favicon.svg
src/
  data/site.json              사이트 문구 (CMS "사이트 정보"에서 수정)
  content/works/*.md          작업물 (CMS "작업물"에서 추가 — 파일명은 작성 시각)
  assets/works/               작업물 이미지 (CMS 업로드 시 랜덤 파일명)
  assets/logo.svg             위쪽 메뉴 로고 (교체만 하면 반영)
  assets/hero-lines.svg       히어로 민들레 선 그림 (선은 Stroke여야 함)
  content.config.ts           작업물 스키마 (zod)
  categories.ts               종류 목록: CMS 한글명 ↔ 사이트 영문명 ↔ key
  lib.ts                      정렬 (작업기간 끝 날짜 기준 최신순)
  styles/global.css           색 변수, 공통 스타일, 모션
  layouts/Base.astro          head, 헤더(로고+메뉴), 푸터, reveal 스크립트
  components/Menu.astro       PC 메뉴 + 드롭다운 / 모바일 슬라이드 메뉴
  components/HeroLines.astro  민들레 SVG를 파싱해 선마다 그리는 애니메이션 생성
  pages/index.astro           메인 (히어로 / 소개 / 필터 / 그리드)
  pages/works/[slug].astro    상세
```

---

## 4. 데이터 (CMS 칸 ↔ 코드)

### 작업물 (`src/content/works/*.md` · 스키마 `content.config.ts`)
| 필드 | CMS 이름 | 필수 | 쓰이는 곳 |
|---|---|---|---|
| `title` | 제목 | O | 그리드 오버레이, 상세 제목, OTHER PROJECTS |
| `category` | 종류 (브랜딩/사진/패키지/그래픽/로고/웹) | O | 필터, 태그 (영문 변환은 `categories.ts`) |
| `year` | 연도 | O | 정렬 보조, 그리드 오버레이(클라이언트 없을 때). **상세에는 표시 안 함** |
| `client` | 클라이언트 | | 그리드 오버레이 작은 글씨, 상세 작은 글씨·정보 표 |
| `cover` | 썸네일 (1:1) | O | 메인 그리드, OTHER PROJECTS, 상단 이미지 대체 |
| `banner` | 상단 이미지 (16:9) | | 상세 맨 위. 빈 문자열/null은 `z.preprocess`로 undefined 처리 |
| `period` | 작업기간 | | 정보 표, **정렬 기준** (`lib.ts` `periodKey`) |
| `contribution` | 기여도 | | 정보 표 |
| `tools` | 사용툴 | | 정보 표 |
| `model` | 모델 | | 정보 표 (사진 작업) |
| `images` | 상세 이미지 (여러 장) | | 상세 오른쪽 |
| `description` | 짧은 설명 | | 상세 설명, meta description |

### 사이트 정보 (`src/data/site.json`)
| 필드 | CMS 이름 | 현재 값 |
|---|---|---|
| `intro` | 메인 큰 글씨 (줄바꿈=한 줄씩) | `Adapt.\nSpread.\nThrive.` |
| `subtitle` | 큰 글씨 아래 작은 글씨 | `Mindel Archiving` (대문자로 표시) |
| `aboutLabel` | 소개 작은 영문 | `About Mindel` |
| `aboutTitle` | 소개 타이틀 (`**굵게**` 가능) | `유연하게 스며들어,\n**경계 없이 확장되는\n디자인.**` |
| `about` | 소개 본문 (`**굵게**` 가능, 줄바꿈 그대로) | 민델(Mindel)은 **철저한 기획과 명쾌한 논리**를 토대로 … 디자인**을 완성합니다. (모바일 390px에서 한 줄에 들어가게 손으로 줄바꿈해 둠) |
| `email` | 이메일 | mindanderlion@gmail.com |

> **CMS 칸을 추가·변경할 때는 `.pages.yml` + `content.config.ts`(또는 `site.json`) + 사용하는 페이지 + `작업물-올리는-방법.md` 네 곳을 같이 고칠 것.**
> 스키마에서 필수로 만든 칸이 비면 빌드가 실패하고, 사이트는 마지막 성공 버전으로 남음.

---

## 5. 작업 방법

```bash
npm ci
npm run dev       # http://localhost:4321
npm run build     # dist/ 생성 — push 전에 꼭 성공 확인
```

- 확인은 **모바일(390px 안팎)과 PC(1440px)** 둘 다. 사용자는 모바일 위주로 봄
- 이미지가 lazy 로딩이라 전체 페이지 스크린샷은 끝까지 스크롤한 뒤 찍어야 이미지가 보임
- 배포 확인: push한 커밋의 GitHub check-run "Cloudflare Pages"가 success인지 확인
  (`gh api repos/minmin104711/mindel/commits/<sha>/check-runs`)
- 큰 변경은 별도 브랜치로 올려 `<브랜치>.mindel.pages.dev`에서 먼저 보여주고 합치는 방식을 사용자가 이해하고 있음
- **CMS도 `main`을 직접 수정함** → 작업 전 `git pull`로 최신 받기 (사용자가 CMS로 글을 올렸을 수 있음)
- 커밋 메시지는 한국어로 무엇을 바꿨는지 짧게

---

## 6. 오늘(2026-12-13) 작업 기록

| 커밋 | 내용 |
|---|---|
| `bce7a11` | studiobold식 레이아웃으로 전면 리뉴얼 (메뉴, 히어로, 소개, 필터, 3열 그리드, 상세 2단, OTHER PROJECTS, CMS 칸 추가: client·banner·about) |
| `8b317ef` | 화이트 → **블랙 베이스**로 변경 |
| `099eafc` | 소개를 타이틀/본문 두 칸으로 분리, 부제 `Mindel Archiving` |
| `ddd0530` | 메인 영문 `Adapt. Spread. Thrive.` + 굵기 800, 소개 문구 교체 |
| `38e3377` | 소개 타이틀 쉼표 뒤 줄바꿈 |
| `de18e2e` | 위쪽 메뉴 로고를 SVG(`src/assets/logo.svg`)로 교체 |
| `71c0310` | 모바일 히어로·소개 한 화면 가득 + 모바일 소개 흰 바탕, 상세 Year 제거, 썸네일 1:1 / 상단 이미지 16:9 분리 (상단 이미지가 상세 이미지 목록에 반복되던 것 제거) |

| `0e5427f` | 소개 타이포 위계(라벨/타이틀/본문, `**굵게**` 지원), 메인 영문 크게, 모바일 민들레 덜 잘리게, 이 인수인계서 추가 |
| (마지막) | 히어로 맨 아래 SCROLL ↓ 안내 + 모션 |

리뉴얼 전 상태는 `3a313ce` (돌아가야 하면 이 커밋 참고).

---

## 7. 남은 일 · 확인할 것

- [ ] **PC 소개 섹션도 흰 바탕으로 할지** 사용자에게 확인 (지금은 모바일만 흰 바탕)
- [ ] 모바일 히어로에서 민들레 그림이 큰 영문 뒤에 많이 가려짐 — 그림 위치를 글씨 위/아래로 옮길지 사용자 반응 확인
- [ ] 레퍼런스처럼 영문 한 단어만 다른 스타일(예: 얇게)로 섞을지 — 지금은 전부 800 (서체는 Pretendard 고정이라 이탤릭 세리프는 불가)
- [ ] 메인 그리드 오버레이에 연도(`Logo · 2024`)가 아직 보임 — 상세처럼 빼고 싶은지 확인
- [ ] 작업물이 아직 2개 (Snap, 빵이당 로고). 글로오리진 패키지 등 추가 예정
- [ ] 기존 작업물 2개에 `client`, `banner`(16:9) 채우기 — 빵이당 로고는 클라이언트 작업
- [ ] `redesign-studio` 브랜치는 `main`에 이미 합쳐져서 필요 없음 (지워도 됨, 사용자 확인 후)

## 8. 참고 · 주의

- 로고 SVG에 굵기 0.8의 아주 얇은 선이 있어 작은 크기에서는 거의 안 보임 (원본 그대로 표시 중). 선이 더 보여야 하면 `vector-effect: non-scaling-stroke` 같은 처리 검토
- 로고 SVG 안에 `stroke="black"` 선이 하나 있음 (흰 도형 위 물결선) — 의도된 것으로 보고 그대로 둠
- 히어로 민들레 선은 PC에서 그림 중심이 오른쪽(`CENTER {x:1260}`)이라 가운데 영문과 겹침 — 지금은 문제없다고 판단
- 이미지 가장자리 얇은 밝은 줄(피그마 내보내기)을 `clip-path: inset(1px)`로 가리고 있음
- 필터 상태는 `sessionStorage` `mindel-filter`에 저장 → 상세에서 돌아와도 유지. 메뉴의 종류 링크는 `/?type=<key>#works`
- 터치 기기 판별은 `@media (hover: none)`
- 사이트에 실명(김혜민)·회사명은 노출하지 않음 — 회사 겸업 규정 때문에 노출을 신경 쓰는 상황이니 추가하지 말 것
