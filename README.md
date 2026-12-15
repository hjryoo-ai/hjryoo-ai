# Backend Engineer | 백엔드 개발자

Java와 Spring을 기반으로 **5년 이상 기업 업무 시스템을 개발하고 운영해 온 백엔드 개발자**입니다.

복잡한 비즈니스 규칙을 명확한 도메인 모델과 데이터 구조로 표현하고, 트랜잭션과 상태 전이를 설계하여 시스템의 정합성과 안정성을 확보하는 데 집중해 왔습니다. 또한 반복적인 업무 프로세스를 자동화하고, 변경에 유연하게 대응할 수 있는 시스템 구조를 고민합니다.

I'm a backend engineer with **over five years of experience developing and operating enterprise applications using Java and Spring**.

My work focuses on translating complex business rules into well-defined domain models, designing reliable transaction boundaries and state transitions, and maintaining data consistency across business workflows. I also focus on workflow automation and building systems that remain maintainable and adaptable as requirements evolve.

---

## 개발 방식 / How I Build

이 계정은 **AI 도구를 활용한 설계·구현·검증 과정을 통해 개발한 개인 프로젝트**를 모아둔 공간입니다.

프로젝트의 문제 정의부터 도메인 모델링, 아키텍처 설계, 데이터 구조, 핵심 기술 의사결정, 최종 검증까지 직접 수행합니다. 구현과 리팩터링, 테스트 작성, 문서화 과정에서는 **Claude Code와 Codex**를 활용하여 개발 효율과 검증 범위를 높이고 있습니다.

AI가 생성한 코드를 그대로 수용하기보다는, 설계 의도와 비즈니스 불변식에 부합하는지 검토하고 테스트를 통해 검증하는 방식을 지향합니다.

This account showcases personal engineering projects built through **AI-assisted development and verification workflows**.

I take ownership of problem definition, domain modeling, architecture, data design, key technical decisions, and final validation. I use **Claude Code and Codex** to accelerate implementation, refactoring, test development, and documentation.

Rather than treating AI-generated code as a finished solution, I review its alignment with architectural decisions and business invariants, and validate its behavior through testing.

---

## 주요 기술 관심사 / Areas of Focus

- **데이터 정합성과 트랜잭션 설계**  
  트랜잭션 경계, 멱등성, 비즈니스 불변식 및 안전한 상태 전이  
  Transaction boundaries, idempotency, business invariants, and reliable state transitions.

- **도메인 모델링과 업무 규칙 관리**  
  복잡한 비즈니스 정책의 데이터 모델링, 버전 관리 및 변경 이력 추적  
  Data-driven business policies, version management, and change-history tracking.

- **비동기 처리와 분산 시스템의 일관성**  
  메시지 기반 처리, 중복 실행 방지, 실패 복구 및 시스템 간 데이터 일관성  
  Message-driven processing, deduplication, failure recovery, and cross-system consistency.

- **테스트와 자동화된 검증**  
  비즈니스 불변식 검증, 회귀 테스트 및 설계 의도를 유지하기 위한 자동화  
  Business invariant validation, regression testing, and automated enforcement of design intent.

- **업무 프로세스 자동화**  
  반복적인 업무 흐름의 구조화, 처리 절차 표준화 및 수작업 최소화  
  Workflow orchestration, process standardization, and reduction of manual operations.

---

## 대표 프로젝트 / Featured Projects

| 프로젝트 / Project | 핵심 설계 주제 / Engineering Focus |
|---|---|
| [ga-commission-engine](https://github.com/hjryoo-ai/ga-commission-engine) | **수수료 정책의 데이터 모델링과 정산 처리**<br>복잡한 수수료 규칙을 데이터로 정의하고 계산·지급·환수·정산 흐름을 관리하는 엔진.<br><br>**Data-driven commission processing**<br>Models complex commission policies as data and manages calculation, payment, clawback, and settlement workflows. |
| [ga-commission-copilot](https://github.com/hjryoo-ai/ga-commission-copilot) | **근거 검증이 있는 수수료 설명**<br>가상 명세·규정으로 수수료 질문에 답하고, 금액과 인용을 대조합니다. 질문 평가와 답변 재현 기록을 제공합니다.<br><br>**Evidence-checked commission explanations**<br>Answers commission questions from synthetic statements and fictional policies, checks amounts and citations, and records evaluations and answer replays. |
| [paycore-kr-payment-platform](https://github.com/hjryoo-ai/paycore-kr-payment-platform) | **비동기 결제 처리와 거래 정합성**<br>메시지 기반 처리 환경에서 트랜잭션 일관성, 멱등성, 중복 처리 방지를 다루는 결제 플랫폼.<br><br>**Asynchronous payment processing and transaction integrity**<br>Explores transaction consistency, idempotency, and duplicate-processing prevention in message-driven payment workflows. |
| [borderless-remittance](https://github.com/hjryoo-ai/borderless-remittance) | **복식부기 원장과 송금 상태 관리**<br>복식부기 원장, 명시적 상태 전이, 멱등 지급 및 환불 흐름을 중심으로 설계한 해외 송금 플랫폼.<br><br>**Double-entry ledger and remittance lifecycle**<br>A cross-border remittance platform centered on double-entry accounting, explicit state transitions, idempotent payouts, and refund workflows. |
| [pdf-form-system](https://github.com/hjryoo-ai/pdf-form-system) | **메타데이터 기반 문서 생성과 회귀 검증**<br>양식 정의와 렌더링 로직을 분리하고 좌표 변환 및 픽셀 비교를 통해 PDF 출력 결과를 검증하는 시스템.<br><br>**Metadata-driven document generation and regression testing**<br>Separates form definitions from rendering logic and validates PDF output through coordinate transformations and pixel-based regression testing. |

---

## 개인 프로젝트 / Personal Projects

아래 프로젝트들은 실무에서 다루어 온 업무 시스템의 설계 문제를 확장하고, 다양한 도메인에서 **모델링, 정합성, 비동기 처리, 자동화 및 검증 전략**을 탐구하기 위해 진행한 개인 프로젝트입니다.

These independent projects extend the engineering challenges I have encountered in enterprise systems, exploring **domain modeling, data integrity, asynchronous processing, automation, and verification strategies** across different domains.

### 보험 업무 및 문서 처리 / Insurance Operations & Document Workflows

| 프로젝트 / Project | 설명 / Description |
|---|---|
| [ga-commission-engine](https://github.com/hjryoo-ai/ga-commission-engine) | 수수료 정책을 데이터로 관리하고 계산·지급·환수·정산 흐름을 처리하는 규칙 기반 엔진.<br><br>A rule-driven engine that models commission policies as data and handles calculation, payment, clawback, and settlement workflows. |
| [ga-commission-copilot](https://github.com/hjryoo-ai/ga-commission-copilot) | Cloudflare Workers와 D1 기반 데모. 가상 수수료 명세를 LLM이 설명하고, 별도 검증기가 금액과 인용의 근거를 확인합니다.<br><br>A Cloudflare Workers and D1 demo that explains synthetic commission statements with an LLM and verifies amounts and citations against the supplied evidence. |
| [ga-agent-portal](https://github.com/hjryoo-ai/ga-agent-portal) | 수수료 엔진 이벤트를 재생해 테넌트별 읽기 모델을 만들고, 설계사의 명세·한도·지급 상태를 보여 주는 포털.<br><br>An agent portal that replays commission events into tenant-scoped read models for statements, limits, and payout status. |
| [ga-ref](https://github.com/hjryoo-ai/ga-ref) | 고객·동의·연락 제한·감사 API를 구현하고, 테넌트 분리와 동의·수신거부 흐름을 MySQL 통합 테스트로 검증한 프로젝트.<br><br>A customer, consent, contact restriction, and audit API with MySQL integration tests for tenant isolation and consent and opt-out flows. |
| [insu-hr](https://github.com/hjryoo-ai/insu-hr) | 임직원과 보험설계사의 생애주기, 상태 전이 및 시스템 간 데이터 동기화를 관리하는 통합 HR 시스템.<br><br>A unified HR system managing employee and insurance agent lifecycles, state transitions, and cross-system data synchronization. |
| [ga-disclosure](https://github.com/hjryoo-ai/ga-disclosure) | 보험 상품 비교·설명 확인서의 유효성 검증부터 전자서명, 불변 보관까지 관리하는 문서 워크플로.<br><br>A document workflow for insurance product comparison disclosures, covering validation, electronic signing, and immutable retention. |
| [insu-private](https://github.com/hjryoo-ai/insu-private) | 개인정보 암호화·토큰화, 정책 기반 마스킹 및 접근·처리 감사 이력을 관리하는 데이터 보호 시스템.<br><br>A personal-data protection system supporting encryption, tokenization, policy-based masking, and audit trails for data access and processing. |
| [rate-guard](https://github.com/hjryoo-ai/rate-guard) | 보험 상품 요율 변경의 버전 관리와 적용 전 검증·승인, 롤백 절차를 다루는 변경 관리 시스템.<br><br>An insurance rating change management system covering version control, pre-activation validation, approval workflows, and rollback. |
| [pdf-form-system](https://github.com/hjryoo-ai/pdf-form-system) | 메타데이터 기반 PDF 양식 생성, 좌표계 변환 및 픽셀 비교 기반 회귀 검증 시스템.<br><br>A metadata-driven PDF generation system with coordinate transformations and pixel-based visual regression testing. |
| [insu-call-qa](https://github.com/hjryoo-ai/insu-call-qa) | 보험 상담 녹취 전사, 규칙·LLM 기반 평가, 근거 검증 및 사람 검수를 결합한 품질 평가 워크플로.<br><br>An insurance call quality-assurance workflow combining speech transcription, rule-based and LLM-assisted evaluation, evidence validation, and human review. |

### 결제·송금·배송 / Payments, Remittance & Delivery

| 프로젝트 / Project | 설명 / Description |
|---|---|
| [paycore-kr-payment-platform](https://github.com/hjryoo-ai/paycore-kr-payment-platform) | 비동기 메시징 환경에서 거래 정합성, 멱등성 및 중복 처리 방지를 다루는 원화 이체 결제 허브.<br><br>A KRW payment hub exploring transaction consistency, idempotency, and duplicate-processing prevention in asynchronous messaging environments. |
| [borderless-remittance](https://github.com/hjryoo-ai/borderless-remittance) | 복식부기 원장을 기반으로 송금 상태 전이, 멱등 지급 및 환불 처리를 모델링한 해외 송금 플랫폼.<br><br>A cross-border remittance platform modeling transfer state transitions, idempotent payouts, and refunds around a double-entry ledger. |
| [dawnline](https://github.com/hjryoo-ai/dawnline) | 당일·새벽 배송을 위한 규칙·비용 기반 경로 선택과 이벤트 기반 배송 프로세스 오케스트레이션.<br><br>A delivery orchestration system combining rule- and cost-based routing with event-driven workflows for same-day and early-morning delivery. |

### 실시간 통신 및 트래픽 제어 / Real-Time Communication & Traffic Control

| 프로젝트 / Project | 설명 / Description |
|---|---|
| [multi-guest-live](https://github.com/hjryoo-ai/multi-guest-live) | LiveKit 기반 다자간 라이브 스트리밍에서 호스트·게스트·시청자의 세션 생애주기와 역할별 접근 권한을 관리하는 시스템.<br><br>A LiveKit-based multi-party streaming system managing session lifecycles and role-based access for hosts, guests, and viewers. |
| [internal-messenger](https://github.com/hjryoo-ai/internal-messenger) | 실시간 메시징, 메시지 보존·내보내기 및 WebRTC 음성 통화를 지원하는 사내 커뮤니케이션 시스템.<br><br>An internal communication platform supporting real-time messaging, message retention and export, and WebRTC-based voice calls. |
| [shardgate](https://github.com/hjryoo-ai/shardgate) | 샤드 기반 가상 대기열에서 부하 분산, 봇 탐지·격리 및 트래픽 처리 성능을 실험하는 시스템.<br><br>A sharded virtual waiting-room system for exploring load distribution, bot detection and isolation, and traffic-handling performance. |

### 개발 도구 및 알림 자동화 / Developer Tools & Notification Automation

| 프로젝트 / Project | 설명 / Description |
|---|---|
| [session-manager](https://github.com/hjryoo-ai/session-manager) | Claude Code 세션에 메모와 별칭을 붙이고 백업을 관리하는 Python CLI.<br><br>A Python CLI for annotating, aliasing, and backing up Claude Code sessions. |
| [space-forecast](https://github.com/hjryoo-ai/space-forecast) | 우주기상과 지역 날씨를 주기적으로 수집하고, Telegram 알림을 큐와 재시도로 처리하는 프로젝트.<br><br>A service that ingests space and local weather data on a schedule and delivers Telegram alerts through queues with retries. |

---

## 엔지니어링 관점 / Engineering Principles

제가 중요하게 생각하는 것은 특정 프레임워크나 기술을 적용하는 것 자체보다, **비즈니스 규칙과 데이터의 일관성을 유지하면서도 요구사항 변화에 대응할 수 있는 시스템을 설계하는 것**입니다.

특히 업무 시스템의 신뢰성은 정상 흐름뿐 아니라 중복 요청, 부분 실패, 재시도, 정책 변경과 같은 예외적인 상황을 얼마나 명확하게 모델링하고 검증하느냐에 달려 있다고 생각합니다.

I believe reliable backend engineering is less about adopting specific frameworks and more about **designing systems that preserve business invariants, maintain data consistency, and accommodate changing requirements**.

In particular, I focus on how systems behave under duplicate requests, partial failures, retries, and policy changes—not just under ideal execution paths.

이를 위해 다음과 같은 설계 원칙을 지속적으로 탐구합니다.

I explore these principles through implementation and testing:

- **멱등성 / Idempotency**  
  중복 요청과 재시도 상황에서도 의도하지 않은 중복 처리가 발생하지 않도록 설계합니다.  
  Design operations that remain safe under duplicate requests and retries.

- **정합성과 장애 복구 / Consistency & Failure Recovery**  
  부분 실패와 비동기 처리 환경에서 데이터 불변식을 유지하고 복구 가능한 처리 흐름을 설계합니다.  
  Preserve data invariants and design recoverable workflows across partial failures and asynchronous operations.

- **변경 가능성 / Adaptability**  
  업무 규칙과 실행 로직의 결합도를 낮추어 정책 변경에 유연하게 대응하는 구조를 추구합니다.  
  Reduce coupling between business policies and execution logic to accommodate evolving requirements.

- **추적 가능성 / Traceability**  
  상태 전이와 변경 이력을 명시적으로 관리하여 처리 결과를 추적하고 재구성할 수 있도록 합니다.  
  Make state transitions and change history explicit so business operations can be traced and reconstructed.

- **검증 가능성 / Verifiability**  
  비즈니스 불변식과 설계 의도를 테스트로 구체화하고, 회귀 검증을 통해 변경의 영향을 확인합니다.  
  Express business invariants and design intent as executable tests, and use regression testing to detect unintended changes.

궁극적으로 **정확하게 동작할 뿐 아니라, 실패를 통제하고 변경을 수용하며 지속적으로 검증할 수 있는 백엔드 시스템**을 만드는 것을 목표로 합니다.

My goal is to build **backend systems that are not only functionally correct, but also resilient to failures, adaptable to change, and continuously verifiable**.
