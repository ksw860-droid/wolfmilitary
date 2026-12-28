# WOLFMILITARY 공식 웹사이트

울프밀리터리(김상완 / KIM SANGWOAN) 브랜드·제품 라인업·USFK GPC / B2B 견적 요청 사이트입니다.
외부 라이브러리 없이 `index.html` 파일 하나(HTML + CSS + JS)와 이미지·로고로 동작합니다.

## 파일 구성

```
wolfmilitary-site/
├── index.html                 # 사이트 본체 (스타일·스크립트 인라인)
├── assets/
│   ├── wolf-logo.png          # 공식 늑대 엠블럼 로고 (1024×1024)
│   ├── hero-tactical.jpg      # 히어로 배경 (1344×756)
│   ├── cat-apparel.jpg        # N-2B 항공 점퍼
│   ├── cat-pouches.jpg        # 5.56 트리플 맥파우치
│   ├── cat-field.jpg          # 캔버스 럭색
│   ├── prod-jacket.jpg        # 에어크루 재킷
│   ├── prod-gloves.jpg        # 전술 글러브
│   ├── prod-belt.jpg          # 전술 벨트
│   ├── prod-utilpouch.jpg     # 몰리 유틸리티 파우치
│   ├── prod-patch.jpg         # 부대마크 자수 패치
│   ├── prod-pvc.jpg           # PVC·벨크로 패치
│   ├── prod-vest.jpg          # 커스텀 플레이트 캐리어
│   ├── prod-backpack.jpg      # 택티컬 백팩 30L
│   └── prod-fieldkit.jpg      # 수통·메스틴 필드 키트
└── README.md
```

모든 경로는 상대 경로(`assets/...`)라서 폴더째 어디에 올려도 그대로 동작합니다.

## 주요 기능

- **공식 엠블럼 로고**: 헤더·히어로·About 사업자 카드·푸터에 `assets/wolf-logo.png`를 패치/배지 프레임 스타일로 적용.
- **KR / EN 이중언어 토글**: 상단 우측과 제품 상세 모달 안의 `KR | EN` 버튼. 선택한 언어는 `localStorage`에 기억되며 모든 문구·필터·제품 카드·모달·견적서가 함께 바뀝니다.
- **제품 라인업 쇼케이스 (12종)**: 카테고리 필터 탭(`전체 / 전술의류 / 파우치·몰리 / 자체제작·패치 / 필드·백팩`), `BEST`·`자체제작`·`GPC납품`·`OEM가능` 배지, 한 줄 스펙, `상세보기` 모달, `+ 견적 담기`.
- **견적 담기 → RFQ 연동**: 카드의 `+ 견적 담기` 또는 상세 모달의 CTA를 누르면 아래 USFK GPC / B2B 견적 요청서 품목란에 자동 반영되고, 담은 품목 칩에서 개별 삭제할 수 있습니다.
- **원스톱 제작 공정 (4단계)**: 기획·시안 → 원단·자재 직접 제작 → 품질 검수 → 매장·온라인·부대(GPC) 직납.
- **USFK GPC / B2B 견적 요청서(RFQ) 빌더**: 품목명·수량·부대/업체명·회신 이메일(필수)과 희망 납기·요청사항(선택)을 입력하면 한/영 견적 본문이 실시간으로 생성됩니다.
  - `이메일로 바로 보내기` → `mailto:ksw860@naver.com` (제목·본문 자동 작성)
  - `견적 문구 복사` → 본문 클립보드 복사
  - 입력값은 서버로 전송되지 않고 브라우저 안에서만 처리됩니다.
- **오시는 길**: 주소 복사, Google Maps, Naver Map 버튼과 Google Maps 임베드 지도.
- **반응형**: 데스크탑(1440px), 태블릿, 모바일(390px) 레이아웃 대응. 모바일 햄버거 메뉴 포함.

## GitHub Pages 배포 정보

- 저장소: `ksw860-droid/wolfmilitary` (공개)
- 배포 주소: https://ksw860-droid.github.io/wolfmilitary/
- 설정: `Settings → Pages → Deploy from a branch`, `main` / `/ (root)`

## 내용 수정이 필요한 위치 (index.html 안)

| 항목 | 위치 |
|---|---|
| 이메일 주소 | `ksw860@naver.com` 검색 (문의 링크·mailto·견적 본문·푸터에 사용) |
| 사업자 정보 | `598-08-02821`, `안정쇼핑로 90` 검색 (ID 카드·푸터) |
| 매장 주소(지도 검색어) | 스크립트의 `var ADDR_KO = '경기도 평택시 팽성읍 안정쇼핑로 90';` |
| 영문 문구 | 스크립트 상단 `var EN = { ... }` |
| 제품 목록·배지·가격 표기 | 스크립트 중간 `var PRODUCTS = [ ... ]`, `var PRODUCT_UI = { ... }` |
| 제작 공정 4단계 | `id="process"` 섹션 |
| 이미지 교체 | `assets/` 안의 같은 파일 이름으로 덮어쓰기 |

## 참고 사항

- 제품 이미지는 분위기 연출용 생성형 이미지이며, 실제 상품과 다를 수 있다는 문구를 푸터에 넣어 두었습니다.
- 판매가가 확정되지 않은 품목은 가격 대신 `매장·온라인 판매`, `B2B·GPC 견적 문의`, `맞춤 제작 견적`으로 표기합니다.
- 영문 주소 표기는 도로명 공식 로마자 표기(`Anjeongshopping-ro`)를 사용했습니다.
- 폰트는 Google Fonts(Barlow Condensed, Noto Sans KR, JetBrains Mono)를 불러오며, 네트워크가 없으면 시스템 폰트로 대체됩니다.
- 지도는 Google Maps 임베드(`output=embed`)를 사용하므로 인터넷 연결이 필요합니다.

## 다국어 버전 (2026-12-28 추가)

`/`(한국어) 외에 6개 언어를 각각 정적 HTML로 제공합니다. 모든 페이지는 같은 디자인·이미지(`/assets/...`)·견적(RFQ) 기능을 그대로 쓰며, 각 페이지 머리에 자기 자신 `canonical`과 7개 언어 + `x-default`(영문) `hreflang` 링크가 들어 있습니다.

| 언어 | 경로 | `<html lang>` |
|---|---|---|
| 한국어 | `/` | `ko` |
| English | `/en/` | `en` |
| 日本語 | `/ja/` | `ja` |
| 繁體中文 | `/zh/` | `zh-Hant` |
| Tiếng Việt | `/vi/` | `vi` |
| ไทย | `/th/` | `th` |
| Bahasa Indonesia | `/id/` | `id` |

- 상단 헤더와 제품 모달의 언어 칩 7개(`한국어 · EN · 日本語 · 中文 · VI · ไทย · ID`)는 각 언어 URL로 이동하는 링크입니다. (예전처럼 한 페이지 안에서 문구만 바꾸는 토글이 아닙니다.)
- 각 페이지의 문구·제품 카탈로그·견적서·JSON-LD(`LocalBusiness`/`Store`, `VideoObject`, `WebSite`)는 그 언어로 번역되어 있고, `VideoObject.uploadDate`는 `2026-12-18T15:36:43+09:00`(KST 포함 ISO 8601)입니다.
- 전화 문의 버튼(`tel:+821076055067`)과 푸터 전화 항목(`+82 10-7605-5067`)이 위치 섹션·푸터에 추가되어 있습니다.
- `sitemap.xml`에 7개 URL과 `xhtml:link` 대체 언어가 들어 있습니다.
- 생성 스크립트와 언어별 번역 원본은 워크스페이스 `work/wolfmil-i18n/`(`build.py`, `lang/*.json`)에 있습니다.
