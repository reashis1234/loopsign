# 루프사인 원페이지 사이트 (`loopsign-landing/`)

의존성 없는 정적 사이트입니다. 폴더를 그대로 올리면 동작합니다.

```
loopsign-landing/
├─ index.html      # 사이트 본문 (HTML + CSS + 소량의 JS 인라인)
├─ robots.txt      # 검색·AI 크롤러 허용 + sitemap 위치
├─ sitemap.xml     # 단일 URL 사이트맵
├─ SOURCES.md      # 사진 출처표 (사진 ↔ 블로그 글 1:1)
└─ assets/
   ├─ hero.jpg                 # 히어로 (충남 서산 모모치과 야간 점등)
   ├─ work-*.jpg (12장)        # 포트폴리오 카드
   ├─ story-*.jpg (4장)        # 현장 스토리 카드 (모모치과 포함)
   ├─ logo.png                 # 실제 루프사인 로고 (헤더용, 투명 배경)
   ├─ favicon-32.png / favicon-48.png   # 파비콘 (로고의 무한대 심볼)
   └─ apple-touch-icon.png     # iOS 홈 화면 아이콘 (180×180)
```

## 배포 방법

두 곳에 배포되어 있습니다.

| 배포처 | 주소 | 올리는 방법 |
|---|---|---|
| Cloudflare Pages | **https://loopsign.pages.dev/** | dash.cloudflare.com → Workers & Pages → `loopsign` → Create deployment → 이 폴더를 zip으로 묶어 업로드 → Save and deploy |
| GitHub Pages | **https://reashis1234.github.io/loopsign/** | 이 저장소 `main` 브랜치에 push 하면 자동 반영 |

(저장소 `reashis1234/loopsign` · `main` 브랜치 루트)

1. `loopsign-landing/` 폴더 안의 파일을 저장소 루트에 올리면 그대로 배포됩니다.
2. 도메인을 바꿀 때는 아래 4곳의 URL 을 새 도메인으로 바꿉니다.
   - `index.html` 의 `<meta property="og:image">`, `<meta property="og:url">`, `twitter:image`, JSON-LD 의 `url`·`image`
   - `sitemap.xml` 의 `<loc>`
   - `robots.txt` 의 `Sitemap:` 줄
3. 배포 주소(`https://reashis1234.github.io/loopsign/`)로 접속해 이미지가 모두 보이는지 확인합니다.
   (다른 호스팅 — Netlify, Vercel, 카페24·가비아 웹호스팅 — 에도 폴더를 그대로 올리면 동작합니다.)

## 확인이 끝난 항목 (2026-12-17 기준)

- 포트폴리오 카드 12개 + 현장 스토리 4개: 사진 1장 ↔ 블로그 글 1개로 정확히 대응, 모든 링크 `target="_blank" rel="noopener noreferrer"`.
- 헤더 로고·파비콘은 실제 루프사인 로고 이미지에서 제작(투명 PNG).
- 사업장 상세 주소는 사이트에 표기하지 않음(문의·푸터·JSON-LD 모두 지역 단위까지만).
- 블로그 글 15개 URL 응답 200 확인.
- JSON-LD 2종(LocalBusiness/ProfessionalService, FAQPage) 파싱 정상.
- 데스크톱 1440px / 모바일 390px 렌더 확인, 이미지 누락·콘솔 오류 없음.

## 문의 정보 (사이트에 반영된 값)

- 상호 루프사인 / 대표 안현수 / 사업자등록번호 142-13-02995
- 010-5967-8398 (블로그·플레이스) · 0507-1310-8398 (네이버 플레이스)
- loopsign26@naver.com · 24시간 영업·연중무휴 (네이버 플레이스)
