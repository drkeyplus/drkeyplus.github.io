# drkeyplus.github.io — 닥터키플러스 홈페이지

- 주소: https://drkeyplus.kr (GitHub Pages · 저장소 `drkeyplus/drkeyplus.github.io` · 브랜치 `main` 맨 위 폴더)
- 만든 날: 2026-12-08 (뼈대 — 첫 화면 · 앱 처리방침/약관 자리 · 404)

## 페이지

| 주소 | 파일 | 상태 |
|---|---|---|
| `/` | `index.html` | 채널 소개 · 인스타그램/유튜브 링크 · 앱 준비 중 |
| `/calculator/` | `calculator/index.html` · `calculator/img/` | 계산기 둘(성장 백분위 · 영양제 하루 총량) 소개(2026-12-29) · 원본과 굽는 도구 `O:/닥터키플러스/02_콘텐츠/웹도구/사이트_계산기쪽/_빌드.py` · 손으로 고치지 않는다 |
| `/robots.txt` · `/sitemap.xml` | 〃 | 검색용. 새 쪽을 더하면 `sitemap.xml`에 한 줄 |
| `/app/privacy/` | `app/privacy/index.html` | 앱 처리방침 전문(앱 안 글과 같음 · 2026-12-12 v0.5) · 판 고정 주소 `/app/privacy/<판>/` |
| `/app/terms/` | `app/terms/index.html` | 앱 이용약관 전문(앱 안 글과 같음 · 2026-12-12 v0.5) · 판 고정 주소 `/app/terms/<판>/` |
| `/app/beta/` | `app/beta/index.html` · `app/beta/img/01~10.png` | 갤럭시 체험판 설치 안내(2026-12-13 · 원본 `O:/닥터키플러스/05_앱_플랫폼/05_베타/갤럭시_설치_안내_2026-12-13/` · 첫 화면에 연결 안 함 · noindex) · 보내는 날 「모두 잠기는 날」을 굽는 날 + 29일로 고친다 |
| 없는 주소 | `404.html` | 첫 화면 안내 |
| ~~`/pack/release/` · `/pack/test/`~~ | (2026-12-14 내림) | 앱 콘텐츠 원격 꾸러미(APP-129) — 맨글자라 누구나 받아 갈 수 있어 내렸다. 옮긴 곳 `E:/_삭제대기/2026-12-14_사이트_공개꾸러미/` |

## 원격 꾸러미(앱 콘텐츠 갱신)

> **2026-12-14 내림(원장 「보안 잠금 최고로」)**: 이 저장소는 공개라 맨글자 꾸러미를 두면 앱을 뜯지 않아도 콘텐츠를 통째로 받아 간다. 앱은 새 판 확인이 실패할 뿐 깔린 내용으로 그대로 돈다. **다시 올릴 때는 잠근 원격 꾸러미로만**(앱 저장소 `docs/security.md` 「남은 구멍」). 아래는 옛 절차.

- 만드는 곳 = 앱 저장소 `node tools/build-content/publish_pack.mjs --channel release|test --out C:/dev/drkeyplus-site/pack/<채널>` → 여기서 commit · push.
- 손으로 고치지 않는다(서명이 깨지면 앱이 버린다). 개인키는 `C:/dev/keys/`에만 — 이 저장소에 절대 넣지 않는다.
- 순번은 올라가기만 한다. 앱 저장소 `content/pack-publish-log.jsonl`도 같이 커밋한다(새 APK에 굽는 순번).
- GitHub Pages가 `Access-Control-Allow-Origin: *`를 보내므로 앱이 받을 수 있다(12-09 확인). 캐시 10분.
- `test` 채널은 원장 승인 전 시험 콘텐츠다. 주소를 아는 사람은 받을 수 있다.

## 지킬 것

- 바깥 글꼴·스크립트·통계(애널리틱스)·광고 태그를 넣지 않는다. 앱 처리방침의 「수집하지 않음」과 어긋나지 않게 한다.
- `CNAME` = `drkeyplus.kr`. 지우면 사용자 도메인이 풀린다.
- 처리방침·약관 쪽은 손으로 고치지 않는다 — 앱 저장소 `content/terms/<판>/`(앱 안 글)에서 `node tools/build-content/site_terms_pages.mjs --site C:/dev/drkeyplus-site`로 굽는다. 판이 바뀌어도 옛 `/app/<쪽>/<판>/` 폴더는 지우지 않는다(처리방침 「이전 판도 다시 볼 수 있습니다」). 다음 판 초안 = `O:/닥터키플러스/05_앱_플랫폼/02_설계/처리방침_약관_초안_v0_2026-12-05/`.
- 올리기(push)는 원장 「올려」 뒤.
