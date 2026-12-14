# 말씀 묵상

성경 말씀을 읽고 묵상한 기록을 모은 읽기 전용 아카이브입니다. 한국어 · English · 繁體中文.

- https://lcolcolco.github.io/Meditation/

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 목록·상세 화면 (한 페이지, `#post-<id>` 및 `#page-<n>` 해시 라우팅). |
| `data/page-1.json`, `data/page-2.json` | 페이지별 묵상 데이터 분할 파일 (1페이지당 최대 10개, 첫 진입 시 최신 1페이지만 로드) |
| `images/isa66.jpg` | 이사야서 66장 삽화 (2026.12.13) |
| `images/isa65.jpg` | 이사야서 65장 삽화 (2026.12.12) |
| `images/isa63.jpg` | 이사야서 63·64장 삽화 (2026.12.11) |
| `images/isa61.jpg` | 이사야서 61장 삽화 (2026.12.07) |
| `images/isa60.jpg` | 이사야서 60장 삽화 (2026.12.06) |
| `images/isa59.jpg` | 이사야서 59장 삽화 (2026.12.04) |
| `images/isa58.jpg` | 이사야서 58장 삽화 (2026.12.03) |
| `images/isa57.jpg` | 이사야서 57장 삽화 (2026.12.02) |
| `images/isa55.jpg` | 이사야서 55장 삽화 (2026.11.29) |
| `images/isa53.jpg` | 이사야서 53장 삽화 (2026.11.28) |
| `images/isa52.jpg` | 이사야서 52장 삽화 (2026.11.26) |
| `images/isa50.jpg` | 이사야서 50장 삽화 (2026.11.21) |
| `images/isa40.jpg` | 이사야서 40장 삽화 (2026.11.08) |
| `images/*-thumb.jpg` | 목록 카드용 240px 썸네일 |

## 언어 전환

- 오른쪽 위 국기 버튼 `🇰🇷` `🇺🇸` `🇭🇰` 으로 한국어 · 영어 · 번체 중국어(繁體中文)를 바꿉니다. 기본은 한국어입니다. 중국어를 고르면 `document.documentElement.lang`이 `zh-Hant`가 되고, 성경 본문은 和合本繁體 표기를 따릅니다.
- 고른 언어는 `localStorage`(`meditation-lang`)에 저장되어 다시 열어도 유지되고, 목록 ↔ 상세 이동·뒤로가기에서도 그대로입니다.
- 외부 번역 위젯(Google Translate 등)은 쓰지 않고, 번역문을 `index.html`의 `POSTS` 항목 안 `ko`/`en`/`zh`에 직접 담아 두었습니다. 그래서 버튼을 누르면 새로고침 없이 즉시 바뀝니다.

## 메모

- 서버나 데이터베이스 없이 정적 파일만으로 동작합니다. 로그인·글쓰기·삭제 기능은 두지 않았습니다.
- 상세 화면은 `#post-isa59`처럼 해시로 열리며, 기기 뒤로가기를 누르면 목록으로 돌아옵니다.
- 빌드는 `work/meditation-archive/build_site.py`가 만듭니다. 실행은 저장소 작업 폴더(`/workspace`)에서 `python3 work/meditation-archive/build_site.py`.
- 새 묵상을 추가할 때: `images/`에 삽화와 썸네일을 넣고, `index.html`의 `POSTS` 배열 맨 앞에 항목을 더한 뒤 같은 항목의 `en`·`zh` 번역을 채웁니다. 빌드 스크립트로 만들 때는 `work/meditation-archive/translations.json`에 그 글의 `en`/`zh`를 함께 넣습니다(비어 있으면 빌드가 멈추고 알려 줍니다).
