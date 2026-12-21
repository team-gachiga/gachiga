# 같이가 (가제)

> 친구들이 여행 후보에 투표하고, 날짜별 동선을 함께 짜고, 여행이 끝나면 함께 쓴 돈을 정산하는 **앱인토스 미니앱**

[문서 사이트 (조회 전용)](https://team-gachiga.github.io/gachiga-docs/) · [문서 저장소 (`team-gachiga/gachiga-docs`)](https://github.com/team-gachiga/gachiga-docs) · [12.21 킥오프 회의록](https://team-gachiga.github.io/gachiga-docs/meetings/2026-12-21-kickoff.html)

---

## 프로젝트 소개

단체 대화방에 흩어진 여행 장소 후보를 한 명이 정리하는 번거로움을 줄이기 위해 기획 중인 공동 여행 계획·정산 서비스입니다.

- **서비스명은 미확정**이며 `gachiga`는 저장소 식별자입니다. 앱 이름, 도메인, 패키지명은 출시 전 팀 합의로 결정합니다.
- 현재는 **초기 기획 및 검증 단계**로 실행 코드와 배포 인프라는 아직 구성되지 않았습니다. 기획안과 회의록은 별도 문서 저장소([`team-gachiga/gachiga-docs`](https://github.com/team-gachiga/gachiga-docs))에서 관리합니다.

## 핵심 기능 (초기 기획안)

| 단계 | 주요 기능 |
| --- | --- |
| **여행 준비** | 토스 로그인 후 여행 생성·초대 링크 공유, 참여자 누구나 장소 후보 등록 및 투표 |
| **일정 편성** | 후보 장소를 날짜별로 배치하고 순서 변경, 숙소·교통 정보 함께 관리 |
| **여행 중** | 미니앱 안에서 다음 목적지 경로 확인 (국내·해외 지도 정책 검증 후 확정) |
| **여행 마무리** | 지출별 결제자·부담자 지정 후 개인별 정산 결과 계산 및 공유 (실제 송금 제외) |

## 저장소 구성

| 저장소 | 역할 |
| --- | --- |
| [`team-gachiga/gachiga`](https://github.com/team-gachiga/gachiga) | 프로덕트 소스 코드 저장소 (현재 저장소) |
| [`team-gachiga/gachiga-docs`](https://github.com/team-gachiga/gachiga-docs) | 기획서·설계 문서·회의록 관리 및 로컬 Markdown 편집 뷰어 |

## 기획 · 설계 문서

모든 문서는 [배포된 문서 사이트](https://team-gachiga.github.io/gachiga-docs/)에서 바로 열람할 수 있으며, 문서 수정 및 커밋 방법은 [`gachiga-docs` README](https://github.com/team-gachiga/gachiga-docs#readme)를 참고하세요.

| 문서 | 다루는 질문 |
| --- | --- |
| [제품 요구사항 (PRD)](https://team-gachiga.github.io/gachiga-docs/PRD.html) | 누가 어떤 문제를 해결하며 성공을 어떻게 측정하는가? |
| [화면 설계 (DESIGN)](https://team-gachiga.github.io/gachiga-docs/DESIGN.html) | 초대에서 정산까지 어떤 화면을 거치는가? |
| [도메인 규칙 (DOMAIN)](https://team-gachiga.github.io/gachiga-docs/DOMAIN.html) · [데이터 모델 (ERD)](https://team-gachiga.github.io/gachiga-docs/ERD.html) | 누가 무엇을 변경할 수 있고 어떤 제약이 필요한가? |
| [시스템 구성 (ARCHITECTURE)](https://team-gachiga.github.io/gachiga-docs/ARCHITECTURE.html) · [API 계약 (API)](https://team-gachiga.github.io/gachiga-docs/API.html) | 클라이언트와 서버는 어디서 책임을 나누는가? |
| [지도와 검색 비용 (MAPS)](https://team-gachiga.github.io/gachiga-docs/MAPS.html) | 검색 결과 20개 제한과 지도 비용을 어떻게 다루는가? |
| [인프라와 운영 (INFRA)](https://team-gachiga.github.io/gachiga-docs/INFRA.html) | 비용과 장애 위험을 어떻게 통제하는가? |
| [개발 로드맵 (ROADMAP)](https://team-gachiga.github.io/gachiga-docs/ROADMAP.html) | 다음 단계로 넘어가는 기준은 무엇인가? |

## 현재 상태 및 다음 단계

1. **킥오프 회의 및 기획 확정** — 팀 합의 내용 반영
2. **첫 기술 검증** — [개발 로드맵](https://team-gachiga.github.io/gachiga-docs/ROADMAP.html) 기준 앱인토스 실기기 지도·길찾기 검증
3. **프로덕트 코드 셋업** — 확정된 기술 스택과 디렉토리 구조, 로컬 실행 방법을 이 README에 추가
