# chzzk-donation-card

치지직(CHZZK) 스타일의 **플랫 단색 후원 카드 UI**를 순수 HTML/CSS와 직접 그린 벡터 아이콘(`치즈 v5.1` · `연속 후원 하단 불꽃`)으로 정리한 **MIT 라이선스** 오픈소스 템플릿입니다.

복잡한 프레임워크나 빌드 도구 없이, 파일 몇 개만으로 **채팅 오버레이 · 방송 위젯 · 웹앱** 어디에든 가볍게 가져다 붙일 수 있어요!

> 실제 치지직(CHZZK) 화면의 공개된 레이아웃·비율·색상 수치를 참고해, 원본 코드·이미지·유료 폰트를 복제하지 않고 최대한 비슷하게 직접 새로 구현한 **비공식 오픈소스 UI 템플릿**입니다.

<p align="center">
  <img src="./Donation%20card.png" alt="chzzk-donation-card 미리보기" width="560" />
</p>

---

## 왜 만들었나요?

치지직 관련 오버레이나 CSS를 만들다 보면 은근히 이런 부분이 귀찮고 막히곤 합니다.

- 공개된 통합 오버레이는 **무거운 프레임워크 + `AGPL-3.0`**이라 카드 UI만 가볍게 떼어 쓰기 부담스러움
- 디자인/CSS 저장소 중에는 **라이선스가 적혀 있지 않거나** 특정 외부 사이트에 종속된 경우가 많음
- `4K UHD` 확대 기준이라 일반 `1080p` 방송 화면에서는 비율을 다시 잡아야 함
- 유료 디스플레이 폰트 느낌을 무료 웹폰트로 자연스럽게 맞추려면 직접 하나씩 비교해 봐야 함

그래서 “**누구나 부담 없이 복사해서 바로 쓸 수 있는, 깔끔하고 정확한 `MIT` 후원 카드 기준 템플릿 하나쯤 있으면 좋겠다**”는 생각으로 만들었습니다.

---

## 어떤 과정으로 만들었나요?

### 1. 컬러 · 여백 · 라운드 기준 맞추기
실제 치지직 플랫 후원 카드의 레이아웃 수치(6단계 티어 색상, `8px` 모서리, `padding: 10px 12px`, 금액 알약 `min-height: 25px` · `border-radius: 13px`, 치즈 `18×18px`, 본문 `13.5px / 19.5px`, 자간 `-0.3px`)를 참고해 `:root` CSS 변수로 정리했습니다. 하드코딩 대신 변수만 바꾸면 원하는 색과 크기로 바로 커스터마이징할 수 있어요.

### 2. 무료 웹폰트 실측 비교 (`SIL OFL 1.1`)
- **기존 치지직 기준:** 닉네임·금액은 **`Sandoll Nemony2`**, 본문은 **`Pretendard Variable`**(`13px / 19px`, 자간 `-0.3px`) 조합을 사용합니다. 다만 **`Sandoll Nemony2`는 돈을 내고 라이선스를 사야 하는 유료 폰트**라서, 누구나 무료로 쓸 수 있는 이 템플릿에는 넣지 않았습니다.
- **닉네임:** `Sandoll Nemony2`를 대신해 묵직하고 깔끔한 디스플레이 느낌을 내려면 무료 웹폰트가 필요했고, 후보들을 실제 브라우저에서 나란히 띄워 비교해 **가장 유사한 느낌을 주는 `Paperlogy 8ExtraBold`**(`PaperlogyDisplay`, `font-weight: 800`, `letter-spacing: -0.55px`, `-webkit-font-smoothing: antialiased`)를 선택했습니다. 이전 `9Black`은 작은 크기에서 획이 뭉쳐 보여 한 단계 가벼운 `8ExtraBold`로 맞췄어요. (`donation-card.css` 안에 `@font-face`로 바로 내장되어 있어요!)
- **금액 알약 숫자 (`.cz-dono-pill`):** `12.5px` 작은 알약에서도 `0`·`8`·`6`의 구멍과 쉼표(`,`)가 또렷하게 읽히도록 **`Pretendard Variable 800` + `font-variant-numeric: tabular-nums`**를 씁니다. 모바일 공식 치지직 화면 캡처와도 결이 맞고, 폰트는 `--cz-font-amount` 변수 하나로 바꿀 수 있어요.
- **후원 메시지 본문:** 처음에는 기존 치지직 방식(`13px`대)을 그대로 따라가 보려 했지만, 실제로 띄워 보니 **오히려 기존 치지직의 방식이 가독성 면에서 더 안 좋았습니다.** 그래서 **작은 크기에서도 읽기 편하고 또렷한 `Pretendard Variable 700`**으로 굵기를 올려 조합했습니다.
- **연속후원 `N일`:** `Pretendard Variable 400`을 유지했습니다.
- **숫자 폭 정렬:** 금액 자릿수가 흔들리지 않도록 `font-variant-numeric: tabular-nums`를 적용했습니다.

### 3. 소프트 매트 치즈 벡터 아이콘 (`assets/cheese.svg` · v5.1)
원본 이미지를 복제·트레이싱하지 않고, 처음부터 베지어 곡선과 부드러운 그라데이션으로 직접 그린 **클린룸 자체 벡터**입니다.
- 과한 플라스틱 광택 대신 **플랫 후원 카드에 잘 녹아드는 소프트 매트 톤(`#FFE642` / `#FFD014`)**
- `18×18px` 실제 크기에서도 깨짐 없이 또렷한 **둥근 모서리 · 4개 구멍 · 밑면 홈 · 은은한 반짝임**

### 4. 연속 후원 UI & 하단 불꽃 띠 (`.is-streak`)
실시간 방송에서 보이는 **연속 후원 카드**를 선택형 클래스(`.is-streak`)로 분리해 넣었습니다.
- **오른쪽 `연속후원 N일`:** `13px / 15px`, `font-weight: 400`, 자간 `-0.3px`, `margin-left: auto`
- **하단 S자 불꽃 띠 (`323×18`):** 원본 이미지를 트레이싱하지 않은 자체 벡터로, **카드 폭이 `323px`이든 `420px`이든 양쪽 모서리에 틀어짐 없이 딱 붙는 단일 반응형 스트립**입니다.
- **레이어 순서:** `잔광(::after, z-index: 0)` → `불꽃 스트립(z-index: 1)` → `텍스트·금액(z-index: 2)`로 정리해, 불꽃이 잔광에 묻히지 않고 선명하게 살아납니다.
- **3탭 미리보기:** `index.html`에서 **`일반 UI` / `연속 후원` / `같이 보기`** 세 탭을 눌러 6단계 전체 티어를 따로 보거나 나란히 비교할 수 있어요!

### 5. 오픈소스 배포용 구조 정리
- HTML 안에 같은 `<svg>`를 여러 번 복붙하지 않고, **`<symbol>` 한 번 선언 후 `<use>`로 재사용**하도록 줄였습니다. 모든 인라인 `<svg>`에 `viewBox`를 직접 넣어 구형 OBS·Safari에서도 비율이 깨지지 않습니다.
- 개인 테스트 문구나 특정 채널 흔적을 모두 빼고 **중립 예시 문구**로 통일했습니다.
- **미리보기 편의 기능:** **`일반 UI` / `연속 후원` / `같이 보기` 3탭**, **`HTML` / `CSS 변수` / `JS 헬퍼` 코드 보기 + 원클릭 복사(`file://` 폴백 지원)**, **`323 / 420` 폭 전환**, **`배경 흰/검` 전환** 버튼을 바로 쓸 수 있습니다.

---

## 파일 구조

```text
chzzk-donation-card/
├── Donation card.png   # 6단계 티어 미리보기 스크린샷
├── index.html          # 일반 UI / 연속 후원 / 같이 보기 3탭 미리보기 (HTML·CSS·JS 스니펫 복사)
├── standalone.html     # 파일 하나만 더블클릭해도 열리는 단독 실행 버전 (CSS·SVG 내장)
├── donation-card.css   # 프로젝트에 바로 복붙해 쓰는 독립 스타일시트 (@font-face 포함)
├── assets/
│   ├── cheese.svg        # 72×72 소프트 매트 벡터 치즈 아이콘 (v5.1)
│   └── streak-flame.svg  # 323×18 연속 후원 하단 불꽃 띠 SVG
├── LICENSE             # MIT License
└── README.md
```

---

## 빠른 사용법

### 0. 공통 스타일시트 연결 (`Pretendard Variable` + `donation-card.css`)

```html
<link rel="stylesheet" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css" />
<link rel="stylesheet" href="./donation-card.css" />
```

> `Paperlogy 8ExtraBold`은 `donation-card.css` 안의 `@font-face`로 자동 로드됩니다. (오프라인·엄격한 CSP 환경에서는 `@font-face`의 `src`를 로컬 `.woff2` 경로로 바꿔 주세요.)

### 1. 일반 UI 카드 (`.cz-dono`)

클래스(`.cz-tier-violet`)와 `data-tier="violet"` 속성 **둘 다** 지원합니다.

```html
<article class="cz-dono" data-tier="violet">
  <div class="cz-dono-head">
    <span class="cz-dono-nick">익명의 후원자</span>
    <span class="cz-dono-tag">영상</span> <!-- 필요할 때만 추가 -->
  </div>
  <div class="cz-dono-msg">오늘 방송도 재밌게 보고 있어요!</div>
  <div class="cz-dono-foot">
    <div class="cz-dono-pill">
      <img class="cz-cheese-icon" src="./assets/cheese.svg" alt="" />
      1,000
    </div>
  </div>
</article>
```

### 2. 연속 후원 카드 (`.cz-dono.is-streak`)

`<article>`에 **`is-streak`** 클래스만 추가하고 하단 불꽃과 `연속후원 N일` 문구를 함께 넣어 주세요.

```html
<article class="cz-dono is-streak" data-tier="violet">
  <img class="cz-dono-flame-strip" src="./assets/streak-flame.svg" alt="" />
  <div class="cz-dono-head">
    <span class="cz-dono-nick">익명의 후원자</span>
  </div>
  <div class="cz-dono-msg">오늘 방송도 재밌게 보고 있어요!</div>
  <div class="cz-dono-foot">
    <div class="cz-dono-pill">
      <img class="cz-cheese-icon" src="./assets/cheese.svg" alt="" />
      1,000
    </div>
    <span class="cz-dono-streak">연속후원 2일</span>
  </div>
</article>
```

> 실시간 오버레이라면 `index.html`처럼 페이지 상단에 `<symbol id="icon-cheese">`와 `<symbol id="icon-streak-flame-strip">`을 한 번만 선언해 `<use>`로 불러오는 방식이 가장 가볍습니다.

---

## 개발자용 팁 (JavaScript 티어 자동 매핑)

```js
// 치지직 후원 금액 → 티어명 변환
function getChzzkTier(payAmount) {
  const n = Number(payAmount) || 0;
  if (n >= 100000) return 'brick';
  if (n >= 50000)  return 'camel';
  if (n >= 10000)  return 'green';
  if (n >= 5000)   return 'teal';
  if (n >= 1000)   return 'violet';
  return 'neutral';
}

// React / Vue / Vanilla JS 어디서든 편하게
// card.dataset.tier = getChzzkTier(extras.payAmount);
```

---

## 색상 티어 한눈에 보기

| 클래스 / `data-tier` | 색상 코드 | 흰 글씨 대비 (WCAG) | 예시 용도 |
| --- | --- | --- | --- |
| `.cz-tier-neutral` / `neutral` | `#838383` | `3.79:1` (큰 글씨 AA) | 500 치즈 미만 / 기본 |
| `.cz-tier-violet` / `violet` | `#574fa8` | `6.80:1` (AA 통과) | 1,000 치즈 |
| `.cz-tier-teal` / `teal` | `#2d7b8b` | `4.86:1` (AA 통과) | 5,000 치즈 / 영상 후원 |
| `.cz-tier-green` / `green` | `#23815a` | `4.82:1` (AA 통과) | 10,000 치즈 / 미션 후원 |
| `.cz-tier-camel` / `camel` | `#d18e3c` | `2.75:1` (AA 미달) | 50,000 치즈 |
| `.cz-tier-brick` / `brick` | `#c54952` | `4.72:1` (AA 통과) | 100,000 치즈 이상 |

> **가독성 참고:** `camel (#d18e3c · 2.75:1)`과 `neutral (#838383 · 3.79:1)` 배경 위 흰 글씨는 플랫폼 기본 톤을 따른 값이며, WCAG 일반 본문 권장 명암 대비(`4.5:1`)보다 낮습니다. 작은 화면이나 접근성이 중요한 환경에서는 배경을 조금 더 어둡게 조정해 사용하시는 것을 권장해요.

---

## 커스터마이징 팁

`donation-card.css` 상단의 `:root` 변수만 바꾸면 전체 카드 스타일을 한 번에 바꿀 수 있습니다.

```css
:root {
  --cz-radius: 8px;                          /* 모서리 둥글기 (더 둥글게 원하면 12px) */
  --cz-pad: 10px 12px;                       /* 카드 안쪽 여백 */
  --cz-gap: 4px;                             /* 닉네임·메시지·금액 간격 */
  --cz-streak-color: rgba(255,255,255,0.85); /* 연속후원 문구 색상 */
  --cz-pill-bg: rgba(0,0,0,0.18);            /* 치즈 금액 알약 배경 */
  --cz-pill-radius: 13px;                    /* 금액 알약 둥글기 */
  --cz-cheese-size: 18px;                    /* 치즈 아이콘 크기 */
  --cz-font-amount: var(--cz-font-body);     /* 금액 알약 숫자 폰트 (Pretendard Variable 800 + tabular-nums) */
}
```

> **옵션 팁:** PC 웹처럼 금액 숫자도 디스플레이 폰트로 쓰고 싶다면 `:root`에 `--cz-font-amount: var(--cz-font-display);` 한 줄만 바꾸거나, `.cz-dono-pill { font-family: var(--cz-font-display); }`를 추가하면 됩니다.

---

## 폰트 안내

아래 무료 웹폰트를 CDN에서 불러옵니다. 인터넷이 제한되거나 CSP가 엄격한 환경(일부 OBS 브라우저 소스 등)에서는 폰트 파일을 직접 내려받아 로컬 경로로 연결해 주세요.

- **Pretendard Variable** — SIL OFL 1.1 (`cdn.jsdelivr.net`) — 후원 본문 `700` · 금액 알약 숫자 `800` (`tabular-nums`) · 연속후원 `400`
- **Paperlogy 8ExtraBold** — SIL OFL 1.1 (`cdn.jsdelivr.net` / 눈누) — 닉네임 `PaperlogyDisplay` (`font-weight: 800`)

---

## 비공식 안내 (Disclaimer)

본 도구는 치지직(CHZZK)과 공식적으로 관련·제휴되어 있지 않습니다. 네이버, 치지직, CHZZK은 NAVER㈜의 등록상표이며, 상표·로고·배지 이미지의 권리는 해당 원저작자에게 있습니다. 본 도구를 사용하여 발생하는 결과에 대한 책임은 사용자에게 있으며, 소프트웨어는 “있는 그대로(AS IS)” 제공됩니다.

또한 본 저장소에는 실시간 WebSocket 수신기나 백엔드 코드가 포함되어 있지 않으며, 순수 프론트엔드 UI 템플릿으로 제공됩니다.

## 라이선스

이 프로젝트는 **[MIT License](./LICENSE)**를 따릅니다. (저장소 루트의 `LICENSE` 파일 참고)

- **가능한 것:** 개인·상업 프로젝트 사용, 코드 수정, 재배포, 오버레이·위젯에 포함
- **지켜 주실 것:** 코드나 배포본에 **저작권 표시와 `LICENSE` 문구**만 남겨 주세요
- **보증 안내:** 본 템플릿은 현 상태 그대로(“AS IS”) 제공되며, 사용 중 발생한 문제에 대한 법적 보증이나 책임은 지지 않습니다

> 포함된 외부 웹폰트(`Pretendard Variable`, `Paperlogy 8ExtraBold`)는 각 제작자의 **SIL OFL 1.1** 라이선스를 따릅니다.
>
> 의무는 아니지만, 이 템플릿이 도움이 되셨다면 저장소에 **별(★)**을 눌러 주시거나 이슈/댓글로 가볍게 감사 인사 한마디 남겨 주시면 큰 힘이 됩니다!

<details>
<summary>업데이트 내역 (눌러서 보기)</summary>

### v1.1.3 (2026-12-30)
**폰트 조합 정밀 조정 — 닉네임 `Paperlogy 8ExtraBold` · 금액 숫자 `Pretendard Variable 800`**
- **닉네임 (`PaperlogyDisplay`): `Paperlogy 9Black` → `Paperlogy 8ExtraBold` (`font-weight: 800`)** — 작은 `13.5px` 크기에서 `9Black`이 뭉쳐 보이던 획을 한 단계 가볍게 조정 (`-webkit-font-smoothing: antialiased` 유지)
- **금액 알약 (`.cz-dono-pill`): `Pretendard Variable 800` + `font-variant-numeric: tabular-nums`** — `12.5px` 알약에서 `0`·`8`·`6` 구멍과 쉼표 가독성 개선, 모바일 공식 치지직 화면과 결을 맞춤
- **금액 폰트 전환용 CSS 변수 `--cz-font-amount` 추가** (기본 `var(--cz-font-body)`) — `var(--cz-font-display)`로 바꾸면 PC 웹처럼 금액 숫자도 디스플레이 폰트로 표시
- **후원 본문 `Pretendard Variable 700` · 연속후원 `N일` `Pretendard Variable 400` 유지**
- **모든 파일 동기화:** `donation-card.css` · `index.html` · `standalone.html`(인라인 CSS · 코드 스니펫) 일괄 반영, 데모 헤더 제목(`h1`) 굵기도 `font-weight: 800`으로 통일
- **README 폰트 안내 갱신:** 닉네임 · 금액 숫자 · 본문 · 연속후원의 실제 적용 폰트와 옵션 팁 1줄 추가

### v1.1.2 (2026-12-28)
**외부 프로젝트 안전성 · 접근성 · CSP 개선**
- **`donation-card.css`에 `.cz-dono, .cz-dono * { box-sizing: border-box; }` 추가:** 전역 리셋이 없는 외부 프로젝트에 붙여도 카드가 가로로 `24px` 삐져나오지 않도록 수정
- **`fallbackCopy()`에 `try / catch / finally` 적용:** 엄격한 인앱 브라우저·iframe에서 `execCommand('copy')` 예외 발생 시에도 임시 `<textarea>`가 반드시 제거되고 실패 문구가 정상 표시되도록 보강
- **인라인 `onclick` 전면 제거 (`0개`):** 모든 버튼 이벤트를 `addEventListener`로 옮기고 `aria-pressed` / `aria-expanded` 상태 속성을 추가해 CSP 호환성과 접근성을 개선
- **`README.md` 색상표에 WCAG 명암비 실측 수치 공개:** `violet 6.80:1`, `teal 4.86:1`, `green 4.82:1`, `brick 4.72:1`, `neutral 3.79:1`, `camel 2.75:1`

### v1.1.1 (2026-12-28)
**버그 수정 · 개발자 편의성 개선**
- **`PaperlogyDisplay` `@font-face`를 `donation-card.css`로 이동:** 이제 `donation-card.css`만 연결해도 디스플레이 폰트가 정상 로드됩니다.
- **`README.md` 빠른 사용법에 `Pretendard Variable` `<link>` 추가:** 복붙 시 스크린샷과 다른 기본 폰트로 표시되던 문제 해결
- **인라인 `<svg>` `viewBox` 명시:** `index.html`·`standalone.html`의 치즈(`0 0 72 72`)·불꽃(`0 0 323 18`) `<svg>`에 `viewBox`를 직접 넣어 구형 OBS·Safari 비율 깨짐 방지
- **`file://` 환경 클립보드 복사 폴백 추가:** `standalone.html`을 로컬에서 더블클릭해 열어도 복사 버튼이 정상 동작 (`execCommand('copy')` + 실패 안내)
- **불꽃 ↔ 잔광 `z-index` 정리:** 잔광(`0`) → 불꽃(`1`) → 콘텐츠(`2`) 순서로 불꽃이 더 선명하게 보이도록 개선 (`object-fit: contain; object-position: bottom;` 추가)
- **개발자 기능 추가:** `data-tier="*"` 속성 선택자 지원, `--cz-pill-radius` / `--cz-cheese-size` CSS 변수 추가, `getChzzkTier(payAmount)` JS 헬퍼 스니펫, `코드 보기` 패널에 **`HTML` / `CSS 변수` / `JS 헬퍼`** 전환 탭 추가, `같이 보기` 탭에 `일반 UI` / `연속 후원` 캡션 표시

### v1.1.0 (2026-12-28)
**연속 후원 UI · 디자인 정밀 보정**
- **연속 후원 카드 (`.is-streak`) 추가:** 기존 일반 카드와 분리해, 필요한 경우에만 `.is-streak` 클래스를 붙여 쓸 수 있도록 설계했습니다.
- **연속 후원 문구 스펙 반영:** 하단 오른쪽에 `연속후원 N일` (`font-size: 13px`, `line-height: 15px`, `letter-spacing: -0.3px`, `font-weight: 400`, `color: rgba(255,255,255,0.85)`, `margin-left: auto`) 배치
- **하단 S자 불꽃 띠 SVG 독립 분리 (`assets/streak-flame.svg`):** 원본 이미지를 복제·트레이싱하지 않고 베지어 곡선으로 직접 그린 `323×18` 단일 반응형 스트립을 분리해, `<img>` 방식과 인라인 `<symbol>` 방식 모두 지원
- **모서리·잔광·혼합감 보정:** 카드 둥글기를 실측 `8px`로 조정(`--cz-radius` 변수로 `12px` 복귀 가능), 불꽃 투명도 `opacity: 0.9`, 양쪽 모서리 하단 `::after` `radial-gradient` 번짐 잔광(`rgba(242, 92, 58, 0.28)`) 추가로 배경색과 자연스럽게 녹아들게 개선
- **치즈 벡터 아이콘 개선 (`assets/cheese.svg` · v5.1):** 과한 광택과 딱딱한 하이라이트 줄·바닥 그림자를 덜어내고, 플랫 카드와 잘 어울리는 소프트 매트 톤(`#FFE642` / `#FFD014`)으로 정리 (`18×18px` 시인성 강화)
- **카드 레이아웃 수치 정밀화:** `padding: 10px 12px`(위아래 균일), 하단 줄 `padding-top: 5px` · `gap: 7px 15px` · `flex-wrap: wrap`, 금액 알약 `min-height: 25px` · `padding: 0 9px 0 7px` · `border-radius: 13px` · `column-gap: 2px`

**미리보기 · 사용성 개선 (`index.html`)**
- **3탭 보기 전환:** **`일반 UI` / `연속 후원` / `같이 보기`** 탭 추가로 6단계 전체 티어를 따로 보거나 한눈에 비교 가능
- **반응형 비교 레이아웃:** `같이 보기` 탭에서 PC(`>= 740px`)는 **양옆 2열**, 모바일·좁은 창(`< 740px`)은 **세로 1열**로 자동 전환 (`323 / 420` 폭 전환 연동)
- **HTML 코드 보기 & 원클릭 복사:** 현재 선택한 탭에 맞는 카드 HTML 스니펫을 펼치고 버튼 한 번으로 클립보드에 복사 가능
- **단독 실행 파일 추가 (`standalone.html`):** CSS·SVG를 모두 내장해, 압축 해제나 별도 파일 없이 `standalone.html` 하나만 더블클릭해도 바로 미리보기 가능

**문서 · 라이선스 정비**
- `README.md` 파일 구조·사용법·커스터마이징 변수·3탭/불꽃 SVG 설명 전면 보강
- 상표·비제휴·원저작자 권리 안내를 포함한 **비공식 면책 문구(Disclaimer)** 반영

### v1.0.0 (2026-12-27)
- **플랫 단색 후원 카드 6단계 티어 최초 공개:** `neutral (#838383)` · `violet (#574fa8)` · `teal (#2d7b8b)` · `green (#23815a)` · `camel (#d18e3c)` · `brick (#c54952)` 및 `:root` CSS 변수 구조
- **무료 웹폰트 실측 조합 적용:** 유료 폰트(`Sandoll Nemony2`)를 대체하는 `Paperlogy 9Black`(닉네임·금액) + 가독성을 개선한 `Pretendard Variable 700`(본문, `tabular-nums`)
- **초기 벡터 치즈 아이콘 & 오픈소스 패키징:** `<symbol>` 재사용 구조, 중립 예시 문구, `323 / 420` 폭·`배경 흰/검` 전환, `MIT License` 적용 및 `README.md` 공개

</details>

<details>
<summary>제작 비하인드 (눌러서 보기)</summary>

원래는 개인적으로 통합 채팅 오버레이 **`띄움 (ttiwoom)`**을 만들던 중에, 후원 카드가 자꾸 실제 느낌과 어긋나서 따로 떼어 내 다듬기 시작한 작업물입니다.

색상과 여백을 맞추고 무료 폰트도 직접 비교해 가며 손보다 보니, “이 정도면 혼자 쓰기 아깝고 다른 개발자분들도 편하게 가져다 쓸 수 있겠다” 싶어서 본문·코드에서 개인 흔적을 덜어 내고 **`MIT` 라이선스**로 공개하게 되었습니다.

</details>
