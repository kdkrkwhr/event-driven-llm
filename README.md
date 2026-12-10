# Event-driven LLM

[English](README.en.md) · [로컬 실행](#실행) · [복구 테스트](#추론은-끝났는데-전달이-실패하면) · [상세 가이드](docs/guide.ko.md)

**LLM 작업을 Kafka로 처리하고, 전달이 실패하면 저장된 답변만 다시 보냅니다.**

[![실제 실행 콘솔: 작업 상태, 대기·추론 시간, 저장된 결과](docs/images/console-executions.png)](docs/images/console-executions.png)

## 요청에서 결과까지

[![API가 PostgreSQL에 작업과 Outbox를 함께 저장합니다. Kafka Worker가 추론 결과와 새 Outbox를 저장하면 Kafka를 통해 Coral로 전달합니다.](docs/images/architecture.svg)](docs/images/architecture.svg)

작업을 접수한 시점과 추론 결과가 저장된 시점에 각각 Outbox 레코드를 남깁니다. 콘솔에서 결과를 열 수 있는 시점과 Coral이 결과를 받은 시점이 다른 이유입니다.

## 실행

Docker + Compose · 기본 `DEMO` 모드, 모델 다운로드 불필요

```sh
git clone https://github.com/kdkrkwhr/event-driven-llm.git
cd event-driven-llm
docker compose up --build -d
```

[콘솔 열기 · localhost:18080](http://localhost:18080) → **새 실행**

```powershell
pwsh -File scripts/smoke.ps1     # 전체 흐름 확인
pwsh -File scripts/recovery.ps1  # 복구 테스트: 로컬 Coral·Kafka를 잠시 중지
```

[Ollama](docs/guide.ko.md#ollama--로컬-모델) · [Codex CLI](docs/guide.ko.md#codex-cli--windows-로그인-사용) · [작업 API](docs/guide.ko.md#작업-api)

## 추론은 끝났는데 전달이 실패하면?

[![Coral 장애 시 저장된 결과는 조회할 수 있습니다. 복구 후 전달만 재시도합니다. Kafka 중단 시 Outbox가 접수한 작업을 보존합니다.](docs/images/recovery.svg)](docs/images/recovery.svg)

[GitHub Actions 복구 로그](https://github.com/kdkrkwhr/event-driven-llm/actions/runs/37577219714/job/112648694841) · [복구 스크립트](scripts/recovery.ps1) · [처리 보장](docs/guide.ko.md#복구와-처리-보장)

## 실제 화면

| [Kafka 토폴로지](docs/images/console-kafka.png) | [바로 재작성 vs 검토 후 수정](docs/images/console-comparison.png) |
| :--- | :--- |
| [![토픽과 Consumer의 실제 파티션 할당](docs/images/console-kafka.png)](docs/images/console-kafka.png) | [![같은 초안, 두 경로의 결과와 호출 수 비교](docs/images/console-comparison.png)](docs/images/console-comparison.png) |

[일괄 실행](docs/images/console-batch.png) · [작성 → 검토 → 수정](docs/images/console-workflow.png) · [모바일](docs/images/console-mobile.png) · [비교 실험 기록](docs/blog/06-codex-review-comparison.md)

<sub>콘솔 캡처: 2026년 9–10월, 로컬 Ollama. 복구 검증: GitHub Actions, DEMO 모드.</sub>
