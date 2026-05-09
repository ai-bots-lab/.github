# ai-bots-lab

n8n + Python + Claude CLI 기반 자율 콘텐츠 발행 봇 모음.
한국 주식 · AI 동향 · 매크로 이벤트를 수집 → 분석 → 게시한다.

---

## 전체 구조

```mermaid
flowchart LR
  subgraph SOURCE [데이터 소스]
    A1[KRX / DART<br/>공시·시세]
    A2[Reddit<br/>AI sub]
    A3[GDELT<br/>매크로 뉴스]
    A4[Threads<br/>댓글 webhook]
  end

  subgraph CORE [n8n 워크플로우]
    B1[bot-stockbot]
    B2[bot-aibrief]
    B3[bot-hotnews]
    B4[bot-prompt-scheduler]
  end

  GATE[bot-skills<br/>Claude 폴리시]

  subgraph OUT [채널]
    D1[Threads]
    D2[Discord]
    D3[Kit Newsletter]
  end

  A1 --> B1
  A2 --> B2
  A3 --> B3
  A4 --> B1
  B1 --> GATE
  B2 --> GATE
  B3 --> GATE
  B4 -. 공통 스케줄러 .-> B1
  B4 -. 공통 스케줄러 .-> B2
  B4 -. 공통 스케줄러 .-> B3
  GATE --> D1
  GATE --> D2
  GATE --> D3
```

> **발행 원칙**: 모든 봇은 발행 직전 `bot-skills`의 Claude 폴리시 1회만 거친다.
> Reviewer/Auditor 적부심사 없이 best-effort, 실패 시 원본 그대로 발행.

---

## bot-stockbot — 한국 주식 자율 발행

시간대별 3개 슬롯 + 사용자 신청 chain.

```mermaid
flowchart LR
  KRX[(KRX / DART)] --> N1[N1 · 09:30<br/>공시 픽]
  KRX --> N2[N2 · 16:00<br/>마감 분석]
  KRX --> N3[N3 · 주 3회<br/>gembot 발굴]
  WH[Threads 댓글<br/>webhook] --> REQ[requests<br/>2h cron]

  N1 --> POL[Claude 폴리시]
  N2 --> POL
  N3 --> POL
  REQ --> POL

  POL --> TH[Threads]
  POL --> DC[Discord]
```

| 슬롯 | 시점 | 역할 |
|---|---|---|
| **N1** | 장 시작 직후 | 공시 기반 한 종목 brief |
| **N2** | 마감 후 | 시장 동향 분석 |
| **N3** (gembot) | 주 3회 | KOSDAQ 중소형 저커버리지 발굴 |
| **requests** | 신청 시 | 댓글 → 큐 → 2h cron → mention reply |

---

## bot-hotnews — 매크로 spike 감지

```mermaid
flowchart LR
  G[(GDELT 2.1)] --> SPK[spike 감지<br/>Python]
  SPK --> CLA[Claude 분석]
  CLA --> POL[폴리시]
  POL --> TH[Threads · Phase 2]
```

매크로/금융 이벤트 급등을 GDELT에서 잡아 분석. Threads 연결은 Phase 2 작업 중.

---

## bot-aibrief — AI 동향 데일리 픽

raw 자산화로 메일·블로그 확장 가능하게 2-workflow 구조.

```mermaid
flowchart LR
  R[(Reddit<br/>AI sub)] --> COL[Collector<br/>워크플로우]
  COL --> RAW[(raw<br/>자산)]
  RAW --> PUB[Publisher<br/>워크플로우]
  PUB --> CLA[Claude<br/>심층 분석]
  CLA --> POL[폴리시]
  POL --> TH[Threads]
  RAW -. 확장 .-> NL[Newsletter]
  RAW -. 확장 .-> BL[Blog]
```

---

## bot-prompt-scheduler — 메타 cron

매분 tick + DB jobs 테이블로 임의 prompt를 스케줄링하는 단일 워크플로우.

```mermaid
flowchart LR
  TICK[매분 tick] --> Q{jobs 테이블<br/>due?}
  Q -->|yes| CMD[pre_command<br/>데이터 주입]
  CMD --> CLA[Claude CLI 실행]
  CLA --> SAVE[(결과 저장)]
  Q -->|no| SKIP[skip]
```

다른 모든 봇이 자체 cron 대신 이걸 호출하면 단일 진입점으로 통일.

---

## bot-skills — 발행 게이트

```mermaid
flowchart LR
  IN[봇 본문] --> POL[Claude 폴리시 1회]
  POL -->|성공| OK[다듬은 본문]
  POL -->|실패·타임아웃| RAW[원본 그대로]
  OK --> CH[채널 발행]
  RAW --> CH
```

이전 Reviewer/Auditor 적부심사 패턴은 **폐기**. 폴리시만 남김.

---

## bot-n8n — 워크플로우 JSON 백업

위 모든 봇의 n8n 워크플로우를 JSON으로 보관하는 저장소 (현재 11개).

---

## 레포 한눈에

| 레포 | 역할 |
|---|---|
| [`bot-stockbot`](https://github.com/ai-bots-lab/bot-stockbot) | 한국 주식 N1·N2·N3·requests |
| [`bot-hotnews`](https://github.com/ai-bots-lab/bot-hotnews) | GDELT 매크로 spike |
| [`bot-prompt-scheduler`](https://github.com/ai-bots-lab/bot-prompt-scheduler) | 메타 cron |
| [`bot-skills`](https://github.com/ai-bots-lab/bot-skills) | 공용 폴리시 게이트 |
| [`bot-n8n`](https://github.com/ai-bots-lab/bot-n8n) | n8n 워크플로우 백업 |
