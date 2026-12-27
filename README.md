# Library · 시청각자료실

태국 드라마 4편(*The Loyal Pin*, *Whale Store xoxo*, *Pluto*, *Us*)의 핵심 태국어 회화 패턴 162개와 실제 본편 장면 790개(총 50화 · 201파트)를 하나의 도서관 아카이브로 통합한 정적 PWA 웹앱입니다.

## 폴더 구성

```text
.
├── index.html               # 통합 앱 엔진 (서재 → 드라마 홈 → 학습 화면)
├── manifest.webmanifest     # 통합 PWA 매니페스트 (start_url: ./index.html)
├── sw.js                    # 통합 서비스 워커 (접속 불가 방지 4단계 폴백)
├── covers/
│   ├── loyal-pin.jpg
│   ├── whale-store.jpg
│   ├── pluto.jpg
│   └── us.jpg
├── data/
│   ├── catalog.js           # 책장 목록 (새 드라마 추가 시 여기 1줄만 추가)
│   ├── loyal-pin.js
│   ├── whale-store.js
│   ├── pluto.js
│   └── us.js
├── icons/
│   ├── icon-512.png
│   ├── icon-192.png
│   ├── apple-touch-icon.png
│   └── favicon-32.png
└── README.md
```

## 새 드라마 추가 방법 (초간단 3단계)

1. 커버 이미지를 `covers/<새아이디>.jpg`로 추가합니다.
2. 드라마 데이터를 `data/<새아이디>.js` 형식으로 추가합니다 (`window.DRAMA_DATA['<새아이디>'] = { ... };`).
3. `data/catalog.js` 배열에 새 항목(제목, `shelf`, `slot`, `spineColor`, `cover`, `dataFile`)을 1개 추가합니다. (`sw.js`의 `PRECACHE_ASSETS`에도 경로를 추가하고 `CACHE_NAME` 버전을 올리면 오프라인 캐시도 즉시 반영됩니다.)

## 배포 방법

- **GitHub Pages / Cloudflare Pages**: 압축을 푼 파일들을 저장소 루트(`/`)에 그대로 업로드하면 별도 빌드 없이 배포됩니다.

---

Library 시청각자료실 | ㅇㅣㄹ ㅇㅕ
