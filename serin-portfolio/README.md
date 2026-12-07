# 세린 포트폴리오 (1파일 HTML) — 호스팅·수정 안내

- 파일: `index.html` (외부 라이브러리·폰트 없음. `img/` 3장만 함께 두면 됩니다)
- 만든 날: 2026-12-07 · 초안 (하리 님 확인 전)
- 구조 참고: `research/x5b/wsrc.html`(@wsrncmrmmp 포트폴리오)의 **1파일·라이트/다크 토글·필터·카드·복사 버튼** 구조만 가져왔습니다. 문구·색·레이아웃은 새로 썼습니다.

## 올리는 법 (GitHub Pages)

1. 이 폴더(`products/serin-portfolio/`)를 저장소 루트로 쓰거나, `index.html`·`img/`를 기존 Pages 저장소의 하위 폴더에 넣습니다.
2. Settings → Pages → Branch `main` / `/`(또는 해당 폴더) 선택.
3. 주소가 `https://<계정>.github.io/<저장소>/` 로 나오면 그 주소를 X 프로필 링크에 넣습니다.
4. `prompt-studio` 저장소는 건드리지 않았습니다. 별도 저장소로 올리는 것을 권합니다.

## 고칠 곳

| 무엇 | 어디 |
|---|---|
| 무료 프롬프트 내용 | `index.html` 안 `<script>`의 `CARDS` 배열 (`krea` / `nai` / `how` / `verify`) |
| 상품 가격·링크 | `#shop` 섹션의 `.buy` 두 블록 |
| 사용 규칙 문구 | `#rules` 섹션 |
| 소개 문단 | `#about` 섹션 |
| 색·테마 | `<style>` 맨 위 `:root` / `html[data-theme="light"]` |

- 카드를 추가하려면 `CARDS`에 객체를 하나 더 넣으면 필터·복사·엔진 탭이 자동으로 붙습니다. `kind`는 `outfit` / `stage` / `tool` 중 하나(필터 버튼과 연결).
- 검증 표기는 **실제로 뽑아 본 범위만** 적으세요. 아직 안 뽑았으면 `실측 전` 그대로 둡니다.

## 검증 결과 (2026-12-07, Chromium 헤드리스)

- 콘솔 에러 0 · 페이지 에러 0 · 실패한 요청 0
- 카드 3장 렌더, 이미지 3장 로드(1024×1536 / 1024×1536 / 800×800), 가로 스크롤 없음(1440px·390px 모두)
- 다크 → 라이트 토글 동작, `localStorage`에 저장되어 새로고침 후에도 유지
- 필터: 전체 3 / 의상 1 / 무대 1 / 도구 1
- 엔진 탭: Krea 2 ↔ NAI V5 전환 시 본문 교체
- 복사: 클립보드 내용이 카드 본문과 **완전 일치**(636자), 라벨 `복사됨 ✓` 1.8초 후 복귀
- 전문 보기·쓰는 법 접기 동작, 스크롤 시 내비 고정, 앵커 이동 시 제목이 내비에 가리지 않음
- 모션 감소 설정·인쇄·JS 꺼짐에서도 내용이 보이도록 처리(`html:not(.js)`, `@media print`)

스크린샷: `browser/portfolio-hero-dark-2026-12-07.png`, `portfolio-full-dark-2026-12-07.png`, `portfolio-full-light-2026-12-07.png`, `portfolio-mobile-dark-2026-12-07.png`, `portfolio-mobile-full-2026-12-07.png`
