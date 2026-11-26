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

### 결제 승인 중 취소되거나 좌석이 회수되면 돈만 빠져나가는 문제
**문제**
`confirmPayment`가 트랜잭션 하나 안에서 Toss 승인 API를 호출하고 있었습니다. 외부 승인과 DB 커밋은 하나로 묶을 수 없어서, 두 가지 경우에 돈은 빠져나갔는데 좌석이 남에게 다시 팔릴 수 있었습니다.
1. 승인은 성공했는데 그 뒤 커밋이 실패하는 경우: 예약이 `PENDING_PAYMENT`로 남고, 홀드 만료 스케줄러가 좌석을 회수합니다.
2. 승인 응답을 기다리는 동안 사용자가 예매를 취소하는 경우: 환불 없이 좌석만 풀립니다.

추가로, 외부 응답을 기다리는 동안 DB 커넥션을 계속 잡고 있었습니다.

**해결**
- `PENDING_CONFIRM` 상태를 새로 두고, **승인을 시도한다는 사실을 먼저 커밋한 뒤** 외부 API를 호출하게 바꿨습니다. 회수 스케줄러는 `PENDING_PAYMENT`만 대상으로 하기 때문에, 이후 어느 단계에서 죽더라도 좌석은 잠긴 채로 남습니다.
- `PENDING_CONFIRM` 상태인 예매를 취소하려 하면 `409 PAYMENT_CONFIRM_IN_PROGRESS`를 돌려줍니다.
- 실패를 원인에 따라 다르게 처리합니다.
  - Toss가 **명시적으로 거절**한 경우: 승인되지 않은 게 확실하므로 좌석을 바로 되돌립니다.
  - **타임아웃이나 네트워크 오류**인 경우: 승인됐는지 알 수 없으므로 좌석을 잠근 채로 둡니다. 결제됐을지 모르는 좌석을 다시 파는 것보다 묶어두는 쪽이 피해가 작다고 판단했습니다.
- 외부 호출을 트랜잭션 밖으로 빼서, 응답을 기다리는 동안 DB 커넥션을 잡고 있지 않게 했습니다.

**검증**
`HoldAndQueueGateTest`로 확인합니다: 승인 중인 예매는 취소가 거절되는지, 거절 응답이면 좌석이 복구되는지, 타임아웃이면 좌석이 유지되는지.

### 취소와 결제 승인이 동시에 오면 둘 다 성공하는 문제
**문제**
취소, 결제 승인, 홀드 만료 회수 세 경로가 모두 같은 예약 행을 락 없이 읽고 고쳤습니다. 그래서 둘이 같은 `PENDING_PAYMENT`를 동시에 읽으면 서로의 결과를 덮어썼습니다. 그 결과 **"취소됐습니다" 응답이 나갔는데 실제로는 환불 없이 PAID로 확정되는** 경우가 생겼습니다. 이와 별개로, 이미 취소되거나 홀드가 만료된 예약도 결제 승인으로 넘어가고 있었습니다. 좌석이 이미 다른 사람에게 팔린 뒤라면 돈을 받고 그 좌석을 SOLD로 덮어쓰게 됩니다.

**해결**
- 세 경로의 조회에 행 락(`PESSIMISTIC_WRITE`)을 걸어 하나씩 순서대로 처리되게 했습니다. 락을 기다린 쪽은 바뀐 상태를 보고 판단합니다.
- 결제 승인은 `PENDING_PAYMENT` 상태에서만 진행합니다. 이미 승인 중이면 `409`(토스 API 중복 호출 방지), 취소나 만료된 예약이면 거절합니다.

**함정: 락을 걸었는데도 테스트가 실패했던 이유**
처음에는 `findByIdAndUser_Email`에 `@Lock`을 붙였습니다. 그런데 이 쿼리는 users 테이블과 조인합니다. 그래서 Hibernate가 `FOR UPDATE`를 조회에 직접 붙이지 않고, **먼저 락 없이 조회한 뒤 `select id ... for update`로 따로 락을 겁니다**(follow-on locking). 락을 얻은 시점에 손에 든 엔티티는 락을 걸기 전에 읽은 낡은 상태라서 경합이 그대로 남았습니다. SQL 로그를 보고 원인을 찾았고, 조인 없이 id로만 잠근 다음 본인 예약인지는 코드에서 확인하도록 바꿨습니다.

**검증**
`SeatReservationConcurrencyTest`에서 실제 PostgreSQL로 예약 50건에 대해 취소와 승인을 동시에 실행하고, 다음 불변식이 지켜지는지 확인합니다.
- 취소가 성공했으면 최종 상태는 CANCELLED, 좌석은 AVAILABLE
- 승인 뒤에 취소된 경우에는 반드시 환불 호출

락을 빼면 이 테스트가 실패하는 것도 확인했습니다.

### 승인 응답을 못 받은 결제가 영원히 잠겨 있는 문제
**문제**
승인 결과를 모르는 `PENDING_CONFIRM` 건은 좌석을 잠근 채로 두는데, 이걸 풀어 줄 방법이 없었습니다. 게다가 `RestTemplate`에 타임아웃이 아예 없어서, Toss가 응답하지 않으면 요청 스레드가 무한정 묶여 있었습니다. 타임아웃 처리 경로도 실제로는 실행될 일이 없었습니다.

**해결**
- `RestTemplate`에 타임아웃을 걸었습니다(연결 5초, 읽기 30초).
- 대사 스케줄러 `reconcilePendingConfirms`를 추가했습니다. 승인을 요청한 지 1분(읽기 타임아웃의 2배)이 지나도 `PENDING_CONFIRM`인 건을 Toss 결제 조회 API(`GET /v1/payments/orders/{orderId}`)로 확인해서 처리합니다.

  | Toss 결제 상태 | 처리 |
  | --- | --- |
  | `DONE`이고 금액 일치 | 예매 확정 |
  | `ABORTED` · `EXPIRED` · `CANCELED` · 결제 없음(404) | 결제 대기로 되돌림 → 홀드 만료 회수에 맡김 |
  | 진행 중, 조회 실패 | 다음 주기에 다시 확인 |
  | 금액 불일치 | 확정하지 않고 에러 로그(사람이 확인) |

- 확정과 되돌리기는 `PENDING_CONFIRM` 상태일 때만 반영되게 막았습니다. 승인 응답이 늦게 도착해서 대사와 같은 건을 동시에 확정하려 해도 **결제 기록과 누적 금액이 한 번만** 들어갑니다.

**검증**
`PaymentReconcileTest`에서 상태별 처리를 확인합니다. Toss 승인 호출이 걸려 있는 사이에 대사가 먼저 확정하는 상황도 재현했고, 상태 확인을 빼면 이 테스트가 실패하는 것을 확인했습니다.

### 대기열 토큰을 남에게 넘길 수 있는 문제
**문제**
대기열 토큰이 사용자와 묶여 있지 않았습니다. 예매 API는 토큰이 ready 상태인지만 확인했고, 진입 API는 로그인 없이도 `?userId=`로 아무 이름이나 받았습니다. 그래서 봇이 토큰을 무한정 받아 다른 계정에 넘기거나 팔 수 있었습니다.

**해결**
- 대기열 진입에 로그인을 필수로 하고, 토큰에 로그인한 사용자를 기록합니다.
- 예매할 때 토큰 주인과 로그인한 사용자가 다르면 거절합니다.
- 부하 테스트 때만 `queue.load-test-mode=true`로 `?userId=` 진입을 허용합니다(기본값 off, `loadtest:` 접두어로 실제 계정과 구분).

**남은 과제**
같은 계정이 대기열에 여러 번 들어와 앞 순번을 노리는 것은 아직 막지 않습니다. 계정당 이벤트별로 토큰을 하나만 두는 처리가 다음 단계입니다.

## 구조

```mermaid
graph TD
    Client["브라우저 (React)"] -->|HTTP / WebSocket| App["Spring Boot"]
    App --> DB[("PostgreSQL")]
    App -->|대기열| Redis[("Redis")]
    App -->|결제 승인·조회| Toss["Toss Payments"]
    App -->|질문| RAG["FastAPI (RAG)"]
    RAG --> Chroma[("ChromaDB")]
    RAG --> OpenAI["OpenAI"]
```

주요 테이블 관계:

```mermaid
erDiagram
    Users ||--o{ Reservation : makes
    Users {
        Long id
        String email
        String name
        Role role
    }

    Reservation ||--|{ ReservationSeat : contains
    Reservation {
        Long id
        String orderId
        int totalPrice
        Status status
    }

    Event ||--|{ Showtime : has
    Event {
        Long id
        String title
        LocalDate date
    }

    Showtime ||--o{ SeatInventory : manages
    
    Venue ||--|{ Event : hosts
    Venue ||--|{ Seat : contains
    
    Seat ||--o{ ReservationSeat : mapped_to
    Seat {
        Long id
        String seatNumber
        String section
    }
```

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
