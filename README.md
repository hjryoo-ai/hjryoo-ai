# 백엔드 개발자 / Backend Engineer

Java와 Spring으로 5년 넘게 기업 업무 시스템을 개발하고 운영했습니다. 주로 인사·결재 업무와 외부 시스템 연동을 맡았습니다. 개인 프로젝트에서는 이체 응답이 유실되거나 지급 요청이 겹칠 때도 거래 기록을 정확히 유지하는 방법을 실험합니다.

I’ve spent over five years building and operating enterprise systems with Java and Spring, mainly in HR, approvals and system integration. In my personal projects, I explore how to keep transaction records consistent when responses go missing or payouts overlap.

**관심 분야 / Interests**  
트랜잭션과 동시성 제어 · 비동기 처리와 장애 복구 · 업무 규칙의 버전 관리 · 회귀 테스트  
Transactions and concurrency · Asynchronous processing and recovery · Versioned business rules · Regression testing

## 대표 프로젝트 / Selected projects

### 이체 응답이 유실되면 / When a transfer response goes missing

[paycore-kr-payment-platform](https://github.com/hjryoo-ai/paycore-kr-payment-platform) · [대사 테스트 / Reconciliation tests](https://github.com/hjryoo-ai/paycore-kr-payment-platform/blob/main/recon-batch/src/test/java/kr/paycore/recon/match/ReconBatchIT.java)  
Java 21 · Spring Boot 4.1 · Oracle · JMS · Kafka

청산망이 이체를 처리한 뒤 응답만 유실될 수 있습니다. 이체를 다시 보내지 않고 상태를 조회한 뒤, 일 마감에 결제 내역·청산 파일·원장을 대사합니다.

A transfer can settle even if the reply never arrives. PayCore queries the transfer status without resending the payment and reconciles payment records, the clearing file and the ledger at day’s end.

### 월 마감 이후에 도착한 실적 / Late arrivals after month-end close

[shipping-bpp](https://github.com/hjryoo-ai/shipping-bpp) · [마감 테스트 / Month-end tests](https://github.com/hjryoo-ai/shipping-bpp/blob/main/src/test/java/com/example/bpp/performance/MonthEndCloseScenarioTests.java)  
Java 27 · Spring Boot 4.2 · Spring Modulith · Spring Batch · PostgreSQL

가상 해운사의 월별 실적을 반영하기 전에 건수와 합계를 원천 자료와 대조합니다. 마감 시 계획 대비 차이와 지표를 고정하고, 늦게 도착한 실적은 사유를 남기고 거부합니다.

For a simulated shipping business, the batch accepts a load only when counts and totals match the source. Month-end close freezes variances and KPIs. The system rejects late records and logs the reason.

### 수수료 한도를 두고 경합하는 요청 / Concurrent payouts against a shared limit

[ga-commission-engine](https://github.com/hjryoo-ai/ga-commission-engine) · [동시성 테스트 / Concurrency test](https://github.com/hjryoo-ai/ga-commission-engine/blob/main/commission-system/commission-infra/src/integrationTest/java/ga/comm/infra/it/OracleLimitRaceIT.java)  
Java 21 · Oracle · Spring Batch

수수료 한도를 확인할 때부터 원장에 기록할 때까지 같은 행을 잠급니다. Oracle에서 두 요청을 동시에 실행해 두 번째 요청이 갱신된 잔여 한도를 적용하는지 확인했습니다.

A row lock covers both the commission limit check and the ledger entry. An Oracle test runs two competing requests and checks that the second sees the updated balance.

### 탐지율과 실제 입장률 / Bot detection versus admission

[shardgate](https://github.com/hjryoo-ai/shardgate) · [실험 보고서 / Load study](https://github.com/hjryoo-ai/shardgate/blob/main/docs/REPORT.ko.md)  
Go · Redis · Kafka · k6

샤드 기반 가상 대기열에서 격리 해제 정책을 바꿨습니다. 탐지율이 비슷해도 실제로 입장한 봇의 비율은 달라져, 두 지표를 나눠 비교했습니다.

In a sharded waiting room, changing how users left isolation altered bot admissions even when detection rates barely moved. I measured both outcomes under load.

## 분야별 개인 프로젝트 / More personal projects

### 송금·매출·배송 / Remittance, revenue and delivery

| 저장소 / Repository | 구현 내용 / Implementation |
| --- | --- |
| [borderless-remittance](https://github.com/hjryoo-ai/borderless-remittance) | 모의 장애에서 중복 지급을 재현하고 같은 시도에 동일한 지급 키를 쓰도록 수정했습니다.<br>Reproduces a duplicate payout in a simulation and shows how a stable retry key prevents it. |
| [revenue-hub](https://github.com/hjryoo-ai/revenue-hub)<br>[지표 테스트 / Metric tests](https://github.com/hjryoo-ai/revenue-hub/blob/main/src/lib/metrics/calculate.integration.test.ts) | Stripe 이력으로 매출과 이탈률을 계산하고 빈 기간과 하루치 데이터를 테스트했습니다.<br>Calculates revenue and churn from Stripe data, with tests for empty and single-day reports. |
| [dawnline](https://github.com/hjryoo-ai/dawnline) | 비용과 배송 제약으로 경로를 고르고 미배정 주문의 원인을 구분했습니다.<br>Ranks feasible routes by cost and records which constraint left each order unassigned. |

### 보험과 고객정보 / Insurance and customer data

| 저장소 / Repository | 구현 내용 / Implementation |
| --- | --- |
| [ga-agent-portal](https://github.com/hjryoo-ai/ga-agent-portal) | 엔진 이벤트를 재생해 설계사별 예상액·확정액·지급액과 잔여 한도를 보여줍니다.<br>Replays engine events to show estimated, confirmed and paid commissions and remaining limits. |
| [ga-commission-copilot](https://github.com/hjryoo-ai/ga-commission-copilot) | 가상 명세와 사규를 바탕으로 LLM이 제시한 금액과 인용을 검증합니다.<br>Checks an LLM’s figures and citations against synthetic statements and fictional policies. |
| [ga-disclosure](https://github.com/hjryoo-ai/ga-disclosure) | 비교설명 확인서에 서명을 연결하고 내보낸 파일과 영수증으로 보관본을 검증합니다.<br>Binds signatures to sealed disclosures and verifies archived copies from an export and receipt. |
| [insu-hr](https://github.com/hjryoo-ai/insu-hr) | 직원과 설계사 역할을 분리하고 교육·보증·제재 이력이 바뀔 때 자격을 다시 판정합니다.<br>Models multiple roles per person and rechecks agent eligibility when supporting records change. |
| [ga-ref](https://github.com/hjryoo-ai/ga-ref) | 동의 등록과 수신거부가 연락 가능 여부를 바꾸는 과정을 HTTP로 검증했습니다.<br>Tests how consent and opt-out change contact permissions across API calls. |
| [rate-guard](https://github.com/hjryoo-ai/rate-guard) | 요율 버전으로 영향 범위를 찾아 관리자 롤백 후 해당 건만 재계산합니다.<br>Uses rate versions to recalculate affected records after an administrator rolls back a change. |
| [insu-private](https://github.com/hjryoo-ai/insu-private) | 토큰으로 고객정보를 참조하고 파기 후 원문과 복제본의 접근 상태를 확인합니다.<br>Uses tokens for customer records and checks access to originals and replicas after erasure. |

### 문서와 커뮤니케이션 / Documents and communication

| 저장소 / Repository | 구현 내용 / Implementation |
| --- | --- |
| [pdf-form-system](https://github.com/hjryoo-ai/pdf-form-system) | 한글 입력과 회전된 PDF에서 텍스트 위치가 어긋나는 문제를 픽셀 비교로 찾습니다.<br>Detects misplaced Korean text on PDF forms and rotated pages through pixel comparisons. |
| [insu-call-qa](https://github.com/hjryoo-ai/insu-call-qa) | LLM이 인용한 발화를 전사문과 대조하고 검증되지 않은 상담은 사람이 검수합니다.<br>Checks the model’s quotes against call transcripts and routes unresolved cases to reviewers. |
| [internal-messenger](https://github.com/hjryoo-ai/internal-messenger) | 한글 부분 일치 검색에 채널 권한을 적용하고 삭제된 대화의 감사용 내보내기를 분리했습니다.<br>Scopes Korean substring search by membership and restricts deleted content to audit exports. |
| [multi-guest-live](https://github.com/hjryoo-ai/multi-guest-live) | 참가자별 오디오 구독 누락을 감지해 복구하고 입장 순서를 바꿔 재현합니다.<br>Detects missing audio subscriptions, retries them and tests different participant join orders. |

### 자동화 도구 / Automation tools

| 저장소 / Repository | 구현 내용 / Implementation |
| --- | --- |
| [space-forecast](https://github.com/hjryoo-ai/space-forecast) | 지역별 일일 예보와 긴급 우주기상 알림을 별도 큐로 발송합니다.<br>Sends daily local forecasts and urgent space weather alerts through separate queues. |
| [session-manager](https://github.com/hjryoo-ai/session-manager) | Claude Code 세션에 메모와 별칭을 붙이고 프로젝트별로 백업하는 도구입니다.<br>A CLI for annotating, naming and backing up Claude Code sessions by project. |

## 개발 방식 / How I work

요구사항과 도메인 모델을 정의하고 주요 설계 결정을 기록합니다. Claude Code와 Codex를 구현·테스트·리뷰에 활용하며, 변경 사항은 설계 문서와 테스트 결과를 직접 대조해 검토합니다.

I define the requirements and domain model, document the key design decisions and review the results. I use Claude Code and Codex for implementation, tests and code review, then check changes against the design and test evidence.
