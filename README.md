# 골반 교정 5분 루틴

피티원 압구정 「골반 교정 운동 루틴 2탄」을 따라 하는 5동작·1분 타이머 PWA.

- 주소: https://darenian713.github.io/pelvic-routine/
- 휴대폰 Chrome에서 열고 메뉴 → **홈 화면에 추가**를 누르면 앱처럼 설치됩니다.
- 동작마다 1분 타이머, 30초 교대 알림, 자동 다음 5초 준비, 이번 주 기록(localStorage)을 제공합니다.
- 첫 방문 이후에는 오프라인에서도 열립니다(서비스 워커 캐시 `pelvic-routine-v1`).

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (UI·타이머·기록) |
| `step1.jpg` ~ `step5.jpg` | 동작 1~5 예시 사진 |
| `manifest.webmanifest` | PWA 매니페스트 |
| `icon-192.png`, `icon-512.png` | 앱 아이콘 |
| `sw.js` | 정적 자산 캐시 서비스 워커 |

## 수정 시

`index.html`이나 사진을 바꾸면 `sw.js`의 `CACHE_NAME` 버전을 올려 주세요(`pelvic-routine-v2` 등).
