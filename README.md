# 쥬비랜드 랜딩 섹션

GitHub Pages: https://kimain1404-design.github.io/juviland/

| 섹션 | 폴더 | 배포 주소 | 라이브클래스 코드 |
|---|---|---|---|
| main-section01 – 글로벌 농업 인재 경력패스 | `main-section01/` | https://kimain1404-design.github.io/juviland/main-section01/ | `main-section01/main-section01-liveklass.html` |
| main-section04 – 6단계 경력 로드맵 | `main-section04/` | https://kimain1404-design.github.io/juviland/main-section04/ | `main-section04/main-section04-liveklass.html` |
| main-section05 – 더 나은 내일을 약속합니다 | `main-section05/` | https://kimain1404-design.github.io/juviland/main-section05/ | `main-section05/main-section05-liveklass.html` |

## 이름 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 폴더 | `main-sectionNN` | `main-section02/` |
| 페이지 | `index.html` (폴더 주소로 바로 열리도록 고정) | `main-section02/index.html` |
| 스타일·스크립트 | `main-sectionNN.css`, `main-sectionNN.js` | `main-section02.css` |
| 이미지 (pc·mob 공통) | `main-sectionNN-이름` | `main-section02-bg.jpg` |
| 이미지 (pc 전용) | `main-sectionNN(pc)-이름` | `main-section02(pc)-scene.webp` |
| 이미지 (mob 전용) | `main-sectionNN(mob)-이름` | `main-section02(mob)-scene.webp` |
| 라이브클래스 코드 | `main-sectionNN-liveklass.html` | `main-section02-liveklass.html` |
| 인수인계 문서 | `main-sectionNN-HANDOFF.md` | `main-section02-HANDOFF.md` |

- `(pc)`, `(mob)`는 피그마 프레임 이름 `main-sectionNN(pc)`, `main-sectionNN(mob)`과 맞춘 것입니다.
- 저장소 맨 위의 `.nojekyll`은 GitHub Pages가 파일을 그대로 보여주도록 하는 빈 파일입니다. 지우지 마세요.

## 검색 노출(SEO)

섹션들은 zuviland.com(라이브클래스) 안에 iframe으로 들어가기 때문에, 검색엔진 입장에서는 원래 `github.io` 주소의 페이지입니다. 그래서 다음처럼 맞춰 두었습니다.

- 모든 섹션 `index.html`에 `<meta name="robots" content="noindex, indexifembedded">`를 넣었습니다.
  - `noindex`: `kimain1404-design.github.io/...` 주소가 검색 결과에 따로 뜨지 않게 합니다 (zuviland.com과 같은 내용이 두 군데 뜨는 것 방지).
  - `indexifembedded`: zuviland.com에 iframe으로 삽입됐을 때는 그 내용을 zuviland.com 페이지의 내용으로 색인하게 합니다 (현재 Google만 지원).
  - 새 섹션을 만들 때도 `<head>`에 같은 줄을 넣어 주세요.
- 섹션마다 제목은 `h1`(section01) / `h2`·`h3`(나머지)로, 실제 글자로 들어가 있어 검색엔진이 읽을 수 있습니다. 문구를 이미지로 바꾸지 마세요.
- `seo-liveklass.html`: 라이브클래스에 붙여 넣는 회사 정보(구조화 데이터) 코드입니다. 화면에는 보이지 않습니다.

네이버는 iframe 안 내용을 바깥 페이지 내용으로 인정하지 않는 경우가 많습니다. 네이버 노출은 라이브클래스의 SEO 설정(제목·설명·대표 이미지)과 네이버 서치어드바이저 사이트 등록이 중심입니다.
