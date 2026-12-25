# 27calc — 2027 생활계산기 (무료 웹툴·계산기 번들)

0원 투자 · 무료 호스팅 · **토스/삼쩜삼 스타일**(화이트 `#F9FAFB`/`#FFFFFF` + 토스 블루 `#3182F6`) UI · AI 일러스트 + 실시간 SVG 인포그래픽 · 애드센스 자리 + 공유 잠금해제 바이럴 루프 + 티스토리·Gumroad·피클 퍼널이 결합된 2027년 한국 생활/재테크 무료 웹 계산기 3종입니다. 모든 계산은 브라우저 안(순수 HTML/CSS/JS)에서만 처리되며 외부 유료 API·외부 폰트·CDN 요청이 0건입니다.

- 작성 기준일: 2026-12-25
- **라이브 사이트(단축 도메인): https://100sinida-droid.github.io/27calc/**
- **GitHub 저장소: https://github.com/100sinida-droid/27calc** (public · 계정 `100sinida-droid` / `100sinida@gmail.com` Google 로그인, `2027-life-calculators`에서 이름 변경)
- 배포 패키지: `webtools/2027-life-calculators-site.zip` (= `webtools/2027-life-calculators-github-pages.zip`, 동일 파일)

## 0. 배포 상태 (2026-12-25 리뉴얼)

| 항목 | 값 |
|---|---|
| 공개 주소 | **https://100sinida-droid.github.io/27calc/** (기존 `…github.io/2027-life-calculators/`는 이름 변경으로 404) |
| 저장소 | https://github.com/100sinida-droid/27calc (public) |
| Pages 소스 | **GitHub Actions** (Settings → Pages → Source: GitHub Actions) |
| 배포 파일 | 저장소 루트의 `2027-life-calculators-site.zip` (사이트 전체) |
| 워크플로 | `.github/workflows/pages.yml` — push 시 zip을 `_site`로 풀어 `actions/upload-pages-artifact@v3` → `actions/deploy-pages@v4` |
| URL 반영 | `js/config.js siteUrl`, `sitemap.xml`(4 URL), `robots.txt` 모두 `https://100sinida-droid.github.io/27calc` |
| Vercel | **시도하지 않음** — Vercel Hobby(무료)는 비상업 전용이라 애드센스·제휴 링크가 있는 이 사이트는 약관에 맞지 않아 GitHub Pages 단축 주소(`/27calc`)만 사용 |

### 사이트를 고칠 때 (업데이트 절차)
1. `webtools/2027-life-calculators/`의 해당 파일 수정 → `qa/verify.py` 재실행(102/102 유지 확인).
2. `webtools/2027-life-calculators-site.zip` 재생성(아래 「zip 만드는 법」) → GitHub 저장소 업로드 페이지(`/upload`)에서 같은 이름으로 교체 커밋 → Actions가 자동 재배포(약 25초).
3. 기준 숫자 변경은 README 8절의 상수 위치 참조. 2027년 공식 경곗값·보험료 상한이 발표되면 해당 상수와 “추정” 문구를 함께 갱신.

zip 만드는 법:
```bash
python3 - <<'EOF'
import zipfile
from pathlib import Path
root = Path("webtools/2027-life-calculators")
out = Path("webtools/2027-life-calculators-site.zip")
include = ["index.html","404.html","robots.txt","sitemap.xml","ads.txt",".nojekyll","README.md",
           "css/style.css","js/config.js","js/common.js","js/work-incentive.js","js/rental-return.js","js/welfare-scholarship.js",
           "tools/work-incentive.html","tools/rental-return.html","tools/welfare-scholarship.html",
           "assets/og-image.png","assets/favicon.svg",
           "assets/hero-hub.webp","assets/hero-work.webp","assets/hero-rental.webp","assets/hero-welfare.webp"]
with zipfile.ZipFile(out, "w", zipfile.ZIP_DEFLATED) as z:
    for f in include: z.write(root / f, f)
EOF
```

## 1. 디자인 리뉴얼 (2026-12-25)

- **토스·삼쩜삼 스타일**: 배경 `#F9FAFB`, 흰 카드 `#FFFFFF`(radius 24px), 포인트 토스 블루 `#3182F6`(`--blue`), 보조 그린 `#00B386`, 라운드 칩·큰 숫자(800 weight, -0.04em), 넉넉한 여백. 기존 크림·민트·골드 테마(`#2E8B6E`)는 CSS에서 제거.
- **텍스트 최소화 → 접이식 아코디언**: 긴 기준 설명·표·FAQ·상세 계산 내역은 모두 `<details class="acc">`(닫힘 기본)으로 숨김. 첫 화면에는 **입력 카드 + 큰 결과 숫자 + 실시간 게이지/비교 막대/스텝 바**만 노출. 결과 해설(`#xx-notes`)도 인포그래픽 아래에 배치.
- **AI 일러스트 4종**(무료 `images` 생성, 1200×675 WebP, 배경 순백 처리 + `mix-blend-mode: multiply`): `assets/hero-hub.webp`(계산기·동전·집·졸업모), `hero-work.webp`(지갑·영수증·달력), `hero-rental.webp`(건물·퍼센트·상승차트·열쇠), `hero-welfare.webp`(가족·학교·졸업모·방패). 허브 히어로 및 각 계산기 컴팩트 히어로에 배치.
- **허브 인포그래픽**: 계산기 3종 카드마다 인라인 SVG 미니 차트(가구별 최대 지급액 막대 / 분리과세 vs 종합과세 막대 / 국가장학금 가~마 스텝 바), 2027 핵심 숫자 6타일, 3단계 사용 흐름.
- **계산기별 실시간 시각 그래프** (입력 즉시 CSS transition으로 부드럽게 이동):
  - ① 근로장려금 — ① 내 소득 위치 게이지(점증/평탄/점감 구간 + 마커, 가구 유형에 따라 구간 폭 변경) ② 예상 지급액 vs 최대 막대 ③ 재산 구간 게이지(1.7억 50% / 2.4억 0원) ④ 가구 유형별 최대 지급액 막대(내 유형 강조) ⑤ 근로장려금+자녀장려금 구성 스택 바.
  - ② 임대수익률 — ① 수익률 3종 막대(월세/자기자본 세전/세후) ② 분리과세 vs 종합과세 막대 비교(유리한 쪽 강조, 2,000만 초과 시 분리과세 행 숨김) ③ 전세가율 게이지(70/100% 기준) ④ 세전 순수익 분배 스택 바(세후·세금·건보료).
  - ③ 복지·장학금 — ① 중위소득 대비 내 위치 게이지(50% 차상위·100%·300% 눈금) ② 급여별 선정기준 4개 막대 + 내 소득 세로선(대상/초과) ③ 국가장학금 가~마 스텝 바(내 구간 강조, 7인 이상은 차트 숨김).
- 기존 기능 모두 유지: 3종 계산 산식(2027 기준), 애드센스 슬롯 3개/페이지 + `ads.txt`, 공유 잠금해제 체크리스트(카카오톡/X/링크 복사 → blur 해제, `?share=1` 수신자 자동 해제, localStorage 저장), 티스토리/Gumroad/피클 초대 퍼널.

## 2. 계산기 3종

| # | 파일 | 내용 | 핵심 기준(2027년) |
|---|---|---|---|
| ① | `tools/work-incentive.html` | **근로장려금·자녀장려금 간편 진단기** — 가구 유형(단독/홑벌이/맞벌이)·부부합산 총급여·재산·부양자녀 수 → 예상 지급액, 점증/평탄/점감 구간, 재산 50% 요건, **9월 반기 신청 대상 여부**, 반기 선지급(35%) | 단독 2,600만·180만 / 홑벌이 3,700만·310만 / 맞벌이 5,200만·360만, 재산 2.4억 미만(1.7억↑ 50%), 자녀 1인당 50~100만 |
| ② | `tools/rental-return.html` | **임대수익률 & 세금·건보료 계산기** — 매입가·보증금·월세·대출금·비용·전세보증금·주택 수·등록 여부·건보 가입 유형 → 월세 수익률, 자기자본 수익률, 전세 전환 수익률, 분리과세(14%) vs 종합과세 비교, 직장인 보수 외 소득(2,000만 초과) 추가 건보료 | 건보 7.19% 동결·장기요양 13.90%, 분리과세 필요경비 50%(등록 60%)·공제 200만(등록 400만), 보수 외 소득 2,000만원 |
| ③ | `tools/welfare-scholarship.html` | **기초생활보장·국가장학금 지원구간 체크기** — 가구원 수(1~6인)·월 소득인정액·학교급 → 생계 32%·의료 40%·주거 48%·교육 50% 대상 여부와 생계급여 예상액, 국가장학금 가~마 구간(추정 경곗값)·Ⅰ유형 금액·다자녀 금액·학자금대출 안내 | 2027 기준 중위소득(1인 2,736,042 ~ 6인 9,129,201), 4인 생계 2,217,563원, Ⅰ유형 가 600·나 440·다 360·라 100만 |

공통: 모바일 우선 반응형(390px~), 시스템 폰트, 계산 자동 갱신(입력 이벤트), 입력 검증, `localStorage` 체크리스트 저장, 인쇄/PDF 저장(`window.print()`), FAQ·근거 표·면책 문구(아코디언).

## 3. 수익화·바이럴 구조 (유지)

- **애드센스 슬롯 자리 3개/페이지** — `<div class="ad-slot" data-ad-slot="top|mid|bottom"><!-- ADSENSE_SLOT -->…</div>`. `js/config.js`의 `adsenseClient`가 비어 있으면 점선 안내 박스로만 보이고 외부 스크립트를 불러오지 않습니다.
  - 승인 후: `js/config.js` → `adsenseClient: "ca-pub-7938956361770773"`, `adsenseSlots: { top: "광고단위ID", mid: "…", bottom: "…" }`. `js/common.js`가 `adsbygoogle.js`를 1회 로드하고 각 슬롯에 `<ins class="adsbygoogle" data-ad-format="auto" data-full-width-responsive="true">`를 만들어 push합니다.
  - `ads.txt`에 `google.com, pub-7938956361770773, DIRECT, f08c47fec0942fa0` (계정 100sinida@gmail.com).
- **공유 잠금해제 바이럴 루프** — 결과 화면의 `공유하면 상세 체크리스트가 열려요` 박스에서 카카오톡(Web Share API, 데스크톱은 링크 복사 폴백) / X(intent URL) / 링크 복사 중 하나를 하면 blur 처리된 체크리스트가 잠금 해제됩니다.
  - 공유 링크에는 `?share=1`이 붙고(공개 주소 `https://100sinida-droid.github.io/27calc/tools/…` 기준), 이 링크로 들어온 친구는 바로 잠금 해제 상태로 열립니다.
  - 해제 상태는 `localStorage`의 `wt_unlock_wi|rr|ws`, 체크박스 상태는 `wt_check_wi|rr|ws`.
- **하단 퍼널(모든 페이지)** — 티스토리 `daily-aiinfo.tistory.com` 관련 글 5개(`/13` 근로장려금, `/14` 기초생활보장, `/15` 국가장학금, `/11` 건강보험료, `/10` 부동산·전월세), Gumroad 무료 샘플팩($0) → 유료 3종($9.99: 2027 미니멀리스트 플래너, Big Trucks 색칠공부, Geometric Mandalas & Botanicals), 피클 초대 링크 `https://pickle.com/i/99Y4HZ9WRWMX`.
- **퍼널 링크 수정 시**: `js/config.js`는 참고용 설정이며, 페이지의 정적 링크는 각 HTML 파일 하단 `funnel`/`site-footer`에 직접 들어 있습니다(SEO를 위해 JS 렌더링 없이 정적 유지).

## 4. 폴더 구조

```
webtools/2027-life-calculators/
├── index.html                     # 허브(히어로 일러스트·계산기 3종 카드+미니차트·핵심 숫자·사용 흐름·아코디언·퍼널)
├── 404.html                       # GitHub Pages 404 (토스 스타일)
├── robots.txt · sitemap.xml       # 단축 주소 반영 (scripts/update_site_url.py)
├── ads.txt · .nojekyll
├── css/style.css                  # 토스 스타일 디자인 시스템 + 게이지·막대·스텝바·아코디언·인쇄 스타일
├── js/config.js                   # 사이트 URL(27calc)·애드센스·퍼널 링크 설정
├── js/common.js                   # 애드센스 슬롯 주입·공유 잠금해제·체크리스트 저장·토스트
├── js/work-incentive.js           # ① 계산 로직 + 결과 히어로 + #wi-viz 실시간 그래프
├── js/rental-return.js            # ② 계산 로직 + #rr-viz 실시간 그래프
├── js/welfare-scholarship.js      # ③ 계산 로직 + #ws-viz 실시간 그래프
├── tools/work-incentive.html      # ① 페이지
├── tools/rental-return.html       # ② 페이지
├── tools/welfare-scholarship.html # ③ 페이지
├── assets/og-image.png (1200×630, 토스 스타일) · favicon.svg · _make_og.py
├── assets/hero-hub.webp · hero-work.webp · hero-rental.webp · hero-welfare.webp  # AI 일러스트(1200×675)
├── assets/hero-*.png              # 원본(배포 zip 미포함)
├── scripts/update_site_url.py     # 배포 주소 → config.js·sitemap·robots 반영
└── qa/verify.py · verify_live.py · qa-report*.json · screenshots/   # 헤드리스 Chromium 검증(로컬·라이브)
```

## 5. 로컬에서 열기

```bash
cd webtools/2027-life-calculators
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080/index.html
```

## 6. 배포 — GitHub Pages (단축 저장소 `27calc`)

- 저장소 `100sinida-droid/27calc` (기존 `2027-life-calculators`에서 이름 변경, public) · 배포 주소 **https://100sinida-droid.github.io/27calc/**.
- 워크플로 `.github/workflows/pages.yml`이 `2027-life-calculators-site.zip`을 풀어 GitHub Pages로 배포합니다(파일명은 저장소 이름과 무관하게 유지).
- `gh` CLI 토큰은 여전히 무효(403)라 **브라우저 GitHub 로그인 상태**로 업로드합니다.
- 배포 주소가 바뀌면 `python3 webtools/2027-life-calculators/scripts/update_site_url.py https://100sinida-droid.github.io/27calc` 실행 → `config.js`·`sitemap.xml`·`robots.txt` 갱신 후 zip 재업로드.

### 배포 후 체크리스트
1. Google Search Console: 새 속성 `https://100sinida-droid.github.io/27calc/` 추가 → `sitemap.xml` 제출 → 4개 URL 색인 요청(구 주소 속성은 삭제/이전).
2. 애드센스: `ads.txt`가 `https://100sinida-droid.github.io/27calc/ads.txt`로 접근되는지 확인. "사이트" 목록의 주소도 새 주소로 등록/변경 필요.
3. 링크 점검: 하단 티스토리 `/11`~`/15` 글 발행 여부 확인.
4. 모바일 실기기에서 카카오톡 공유(Web Share API) → `?share=1` 링크로 친구 화면 잠금 해제 확인.

## 7. 2027년 계산 기준과 출처 (2026-12-25 확인)

**① 근로장려금·자녀장려금** — 조세특례제한법 일부개정(법률 제22152호, 2026-12-22 공포, 2027-01-01 시행), 국세청 보도참고(2026-12-17).
- 2027년 소득분: 단독 2,600만·180만(점증 400만 미만, 평탄 900만, 점감 900~2,600만) / 홑벌이 3,700만·310만(700·1,400) / 맞벌이 5,200만·360만(800·1,800).
- 점감 산식: 최대액 − (총급여 − 평탄 상한) × 최대액 ÷ (소득기준 − 평탄 상한).
- 재산: 2억 4,000만원 미만(부채 차감 없음), 1억 7,000만원 이상 50%. 자녀장려금: 18세 미만 부양자녀, 총소득 7,000만 미만, 1인당 50~100만원(홑벌이 2,100만·맞벌이 2,500만 미만 100만), 단독 제외, 자녀세액공제 차감.
- 일정: 2027.3.1~15(하반기분, 2026년 소득·종전 기준) / 5.1~31(정기, 종전) / 6.1~11.30(기한 후 95%) / **9.1~15(상반기분, 새 기준 첫 적용, 12.30까지 연간 산정액 35% 선지급)** / 2028.3·5월.
- **한계**: 실제 지급액은 시행령 산정표에 따름(계산기는 조문 산식 참고값). 2027년 3·5월 신청용 2026년 소득분 계산은 제공하지 않고 표로만 안내.

**② 임대수익률·세금·건보료** — 소득세법 제14조·제25조·제64조의2, 국세청 주택임대소득 안내·사례, 보건복지부 2027년 보험료율(2026-09-08)・장기요양보험료율(2026-10-30), 국민건강보험공단 보수 외 소득월액보험료 안내.
- 1주택 기준시가 12억 이하 월세 비과세 / 초과·2주택 월세 과세 / 3주택 이상(2주택은 보증금 12억 초과) 간주임대료.
- 연 수입 2,000만 이하: 분리과세(필요경비 50%, 등록 60%; 공제 200만/400만 — 다른 종합소득 2,000만 이하일 때; 14% + 지방세 10%) 또는 종합과세 선택. 2,000만 초과: 종합과세(6~45%).
- 종합과세 비교는 단순경비율 42.6% 가정, 근로소득공제·인적공제 150만/인·4대보험료 8.6% 가정으로 추정 과세표준 산출(실제와 차이 가능).
- 건보: 7.19% 동결, 장기요양 0.9994%(건보의 13.90%). 직장가입자 보수 외 소득 연 2,000만 초과분 ÷12 × 7.19% + 장기요양 13.90%, 본인 전액. 소득 반영: 사업·임대 100%. 2026년 상한 월 4,591,740원 적용(2027년 고시 전). 피부양자는 주택임대소득이 있으면 자격 상실.
- **한계**: 간주임대료·실제 경비·세액공제·감면(조특법 제96조 소형주택 등) 미반영, 지역가입자 재산보험료 별도. 참고용 시뮬레이션.

**③ 기초생활보장·국가장학금** — 보건복지부 고시 제2026-157호(2027 기준 중위소득, 1인 2,736,042 / 2인 4,480,645 / 3인 5,718,091 / 4인 6,929,885 / 5인 8,063,019 / 6인 9,129,201), 제4차 기초생활보장 종합계획, 한국장학재단 2027학년도 1학기 공지·지원구간 개편 안내(2026-11-23).
- 급여 비율: 생계 32%·의료 40%·주거 48%·교육 50%. 생계급여 = 선정기준 − 소득인정액. 교육활동지원비 초 51.3·중 71.4·고 94.5만원. 서울 기준임대료 1인 38.1만·4인 59.6만원.
- 국가장학금: 가(중위 70%↓, Ⅰ유형 600만·다자녀 610만) / 나(130%, 440·505) / 다(200%, 360·465) / 라(300%, 100·135) / 마(300%↑, 미지원). **2027년 공식 경곗값 미발표** → 2027 기준 중위소득 × 비율로 추정(2026년 4인 공식 경곗값과 같은 산출 방식임을 확인).
- 7인 이상 가구는 별도 고시 기준이 있어 계산하지 않고 안내만 표시.
- **한계**: 소득인정액은 사용자가 입력(복지로 모의계산 값). 부양의무자 기준·재산 환산·차상위 자격은 심사로 확정.

## 8. 검증 (헤드리스 Chromium 161)

`qa/verify.py` — 로컬 http 서버 + Playwright Chromium(헤드리스), 데스크톱 1280×900 / 모바일 390×844(DPR 2).

- **로컬 결과: 102/102 통과 · 콘솔 에러 0 · 페이지 에러 0 · 실패 요청 0** (`qa/qa-report.json`).
- **라이브(배포 URL) 결과: `qa/qa-report-live.json`** (`qa/verify_live.py`, 대상 `https://100sinida-droid.github.io/27calc/`).
- 검증 항목(요약):
  - 정적: `config.js` siteUrl·sitemap 4 URL·robots가 단축 도메인(`/27calc`), 히어로 WebP 4종·og-image 존재, CSS 토스 블루 테마(기존 `#2E8B6E` 제거), 외부 폰트/CDN 링크 0.
  - 디자인·인포그래픽: 허브 히어로 일러스트 로드, 계산기 카드 SVG 미니차트 3개, 사용 흐름 3단계, theme-color `#3182F6`, 긴 FAQ·기준 설명이 아코디언 닫힘 상태에선 안 보이고 열면 보임.
  - ① 계산: 홑벌이 2,800 → 121만 3,043원 / 맞벌이 2,800 → 254만 1,176원 / 맞벌이 1,600 → 360만원(평탄) / 맞벌이 6,000 → 소득기준 초과 0원 / 재산 2억 → 50%(180만) / 재산 2.5억 → 0원 / 홑벌이 2,000·자녀 2 → 자녀장려금 200만(합계 429만 1,304원) / 사업소득 체크 해제 → 9월 반기 대상 아님 / 근로소득만 → 대상·35% 선지급.
    - 인포그래픽: 게이지 마커 53.8%(2,800/5,200), 구간 폭 점증 15.4%, 맞벌이 막대 강조, 지급액 막대 70.6%, 소득기준 초과 마커 over 표시.
  - ② 계산: 기본값(매입가 5억·보증금 5,000만·월세 150만·대출 2억@4%·비용 300만): 월세 수익률 3.50%, 자기자본 수익률 2.6%, 분리과세 14%가 종합과세(235만원)보다 유리 → 139만원 적용, 세후 자기자본 수익률 2.1%, 전세가율 64.0%, 전세 자기자본 수익률 0.6%. 월세 400만 → 연 4,800만 종합과세 + 추가 건보료 월 45,240원·장기요양 6,280원. 1주택 비과세 → 세금 0. 피부양자 → 자격 상실 경고.
    - 인포그래픽: 분리과세 59% vs 종합과세 100% 막대·유리한 쪽 강조, 수익률 막대 순서(월세>세전>세후), 전세가율 마커 53.3%(64/120), 2,000만 초과 시 분리과세 행 숨김·종합과세 100%, 임대료 변경 시 막대 증가.
  - ③ 계산: 4인 300만 → 생계 대상 아님·주거·교육급여 대상·가구간(Ⅰ유형 600만원)·중학생 교육활동지원비 71만 4,000원. 4인 100만 → 생계급여 1,217,563원. 1인 90만 → 생계 미대상·의료급여 대상. 4인 1,500만 → 라구간(100만). 4인 2,500만 → 마구간(미지원). 7인 이상 → 별도 고시 안내(차트 숨김).
    - 인포그래픽: 중위소득 위치 마커 12.4%(300만=중위 43.3%), 생계급여 막대 grey/미대상 → 100만이면 blue/대상, 100만에서 마커 왼쪽 이동, 1,500만 라구간·2,500만 마구간 스텝 강조.
  - 공유 잠금해제: 초기 잠김(blur) → 링크 복사로 해제 → 클립보드에 `https://100sinida-droid.github.io/27calc/tools/work-incentive.html?share=1` → 새로고침 유지 → 새 컨텍스트 `?share=1` 자동 해제 → 카카오톡(클립보드 폴백)·X 버튼 해제.
  - 레이아웃: 4개 페이지 데스크톱·모바일 가로 넘침 없음(`scrollWidth <= innerWidth`), 모바일 탭 타깃 36px 이상, 광고 슬롯 3개/페이지·`<!-- ADSENSE_SLOT -->` 마커, 티스토리·Gumroad·피클 링크.
- 스크린샷(`qa/screenshots/`): `01-index-desktop.png`, `02-work-incentive-desktop.png`, `03-rental-return-desktop.png`, `04-welfare-scholarship-desktop.png`, `mobile-*.png`(4장), `viewport-*-desktop.png` / `viewport-*-mobile.png`(첫 화면 1280×900·390×844), `live-*.png`.
- 재실행:
```bash
LD_LIBRARY_PATH=/workspace/tmp/pwlibs/root/usr/lib/x86_64-linux-gnu \
PLAYWRIGHT_BROWSERS_PATH=/workspace/.cache/ms-playwright TMPDIR=/workspace/tmp/pwdl \
python3 webtools/2027-life-calculators/qa/verify.py
```

## 9. 기준이 바뀌면 고칠 곳

- ① `js/work-incentive.js`의 `RULES`(소득기준·최대액·평탄 상한), 재산 기준 상수 `ASSET_HIGH/ASSET_MID/ASSET_SCALE`, `calcChild`의 7,000만·2,100만·2,500만.
- ② `js/rental-return.js`의 `RATE_SI`(7.19%)·`RATE_LTC_OF_SI`(13.90%)·`HEALTH_CAP_MONTHLY_SI`·`SIMPLE_EXPENSE_RATE`·`BRACKETS`(기본세율표), 분리과세 경비율 0.5/0.6·공제 200/400.
- ③ `js/welfare-scholarship.js`의 `MEDIAN`(2027 중위소득), `BENEFITS` 비율, `SCHOLAR` 구간 금액, `EDU_AMOUNT`, `RENT_SEOUL`.
- 2027년 공식 발표(학자금 경곗값, 건보 상한 등)가 나오면 해당 상수와 `README`·페이지의 "추정" 문구를 함께 갱신하세요.
