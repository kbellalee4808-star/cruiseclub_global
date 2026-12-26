# CRUISE CLUB 홈페이지 변경 이력

## 2026-12-15 · v2 심플 버튼형 홈
- 기존 index.html(네이비 대형 배너형)을 `archive/index-v1-2026-12-15.html`로 백업 (검색 노출 안 되게 noindex 추가)
- 새 index.html: 화이트·아이보리 바탕, 네이비 글씨, 은은한 골드 포인트의 버튼형 카드 4개
  - 01 처음 오셨나요? — 소개, 환영 영상 자리, DAY 1·3·7 펼침 카드
  - 02 멤버십 제대로 누리기 — 영상 자리, 크루즈 허브 자료 바로가기 5개 (자료 중복 제작 없음)
  - 03 함께 여행하고 이야기하기 — 경험 공유(준비 중), 주간 멤버 미팅(Zoom 준비 중), 친구 한 명 소개 안내 + 링크 공유
  - 04 여행하며 일하는 삶 — 영상 자리, 희망자용 파트너 아카데미(academy.html) 연결
- 오른쪽 위 국기 언어 선택(한국어·English·日本語·简体中文), 선택 언어 기억
  - academy.html 과 같은 저장 키(`cruise-club-language`)를 써서 두 페이지 언어가 이어짐
- 외부 글꼴·라이브러리 없이 시스템 글꼴만 사용
- 메뉴별 바로가기 주소: `#first` `#membership` `#together` `#lifestyle`
- academy.html 변경 없음 / cruiseclub_hub 변경 없음

### 주소 연결 방법
index.html 아래쪽 `<script>` 안의 `CONFIG` 한 곳만 바꾸면 됩니다.
- `videos.welcome` / `videos.membership` / `videos.lifestyle` — YouTube·Vimeo·mp4 주소
- `zoomUrl` — 주간 멤버 미팅 Zoom 주소
- `shareSpaceUrl` — 여행 경험 공유 공간 주소
- `meetingSchedule` — 미팅 일정 문구 (언어별)
- `preview` — 공식 승인 후 `false`로 바꾸면 "미리보기" 문구가 사라짐

비어 있는 항목은 "준비 중"으로만 표시되고 버튼은 나타나지 않습니다.

## 2026-12-20 · v3 사진 + 2×2 버튼 첫 화면
- 첫 화면 설명 문단을 빼고 벨라님이 직접 찍은 크루즈 사진(img/hero.jpg, 위치 정보 제거)을 넣음
- 제목: "소유하지 않아도, 풍요롭게 누릴 수 있는 삶." + 한 줄 소개 + Own Less. Experience More.
- 버튼 4개를 하얀 2×2 타일로 바꿔 휴대폰 첫 화면 안에 들어오게 함 (누르면 아래에 안내가 펼쳐짐)
- 헤더 부제: GLOBAL TRAVEL & LIFESTYLE COMMUNITY
- 아래쪽에 "CRUISE CLUB의 진짜 역할" 소개 그림 추가 (TRAVEL · LIFESTYLE → COMMUNITY · CONNECTION)
- 카카오톡 공유 미리보기 이미지(img/og.jpg) 추가

## 2026-12-20 · 처음 오신 분 안내 한 장 (start.html)
- 홈 화면 바로가기 만드는 법(아이폰·안드로이드 그림 3단계) + 꼭 필요한 링크 4개(홈페이지·공식 회원 사이트·허브·웰컴 키트) + 알아둘 점
- 홈 화면 아이콘(img/icon-*.png)과 manifest.webmanifest 추가 — 바로가기 아이콘이 크루즈 사진으로 보임
- start.html 은 검색 노출 안 되게 noindex

## 2026-12-21 · 화요일 멤버십 설명회 연결
- 03 메뉴 "친구 한 명에게 소개하기" 아래에 화요일 밤 9시(한국 시간) Zoom 멤버십 설명회 안내와 입장 버튼 추가 (잠금 없음)
- 줌 링크를 바꿀 때는 index.html 의 CONFIG.sessionZoomUrl 한 줄만 교체

## 2026-12-26 · 카리브해 기항지 가이드 추가
- port-guide.html: 벨라님이 만든 카리브해 기항지 14곳 가이드를 그대로 추가
- 홈페이지 02 메뉴 자료 바로가기 맨 아래에 "카리브해 기항지 가이드" 연결 (4개 언어)

## 2026-12-26 · 기항지 가이드에 지도 추가
- port-guide.html 맨 위(제목 아래)에 카리브해 기항지 그림 지도(img/caribbean-map.jpg) 추가

## 2026-12-26 · 기항지 지도 새로 그림
- 실제 해안선 데이터로 14곳 전체가 들어간 지도(SVG)를 직접 그려 교체, 번호·이름을 누르면 해당 기항지 카드로 이동
- 이전 그림 지도 이미지(img/caribbean-map.jpg) 삭제

## 2026-12-26 · 기항지 가이드 정리
- 귀선 시간 계산 칸: 아이폰에서 두 입력칸이 겹치던 문제 수정, 여백 조정
- 산후안 쇼핑 체크리스트 삭제
