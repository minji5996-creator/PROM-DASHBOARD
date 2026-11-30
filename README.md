# SOCIAL PULSE · SNS KPI Dashboard

배포: https://minji5996-creator.github.io/PROM-DASHBOARD/

## 최신 조사: 2026-11-30

## x

팔로워0·팔로잉2·공개글15개(자체답글 포함). 공개글 누적조회500·좋아요2·답글5·재게시0·북마크0. Preview02 누적25회·좋아요1, 이전 Preview21회·좋아요1. Game Cinematic 본문83회·자체연결글71/61회. 누적관측이며 하루 발생량이 아닙니다. 티저 첫 장면과 제작과정 후속글을 비교 테스트하세요.

출처: https://x.com/promrecord

## instagram

최근30일 조회21.8만·반응6,607·프로필방문1,870·링크19, 최근7일 조회3.7만·반응836·방문482·링크2. 축약조회는 정확숫자 null로 보존. 30일 조회 비팔로워94.6%, 릴스93.1%. 프로필의 링크 목적과 고정댓글 동선을 명확히 하는 비교실험을 권장합니다. 인기11/3릴스 상세 저장161·공유145·팔로우93(상세 기간 미표시).

출처: https://www.instagram.com/accounts/insights/?timeframe=30

## threads

최근30일(10/31~11/29) 조회4,003·조회한사람2,157·반응89·순팔로워0. 최근7일(11/23~29) 조회536·조회한사람310·반응12·순팔로워-2. 프로필팔로워2,307, 인사이트2,306은 서로 다른 표시 그대로 보존. 30일 조회자 대한민국85%, 25~44세74%. 한국어 제작과정과 후속편 예고에 팔로우 이유를 붙여 비교하세요. 콘텐츠목록은 최신순 관측, 상위랭킹으로 주장하지 않습니다.

출처: https://www.threads.com/insights?days=30

## youtube

최근28일(11/1~28) 조회4.7만·시청282.9시간·순구독자-10·예상수익$3.39. 최근7일(11/22~28) 조회1.6만·77.4시간·순구독자-9·$1.16. 총구독자19,742. 축약조회는 정확숫자null. 28일 검색유입61.1%, 비구독시청시간98.5%, 신규시청자84.8%. 기존작 검색 유입을 후속영상·구독 동선으로 연결하는 실험을 권장합니다. 최근Preview02카드200회·평균조회율38%·좋아요2. 7일 선택 후에도 월간/인구통계/상위영상28일은 그대로28일 자료로 보존.

출처: https://studio.youtube.com/channel/UC0UncCw3Cmx-SHEJa0VoJog/analytics/hub_overview

## facebook

지정 Prom Record 프로필에서 스냅샷3회 실패. 계정과 오늘 수치를 확인하지 못해 null로 저장하며, 마지막 성공11/26 관측은 원래 날짜로 보존했습니다. NEURA 계정이나 Instagram 교차게시 조회를 Facebook 계정 분석으로 대체하지 않았습니다.

출처: https://www.facebook.com/profile.php?id=61595324797271

## 집계와 보존

기존 전체 이력·게시물metadata·챗봇·문의 보존. Facebook 스냅샷3회 실패, 당일null/11월26일 성공이력 보존. 축약값 exactnull+원문. IG기간은 오늘제외 공식정의로 경계계산, Threads/YT는 표시경계. Threads 프로필2307/인사이트2306 구분. YT7일 선택 후28일로 명시된 콘텐츠·오디언스는28일로 유지. 누적·이동기간 차이는 일별발생량이 아님.

총 {"metricRows":7338,"periodMetrics":1909,"audienceRows":3794,"posts":107,"dailyRuns":36}

[일일 조사 상세](DAILY-2026-11-30.md)

## 메뉴·키워드 기반 챗봇

오른쪽 아래 대화 버튼으로 시작합니다. 생성형 AI/API 호출 없이 `chatbot-flow.json`의 등록 답변과 규칙만 사용합니다. 같은 탭 새로고침 시 sessionStorage로 대화를 복원하며 초기화 시 기록을 삭제합니다.

문의 양식은 기존 PROM RECORD Supabase 테이블을 사용하도록 구현했습니다. 기존 컬럼 단위 등록 권한을 그대로 사용하며, 공개 API 문의 등록과 익명 조회 차단 및 테스트 건 삭제를 검증했습니다. 세부 답변 목록과 운영 시 확인할 정보는 [CHATBOT_GUIDE.md](CHATBOT_GUIDE.md)를 참고합니다. 독립 양식은 [contact.html](contact.html)입니다.

추가 검증: `node verify-chatbot.cjs`.
