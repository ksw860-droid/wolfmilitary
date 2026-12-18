# WOLFMILITARY 공식 웹사이트

울프밀리터리(김상완 / KIM SANGWOAN) 브랜드·카탈로그·USFK GPC / B2B 견적 요청 사이트입니다.
외부 라이브러리 없이 `index.html` 파일 하나(HTML + CSS + JS)와 이미지 4장으로 동작합니다.

## 파일 구성

```
wolfmilitary-site/
├── index.html              # 사이트 본체 (스타일·스크립트 인라인)
├── assets/
│   ├── hero-tactical.jpg   # 히어로 배경 (1344×756)
│   ├── cat-apparel.jpg     # CAT.01 전술 의류·항공점퍼 (1024×1024)
│   ├── cat-pouches.jpg     # CAT.02 파우치·로드아웃 (1024×1024)
│   └── cat-field.jpg       # CAT.03 필드·서플러스 기어 (1024×1024)
└── README.md
```

모든 경로는 상대 경로(`assets/...`)라서 폴더째 어디에 올려도 그대로 동작합니다.

## 주요 기능

- **KR / EN 이중언어 토글**: 상단 우측(모바일에서는 헤더)과 품목 상세 모달 안의 `KR | EN` 버튼.
  선택한 언어는 브라우저(`localStorage`)에 기억됩니다. 모든 문구·모달·견적 요청서·지도 언어가 함께 바뀝니다.
- **취급 품목 카드 → 상세 모달**: 카테고리별 대표 품목·설명·스펙 태그를 보여 주고, 모달의 버튼으로 해당 카테고리를 견적 품목에 자동 입력합니다.
- **USFK GPC / B2B 견적 요청서(RFQ) 빌더**: 품목명·수량·부대/업체명·회신 이메일(필수)과 희망 납기·요청사항(선택)을 입력하면 한/영 견적 본문이 실시간으로 생성됩니다.
  - `이메일로 바로 보내기` → `mailto:ksw860@naver.com` (제목·본문 자동 작성)
  - `견적 문구 복사` → 본문 클립보드 복사
  - 입력값은 서버로 전송되지 않고 브라우저 안에서만 처리됩니다.
- **오시는 길**: 주소 복사, Google Maps, Naver Map 버튼과 Google Maps 임베드 지도.
- **반응형**: 데스크탑(1440px), 모바일(390px) 레이아웃 검증 완료. 모바일 햄버거 메뉴 포함.

## GitHub Pages 배포 방법

1. GitHub에 새 저장소(예: `wolfmilitary-site`)를 만듭니다.
2. 이 폴더의 `index.html`, `assets/`, `README.md`를 저장소 루트에 업로드합니다.
3. 저장소 → **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 저장합니다.
4. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 주소로 사이트가 열립니다.
5. 나중에 커스텀 도메인을 연결하면 `og:image` 등도 절대 주소로 바꿔 두는 것이 좋습니다.

## 내용 수정이 필요한 위치 (index.html 안)

| 항목 | 위치 |
|---|---|
| 이메일 주소 | `ksw860@naver.com` 검색 (문의 링크·mailto·견적 본문·푸터에 사용) |
| 사업자 정보 | `598-08-02821`, `안정쇼핑로 90` 검색 (ID 카드·푸터) |
| 매장 주소(지도 검색어) | 스크립트의 `var ADDR_KO = '경기도 평택시 팽성읍 안정쇼핑로 90';` |
| 영문 문구 | 스크립트 상단 `var EN = { ... }` |
| 카테고리 상세 품목·스펙 | 스크립트 중간 `var CATALOG = { ... }` |
| 이미지 교체 | `assets/` 안의 같은 파일 이름으로 덮어쓰기 |

## 참고 사항

- 제품 이미지는 분위기 연출용 생성형 이미지이며, 실제 상품과 다를 수 있다는 문구를 푸터에 넣어 두었습니다.
- 영문 주소 표기는 도로명 공식 로마자 표기(`Anjeongshopping-ro`)를 사용했습니다.
- 폰트는 Google Fonts(Barlow Condensed, Noto Sans KR, JetBrains Mono)를 불러오며, 네트워크가 없으면 시스템 폰트로 대체됩니다.
- 지도는 Google Maps 임베드(`output=embed`)를 사용하므로 인터넷 연결이 필요합니다.
