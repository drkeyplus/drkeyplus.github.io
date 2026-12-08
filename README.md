# drkeyplus.github.io — 닥터키플러스 홈페이지

- 주소: https://drkeyplus.kr (GitHub Pages · 저장소 `drkeyplus/drkeyplus.github.io` · 브랜치 `main` 맨 위 폴더)
- 만든 날: 2026-12-08 (뼈대 — 첫 화면 · 앱 처리방침/약관 자리 · 404)

## 페이지

| 주소 | 파일 | 상태 |
|---|---|---|
| `/` | `index.html` | 채널 소개 · 인스타그램/유튜브 링크 · 앱 준비 중 |
| `/app/privacy/` | `app/privacy/index.html` | 자리만 — 앱 출시 전에 처리방침 전문 |
| `/app/terms/` | `app/terms/index.html` | 자리만 — 앱 출시 전에 이용약관 전문 |
| 없는 주소 | `404.html` | 첫 화면 안내 |
| `/pack/release/` · `/pack/test/` | `pack/<채널>/manifest.json` · `manifest.sig` · `files/<sha256>` | 앱 콘텐츠 원격 꾸러미(APP-129) — 2026-12-09 순번 1 |

## 원격 꾸러미(앱 콘텐츠 갱신)

- 만드는 곳 = 앱 저장소 `node tools/build-content/publish_pack.mjs --channel release|test --out C:/dev/drkeyplus-site/pack/<채널>` → 여기서 commit · push.
- 손으로 고치지 않는다(서명이 깨지면 앱이 버린다). 개인키는 `C:/dev/keys/`에만 — 이 저장소에 절대 넣지 않는다.
- 순번은 올라가기만 한다. 앱 저장소 `content/pack-publish-log.jsonl`도 같이 커밋한다(새 APK에 굽는 순번).
- GitHub Pages가 `Access-Control-Allow-Origin: *`를 보내므로 앱이 받을 수 있다(12-09 확인). 캐시 10분.
- `test` 채널은 원장 승인 전 시험 콘텐츠다. 주소를 아는 사람은 받을 수 있다.

## 지킬 것

- 바깥 글꼴·스크립트·통계(애널리틱스)·광고 태그를 넣지 않는다. 앱 처리방침의 「수집하지 않음」과 어긋나지 않게 한다.
- `CNAME` = `drkeyplus.kr`. 지우면 사용자 도메인이 풀린다.
- 처리방침·약관 원고 정본 = `O:/닥터키플러스/05_앱_플랫폼/02_설계/처리방침_약관_초안_v0_2026-12-05/`.
- 올리기(push)는 원장 「올려」 뒤.
