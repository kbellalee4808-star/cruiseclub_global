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
