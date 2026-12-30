# Afterglow · 디자인 시스템

[확정된 S01](index.html)의 [실제 스타일](style.css)을 기준으로 모든 화면이 이 문서의 공통 토큰과 컴포넌트를 사용한다. 화면별 정보 구조와 행동은 [structure.md](structure.md)를 따른다.

- **공통 기본값** · `:root`에 정의한다. GNB, 색상, 서체, 정보 위계, 맛 태그는 S01~S06에 동일하게 적용한다.
- **홈 전용** · `.home#a`와 그 하위 요소에만 적용한다. 로고의 전시 크기, 원목·대리석, 잔의 배치와 조명, 반사, 호버 연출을 포함한다.
- **화면별 규격** · [S02](S02-explore.html), [S03](S03-detail.html), [S04](S04-compare.html)의 구조와 전용 조작부에 필요한 치수를 명시한다. S05·S06은 공통 규칙을 상속하며 전용 화면 구성은 미확정이다.

CSS 예시는 신규 화면을 위한 참조 규격이다. 색은 HEX, 크기·간격은 px, 유동 배치는 계산식과 대표 크기를 병기한다. 패딩은 상하·좌우 순이며 크기는 테두리를 포함한다.

## 1. Design Principles · 디자인 원칙

홈은 잔의 실루엣을 먼저 보여준다. 관심을 보일 때만 이름과 감각 정보를 드러낸다. 조명으로 시선을 유도하고 잔의 위치와 크기는 고정한다.

후속 화면은 영문명, 한글 정보, 맛 표현의 순서를 활용한다. 데이터와 조작부에는 읽기 쉬운 고딕을 우선한다. 다음 기준으로 검토한다.

1. **제품을 먼저 식별한다.** 사진의 라벨과 이름에 배지나 조작부가 겹치면 장식부터 줄인다.
2. **경험과 측정값을 구분한다.** 맛의 강도, 개인 만족도, 응답 비율, 알코올 도수에 각각 척도와 단위를 붙인다. 강도가 높다고 더 좋은 제품처럼 강조하지 않는다.
3. **동등한 정보는 같은 무게로 보여준다.** S04 양쪽의 이미지 크기, 막대 길이와 색을 맞춘다. 차이는 수치와 문장으로 읽을 수 있어야 한다.
4. **상태를 색에만 맡기지 않는다.** 선택은 체크와 문구, 저장은 북마크 채움, 포커스는 외곽선으로 구분한다. 상태 전환 시 카드 크기와 정렬은 유지한다.

## 2. Color · 색상
기본 배경 위에서 본문·보조·강조 색을 역할별로 구분한다. 메뉴와 조작부, 그래프의 강조색은 같은 토큰을 참조한다.

```css
:root {
  --pa-bg: #100E0C;
  --pa-surface: #191614;
  --pa-raised: #24201C;
  --pa-text: #F3EFE8;
  --pa-muted: #CFC5B9;
  --pa-accent: #D2B994;
  --pa-divider: #3C3530;
  --pa-outline: #84796D;
  --pa-on-accent: var(--pa-bg);

  --pa-accent-hover: var(--pa-taste-ink);
  --pa-accent-pressed: var(--pa-muted);
  --pa-selected: var(--pa-taste-bg);
  --pa-clear: #00000000;
  --pa-focus: var(--pa-accent);
  --pa-disabled-bg: var(--pa-divider);
  --pa-disabled-text: var(--pa-muted);
  --pa-track: var(--pa-divider);
  --pa-fill: var(--pa-text);
  --pa-marker: var(--pa-accent);
  --pa-photo-bg: var(--pa-surface);
  --pa-overlay-bg: var(--pa-raised);
  --pa-scrim: #00000099; /* 검정, 불투명도 0.60 */
  --pa-display-edge: #F3EFE822;
  --pa-hint: #CFC5B9CF;
  --pa-drink-meta: #FFFFFF99;
  --pa-taste-ink: #F1DABD;
  --pa-taste-border: #DBB88955;
  --pa-taste-bg: #DBB8890D;
}
.home#a {
  --wall: #0C0907;
}
```

- 기본 글자는 `--pa-text`, 보조 설명은 `--pa-muted`를 쓴다. 샴페인 골드로 채운 버튼의 글자와 아이콘은 `--pa-on-accent`다.
- `--pa-divider`는 장식용이다. 조작부의 경계를 식별해야 하면 `--pa-outline`을 쓴다. 비활성 버튼은 전용 색과 disabled 속성을 함께 사용한다.
- 일반 문구 대비 4.5:1 이상, 필수 조작부 경계와 포커스 3:1 이상을 검토한다. 사진 위 문구는 최종 합성 결과로 재검사한다.

## 3. Typography · 서체와 숫자

Afterglow 로고, 영문 UI, 한국어 정보, 맛 표현을 구분한다. 로고의 서체 조합은 서비스 공통이며 대형 로고 크기는 홈에만 적용한다.

```css
:root {
  --pa-font-ui: "Pretendard", "Pretendard Variable", "Segoe UI", sans-serif;
  --pa-font-brand-en: "Cormorant Garamond", Baskerville, "Baskerville Old Face", Georgia, serif;
  --pa-weight-regular: 400;
  --pa-weight-medium: 500;
  --pa-weight-strong: 600;
  --pa-type-title: 600 32px/44px var(--pa-font-ui);
  --pa-type-section: 600 24px/34px var(--pa-font-ui);
  --pa-type-product: 600 18px/26px var(--pa-font-ui);
  --pa-type-body: 400 16px/26px var(--pa-font-ui);
  --pa-type-action: 500 16px/24px var(--pa-font-ui);
  --pa-type-label: 500 14px/20px var(--pa-font-ui);
  --pa-type-meta: 400 14px/22px var(--pa-font-ui);
  --pa-type-value: 600 24px/32px var(--pa-font-ui);

  --pa-font-english: "NewYork Personal", Georgia, serif;
  --pa-font-logo-em: "Cormorant Garamond", "Times New Roman", serif;
  --pa-type-nav: 400 13px/24px var(--pa-font-english);
  --pa-type-hint: 400 16px/22px var(--pa-font-english);
  --pa-type-drink: 400 26px/34px var(--pa-font-english);
  --pa-track-logo: -3px;
  --pa-track-nav: 1.6px;
  --pa-track-hint: 0.35px;
  --pa-font-kr: "Archive KR", var(--pa-font-ui);
  --pa-type-drink-meta: 400 13px/19px var(--pa-font-kr);
  --pa-type-taste: 600 15px/22px "MaruBuri Taste", var(--pa-font-kr);
}
.home#a {
  --pa-type-drink-compact: 400 24px/28px var(--pa-font-english);
  --pa-type-logo-en: 500 92px/98px var(--pa-font-brand-en);
}
```

로고의 After는 영문 브랜드 서체 500, glow는 `--pa-font-logo-em` 400 italic이다. NewYork은 메뉴·안내·영문 주류명에 쓴다. `Archive KR`은 로컬 Pretendard Regular·Medium, `MaruBuri Taste`는 [마루부리 SemiBold](MaruBuri-SemiBold.ttf) 600이다. NewYork PERSONAL USE는 CSS에 포함되어 있다. 배포 전 사용 범위를 확인한다. 로고 서체와 Pretendard는 설치 환경에 따라 대체 서체로 표시될 수 있다.

`font: var(--pa-type-body)`처럼 사용한다. 제목에는 한글 어절 단위 줄바꿈을 우선한다. 카드명은 두 줄 공간 52px까지 허용하고 긴 이름도 북마크를 밀지 않게 한다. 비교 수치는 `font-variant-numeric: tabular-nums`를 사용한다. 적합도는 높음·보통·낮음, 도수는 ‘도수 13.5%’, 제품 특성은 ‘4/5’, 집계는 ‘82%’처럼 구분한다.

## 4. Layout & Grid · 화면별 그리드

```css
:root {
  --pa-explore-max: 1220px;
  --pa-detail-max: 1120px;
  --pa-compare-max: 1180px;
  --pa-compare-axis: 130px;
  --pa-grid-row: 32px;
  --pa-grid-column: 22px;

  --pa-page-inset: 32px;
  --pa-detail-gap: 56px;
  --pa-nav-height: 72px;
  --pa-nav-gap: 56px;
  --pa-note-meta-gap: 6px;
  --pa-note-tag-gap: 16px;
  --pa-taste-gap: 7px;
  --pa-taste-pad: 4px 10px;
}
```

| 화면 | 1440px × 900px 기준 | 폭과 높이가 달라질 때 |
|---|---|---|
| S01 | 잔 바닥선 630px, 잔 중심 간격 약 177px, 7열 | 아래 반응형 규칙 적용. 바닥선은 대리석의 윗변과 구분한다. |
| S02 | 최대 1220px, 4열, 열 간격 22px, 행 간격 32px. 카드 폭 약 289px | 카드 폭은 남은 공간을 균등 분배한다. 현행 880px 이하에서는 2열이다. |
| S03 | 최대 1120px, 왼쪽 약 436px, 오른쪽 약 628px, 사이 56px. 종합 평가는 양쪽 열 전체 폭 | 좁아지면 기존 비율을 유지한다. 현행 900px 이하에서는 한 열이다. |
| S04 | 오버레이 최대 1180px, 본문 좌우 여백 약 59px, 중앙 축 130px, 좌우 동일 폭 | 최대 높이는 900px 화면에서 828px, 768px 화면에서 약 707px. 넘칠 때 내부 스크롤을 유지한다. |
중앙 정렬과 기존 유동 폭을 우선한다. 수치가 ‘약’으로 표시된 값은 해당 화면에서의 환산값이다. 검토 크기는 1366×768px, 1440×900px, 1920×1080px다.

### S01 반응형 규칙
최소 980×700px, 높이 100vh, 넘침 숨김. 일곱 잔은 같은 바닥선에 둔다. 가로 중앙에 놓인 선반 폭을 7등분한다. 아래 수치는 모니터 해상도가 아닌 브라우저 내부 표시 영역 기준이다.

```css
.home#a {
  --pa-home-min-width: 980px;
  --pa-home-min-height: 700px;
  --pa-shelf-width: min(86%, 138vh, 1360px);
  --pa-note-width: min(360px, 36vw);
  --pa-note-end-width: min(336px, 23vw);
  --pa-note-top: max(40px, 5vh);
  --pa-taste-height: 22px; /* 줄 높이 */
  --pa-meta-height: 19px;
  --note-title: var(--pa-type-drink);
  --bar-drop: 0px;
  --level: calc(70% + var(--bar-drop));
}
@media (min-width: 1440px) and (min-height: 901px) {
  .home#a { --bar-drop: clamp(0px, 105vh - 945px, 17.5vh); }
}
@media (min-width: 1440px) and (min-height: 1000px) {
  .home#a { --pa-note-top: 4.5vh; }
}
@media (min-width: 1440px) and (min-height: 1030px) {
  .home#a {
    --pa-note-top: 4.1vh;
    --note-title: var(--pa-type-drink-compact);
    --pa-note-meta-gap: 1px;
    --pa-meta-height: 17px;
    --pa-note-tag-gap: 6px;
    --pa-taste-pad: 2px 10px;
    --pa-taste-height: 20px;
  }
}
```

| 표시 영역 | 선반 폭 | 잔 바닥선 | 정보 상단 패딩 | 태그 높이 |
|---|---:|---:|---:|---:|
| 1366×768px | 약 1060px | 약 538px | 40px | 32px |
| 1440×900px | 약 1238px | 630px | 45px | 32px |
| 1920×1080px | 1360px | 945px | 약 44px | 26px |
바닥선이 내려갈 때 벽과 상판 배경의 아래쪽도 `calc(var(--bar-drop) / -0.7)`만큼 확장한다. 1920×1080px에서 한 줄 태그 아래 여백은 약 13px다. 긴 태그가 두 줄로 넘어가는 경우와 최소 크기 미만의 화면은 별도 검증이 필요하다.

## 5. Spacing · 간격

```css
:root {
  /* 4px 보정, 8px 기본 단위 */
  --pa-space-1: 4px;
  --pa-space-2: 8px;
  --pa-space-3: 12px;
  --pa-space-4: 16px;
  --pa-space-5: 20px;
  --pa-space-6: 24px;
  --pa-space-8: 32px;
  --pa-space-10: 40px;
  --pa-space-12: 48px;
  --pa-space-16: 64px;
  --pa-gap-icon: var(--pa-space-2);
  --pa-gap-fields: var(--pa-space-4);
  --pa-pad-panel: var(--pa-space-5);
  --pa-gap-section: var(--pa-space-8);
}
```

주류명과 메타 정보는 6px, 아이콘은 8px, 맛 태그는 7px, 사진과 설명은 12px, 폼 그룹은 16px, 패널 내부는 20px, 주요 섹션은 32px를 기본으로 한다. 22px 카드 간격처럼 현행 그리드에 필요한 예외는 해당 화면 토큰을 우선한다.


## 6. Border & Radius · 경계와 모서리
모서리 반경은 요소의 역할에 맞는 토큰을 사용한다.

```css
:root {
  --pa-line: 1px solid var(--pa-divider);
  --pa-control-line: 1px solid var(--pa-outline);
  --pa-active-line: 1px solid var(--pa-accent);
  --pa-focus-line: 2px solid var(--pa-focus);
  --pa-focus-offset: 3px;
  --pa-radius-photo: 4px;
  --pa-radius-tag: 6px;
  --pa-radius-control: 8px;
  --pa-radius-panel: 12px;
  --pa-radius-dialog: 16px;
}
```
구분선은 line, 입력·보조 버튼은 control-line, 선택은 active-line을 쓴다. 키보드 포커스는 기존 경계 바깥에 focus-line을 3px 띄워 그린다. 사진 위 조작부는 어두운 단색 바탕을 확보한다.

모든 맛 태그는 1px 실선과 6px 반경을 쓴다. 잔 링크의 키보드 포커스는 받침 아래 3px 강조선이다. 일반 조작부의 외곽선 규칙과 구분한다.

## 7. Shadow · 깊이

```css
:root {
  --pa-shadow-card: none;

  --pa-shadow-bar: 0px -6px 24px #00000033;
  --pa-shadow-tip: 0px 6px 18px #00000040;
  --pa-shadow-dialog: 0px 16px 48px #00000066;
  --pa-z-bar: 10;
  --pa-z-scrim: 20;
  --pa-z-dialog: 30;
  --pa-z-tip: 40;
}
```
일반 카드와 배너는 배경과 여백으로 구획한다. 하단 비교 바, 설명 팝업, 비교창에만 각각 bar, tip, dialog 그림자를 쓴다. 비교창 아래에 scrim을 한 번만 적용한다. 설명 팝업의 층 순서는 소속 화면 안에서만 유효하다.

 S01의 깊이는 접촉 그림자, 상판 반사, 조명으로 표현한다. 정보 영역에는 카드 그림자를 쓰지 않는다. 뒤부터 원목 사진(-5), 조명·하단 색 보정(-4), 배경 감광(-3), 선택 잔의 빛(-2), 잔·텍스트 순으로 합성한다. 이 순서는 홈 내부에서만 사용한다.

## 8. Components · 컴포넌트
아래 표에서 색·서체·모서리 이름은 공통 변수의 `--pa-`, `--pa-type-`, `--pa-radius-`를 각각 생략했다.

```css
:root {
  --pa-choice-height: 72px;
  --pa-food-height: 42px;
  --pa-card-photo-height: 222px;
  --pa-save-size: 36px;
  --pa-slot-min: 64px;
  --pa-detail-photo-height: 514px;
  --pa-context-photo-height: 568px;
  --pa-tip-gap: 6px;
  --pa-metric-gap: 5px;
  --pa-detail-bar: 9px;
  --pa-compare-bar: 11px;

  --pa-button-min: 48px;
  --pa-button-pad: var(--pa-space-3) var(--pa-space-6);
  --pa-tip-pad: var(--pa-space-3) var(--pa-space-4);
  --pa-tip-width: 288px;
  --pa-button-bg: var(--pa-accent);
  --pa-button-text: var(--pa-on-accent);
}
```

### 공통 컴포넌트

상단 메뉴는 Home · Explore · My Archive · Saved 순서다. 상세와 비교는 Explore 하위 화면으로 둔다. 일반 카드 제목은 product, 주류의 영문명은 drink를 사용한다. 읽기 전용 태그와 설명형 태그는 같은 기본 스타일을 공유한다.

```css
.pa-nav {
  display: flex;
  justify-content: center;
  height: var(--pa-nav-height);
  gap: var(--pa-nav-gap);
  border-bottom: 1px solid var(--pa-display-edge);
}
.pa-nav a {
  display: grid;
  align-items: center;
  font: var(--pa-type-nav);
  letter-spacing: var(--pa-track-nav);
  text-transform: uppercase;
  text-decoration: none;
  color: var(--pa-muted);
}
.pa-nav [aria-current] {
  color: var(--pa-text);
  box-shadow: inset 0 -2px var(--pa-accent);
}
.pa-drink-name { margin: 0; font: var(--pa-type-drink); color: var(--pa-text); }
.pa-drink-meta {
  display: block;
  margin-top: var(--pa-note-meta-gap);
  color: var(--pa-drink-meta);
  font: var(--pa-type-drink-meta);
}
.pa-taste-list {
  display: flex;
  flex-wrap: wrap;
  gap: var(--pa-taste-gap);
  margin-top: var(--pa-note-tag-gap);
}
.pa-taste {
  font: var(--pa-type-taste);
  padding: var(--pa-taste-pad);
  border: 1px solid var(--pa-taste-border);
  border-radius: var(--pa-radius-tag);
  background: var(--pa-taste-bg);
  color: var(--pa-taste-ink);
}
```

다음 표의 규격은 기본 상태에 적용한다. 홈의 높이별 예외는 4절을 따른다.

| 요소 | 크기와 여백 | 표현과 상태 |
|---|---|---|
| 상단 내비게이션 | 중앙 정렬, 높이 72px, 간격 56px, 하단 1px display-edge | nav 대문자, 자간 1.6px. 기본 muted, 현재 text와 2px accent 밑줄 |
| 주요 버튼 | 최소 높이 48px, 패딩 12px 24px, 아이콘 간격 8px | action, control, button-bg와 button-text. 호버 accent-hover, 누름 accent-pressed, 비활성 disabled-bg와 disabled-text |
| 보조 버튼 | 최소 높이 48px, 패딩 11px 23px, 경계 1px | action, control, clear와 text. 호버 raised, 선택 selected와 active-line |
| 저장 | 36px × 36px, 아이콘 23px 중앙 | control, 사진 위 surface. 기본 외곽선, 저장 시 accent 채움. 상세에서 글자가 붙으면 보조 버튼 규격 유지 |
| 주류 정보 | 영문명 26px/34px, 6px 아래 한글 정보 13px/19px, 태그까지 16px | 영문명 NewYork, 한글명·주종·도수 Pretendard Regular와 drink-meta. 없는 정보는 생략 |
| 맛 태그 | 패딩 4px 10px, 경계 1px, 반경 6px, 높이 32px, 간격 7px | MaruBuri SemiBold 15px/22px, taste-ink·taste-border·taste-bg. 줄바꿈 허용 |
| S03·S04 설명형 태그 | 공통 맛 태그 규격 | 호버·포커스 시 active-line과 설명 표시. 고정 시 selected와 강조선 유지 |
| 용어 설명 | 태그 하단 6px, 최대 폭 288px, 패딩 12px 16px | meta, raised, panel, shadow-tip. 가장자리에서 좌우 이동하고 긴 문장은 줄바꿈. 클릭 고정, 재클릭·바깥 클릭·Esc로 해제 |

### 화면 전용 규격

| 화면과 요소 | 크기와 여백 | 표현과 상태 |
|---|---|---|
| S01 | 아래 홈 컴포넌트 규격과 4절 반응형 값 사용 | 영문명·한글 정보·맛 태그를 잔 아래에 표시 |
| S02 배너 | 기본 패딩 34px 44px, 펼침 23px 40px, 항목명 열 195px | surface, panel, title과 body 사이 8px. 조건 변경 시 같은 위치에서 문구 갱신 |
| S02 음식 입력·선택지 | 입력 높이 42px, 선택지 높이 72px, 간격 9px, 추천 버튼 최소 폭 180px. 입력 좌우 12px, 아이콘 아래 4px | control, 입력 body, 선택지 label. 선택 시 체크와 active-line, selected 배경 |
| S02 주류 카드 | 사진 높이 222px, 비교 버튼 상단·우측 10px, 패딩 7px 11px. 사진 아래 12px, 이름 아래 6px | 사진 photo, 영문명 drink, 한글 정보 drink-meta. 호버·키보드 진입 시 ‘비교해보기’ 표시. 선택 상태는 포인터가 떠나도 유지 |
| S02 하단 비교 바 | 패딩 14px, 두 슬롯 최소 높이 64px, 간격 16px | raised, shadow-bar. 두 개까지 비교 가능하다는 안내는 meta. 두 제품 선택 시 주요 버튼 활성화. 마지막 카드 아래에 바 높이만큼 여유 확보 |
| S03 제품과 행동 | 기본 사진 높이 514px, 상황별 568px, 사진 아래 행동 패딩 13px 4px | photo-bg, photo. 영문명 drink, 한글 정보 drink-meta, 설명 body. 저장·비교 등 기존 행동의 위치와 순서 유지 |
| S03 추천 이유·다른 사람의 평가 | 이유 패딩 14px 20px, 하단 평가 위 20px, 패딩 15px 22px | surface, panel. 제목 product, 본문 body, 집계 value. 하단 평가 영역은 두 열 전체에 배치 |
| S03 맛 그래프 | 행 최소 31px, 5칸 높이 9px, 간격 5px | 기본부터 표시. 현재 제품 fill, 빈칸 track, 기존에 마신 술은 marker 색의 아래쪽 삼각형과 제품명으로 식별 |
| S04 비교창 | 헤더 패딩 18px 32px, 요약 패딩 18px 22px, 간격 20px | overlay-bg, dialog, shadow-dialog. 제품명과 태그를 같은 높이에 정렬. 하단 상세보기 버튼 없음 |
| S04 맛 비교 | 행 최소 41px, 좌우 각 5칸 높이 11px, 간격 5px | 중앙 항목명에서 바깥쪽으로 채운다. 양쪽 모두 fill과 track 사용. S03과 같은 태그 설명을 해당 열 아래에 표시 |

### S01 컴포넌트

| 요소 | 구현 위치 | 재사용 규칙 |
|---|---|---|
| 공통 메뉴 | `nav` | Home · Explore · My Archive · Saved. 현재 항목은 aria-current로 표시한다. 구현본의 메뉴는 화면 이동이 연결되지 않았다. |
| 브랜드 영역 | `header > h1 + p` | 그룹 중심은 화면 높이 23% + 13px, 높이 800px 이하는 24% + 13px. 로고 자간 -3px. 안내는 위 12px, 높이 800px 이하는 4px, 자간 0.35px, hint 색. 문구는 “Hover to discover. Click to explore.” |
| 잔 링크 | `.shelf > .drink > a.glass` | 기본 상태는 잔만 표시. 주류명을 aria-label로 제공하고 aria-describedby로 바로 뒤의 정보 블록을 연결한다. 클릭·Enter로 이동한다. |
| 주류 정보 | `.note > h2 + small + b.taste-tags` | 선택 잔 아래 중앙 정렬. 양 끝은 전용 폭 사용. 영문명 아래 한글명 · 주종 · 도수 순으로 표시한다. 도수가 없으면 구분점까지 생략한다. |
| 맛 태그 | `.taste-tags > span` | 마루부리 600, 태그 사이 7px. 가운데 정렬과 줄바꿈 허용. 1px taste-border, taste-ink, taste-bg, 6px 반경. 별도 클릭·포커스 없음. |
소비뇽 블랑은 [S03](S03-detail.html)에 연결된다. 나머지 여섯 잔은 같은 HTML 안의 임시 상세로 이동한다. 이 연결 상태는 완성된 제품별 상세 규격을 의미하지 않는다.

#### 상태와 시간

```css
.home#a {
  --pa-glass-dim: 0.32;
  --pa-glass-blur: 0.75px;
  --light-time: 340ms;
  --light-ease: cubic-bezier(.22,.7,.25,1);
  --pa-brand-dim: .32;
  --pa-active-brightness: 1.09;
  --pa-glass-focus: 0 3px 0 var(--pa-accent);
  --pa-note-rise: 7px;
  --pa-note-fade: 240ms;
  --pa-note-move: 300ms;
  --pa-note-stagger: 45ms;
  --pa-note-exit: 100ms;
  --pa-reflection-idle: .78;
  --pa-reflection-active: 1;
  --pa-reflection-blur: 2px;
  --glass-saturation: 1.06;
}
```

1. 평상시 메뉴와 로고는 유지하고 주류 정보는 숨긴다.
2. 호버 또는 키보드 포커스 시 선택 잔 밝기 배율을 1.09로 높이고 반사 불투명도를 0.78에서 1로 바꾼다. 다른 잔은 불투명도 0.32, 흐림 0.75px이다. 로고와 안내만 불투명도 0.32로 낮춘다. 조명 전환은 340ms다.
3. 영문명, 한글 정보, 태그 그룹을 0ms, 45ms, 90ms 차례로 시작한다. 각각 7px 아래에서 300ms 동안 올라오며 240ms 동안 선명해진다. 마우스 호버가 있으면 그 잔을 먼저 표시한다.
4. 호버와 포커스가 모두 해제되면 100ms 후 정보를 숨긴다. 동작 줄이기 설정에서는 전환을 생략한다.

### 화면별 공통 규칙 적용

| 화면 | 공통 적용 | 해당 화면에 남길 규칙 |
|---|---|---|
| S02 탐색 | 메뉴, NewYork 영문명, Pretendard 한글 정보, 읽기 전용 맛 태그 | 카드 목록의 정보는 기본 노출. 저장·비교는 독립된 조작부로 유지 |
| S03 상세 | 이름과 메타 정보의 순서, 맛 태그 색과 마루부리 | 태그 설명, 추천 이유, 기록 비교와 평가는 상세에 유지 |
| S04 비교 | 같은 태그와 서체, 양쪽의 동일한 정보 위계 | 중앙 축과 양쪽 수치의 정렬을 우선. 두 제품에 같은 밝기 적용 |

S05·S06에서도 공통 메뉴, 주류 정보 및 태그, 버튼과 패널 규격을 사용한다.
홈의 92px 로고, 원목 배경, 잔의 조명과 반사, 화면 높이에 따른 위치 보정은 S01 전용이다.

## 9. Image & Icon · 사진과 아이콘

```css
:root {
  --pa-bottle-width: 125px;
  --pa-slot-thumb: 34px 54px;
  --pa-record-thumb: 46px 58px;
  --pa-icon-save: 23px;
  --pa-icon-choice: 25px;

  --pa-icon-small: 16px;
  --pa-icon-action: 20px;
  --pa-icon-close: 24px;
  --pa-icon-stroke: 1.5px;
  --pa-icon-strong: 2px;
}
```

- **홈 ** · CSS에 포함된 원목·대리석 사진과 일곱 잔 이미지를 사용한다. 원목 사진은 폭 100%, 높이 96%, grayscale 0.49, brightness 0.82다. 위쪽 빛은 #FFDFB832에서 아래로 약해진다. 상판 아래는 brightness 3.3, grayscale 0.64와 #94857816 → #AD9A8828 → #93847618로 웜그레이를 만든다.
- **잔 ** · 원본을 공유하는 이미지 영역의 비율은 352:664, 배경 폭은 617.04545%다. 잔별 위치와 잘라내기 좌표는 style.css의 .d1~.d7을 참조한다. 리슬링, 준마이 긴죠, 다이키리, 소비뇽 블랑, 싱글 몰트, 프로세코, 피노 그리 순으로 클릭 영역 높이는 69%, 25%, 55%, 90%, 40%, 82%, 72%다.
- **합성 ** · 기본 screen 합성, 밝기 1.34, 대비 1.09, 채도 1.06. 도자기와 위스키는 normal 합성으로 배경 투과를 막는다. 위스키는 밝기 1.62와 대비 1.025를 쓴다. 반사는 받침에서 아래로 흐려지며 세로 배율은 일반 -0.116, 도자기 -0.39, 위스키 -0.255다.
- **탐색·상세·비교** · 판매 제품은 병, 조주 칵테일은 잔으로 표시한다. 탐색 병 너비는 125px 기준이다. 사진 영역 안쪽에 최소 12px를 남기고 원본 비율을 유지해 전체를 중앙에 맞춘다. 라벨과 병목을 자르지 않는다. 같은 제품은 화면 간 같은 원본을 쓴다.
- **축소 이미지** · 비교 슬롯 34px × 54px, 이전 기록 46px × 58px. 두 값으로 된 thumb 토큰은 CSS의 `background-size`에 사용할 수 있다. 원본 비율이 다르면 해당 크기의 상자 안에서 `object-fit: contain`을 쓴다.
- **아이콘** · 보조 정보 16px, 일반 행동 20px, 닫기 24px. 기본 선 1.5px, 체크·선택 강조 2px. 글자와 같은 색을 상속하고 단독 아이콘은 최소 36px × 36px 영역 중앙에 둔다. 저장 23px와 상황 선택 25px는 전용 규격을 유지한다.
