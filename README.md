# 깐부킹당구장 · 고객 부킹 + 직원용 페이지 (GitHub Pages)

- 고객 부킹: `/` (index.html)
- 직원용(점수판·가입·관리자): `/s-51ddab4faa/` 아래 — 주소는 직원에게만 알려주세요. 검색엔진에는 노출되지 않게 설정되어 있습니다.
  - `/s-51ddab4faa/admin.html` 관리자
  - `/s-51ddab4faa/join.html` 가입 태블릿
  - `/s-51ddab4faa/score.html?table=1` ~ `?table=5` 점수판

보안은 주소를 숨기는 것이 아니라 **Firebase 로그인 + Firestore 규칙**으로 합니다. 코드에는 비밀번호가 없습니다.
이 파일들은 `kkanbuking-store`(비공개)의 `tools/build.py` 결과물입니다. 수정은 그쪽에서 하고 결과물만 복사합니다.
