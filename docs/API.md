# 같이가 (가제) · API 계약 초안

공통 경로는 /v1이다. 로그인 외에는 서비스 세션이 필요하다. 연결 해제 콜백은 별도 발신자 검증과 중복 처리를 적용한다.

| 메서드 | 경로 | 동작 |
| --- | --- | --- |
| POST | /auth/toss, /auth/logout | 인가 코드 교환과 가입 또는 로그아웃 |
| GET, PATCH, DELETE | /users/me | 내 정보 조회·수정·탈퇴 |
| GET, POST | /trips | 내 여행 목록·생성 |
| GET, PATCH, DELETE | /trips/{id} | 여행 상세·수정·삭제 |
| POST | /invitations/join | 본문의 초대 토큰으로 참여 |

다음 경로는 /v1/trips/{id} 아래에 둔다.

| 메서드 | 경로 | 동작 |
| --- | --- | --- |
| POST, DELETE | /invitations, /invitations/{inviteId} | 발급·회수 |
| GET, DELETE | /members, /members/{memberId} | 목록·나가기 또는 내보내기 |
| POST | /transfer | 방장 위임 |
| GET, POST | /places, /schedule-items, /expenses | 목록·생성 |
| GET, PATCH, DELETE | /places/{placeId}, /schedule-items/{itemId}, /expenses/{expenseId} | 개별 조회·수정·삭제 |
| PUT, DELETE | /places/{placeId}/vote | 내 투표 설정·취소 |
| PUT | /schedule-items/order | 날짜·순서 ID 목록과 버전으로 일괄 변경 |
| GET | /settlement | 개인별 잔액과 송금 제안 |

지출 생성 시 Idempotency-Key를 요구한다. 같은 키와 본문은 기존 결과를 반환하고 본문이 다르면 409를 반환한다. 지출과 분담금은 함께 커밋한다. 일정 순서 변경은 해당 날짜의 모든 항목을 정확히 한 번씩 포함해야 한다.

잘못된 입력은 400, 미인증은 401, 참여자의 권한 부족은 403, 비참여자의 리소스 접근은 404, 버전 충돌은 409, 호출 제한은 429로 처리한다. 오류에는 코드와 요청 ID를 포함하고 내부 예외는 숨긴다.
