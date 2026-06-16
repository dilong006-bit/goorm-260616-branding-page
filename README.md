# 임지홍 · 퍼스널 브랜딩 페이지

> **이슈를 지표로, 지표를 구조로, 구조를 성과로.**
> 데이터로 학습 경험을 설계하는 HRD 서비스 기획자, 임지홍의 퍼스널 브랜딩 웹페이지입니다.

**HTML / CSS / JS**로 구성되어 GitHub Pages에서 별도 빌드 없이 바로 동작합니다. (`index.html` · `style.css` · `main.js`)
디자인은 **Anthropic Light Theme**(따뜻한 아이보리 베이스 + 클레이/코럴 액센트)을 따릅니다.

---

## 🎯 페이지가 전하려는 한 문장

> *"데이터로 학습 경험을 구조화하고 성과로 증명하는 기획자"*

회사명에 종속되지 않는 범용 포지셔닝 위에, 본인의 방법론(**데이터 → 구조 → 성과**)을 정면에 둡니다.
데이터·운영·AI를 병렬로 나열하지 않고, **하나의 파이프라인(정의 → 구조화 → 자동화)** 으로 엮어 보여줍니다.

---

## 🧩 페이지 구성 (8개 섹션)

| # | 섹션 | 내용 |
|---|------|------|
| 1 | **Hero** | 포지셔닝 헤드라인 + `이슈 → 지표 → 구조 → 성과` 변환 파이프라인 + CTA |
| 2 | **How I Work** | 데이터(DEFINE) · 운영(STRUCTURE) · AI(AUTOMATE) 3단계 파이프라인 |
| 3 | **Experience** | KG에듀원 · NHN EDU · 교원그룹 · 천재교육 경력 4사 타임라인 |
| 4 | **Selected Work** | 원더버스 · 밀크T고등 · CLASS · RE:LIVE 대표 프로젝트 4개 (수치 강조) |
| 5 | **Recognition** | 장관상·교육박람회 등 수상·선정 4건 |
| 6 | **Capabilities** | 기획·데이터·AI 역량 + 학력·자격증·로드맵 (아코디언 접기) |
| 7 | **For your team** | 회사별로 갈아끼울 수 있는 맞춤 제안 슬롯 (3-Phase) |
| 8 | **Contact** | 이메일 · 전화 연락처 |

---

## 🎨 디자인 & 구현 특징

이번 프로젝트에서 적용한 핵심 작업입니다.

- **Anthropic Light Theme** — 따뜻한 아이보리 배경(`#F4F0E9`), 짙은 잉크 텍스트, 차분한 클레이/코럴 액센트.
- **두 가지 액센트 분리** — "지표·구조"에는 **기획 액센트(클레이)**, "성과"에는 **데이터/성과 액센트(차분한 그린)** 를 적용해 방법론을 색으로 구분.
- **데이터 정체성** — 지표 수치·연도·라벨에 **모노스페이스 폰트(JetBrains Mono)** 를 일관 적용해 "데이터 기획자" 느낌을 시각화.
- **변환 파이프라인** — `이슈 → 지표 → 구조 → 성과` 4단계를 Hero 하단에 시각적 흐름으로 표현 (모바일에서는 2×2로 자동 reflow).
- **수치 강조** — `+30%`, `4.5/5.0` 등 성과 수치는 크고 또렷하게, 단위·설명은 작게.
- **정보 다이어트** — 학력·자격증·성장 로드맵 등 보조 정보는 아코디언으로 접어 첫 화면을 핵심에 집중.
- **모션** — 스크롤 시 부드러운 fade-up reveal (IntersectionObserver), `prefers-reduced-motion` 존중.
- **접근성 & 반응형** — 모바일까지 대응, 키보드 포커스 표시, 시맨틱 HTML, `mailto:`·`tel:` 링크.
- **무의존 배포** — 외부 라이브러리 없이 폰트 CDN(Pretendard, JetBrains Mono)만 사용.

---

## 📁 파일 구조

```
goorm-260616-branding-page/
├── index.html      # 페이지 마크업 (시맨틱 구조, style.css·main.js 링크)
├── style.css       # Anthropic Light Theme 디자인 토큰 + 전체 스타일
├── main.js         # 스크롤 reveal · 네비게이션 동작 (의존성 없음)
└── README.md       # 이 문서
```

---

## 🚀 GitHub Pages 배포

1. 이 폴더를 GitHub 레포지토리로 푸시합니다.
   ```bash
   git init
   git add .
   git commit -m "Add personal branding page"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/<REPO>.git
   git push -u origin main
   ```
2. GitHub 레포 → **Settings → Pages** 이동
3. **Build and deployment → Source**를 `Deploy from a branch`로 설정
4. Branch를 `main` / `/ (root)`로 지정 후 **Save**
5. 1~2분 뒤 `https://<USERNAME>.github.io/<REPO>/` 에서 확인

### 로컬 미리보기

```bash
python -m http.server 8000   # http://localhost:8000
```

또는 `index.html`을 브라우저로 바로 열어도 됩니다.

---

## ✏️ 콘텐츠 수정 가이드

| 수정 대상 | 위치 |
|-----------|------|
| **맞춤 제안 슬롯** (지원 회사별 문구 교체) | `#team` 섹션의 헤드라인·PHASE 문구 |
| **연락처** | `#contact` 섹션의 `mailto:` / `tel:` href 및 표시 텍스트 |
| **색상 토큰** | `style.css` 상단 `:root` — `--clay`(기획), `--result`(성과) 등 |
| **경력 / 프로젝트** | `index.html`의 `#experience`, `#projects` 섹션 블록 |
| **스크롤 모션 동작** | `main.js` (IntersectionObserver 설정) |

---

## 🛠 기술 스택

- HTML5 (시맨틱 마크업)
- CSS3 (CSS 변수 기반 디자인 토큰, Grid/Flex 반응형)
- Vanilla JavaScript (IntersectionObserver 기반 reveal, 의존성 없음)
- Fonts: [Pretendard](https://github.com/orioncactus/pretendard), JetBrains Mono

---

*ⓒ 2026 임지홍 · jiHong Im — Personal branding page for GitHub Pages*
