# 냥박사 에디터 (뽀송이·피클 공용)

- index.html: 입구 / blog.html: 네이버 블로그용 / clip.html: 네이버 클립용
- blog.html 안 `const DATA=[...]` 에 그날 글 2편의 title/body/tags/images를 교체해 올린다. 이미지는 images/ 폴더에 넣고 상대경로로 적는다.
- 본문에서 사진 넣을 자리는 【여기에 이미지1 첨부】처럼 표시한다.
- clip.html 설명란에는 특가·온핏 링크와 제휴 고지가 기본으로 들어 있다. 그날 상품 링크가 있으면 설명 맨 위에 추가한다.
- 개인정보(이름·전화·이메일)는 이 저장소에 넣지 않는다. 검색 차단(noindex, robots.txt) 유지.
- 기존 저장소(nyangbaksa-deals, nyangbaksa-style)는 건드리지 않는다. 이 에디터 전용 새 저장소만 쓴다.

## 관리자 페이지 (admin.html)
- 주소: https://hohilee-cmyk.github.io/nyangbaksa-editor/admin.html
- 로그인: GitHub Personal Access Token 입력. 토큰은 sessionStorage에만 저장되고 탭을 닫으면 사라진다. 코드에 토큰을 넣지 않는다.
- 토큰 발급: GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token → Repository access에서 nyangbaksa-editor만 선택 → Permissions의 Contents를 Read and write로 설정.
- 기능: 파일 목록 조회, 텍스트 파일 등록/편집/삭제(커밋), 이미지 업로드 전 드래그 핸들로 크기 조절 후 canvas 리사이즈 업로드.
