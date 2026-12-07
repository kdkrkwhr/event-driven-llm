# Event-driven LLM

[한국어](README.md) · [Full guide](docs/guide.en.md)

**Run LLM jobs through Kafka. If delivery fails, resend the saved response instead of running inference again.**

[![Running console with task status, queue and inference timings, and saved output](docs/images/console-executions.png)](docs/images/console-executions.png)

## Run locally

Docker + Compose · Default `DEMO` mode, no model download required

```sh
git clone https://github.com/kdkrkwhr/event-driven-llm.git
cd event-driven-llm
docker compose up --build -d
```

[Open the console · localhost:18080](http://localhost:18080) → **새 실행** (New execution)

```powershell
pwsh -File scripts/smoke.ps1     # verify the end-to-end flow
pwsh -File scripts/recovery.ps1  # briefly stops local Coral and Kafka
```

[Ollama](docs/guide.en.md#ollama--local-model) · [Codex CLI](docs/guide.en.md#codex-cli--use-the-windows-login) · [Job API](docs/guide.en.md#job-api)

## From request to result

[![The API saves the job and outbox in PostgreSQL; a Kafka worker saves inference output and an outbox entry before Kafka delivers the result to Coral.](docs/images/architecture.svg)](docs/images/architecture.svg)

## What if inference finishes but delivery fails?

[![Saved output remains available during a Coral outage. Only delivery is retried. The outbox keeps accepted work during a Kafka outage.](docs/images/recovery.svg)](docs/images/recovery.svg)

[GitHub Actions recovery log](https://github.com/kdkrkwhr/event-driven-llm/actions/runs/37577219714/job/112648694841) · [Recovery script](scripts/recovery.ps1) · [Delivery guarantees](docs/guide.en.md#recovery-and-delivery-guarantees)

## Screenshots

| [Kafka topology](docs/images/console-kafka.png) | [Direct rewrite vs. review first](docs/images/console-comparison.png) |
| :--- | :--- |
| [![Topics and live consumer partition assignments](docs/images/console-kafka.png)](docs/images/console-kafka.png) | [![Outputs and model execution counts for the same draft](docs/images/console-comparison.png)](docs/images/console-comparison.png) |

[Batch execution](docs/images/console-batch.png) · [Draft → review → revision](docs/images/console-workflow.png) · [Mobile](docs/images/console-mobile.png) · [Experiment notes (Korean)](docs/blog/06-codex-review-comparison.md)

<sub>Console screenshots: Sep–Oct 2026, local Ollama. Recovery verification: GitHub Actions in DEMO mode.</sub>
