# 마을건설단

건물을 짓고 주민과 함께 마을을 키우는 클래식 마을 건설 게임입니다.
계절(봄·여름·가을·겨울)이 바뀌고 재난이 찾아오며, 세이브 슬롯 3칸과 샌드박스 모드를 지원합니다. 휴대폰에서 앱처럼 홈 화면에 추가해 플레이할 수 있습니다.

## 플레이 주소

https://www59428.github.io/green-village-classic/

## 안드로이드 크롬에서 홈 화면에 추가

1. 위 주소를 크롬으로 엽니다.
2. 주소창 오른쪽 `⋮` 메뉴 → **앱 설치** 또는 **홈 화면에 추가**를 누릅니다.
3. 홈 화면의 **마을건설단** 아이콘을 누르면 주소창 없이 전체 화면으로 실행됩니다.

## 구성

- `index.html` — 게임 본체 (단일 파일)
- `manifest.webmanifest` — 앱 이름, 아이콘, standalone 실행 설정
- `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — 홈 화면 아이콘
- `sw.js` — 네트워크 우선 서비스 워커 (최신 파일 우선, 오프라인 시 캐시 사용)

## 저장

- 게스트: 이 기기의 `localStorage` (`gvc.slot1` ~ `gvc.slot3`)
- 로그인(Google · 이메일): Firebase 클라우드 `/users/{uid}/classic_saves/slot1` ~ `slot3` 에 자동 저장

GitHub Pages: `main` 브랜치 `/` 루트에서 배포됩니다.
