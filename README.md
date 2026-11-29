# 📓 지유노트 아카이브 · JIYU NOTE ARCHIVE

정보 · 리빙 큐레이션 프로필 링크 페이지입니다. 숏폼(인스타그램·스레드)과 블로그(티스토리·네이버 블로그)에서
"프로필에서 001번 검색하세요"로 안내한 상품을 코드 하나로 다시 찾을 수 있게 모아 둡니다.

- 공개 주소: **https://sallyyyn.github.io/jiyunote-archive/**
- 코드 검색 단축 링크: `https://sallyyyn.github.io/jiyunote-archive/?q=001`
- 정적 HTML/CSS/JS — 빌드 없이 GitHub Pages에서 바로 동작합니다.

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
  "code": "006",
  "name": "상품 이름",
  "hook": "왜 사고 싶은지 한두 줄. 카드에서 2~3줄로 잘려 보입니다.",
  "keywords": ["검색어", "동의어", "카테고리명"],
  "category": "storage",
  "price": "1만원대",
  "rank": 2,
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
| `category` | `storage`(수납·정리) / `kitchen`(주방) / `appliance`(생활가전) / `tips`(살림꿀템) / `digital`(전자책·플래너) |
| `price` | `2만원대`, `5천원대`처럼 짧게 |
| `rank` | 랭킹순 정렬 기준. 1~3위는 `BEST 1` 배지가 붙습니다. |
| `featured` | `true`면 목록 맨 위에 고정되고 `BEST` 배지는 붙지 않습니다(자체 제작 상품용). |
| `date` | `YYYY-MM-DD`. 최신순 정렬 기준. |
| `url` | **쿠팡파트너스·쇼핑커넥트 제휴 링크**, 또는 자체 판매 링크(예: Gumroad). 비우면 카드가 링크 없이 표시됩니다. |
| `image` | 상품 이미지 주소(선택). 비우면 카테고리 아이콘 플레이스홀더가 나옵니다. |

맨 위 `"updated": "2026-11-30"` 도 함께 바꾸면 페이지 하단에 `UPDATED — 2026.11.30`으로 표시됩니다.

## 채널 링크 — `data/config.json`

`channels`의 `url`만 채우면 상단 칩이 바로 링크로 바뀝니다. 비어 있으면 `준비 중`으로 표시됩니다.

```json
"channels": [
  { "label": "티스토리", "url": "https://jiyunote.tistory.com/" },
  { "label": "네이버 블로그", "url": "https://blog.naver.com/dmseldckseld" },
  { "label": "인스타그램", "url": "https://www.instagram.com/pass_one27/" },
  { "label": "스레드", "url": "https://www.threads.com/@pass_one27" }
]
```

## 수정하는 방법 (GitHub 웹에서)

1. https://github.com/sallyyyn/jiyunote-archive → `data/items.json` 열기
2. 오른쪽 위 연필(Edit) → 항목 추가 → **Commit changes**
3. 1~2분 뒤 페이지 새로고침

## 주의

- `data/*.json`은 `index.html`이 `fetch`로 읽습니다. **로컬에서 `file://`로 열면** 브라우저 보안 때문에
  JSON을 못 읽어서, `index.html` 안에 들어 있는 예시 데이터로 보입니다. 실제 확인은 공개 주소에서 하세요.
- 쿠팡파트너스·쇼핑커넥트 활동 시 대가성 문구 표시는 필수입니다. 고지 문구는 `config.json`의 `notice`에서
  수정할 수 있고, 기본 문구가 이미 들어 있습니다.
- 상품 이미지를 쓸 때는 판매처가 제공하는 이미지 주소를 그대로 쓰지 말고, 제휴 프로그램에서 제공하는
  이미지로 교체하는 편이 안전합니다.
