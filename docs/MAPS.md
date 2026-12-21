# 같이가 (가제) · 지도 및 검색 비용 결정 기록

## 공급자 선택

여행 국가가 KR이면 카카오맵만 쓴다. 네이버지도와 회원별 지도 설정은 보류한다. 해외는 Google Maps를 쓴다. 외부 지도 앱 실행 없이 목적지까지의 경로를 확인하는 것이 출시 조건이다. 실시간 내비게이션은 제외한다.

| 용도 | 국내 | 해외 |
| --- | --- | --- |
| 일정 지도 | Kakao Maps JS | Maps JavaScript API |
| 후보 탐색 | 카카오 키워드·카테고리 검색 | Places UI Kit 검색·상세 |
| 도보·대중교통 | 카카오 경로 조회 | Maps Embed directions |
| 자동차 | 카카오모빌리티 | Maps Embed directions |

## 해외 검색

기존 개인판 커밋 0aff03f는 UI Kit의 20개 제한 때문에 REST 페이지네이션을 도입했다. 공개판은 검색량을 관찰하면서 다음 조합을 검증한다.

1. 검색 버튼으로 UI Kit을 호출한다. 첫 화면은 최대 20개를 목표로 한다. 자동완성은 보류한다. 지도 이동 후 ‘이 지역에서 재검색’을 제공한다.
2. ‘더 많은 장소 찾기’를 누르면 Text Search Pro 첫 페이지부터 목록을 교체한다. 토큰을 공유할 수 없고 결과 순서도 다를 수 있다. 선택한 후보는 Place ID로 유지한다.
3. 다음 페이지 토큰이 있을 때만 20개씩 요청한다. 전체 최대 60개이며 결과 수는 보장되지 않는다. ID·표시 이름·주소·좌표·다음 페이지 토큰만 요청한다. 평점·리뷰 수·영업 여부는 확장 요청에서 제외한다.
4. Google 응답을 통째로 저장하지 않는다. 사용자 입력과 외부 식별자를 분리한다. UI Kit 좌표 캐시는 최대 30일 후 삭제한다. 출처 표기와 각 필드 저장 허용 범위를 출시 전 재검토한다.

## 검증할 비용 가설

월 검색 2만 회, 확장률 10%, 확장당 평균 2페이지라면 UI Kit 검색 2만 건과 Pro 4천 건이다. 계획 단가로 UI Kit 월 1만 건 초과분은 1천 건당 1달러, Pro는 월 5천 건 초과분부터 1천 건당 32달러다. 이 경우 검색만 월 10달러다. UI Kit 상세 요청은 같은 무료량을 쓰고 지도 로딩은 별도다.

카카오 무료 대상 앱은 도보·대중교통 각각 일 1천 건을 계획 기준으로 삼는다. 계정 자격과 월간 통합 한도를 재확인한다. 유료 초과는 기본 비활성화한다.

검색·등록·결과 없음·재검색·확장·페이지 호출을 집계한다. 검색어와 좌표 원문은 남기지 않는다. 확장률은 확장한 검색 수를 기본 검색 수로 나눈다. 15% 이상이면 검색 조건, 30% 이상이면 REST 확대 비용을 검토한다. 등록률과 표본 크기를 함께 보고 자동 전환하지 않는다.

[카카오 쿼터](https://developers.kakao.com/docs/ko/getting-started/quota) · [구글 요금](https://developers.google.com/maps/billing-and-pricing/pricing) · [구글 약관](https://cloud.google.com/maps-platform/terms/maps-service-terms) · [Text Search](https://developers.google.com/maps/documentation/places/web-service/text-search) · [토스 지도 관련 답변](https://techchat-apps-in-toss.toss.im/t/webview/3914)
