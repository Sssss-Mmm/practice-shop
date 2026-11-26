# Practice Shop

공연 티켓 예매 서비스입니다. 인기 공연 오픈 때처럼 사람이 한꺼번에 몰리는 상황을 가정하고 만들었습니다.

화면을 많이 만드는 것보다 **좌석 하나가 두 번 팔리지 않는 것**, **돈은 나갔는데 좌석이 없는 상황이 생기지 않는 것**에 시간을 더 썼습니다. 그래서 이 README도 기능 목록보다 [트러블슈팅](#트러블슈팅)과 [검증](#검증) 쪽이 깁니다.

- 백엔드: Spring Boot 3.5, Java 17, PostgreSQL 15, Redis 7
- 프론트: React 19, MUI 7
- 결제: Toss Payments
- 기타: 문서 기반 질의응답 챗봇(FastAPI + LangChain + ChromaDB)

## 시연

로컬에서 직접 실행해서 캡처했습니다. 공연과 포스터는 시연용으로 만든 가상 데이터입니다.

### 메인, 공연 상세

| 메인 | 공연 상세 · 회차 선택 |
| --- | --- |
| <img src="docs/images/01-home.png" width="420"> | <img src="docs/images/02-event-detail.png" width="420"> |

### 대기열

예매 버튼을 누르면 바로 좌석 화면으로 가지 않고 Redis 대기열에 먼저 들어갑니다. 아래는 2,000명이 먼저 들어가 있는 상태에서 진입한 화면입니다. 순번이 오면 좌석 선택 화면으로 자동으로 넘어갑니다.

<img src="docs/images/03-queue.png" width="420">

### 실시간 좌석 반영

좌석을 고르고 있는 사이에 다른 계정으로 C5·C6을 예매했습니다. 새로고침하지 않아도 WebSocket(STOMP)으로 받아서 바로 '예매 완료'로 바뀝니다.

| 좌석 선택 중 | 다른 사용자가 C5·C6 예매한 직후 |
| --- | --- |
| <img src="docs/images/04-seats-selected.png" width="420"> | <img src="docs/images/05-seats-realtime.png" width="420"> |

### 예매 내역, 관리자, API 문서

| 나의 예매 내역 | 관리자 일괄 등록 | Swagger |
| --- | --- | --- |
| <img src="docs/images/06-my-tickets.png" width="280"> | <img src="docs/images/07-admin-wizard.png" width="280"> | <img src="docs/images/08-swagger.png" width="280"> |

## 예매 흐름

```
대기열 진입 ─▶ 순번 대기 ─▶ 입장 토큰 발급 ─▶ 좌석 선택(10분 홀드) ─▶ 결제 승인 ─▶ 예매 확정
                                                   │                      │
                                        10분 지나면 자동 회수      응답 없으면 대사 스케줄러가 확인
```

- **대기열**: Redis sorted set으로 순번을 관리합니다. `QueueWorker`가 2초마다 앞에서부터 300명씩 입장시킵니다. 토큰은 로그인한 사용자에 묶여 있어서 다른 계정에 넘겨도 쓸 수 없습니다.
- **좌석 홀드**: 좌석을 고르면 10분 동안 잡아 둡니다. 결제하지 않으면 스케줄러가 1분마다 만료된 홀드를 풀어 줍니다.
- **동시성**: 좌석 재고와 예약 행은 비관적 락(`SELECT ... FOR UPDATE`)으로 잠급니다. 같은 좌석에 100명이 동시에 들어와도 1건만 성공합니다.
- **결제**: Toss 승인 API를 트랜잭션 밖에서 호출합니다. 승인 결과를 모르는 건은 좌석을 잠가 두고, 대사 스케줄러가 Toss에 조회해서 확정하거나 되돌립니다.
- **실시간 반영**: 좌석 상태가 바뀌면 트랜잭션이 커밋된 뒤에 STOMP로 브로드캐스트합니다. 롤백된 변경이 화면에 먼저 보이는 일을 막으려고 커밋 이후로 미뤘습니다.

그 밖에 만든 것:

- JWT(Access/Refresh) 로그인, Google OAuth2 로그인, USER/ADMIN 권한
- 공연 검색(키워드, 카테고리), 리뷰와 별점
- 관리자 페이지: 공연·공연장·회차를 한 화면에서 등록, 구역·좌석 일괄 생성, 좌석 배치 편집
- 문서 기반 챗봇: 운영 문서를 ChromaDB에 넣어 두고, 질문과 가까운 문서를 찾아 GPT-3.5로 답변

## 검증

### 좌석 동시 예매 테스트
`SeatReservationConcurrencyTest`는 Testcontainers로 실제 PostgreSQL 15를 띄워서 실행합니다(Docker 필요). 100개 스레드가 같은 좌석을 동시에 예매합니다.

| 조건 | 성공한 예약 수 |
| --- | --- |
| 비관적 락 적용 (현재 코드) | **1건** (나머지 99건은 `SEAT_ALREADY_RESERVED`) |
| `@Lock` 제거 시 | **10건 중복 예약** (동시 진입 수가 커넥션 풀 크기 10에서 막힘) |

```bash
./gradlew test --tests '*SeatReservationConcurrencyTest'
```

### 대기열 진입 부하 테스트
`scripts/load_test_queue.py`로 측정했습니다. 동시 워커 100개, `POST /api/queue/enter` 응답시간만 쟀습니다.

| 가상 유저 | 실패 | p50 | p95 | max |
| --- | --- | --- | --- | --- |
| 200 | 0 | 9ms | 537ms | 568ms |
| 500 | 0 | 5ms | 349ms | 554ms |
| 1,000 | 0 | 4ms | 80ms | 853ms |
| 2,000 | 0 | 3ms | 15ms | 686ms |

> 측정 환경: 로컬 단일 머신(WSL2, 16코어). 서버와 부하 발생기가 같은 머신에서 돌았고, Redis 7과 Postgres 15는 Docker로 띄웠습니다. 200명 구간의 p95가 높은 건 JVM 워밍업 영향으로 보입니다. 운영 환경 수치가 아닙니다.

```bash
# 서버는 부하 테스트 모드로 실행 (로그인 없이 ?userId= 진입 허용, 기본값 off)
java -jar build/libs/practice-shop-0.0.1-SNAPSHOT.jar --queue.load-test-mode=true
python3 scripts/load_test_queue.py --users 1000 --workers 100 --polls 1
```

---

## 트러블슈팅

### 1. 결제는 됐는데 좌석이 다시 팔리는 문제
**문제** Toss 승인 API를 트랜잭션 안에서 호출하고 있었습니다. 승인 직후 커밋이 실패하거나 승인 대기 중에 사용자가 취소하면, 돈은 빠져나갔는데 좌석은 풀렸습니다.

**해결**
- `PENDING_CONFIRM` 상태를 먼저 커밋한 뒤 외부 API를 호출합니다. 이 상태의 좌석은 회수하지 않고, 취소 요청은 `409`로 거절합니다.
- Toss가 명시적으로 거절하면 좌석을 바로 풀고, 타임아웃이면 잠가 둡니다. 결제됐을 수도 있는 좌석을 다시 파는 것보다 잠시 묶어 두는 편이 피해가 작다고 판단했습니다.

**검증** `HoldAndQueueGateTest`

### 2. 취소와 결제 승인이 동시에 둘 다 성공하는 문제
**문제** 취소, 승인, 홀드 회수가 같은 예약 행을 락 없이 수정했습니다. 그래서 "취소됐습니다" 응답이 나갔는데 실제로는 PAID로 남는 경우가 있었습니다.

**해결** 세 경로 모두 행 락(`PESSIMISTIC_WRITE`)을 잡게 해서 하나씩 처리되게 했습니다.

**함정** 처음엔 락을 걸었는데도 테스트가 실패했습니다. users 테이블과 조인하는 쿼리라서 Hibernate가 락 없이 먼저 읽고 나중에 따로 락을 걸었기 때문입니다(follow-on locking). SQL 로그를 보고 찾았고, id로만 락을 걸도록 바꿨습니다.

**검증** `SeatReservationConcurrencyTest`: 실제 PostgreSQL에서 예약 50건을 동시에 취소·승인합니다. 락을 빼면 실패하는 것도 확인했습니다.

### 3. 승인 결과를 모르는 결제가 계속 잠겨 있는 문제
**문제** `PENDING_CONFIRM` 건을 풀어 줄 방법이 없었습니다. 게다가 `RestTemplate`에 타임아웃이 없어서 Toss가 응답하지 않으면 스레드가 무한정 기다렸습니다.

**해결**
- 타임아웃을 걸었습니다(연결 5초, 읽기 30초).
- 대사 스케줄러를 추가했습니다. 1분이 지나도 `PENDING_CONFIRM`인 건은 Toss 조회 API로 확인해서, `DONE`이면 확정하고 실패나 만료면 되돌립니다. 금액이 다르면 에러 로그만 남기고 사람이 확인합니다.
- 늦게 온 승인 응답과 스케줄러가 같은 건을 동시에 확정해도 결제 기록은 한 번만 남습니다.

**검증** `PaymentReconcileTest`

### 4. 대기열 토큰을 남에게 넘길 수 있는 문제
**문제** 토큰이 사용자와 묶여 있지 않아서, 봇이 토큰을 대량으로 받아 다른 계정에 넘길 수 있었습니다.

**해결** 대기열 진입에 로그인을 필수로 바꾸고, 예매할 때 토큰 주인과 로그인한 사용자가 같은지 확인합니다.

**남은 과제** 한 계정이 대기열에 여러 번 들어오는 것은 아직 막지 못했습니다.

## 구조

<img src="docs/images/00-architecture.png" width="860">

주황색으로 표시한 대기열, 예매, 결제가 이 프로젝트에서 가장 공들인 부분입니다. 원본 SVG는 `docs/images/`에 있습니다.

주요 테이블 관계:

<img src="docs/images/00-erd.png" width="860">

```text
src/main/java/com/example/practice_shop
├── config        Security, Swagger, WebSocket 설정
├── controller
├── service       예매·대기열·결제 로직 (TicketingService, QueueService, QueueWorker)
├── repository
├── entity
├── integration   Toss, RAG 서버 호출
└── security      JWT, OAuth2
```

## 실행

### Docker Compose

루트에 `.env`를 만듭니다.

```properties
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_DB=shop
DB_URL=jdbc:postgresql://db:5432/shop
DB_USERNAME=postgres
DB_PASSWORD=your_password
JWT_SECRET=your_jwt_secret
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
TOSS_SECRET_KEY=your_toss_secret_key
OPENAI_API_KEY=your_openai_api_key   # 챗봇을 쓸 때만
```

```bash
docker-compose up -d --build
```

DB, Redis, 백엔드가 뜹니다.

- 백엔드: http://localhost:8084
- Swagger: http://localhost:8084/swagger-ui.html
- PgAdmin: http://localhost:5050 (`admin@local.com` / `admin`)

### 따로 실행

```bash
./gradlew bootRun                                         # 백엔드
cd practice-shop-frontend && npm install && npm start     # 프론트
cd practice-shop-rag && pip install -r requirements.txt && python main.py   # 챗봇 (http://localhost:8000/docs)
```
