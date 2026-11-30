# 📓 지유노트 아카이브 · JIYU NOTE ARCHIVE

2030 갓생 루틴 · 노견 케어 · 실속 소품을 모아 두는 프로필 링크 페이지입니다.
숏폼(인스타그램·스레드)과 블로그(티스토리·네이버 블로그)에서 "프로필에서 001번 검색하세요"로
안내한 물건을 코드 하나로 다시 찾을 수 있게 정리합니다.

- 공개 주소: **https://sallyyyn.github.io/jiyunote-archive/**
- 코드 검색 단축 링크: `https://sallyyyn.github.io/jiyunote-archive/?q=001`
- 정적 HTML/CSS/JS — 빌드 없이 GitHub Pages에서 바로 동작합니다.

## 주제 3축

| 카테고리 | `id` | 다루는 것 |
| --- | --- | --- |
| 2030 실속템 | `value` | 1~2만 원대 가성비 생활 소품, 통신비·생활비 절약 팁 |
| 노견케어 | `senior-dog` | 13·14살 토이푸들 두 마리(5.6kg·4.3kg) 케어템 — 관절·눈물·치석, 미끄럼방지 매트 등. **돼지고기 성분·딱딱한 간식/사료는 넣지 않습니다.** |
| 다이어트·홈트 | `fitness` | 요가매트·폼롤러·스트레칭 밴드, 식단·저당 간식. **병원명·가격·의학적 효능 과장은 넣지 않습니다.** |
| 내방소품 | `room` | 내 방 조명, 파우치, 책상 위 소품 등 1~2만 원대 아이템 |

위 4개 카테고리에 들어가지 않는 물건은 이 페이지에 올리지 않습니다.

## 폴더 구조

```
jiyunote-archive/
├─ index.html          페이지 전체 (디자인·검색·정렬·필터)
├─ data/
│  ├─ config.json      이름·소개·채널 링크·카테고리·제휴 고지 문구
│  └─ items.json       상품 목록 (여기만 고치면 페이지가 바뀝니다)
└─ README.md
```

## 상품 추가·수정 — `data/items.json`

`items` 배열에 항목을 하나 더 넣고 저장하면 끝입니다. 커밋 후 1~2분 안에 페이지에 반영됩니다.

```json
{
  "code": "001",
  "name": "상품 이름",
  "hook": "왜 사고 싶은지 한두 줄. 카드에서 2~3줄로 잘려 보입니다.",
  "keywords": ["검색어", "동의어", "카테고리명"],
  "category": "value",
  "price": "1만원대",
  "rank": 1,
  "date": "2026-11-30",
  "url": "https://link.coupang.com/a/...",
  "image": ""
}
```

| 필드 | 설명 |
| --- | --- |
| `code` | 상품 번호. `001`처럼 3자리로. `#001`, `1`로 검색해도 찾아집니다. |
| `name` | 상품명 (카드 제목) |
| `hook` | 핵심 소구점 1~2줄 |
| `keywords` | 검색에 함께 걸리는 단어들 (카테고리명·동의어) |
| `category` | `value`(2030 실속템) / `senior-dog`(노견케어) / `fitness`(다이어트·홈트) / `room`(내방소품) |
| `price` | `2만원대`, `5천원대`처럼 짧게 |
| `rank` | 랭킹순 정렬 기준. 1~3위는 `BEST 1` 배지가 붙습니다. |
| `date` | `YYYY-MM-DD`. 최신순 정렬 기준. |
| `url` | **쿠팡파트너스·쇼핑커넥트 제휴 링크**. 비우면 카드가 링크 없이 표시됩니다. |
| `image` | 상품 이미지 주소(선택). 비우면 카테고리 아이콘 플레이스홀더가 나옵니다. |

맨 위 `"updated": "2026-11-30"` 도 함께 바꾸면 페이지 하단에 `UPDATED — 2026.11.30`으로 표시됩니다.

## 채널 링크 — `data/config.json`

`channels`의 `url`만 채우면 상단 칩이 바로 링크로 바뀝니다. 비어 있으면 `준비 중`으로 표시됩니다.

```json
"channels": [
  { "label": "티스토리", "url": "https://jiyunote.tistory.com/" },
  { "label": "네이버 블로그", "url": "https://blog.naver.com/dmseldckseld" },
  { "label": "인스타그램", "url": "https://www.instagram.com/jiyu.dailylog/" },
  { "label": "스레드", "url": "https://www.threads.com/@jiyu.dailylog" }
]
```

## 수정하는 방법 (GitHub 웹에서)

1. https://github.com/sallyyyn/jiyunote-archive → `data/items.json` 열기
2. 오른쪽 위 연필(Edit) → 항목 추가 → **Commit changes**
3. 1~2분 뒤 페이지 새로고침

## 주의

- `data/*.json`은 `index.html`이 `fetch`로 읽습니다. **로컬에서 `file://`로 열면** 브라우저 보안 때문에
  JSON을 못 읽어 목록이 빈 상태로 보입니다. 실제 확인은 공개 주소에서 하세요.
  (`index.html` 안의 `FALLBACK_CONFIG`는 이때 쓰는 예비값입니다. 카테고리를 바꾸면 여기도 함께 고쳐야 합니다.)
- 등록된 상품이 0개(`items: []`)이면 목록 자리에 "아직 등록된 상품이 없습니다" 안내와 `총 0개`가 표시됩니다.
- 쿠팡파트너스·쇼핑커넥트 활동 시 대가성 문구 표시는 필수입니다. 고지 문구는 `config.json`의 `notice`에서
  수정할 수 있고, 기본 문구가 이미 들어 있습니다.
- 상품 이미지를 쓸 때는 판매처가 제공하는 이미지 주소를 그대로 쓰지 말고, 제휴 프로그램에서 제공하는
  이미지로 교체하는 편이 안전합니다.
