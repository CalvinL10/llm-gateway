# llm-gateway

[![Verify Gateway](https://github.com/CalvinL10/llm-gateway/actions/workflows/verify.yml/badge.svg)](https://github.com/CalvinL10/llm-gateway/actions/workflows/verify.yml)
[![Release v0.2.1](https://img.shields.io/badge/release-v0.2.1-blue.svg)](https://github.com/CalvinL10/llm-gateway/releases/tag/v0.2.1)
[![Node.js](https://img.shields.io/badge/Node.js-24%20(CI)-339933.svg)](.github/workflows/verify.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**English** | [中文](README.zh-CN.md)

A bounded multi-agent task gateway control-plane plugin for compatible **DeepSeek Harness (`dsh`) Web** hosts. Instead of reimplementing an LLM runtime, it mounts onto the host's native models, accounts, authorized workspaces, tools, and approvals to add deterministic admission budgets, causal lineage tracing, crash-safe reconciliation, and isolated command boundaries—while leaving ordinary DSH sessions unrestricted.

**Install & Release**: [Plugin Quickstart](integrations/dsh-agent-gateway/README.en.md) · [v0.2.1 Release Notes](docs/releases/v0.2.1.en.md) · [Download Tarball](https://github.com/CalvinL10/llm-gateway/releases/tag/v0.2.1)

**Architecture & Specs** *(in Chinese)*: [System Architecture](docs/architecture.md) · [Option A Roadmap](PLAN.md) · [Engineering Rules](AGENTS.md)

> **Note**: The earlier Python FastAPI + Redis Singleflight L1 cache prototype is archived and isolated under [legacy/python-cache-experiment/](legacy/python-cache-experiment/README.md).

## Key Capabilities (`v0.2.1`)

- **Persist-Before-Admit Ledger (`ledger.js`)**: Durably records task creation, `requestId` idempotency, stream admissions, approvals/denials, and Win32 transient file-lock backoff (`EBUSY` / non-`open` `EPERM`) before invoking upstream streams.
- **Shared Tree-Level Budgets**: Traces multi-level subagent calls via `parentSession` lineage (`taskOwner`) and enforces shared root+child call caps (`maxCalls`) and optional cumulative token caps (`maxTotalTokens`, soft warning `tokenWarningRatio`) at stream admission.
- **OTel Causal Trace & Deterministic Policy Sensor (`report.js`)**: Emits redacted `gateway-otel-trace-v1` trees (`task -> attempt -> llm -> tool -> approval / denial / sensor`) and post-task `gateway-policy-sensor-v1` gates (`L1_AUTO_PASS` / `L2_AUTO_WARNING` / `L3_HUMAN_REQUIRED`) backed by read-only Git baseline/delta inspection.
- **Read-Only Prefix-Cache Telemetry**: Reports `gateway-prefix-cache-v1` hit ratios (`cacheReadTokens / (inputTokens + cacheReadTokens)`) and `PREFIX_CACHE_DROP` warnings per `(sessionId, provider, model, source)`; missing usage stays `missing`/`unreported` and is never zero-filled.
- **Crash-Safe Convergence Without Replay**: Process restart converges active tasks (`queued`, `running`, `cancel_requested`) to `unknown` with zero automatic replay; explicit read-only `reconcile` is required before continuing.
- **Fail-Closed Execution Boundary (`tools.js`, `docker-pwsh-executor.js`)**: Command execution is disabled unless `executor: docker` (`--network=none --read-only --cap-drop=ALL`) is explicitly configured; it never falls back to the host shell.

## Architecture

### Control Plane vs. Host Runtime

```mermaid
flowchart TD
    UI["Host Web UI & Panel (panel.js)<br/>/api/gateway-agent-tasks (127.0.0.1 · Auth · Origin)"]
    PLUGIN["plugin.js<br/>Registers presets · Host sessions pass through"]
    IDX["index.js · Control Plane<br/>Policy validation · Single-writer workspace lease<br/>Hooks llm/stream & session/event · Read-only Git delta"]
    LEDGER["ledger.js · TaskLedger<br/>Persist-before-Admit · parentSession tree attribution<br/>Shared maxCalls/maxTotalTokens · Win32 lock backoff"]
    REPORT["report.js<br/>Redacted publicTask / auditExport<br/>OTel trace · Policy Sensor (L1/L2/L3) · prefixCache"]
    TOOLS["tools.js · Execution Guard<br/>Root/child tool narrowing · Win32 path/link denials<br/>Read-only enforcement during reconcile"]
    DOCKER["docker-pwsh-executor.js<br/>Opt-in only · --network=none --read-only --cap-drop=ALL<br/>Fail-closed, never falls back to host shell"]
    DSH["DSH Host Kernel (Session / Agent / Spawn / Providers)"]

    UI --> IDX
    PLUGIN --> IDX
    IDX --> LEDGER
    IDX --> REPORT
    IDX --> TOOLS
    TOOLS --> DOCKER
    IDX --> DSH
    DSH -->|"llm/stream & session/event"| IDX
```

### Task & Attempt State Machine (No Auto-Replay)

```mermaid
stateDiagram-v2
    [*] --> queued: "POST create (Persist-before-Admit)"
    queued --> stopped: "Canceled in queue (0 model calls)"
    queued --> unknown: "Process restart (recover)"
    queued --> running: "Concurrency slot + workspace write lease"
    running --> completed: "turn/end completed & persisted"
    running --> limited: "Shared budget exhausted (TASK_CALL_LIMIT / TOKEN)"
    running --> failed: "Preparation error (before prompt)"
    running --> cancel_requested: "Cancel requested"
    cancel_requested --> stopped: "Tree settled & persisted"
    cancel_requested --> unknown: "Settle timeout / unconfirmed persist"
    running --> unknown: "Process restart / abrupt interruption"
    unknown --> reconciled: "Explicit read-only reconcile succeeds"
    unknown --> unknown: "Reconcile fails (write stays locked)"
    completed --> queued: "Explicit continue / supplement"
    stopped --> queued: "Explicit continue / supplement"
    limited --> queued: "Continue with approved budget increment"
    reconciled --> queued: "Explicit continue / supplement"
```

## Repository Layout

| Directory | Purpose |
| :--- | :--- |
| [integrations/dsh-agent-gateway/](integrations/dsh-agent-gateway/README.en.md) | `@llm-gateway/dsh-agent-gateway` shippable plugin core (8 root runtime modules + `presets/` + bilingual READMEs; 22 packaged files) |
| `integrations/dsh-agent-gateway/ops/` | Local managed service lifecycle (`lifecycle.mjs`), offline maintenance (`maintenance.mjs`), and offline cost attribution (`cost-report.mjs`) |
| `integrations/dsh-agent-gateway/smoke/` | Zero-credential HTTP/SSE smoke (`web-smoke.mjs`) and manual approval harness (`approval-manual.mjs`) |
| `integrations/dsh-agent-gateway/tests/` | Core security/state-machine/portability/sensor regression suites and `tests/ops/` operational tests (`31` test files) |
| [docs/](docs/architecture.md) | [Architecture](docs/architecture.md), [Runbook](docs/runbook.md), [Local Use](docs/local-use.md), [History Snapshot](docs/history-snapshot.md) *(Chinese)*, and [v0.2.1 Release Notes](docs/releases/v0.2.1.en.md) |
| [legacy/python-cache-experiment/](legacy/python-cache-experiment/README.md) | Archived Python FastAPI + Redis Singleflight L1 cache prototype (isolated from the DSH control plane) |

## Quick Verification

In the `v0.2.1` hosted baseline ([Verify Gateway #45327579046](https://github.com/CalvinL10/llm-gateway/actions/runs/45327579046) on `windows-latest`), all **272 regression tests** (`31` files), **3 documentation contracts**, **exact 22-file package boundary check**, and **zero-model HTTP/SSE smoke** (`AGENT_GATEWAY_PASS`, `realModelCalls: 0`) passed.

```powershell
# 1. Gateway core and ops regression (run serialized to prevent port/directory contention)
$core = Get-ChildItem -LiteralPath integrations/dsh-agent-gateway/tests -Filter '*.test.mjs' | Sort-Object Name | ForEach-Object FullName
$ops  = Get-ChildItem -LiteralPath integrations/dsh-agent-gateway/tests/ops -Filter '*.test.mjs' | Sort-Object Name | ForEach-Object FullName
node --test --test-concurrency=1 @core @ops

# 2. Zero-model HTTP/SSE smoke, documentation contract & shippable tarball boundary check
node integrations/dsh-agent-gateway/smoke/web-smoke.mjs --http
node --test docs/documentation.test.mjs
npm pack --dry-run ./integrations/dsh-agent-gateway
```

## Supported Scope & Honest Boundaries

- Acceptance covers **Windows, local `127.0.0.1` loopback, and compatible DSH Web hosts** only; cross-OS or public multi-tenant production readiness is not claimed.
- Automated verification uses scripted loopback fixtures (`realModelCalls: 0`) and does not run real Docker development commands or establish live-model cost/quality gains.
- Command execution remains disabled unless a supported isolated executor (`executor: docker`) is explicitly configured; it never falls back to the unisolated host shell.
- Interrupted tasks converge to `unknown` on process restart with no automatic replay; explicit read-only `reconcile` is required first.
- Missing token `usage` stays `unknown`/`missing` (never zero-filled), and `businessOutcome` / `validation` remain `unverified` / `not-established` unless separately verified; see [History Snapshot](docs/history-snapshot.md) (full P01–P12 logs are preserved in tag `archive/p01-p12-history`).

## License

Original code in this repository is licensed under the [MIT License](LICENSE). Third-party upstream packages remain governed by their respective licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
