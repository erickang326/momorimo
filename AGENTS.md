# AGENTS.md

MOMORIMO(모모리모) — 탈모증상완화 기능성 올인원 샴푸 브랜드의 원페이지 마케팅 사이트(v4.0). 빌드 없이 순수 HTML/CSS/JS 로 된 정적 사이트다.

- 구성: `index.html`(21개 섹션) · `css/style.css`(CSS 변수 기반, 768px·480px 반응형) · `js/main.js`(GSAP 3.12.5 + ScrollTrigger, 섹션별 IIFE). GSAP 과 폰트(Outfit · Noto Sans KR)는 CDN 으로 불러온다.
- `img/origin/` 은 상세페이지 원본 이미지 21장이다. Product Showcase(`detail_05`) · Gift(`detail_11`) · POINT 02 배경(`detail_12`) · Model CTA 배경(`detail_15`)이 직접 참조하므로, 지우거나 이름을 바꾸면 그 섹션이 깨진다.
- `prefers-reduced-motion` 이면 모든 애니메이션을 완료 상태로 바로 보여 준다. 애니메이션을 추가할 때도 이 폴백에 넣는다.
- 로컬 확인: `index.html` 을 Live Server 등으로 연다. 설치·빌드 과정은 없다.
- 배포: Netlify 정적 호스팅. `master` 에 push 하면 자동 배포된다. 원격 `https://github.com/erickang326/momorimo.git`.
