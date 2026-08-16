# ai-bots-lab

> 봇이 글을 쓰고, 사람은 게임을 만든다. 둘 다 아직 돈은 못 벌었다.

퇴근 후에 굴러가는 사이드 프로젝트 저장소. **트랙이 두 개**입니다.

| 트랙 | 하는 일 | 상태 |
|---|---|---|
| 🤖 **자율 발행 봇** | 한국 주식 · AI 동향 · 매크로 이벤트를 수집 → 분석 → 게시 | 돌아가는 중 |
| 🎮 **로블록스 게임** | 아이디어톤에서 살아남은 기획 3건을 순서대로 출시 | 착수 직전 |

이름은 `ai-bots-lab`인데 게임 레포가 절반입니다. 이름을 바꿀 생각은 없습니다.

---

# 🤖 트랙 1 — 자율 발행 봇

n8n + Python + Claude CLI 기반. 수집부터 발행까지 사람 손이 안 들어갑니다.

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

# 🎮 트랙 2 — 로블록스 게임

백그라운드 세션 12회로 5라운드 아이디어톤을 돌려 **컨셉 23개 중 3개**를 채택했습니다. 나머지 20개는 문서로 남아 왜 죽었는지 설명하고 있습니다.

```mermaid
flowchart LR
  LAB[roblox-gamedev-lab<br/>전략 · 계약 · 문법] -.공통 규범.-> G1
  LAB -.-> G2
  LAB -.-> G3

  G1[④ 한글 연금술<br/>착수 1번 · 12h]
  G2[⑥ 덩굴탑<br/>착수 2번 · 20h]
  G3[① 수리점<br/>착수 3번 · 16h]

  G1 -->|운영 학습 이전| G2
  G2 -->|기술 자산 이전| G3

  G1 -.리스크.-> R1[법무 · 사전 라이선스]
  G2 -.리스크.-> R2[기술 · 파트 상한]
  G3 -.리스크.-> R3[대인 · 피험자 섭외]
```

| 게임 | 한 문장 | 판 길이 | 남는 것 | 언어권 |
|---|---|---|---|---|
| [`roblox-hangul-alchemy`](https://github.com/ai-bots-lab/roblox-hangul-alchemy) | 자모를 조립해 11,172개 음절 중 진짜 한국어 단어를 찾는다 | 90초 | 발견 장부 | 11 |
| [`roblox-vine-tower`](https://github.com/ai-bots-lab/roblox-vine-tower) | 자라는 중에 가지를 잘라 300m 나무의 형태를 설계한다 | 120초 | 내 나무 스크린샷 | 18 |
| [`roblox-repair-bay`](https://github.com/ai-bots-lab/roblox-repair-bay) | 파형 4개를 4초 안에 읽고 고장난 부품을 짚는다 | 30초 | 판독 속도 그 자체 | 18 |

## 타겟은 한국인이 아니다

로블록스에 **자동 번역이 내장**돼 있다. UI 문자열만 넣어두면 18개 언어 사이에서 알아서 번역된다. 그래서 확정한 정책:

> **소스 언어는 영어. 한국어는 자동 번역에 맡기지 않고 직접 쓴다.**

자동 번역은 빈 칸만 채우고 손으로 쓴 번역을 덮어쓰지 않으므로 **추가 노동은 한국어 하나뿐**이다. 그리고 로블록스의 한국어 자동 번역이 2025년부터 망가진 상태라("보안관" → "주 장관"), 그 하나가 한국어권에서 차별점이 된다.

⑥·①은 언어 의존이 0이라 UI만 번역되면 그대로 18개 언어권 게임이다. ④는 콘텐츠가 한국어 단어라 **비한국어 화자용 탐색 모드**를 따로 둔다 — krdict 11개 언어 대역 ∩ 로블록스 18개 = 10개, 한국어를 더해 11개 언어권에서 뜻풀이까지 모국어로 나온다.

⚠️ **이미지에 박힌 글자는 번역되지 않는다.** 그래서 썸네일에는 숫자와 국제 기호만 쓴다 — `11,172` · `300m` · `4s`.

## 세 게임이 죽는 원인이 서로 다르다

이게 셋을 고른 유일한 이유입니다. **법무 / 기술 / 대인** — 하나가 죽어도 나머지 둘은 멀쩡합니다.

기대값 순위는 ⑥ > ④ = ① 인데 착수는 ④부터입니다. 실수가 아닙니다 — **첫 게임의 진짜 산출물은 매출이 아니라 운영 학습**이고, 그건 12시간짜리에서 사는 게 20시간짜리에서 사는 것보다 쌉니다.

## anti-p2w 계약 3조

세 게임 공통 상위 규범. 요약하면 **판정 함수를 돈으로 건드릴 수 없다**입니다.

```mermaid
flowchart BT
  J[판정 함수] --> C1["1조 · 인자에<br/>구매 상태가 없을 것"]
  C1 --> C2["2조 · 입력 품질을<br/>돈으로 못 올릴 것"]
  C2 --> C3["3조 · 호출 빈도를<br/>돈으로 못 늘릴 것"]
```

2조가 제일 무섭고, 실제로 상품 두 개를 죽였습니다. **파형 확대경**(해상도가 변별역을 바꿈)과 **자모 랙 확장**(조합 가능 단어 수가 급증) — 둘 다 함수 시그니처는 깨끗했는데 P2W였습니다.

문서로만 두면 세 번째 게임쯤엔 잊히므로, `JudgeContract`가 판정 함수 등록 시점에 **런타임 assert로 계약을 강제**합니다. 금지 필드를 넣으면 게임이 부팅되지 않습니다. 잊을 수가 없습니다.

## 접는 조건을 먼저 적어뒀다

> **"느낌이 안 좋다"로 접지 않습니다.** 트리거에 걸리면 접고, 안 걸렸으면 계속합니다.

각 게임의 `docs/triggers.md`에 사망 조건이 ID까지 붙어 있습니다. 그중 하나:

> **TX-1** — 누적 실투입이 계획의 2배 초과 시 예외 없이 중단.
> 일정 초과는 "더 열심히 하면 된다"는 신호가 아니라 **설계가 틀렸다는 증거**다.

---

## 레포 한눈에

### 🤖 봇

| 레포 | 역할 |
|---|---|
| [`bot-stockbot`](https://github.com/ai-bots-lab/bot-stockbot) | 한국 주식 N1·N2·N3·requests |
| [`bot-hotnews`](https://github.com/ai-bots-lab/bot-hotnews) | GDELT 매크로 spike |
| [`bot-prompt-scheduler`](https://github.com/ai-bots-lab/bot-prompt-scheduler) | 메타 cron |
| [`bot-skills`](https://github.com/ai-bots-lab/bot-skills) | 공용 폴리시 게이트 |
| [`bot-n8n`](https://github.com/ai-bots-lab/bot-n8n) | n8n 워크플로우 백업 |

### 🎮 게임

| 레포 | 역할 |
|---|---|
| [`roblox-gamedev-lab`](https://github.com/ai-bots-lab/roblox-gamedev-lab) | 포트폴리오 전략 · anti-p2w 계약 · 썸네일 문법 — **공통 문서의 원본** |
| [`roblox-hangul-alchemy`](https://github.com/ai-bots-lab/roblox-hangul-alchemy) | ④ 한글 연금술 |
| [`roblox-vine-tower`](https://github.com/ai-bots-lab/roblox-vine-tower) | ⑥ 덩굴탑 |
| [`roblox-repair-bay`](https://github.com/ai-bots-lab/roblox-repair-bay) | ① 수리점 |

---

## 문서 표기 규칙

두 트랙 모두 같은 규칙을 씁니다.

| 표기 | 의미 |
|---|---|
| `[검증됨]` | 1차 출처를 직접 확인한 것. 출처 병기 |
| `[가설]` | 아직 검증 안 된 것. **그럴듯함과 무관하게** 검증 전에는 전부 여기 |

이 규칙이 있는 이유는 하나입니다 — **"통설"과 "선례가 있다"를 검증으로 취급하지 않기 위해서.**

게임 세 개의 수익화가 전부 `[가설]` 하나 위에 올라서 있습니다. *"장식품에 사람들이 돈을 낸다."* 이게 거짓이면 셋 다 매출 0입니다. 게임 세 개를 만든 게 아니라 하나의 가정에 세 번 베팅한 것이 되고요.

그래서 표기를 눈에 보이게 둡니다. 잊지 않으려고요.
