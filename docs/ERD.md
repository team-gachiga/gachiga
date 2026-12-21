# 같이가 (가제) · 논리 데이터 모델

MySQL 8.4 LTS와 JPA 기준 초안이다. 각 테이블은 별도 기본 키를 둔다.

| 테이블 | 주요 속성 | 제약 |
| --- | --- | --- |
| users | 보호된 토스 식별자, nickname, status | 중복 가입 방지 |
| trips | title, destination, country_code, timezone, currency, start_date, end_date, version | 시작일 ≤ 종료일 |
| trip_members | trip_id, user_id, role, joined_at, left_at | 여행·회원별 한 행 |
| invitations | trip_id, token_digest, expires_at, revoked_at | digest 유일, 원문 미저장 |
| places | trip_id, creator_member_id, provider, external_id, user_label, memo | 직접 입력은 외부 ID 생략 |
| votes | trip_id, place_id, member_id | 장소·참여자 유일 |
| schedule_items | trip_id, place_id, kind, local_date, local_time, position | 여행·날짜·순서 인덱스, 장소 생략 가능 |
| expenses | trip_id, creator_member_id, payer_member_id, amount, spent_on, request_key, version | 여행·등록자·요청 키 유일 |
| expense_shares | trip_id, expense_id, member_id, amount | 지출·참여자 유일 |

회원과 여행은 참여자를 통해 다대다로 연결한다. 후보 하나에 여러 일정이 연결된다. 지출 하나에 여러 분담 행이 연결된다.

부모의 (trip_id, id) 고유 키를 참조하는 복합 외래키로 타 여행 리소스 연결을 막는다. 방장 변경은 여행 행을 잠그고 한 트랜잭션에서 처리한다. 회원 삭제가 공동 장부를 연쇄 삭제하지 않도록 한다.
