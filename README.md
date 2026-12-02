# glowing-carnival

체험단 선정 관리 페이지입니다. `index.html` 하나로 동작합니다.

- GitHub Pages 주소(활성화 후): https://dayea90-byte.github.io/glowing-carnival/
- Pages 켜는 법: Settings → Pages → Source `Deploy from a branch` → Branch `main` / 폴더 `/ (root)` → Save
  (모바일 웹에서는 Settings에 Pages 메뉴가 보이지 않을 수 있습니다. PC에서 열거나 브라우저의 '데스크톱 사이트 요청'을 켜면 보입니다.)
- 검색엔진 노출 방지를 위해 `<meta name="robots" content="noindex, nofollow">`를 넣어 두었습니다.
- 입력한 데이터는 Supabase `campaigns` 테이블에 저장되어 아이폰·갤럭시·PC가 같은 목록을 봅니다. 연결이 끊기면 localStorage에 쌓아 두었다가 다시 올립니다.
- 원본 파일: `work/blog-experience/체험단_당첨_관리.html`

## 기능

- 목록: 마감 임박순 카드, 상태(미예약/예약완료/완료) 전환, 검색·정렬
- 방문 예약 일시: 카드의 `방문일 설정`/`변경` → 날짜·시간 저장 (상태가 예약완료로 바뀝니다)
- 누구랑(동행자): 방문 예약 시트·추가 시트의 칩 `엄마`·`아빠`·`다나`·`호진`(복수 선택) + 직접 입력 → `companion` 배열로 Supabase에 저장, 카드 배지(`📅 12/8(화) 18:30 방문 예정 · 엄마`)·캘린더 칩·상세에 표시
- 캘린더: `캘린더` 버튼으로 월간 전환, 초록=방문 예약 / 살구=리뷰 마감, 날짜를 누르면 그날 상세 카드
- 지도·내비: 매장명 또는 `📍 네이버 지도` → 네이버 지도 검색, `🚗 네비 연결` → 네이버 지도 앱 내비(없으면 웹 길찾기)
