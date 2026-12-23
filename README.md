# 루프사인 원페이지 사이트 (`loopsign-landing/`)

의존성 없는 정적 사이트입니다. 폴더를 그대로 올리면 동작합니다.

```
loopsign-landing/
├─ index.html      # 사이트 본문 (HTML + CSS + 소량의 JS 인라인)
├─ robots.txt      # 검색·AI 크롤러 허용 + sitemap 위치
├─ sitemap.xml     # 단일 URL 사이트맵
├─ SOURCES.md      # 사진 출처표 (사진 ↔ 블로그 글 1:1)
└─ assets/
   ├─ hero.jpg                 # 히어로 슬라이드 1 (충남 서산 모모치과 야간 점등)
   ├─ work-*.jpg (13장)        # 포트폴리오 카드 (시공 사례) — 그중 4장은 히어로 슬라이드 2~5에도 사용
   ├─ branding-*.jpg (6장)     # 포트폴리오 카드 (브랜딩·로고 — 로고 디자인·적용 시안)
   ├─ story-*.jpg (4장)        # 현장 스토리 카드 (모모치과 포함)
   ├─ compare-*.jpg (4장)      # 시안↔실제 시공 비교 (하나부동산·모모치과)
   ├─ craft-*.jpg (4장)        # 소재·마감 쇼케이스 (스텐·후광·아크릴·네온)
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
   - `index.html` 의 `<link rel="canonical">`, `<meta property="og:image">`, `<meta property="og:url">`, `twitter:image`, JSON-LD 의 `url`·`image`
   - `sitemap.xml` 의 `<loc>`
   - `robots.txt` 의 `Sitemap:` 줄
3. 배포 주소(`https://loopsign.pages.dev/`)로 접속해 이미지가 모두 보이는지 확인합니다.
   (다른 호스팅 — Netlify, Vercel, 카페24·가비아 웹호스팅 — 에도 폴더를 그대로 올리면 동작합니다.)

## 확인이 끝난 항목 (2026-12-18 기준)

- 페이지 구성: 01 루프사인의 기준(+시안↔시공 비교) · 02 시공 사례(간판·사인 시공 13건) · 03 브랜딩 · 로고 디자인(6건 별도 섹션, `#branding`) · 04 현장 스토리 · 05 소재와 마감 · 06 프로세스(6단계) · 07 시공 지역·주문제작 기준(핵심 시공 지역, 견적을 결정하는 다섯 가지 기준, 크몽 고객 후기 4.9·리뷰 12건, 당일 가견적 안내) · 08 FAQ · 09 문의(사진 1장 당일 가견적 안내 + 준비 체크리스트).
- 히어로 대표 시공 사례 슬라이드 5장(모모치과 → 하나부동산 → 탄탄필라테스 → 찐하오마라탕 → AZWELL): 4.5초 간격 자동 크로스페이드, 하단 캡션(매장명·지역·업종/간판) 연동, 좌우 버튼·도트·`1 / 5` 카운터, 호버/포커스 시 일시 정지, 모바일 좌우 스와이프, `prefers-reduced-motion` 시 자동 전환 정지. (기존 `work-*.jpg` 4장을 재사용, 새 이미지 없음)
- 포트폴리오 카드 19개(시공 13 + 브랜딩·로고 6) + 현장 스토리 4개: 사진 1장 ↔ 블로그 글 1개로 정확히 대응, 모든 링크 `target="_blank" rel="noopener noreferrer"`. 시공 카드에는 `EXTERIOR / INTERIOR / LOGO WALL / WAYFINDING / NEON / FLEX SIGN / STANDING SIGN` 영문 태그를, 브랜딩 카드에는 `Branding` 태그를 붙였습니다. (2026-12-23) 맨 앞에 SENNE MAISON STUDIO 입간판(2026-12-21 블로그 글) 카드를 추가했습니다.
- 시공 사례 필터: 전체 · 입간판 · 부동산 · 병원·치과 · 필라테스·운동 · 카페·식당·펍 · 오피스·사무실 · 상가·안내 (시공 사례 13건 전용). 브랜딩·로고 사례 6건은 아래 별도 섹션(`03 — BRANDING & LOGO`, `#branding`)으로 분리했고, 상단 메뉴에 `브랜딩·로고` 링크(`#branding`)를 추가했습니다. 안내 문구 “로고·브랜딩 디자인부터 간판까지, 한 흐름으로.” 띠는 브랜딩 섹션으로 옮겼습니다.
- 브랜딩·로고 사례 6건(로고 이미지 ↔ 블로그 글 1:1): 주온한의원(한의원) · FLORA 꽃집 · 가디언 동물병원 · 소울정신건강의학과(로고 제안 시안) · 모모치과 · 대진건설. 상세 출처는 `SOURCES.md`.
- 시안↔시공 비교 2건(하나부동산·모모치과)은 블로그 합성 컷을 분리해 실제 시안·실제 시공 사진만 사용했습니다.
- 헤더 로고·파비콘은 실제 루프사인 로고 이미지에서 제작(투명 PNG).
- 사업장 상세 주소·‘용인 기반’ 표현은 사이트에서 삭제(문의·푸터·JSON-LD 모두 지역 범위만 표기).
- 블로그 글 15개 URL 응답 200 확인.
- JSON-LD 4종(WebSite, LocalBusiness/ProfessionalService, Service, FAQPage) 파싱 정상, FAQ 10문항. FAQ 5번 문항은 `병·의원 간판도 제작하나요?`(JSON-LD FAQPage 동일).
- 섹션 구분선 정리: FAQ 상단 이중선 제거(`.faq`의 `border-top` 삭제 → `.section__head`의 `border-bottom` 1줄만 유지), 01~09 전 섹션 테두리 충돌 점검.
- 데스크톱 1440px / 모바일 390px 렌더 확인, 이미지 누락·콘솔 오류 없음.

## 문의 정보 (사이트에 반영된 값)

- 상호 루프사인 / 대표 안현수 / 사업자등록번호 142-13-02995
- 010-5967-8398 (전화·카카오톡 채널·네이버 블로그)
- loopsign26@naver.com
