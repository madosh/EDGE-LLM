# EDGE-LLM (Cami Fleet)

[![CI](https://github.com/madosh/EDGE-LLM/actions/workflows/ci.yml/badge.svg)](https://github.com/madosh/EDGE-LLM/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Go 1.23](https://img.shields.io/badge/Go-1.23-00ADD8.svg)](https://go.dev)
[![Rust](https://img.shields.io/badge/Rust-stable-orange.svg)](https://www.rust-lang.org)
[![SvelteKit](https://img.shields.io/badge/SvelteKit-2-FF3E00.svg)](https://kit.svelte.dev)

A control plane and device agent system for managing **edge AI deployments at scale**.

Deploy models to devices by tag, watch each device download, verify the SHA-256, load the model, and stream live inference telemetry — all from an operator dashboard.

<!-- Demo video: record the ESP32 display while scripts/demo-failures.sh runs, save as docs/demo.gif, then uncomment.
![Cami Fleet demo](docs/demo.gif)
-->

**Measured, not claimed** ([full results](docs/results.md)):

- A real model (Qwen2.5-0.5B, 469 MB) deployed through the fleet, hash-verified on the device, then serving at **62.6 tok/s** median on CPU.
- **1,000 simulated agents**, each with its own mTLS certificate. Zero errors, heartbeat p50 11 ms, 312 MB of control-plane memory. One deployment reached all of them in 10.7 s.
- Failure paths checked on every CI run: tampered artifact refused, rollback, offline detection, certificate revocation (streams cut in 5 s).

Read more: [complete guide: every part and its role](docs/cami-fleet.html) · [design decisions](docs/decisions.md) · [field notes](docs/field-notes.md) · [ESP32 display](docs/esp32-display.md)

## How it works

```mermaid
flowchart LR
    YOU(["You"])

    subgraph SERVER["Your server or cloud"]
        DASH["Dashboard"]
        CP["Control plane"]
    end

    subgraph EDGE["At the edge"]
        DEV["Edge devices<br/>Raspberry Pi, Jetson,<br/>mini PC"]
        AI["AI model<br/>runs on the device"]
    end

    YOU -->|"1 · pick a model<br/>and devices"| DASH
    DASH <-->|"2 · deploy /<br/>live status"| CP
    CP <-->|"3 · job out /<br/>health back"| DEV
    DEV -->|"4 · verify the file,<br/>start the model"| AI

    classDef person fill:#1e1b4b,stroke:#6366f1,color:#e0e7ff
    classDef cloud fill:#0f172a,stroke:#38bdf8,color:#e0f2fe
    classDef edge fill:#1c1917,stroke:#f97316,color:#ffedd5
    classDef model fill:#1a1a2e,stroke:#a78bfa,color:#ede9fe
    class YOU person
    class DASH,CP cloud
    class DEV edge
    class AI model
    style SERVER fill:transparent,stroke:#38bdf8,stroke-dasharray:4 4
    style EDGE fill:transparent,stroke:#f97316,stroke-dasharray:4 4
```

1. **You choose** a model and which devices should get it, for example "every device in Barcelona".
2. **The control plane** keeps track of every device and deployment, and shows you live status on the dashboard.
3. **It sends the job** to each matching device over a secure connection, and each device reports its health back.
4. **Each device** downloads the model, checks it is exactly the file you published (by its SHA-256 fingerprint), and runs it locally. Answers are generated on the device, with no cloud call.

The [Architecture](#architecture) section below shows every component and connection.

---

## Features

- **Tag-based deployment as desired state** — deploy to a label selector (e.g. `location=barcelona`); a device that joins later, or changes its labels, gets the newest matching deployment when it connects
- **Staged rollout and rollback** — start with a canary percentage, promote to 100%, or roll back so every device returns to the model it ran before (usually still in its verified cache, so no download)
- **Model requirements** — a deployment can require RAM, an accelerator or a CPU architecture; devices that don't qualify are skipped with the reason instead of failing at load time
- **Ask a device** — an AI agent on the device answers questions with the model it runs, calling read-only local tools (status, cached models) through LiteRT-LM function calling
- **Verified artifacts, verified execution** — the agent streams each artifact to disk while hashing it, keeps it only if the SHA-256 matches, and the runtime loads *that exact file*
- **Per-device mTLS identity** — gRPC over TLS 1.3; each device has its own certificate, and the control plane checks every request against the certificate's name
- **Real on-device inference** — Google [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) (`litert-lm serve`), Ollama, or a stub for demos and CI
- **Honest telemetry** — time to first token from the first streamed token, decode speed from real token counts; a failing runtime shows as `error`, not as made-up numbers
- **Offline detection** — heartbeat watchdog marks devices offline after 30s
- **Event bus** — NATS for device and deployment events
- **Operator UI** — SvelteKit dashboard with fleet overview, deploy form (rollout and requirements), promote/rollback, and device detail with the agent chat

---

## Architecture

```mermaid
flowchart TB
    subgraph OPS["Operator"]
        BROWSER["Browser"]
        WEB["Web app<br/>adds API key"]
        CLI["curl · scripts"]
    end
    subgraph CP["Control plane · Go"]
        REST["REST API :8080<br/>deploy · promote<br/>rollback · ask"]
        FLEET["Targeting<br/>labels · rollout %<br/>requirements"]
        GRPC["gRPC :9090<br/>mutual TLS<br/>per-device identity"]
        FILES["Artifact server<br/>model + .sha256"]
    end
    subgraph DATA["State"]
        PG[("Postgres<br/>devices · deployments<br/>tasks")]
        CH[("ClickHouse<br/>telemetry")]
        NATS{{"NATS<br/>events"}}
    end
    subgraph EDGE["Edge device · one of N"]
        AGENT["cami-agent · Rust<br/>own certificate"]
        CACHE[("Verified cache<br/>by SHA-256")]
        RUNTIME["LiteRT-LM serve<br/>Ollama · stub"]
        TOOLS["Agent tools<br/>read-only"]
    end
    BROWSER --> WEB
    WEB -->|"/api"| REST
    CLI -->|"API key"| REST
    REST --> FLEET
    FLEET -->|"instruction"| GRPC
    REST --> PG
    REST <-.->|"events"| NATS
    REST -.->|"queries"| CH
    GRPC --> PG
    GRPC -->|"telemetry"| CH
    GRPC <-->|"jobs · status · telemetry"| AGENT
    FILES -->|"model download"| AGENT
    AGENT -->|"SHA-256 match"| CACHE
    AGENT -->|"load verified file"| RUNTIME
    CACHE -.-> RUNTIME
    AGENT -->|"tool calls"| TOOLS
    classDef person fill:#1e1b4b,stroke:#6366f1,color:#e0e7ff
    classDef cloud fill:#0f172a,stroke:#38bdf8,color:#e0f2fe
    classDef store fill:#0c1a0c,stroke:#4ade80,color:#dcfce7
    classDef edge fill:#1c1917,stroke:#f97316,color:#ffedd5
    classDef model fill:#1a1a2e,stroke:#a78bfa,color:#ede9fe
    class BROWSER,WEB,CLI person
    class REST,FLEET,GRPC,FILES cloud
    class PG,CH,NATS store
    class AGENT,CACHE,TOOLS edge
    class RUNTIME model
```

- **Operator.** The web app runs a small server that adds the API key to `/api` calls, so the key never reaches the browser. Scripts call the REST API with the key directly.
- **Control plane.** REST takes deployments, promotions, rollbacks and questions. Targeting picks the devices by label, rollout percentage and requirements (RAM, accelerator, CPU architecture). gRPC sends each device its instruction over mutual TLS. The device name comes from its certificate, never from the request.
- **State.** Postgres holds devices, deployments and agent tasks. ClickHouse stores telemetry. NATS carries device and deployment events.
- **Edge device.** The agent downloads the model, keeps it only if the SHA-256 matches, and loads that exact file into LiteRT-LM, Ollama or the stub. When asked a question, it answers with the local model and can call read-only tools first. Every device repeats this; on connect, each gets the newest deployment that matches it.

---

## Quick Start

```bash
git clone https://github.com/madosh/EDGE-LLM.git
cd EDGE-LLM
cp .env.example .env
docker compose up --build
```

Open **http://localhost:5173** — two simulated devices appear within ~60 seconds. They run the **stub** backend, so the quick start works offline with no model download. For real inference, see [Real on-device inference with LiteRT-LM](#real-on-device-inference-with-litert-lm).

Requires Docker Engine 26+ and Compose 2.23+ (each container mounts only its own certificate directory, using volume `subpath`).

### Deploy a model

```bash
SHA=$(cat artifacts/sample-gemma-4-e2b.tar.gz.sha256)

curl -s -X POST http://localhost:8080/api/deployments \
  -H "X-Api-Key: changeme" \
  -H "Content-Type: application/json" \
  -d "{
    \"model_id\": \"gemma-4-e2b\",
    \"artifact_url\": \"http://control-plane:8080/artifacts/sample-gemma-4-e2b.tar.gz\",
    \"artifact_sha256\": \"$SHA\",
    \"tag_selector\": {\"location\": \"barcelona\"}
  }" | jq .
```

Each device cycles through `pending → downloading → verifying → running` within seconds. The sample artifact is a placeholder file, so only the stub backend can "run" it; a real runtime rejects it.

An empty `tag_selector` targets every device and must be confirmed with `"all_devices": true`.

### Canary, promote, roll back

```bash
# 1. Send a new model to 10% of matching devices, only those with 4 GB+ RAM.
curl -s -X POST http://localhost:8080/api/deployments -H "X-Api-Key: changeme" \
  -H "Content-Type: application/json" -d "{
    \"model_id\": \"gemma-4-e2b\", \"artifact_url\": \"...\", \"artifact_sha256\": \"$SHA\",
    \"tag_selector\": {\"location\": \"barcelona\"},
    \"rollout_percent\": 10,
    \"requirements\": {\"min_mem_mb\": 4096}
  }" | jq .targeting      # → which devices got it, which were skipped and why

# 2. Looks good: promote to everyone.
curl -s -X POST http://localhost:8080/api/deployments/$ID/promote -H "X-Api-Key: changeme" \
  -d '{"rollout_percent": 100}'

# 3. Or not: roll back. Devices return to the model they ran before.
curl -s -X POST http://localhost:8080/api/deployments/$ID/rollback -H "X-Api-Key: changeme"
```

The rollout is deterministic per device: raising the percentage only ever adds devices.

### Ask a device

```bash
curl -s -X POST http://localhost:8080/api/devices/$DEVICE_ID/tasks -H "X-Api-Key: changeme" \
  -d '{"prompt": "How much free memory do you have, and which model are you running?"}'
curl -s http://localhost:8080/api/devices/$DEVICE_ID/tasks -H "X-Api-Key: changeme" | jq '.[0]'
```

The agent on the device answers with its loaded model. It may call three read-only tools first (`device_status`, `list_cached_models`, `current_model`); each call and its result is stored with the answer. On the stub backend the "agent" just reports the device status, labelled as such.

---

## Inference Backends

The agent supports three runtime backends, selected via `RUNTIME_BACKEND` or auto-detected (LiteRT > Ollama > Stub):

| Backend | Env Var | Runs the verified file by | Best for |
|---------|---------|---------------------------|----------|
| **LiteRT-LM** | `LITERT_URL`, `LITERT_ACCELERATOR` | passing its absolute path to `litert-lm serve` | Edge devices: Raspberry Pi 5, Linux ARM/x86, CPU/GPU/NPU |
| **Ollama** | `OLLAMA_URL` | uploading it as a blob (`/api/blobs/sha256:…`) and creating the model from that digest | x86/ARM servers with CUDA or CPU |
| **Stub** | *(default)* | — (synthetic telemetry, labelled `stub`) | CI, demos, development without a runtime |

Every artifact is stored under its SHA-256 in `MODEL_CACHE_DIR`. A cached file is re-hashed before each use, so tampering on disk is caught too.

### Real on-device inference with LiteRT-LM

[LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) is Google's on-device LLM runtime; it powers on-device GenAI in Chrome, Chromebook Plus and Pixel Watch. Its CLI ships `litert-lm serve`, an OpenAI-compatible server that runs `.litertlm` models on Linux, macOS, Windows and Raspberry Pi, with CPU, GPU and NPU backends. The agent uses it like this:

1. Download the artifact, hashing while streaming; keep it only if the SHA-256 matches.
2. Ask `litert-lm serve` to load `"<absolute path>,<accelerator>"` — the server accepts a file path as the model, so the verified bytes are what runs.
3. Every `PROBE_INTERVAL_SECS`, stream a short completion: time to first token is when the first token arrives; decode speed comes from the server's `usage.completion_tokens`.

**On a real device** (e.g. Raspberry Pi 5) — full walkthrough with systemd services and a benchmark script in [docs/edge-device-setup.md](docs/edge-device-setup.md):

```bash
uv tool install litert-lm
litert-lm serve                       # 127.0.0.1:9379
RUNTIME_BACKEND=litert DEVICE_NAME=pi-1 ./cami-agent
```

**With Compose**, put a `.litertlm` model and its digest in `artifacts/`, then start the `litert` profile:

```bash
# e.g. gemma-4-E4B-it.litertlm from https://huggingface.co/litert-community/gemma-4-E4B-it-litert-lm
sha256sum artifacts/gemma-4-E4B-it.litertlm > artifacts/gemma-4-E4B-it.litertlm.sha256
docker compose --profile litert up --build
```

Deploy it to `{"runtime": "litert"}` with the digest from the `.sha256` file. (`--profile ollama` does the same for a GGUF model on Ollama; [docs/results.md](docs/results.md#1-real-inference-through-the-fleet) walks through it with Qwen2.5-0.5B. Then run `scripts/fleet-bench.sh device-edge-ollama` for a table of the measured numbers.)

> For LiteRT running inside an Android app — the runtime loading a model on a phone — see
> [`examples/litert-android`](examples/litert-android/README.md).

### A status display on an ESP32

A 2.8" ESP32-S3 touch board can join the fleet as a live agent dashboard. It
lists who is up and, on a tap, what that agent's newest deployment needed
(RAM, accelerator, architecture), whether the agent has it, and its live
tokens/s and time to first token, marked measured or simulated. It registers
with its own certificate and heartbeats like any agent, but talks JSON over
HTTPS (port 8443, mutual TLS, same identity checks) because gRPC over TLS 1.3
is too much for it. Firmware in [`firmware/esp32-display`](firmware/esp32-display/README.md);
setup, protocol and demo script in [docs/esp32-display.md](docs/esp32-display.md).

---

## Examples

| Example | Stack | What it shows |
|---------|-------|---------------|
| [`examples/litert-android`](examples/litert-android/README.md) | Android · Kotlin · Compose | **Google LiteRT on-device**: MobileNet image classification (`Interpreter` API + GPU delegate) and Gemma text generation (LiteRT-LM). 100% offline, no `INTERNET` permission. |

---

## Project Structure

```
├── .github/workflows/ci.yml    CI pipeline (Go, Rust, Web, Docker)
├── docker-compose.yml           Full stack orchestration
├── Makefile                     Dev shortcuts
├── .env.example                 Configuration template
│
├── control-plane/               Go 1.23 — REST + gRPC server
│   ├── proto/device.proto       AgentService definition
│   ├── cmd/server/main.go       Entry point + config
│   └── internal/
│       ├── api/grpc/            gRPC server (register, heartbeat, deploy, telemetry)
│       ├── api/devicehttp/      Same device API as JSON over HTTPS, for microcontrollers
│       ├── api/rest/            REST API (devices, deployments, artifacts)
│       ├── store/postgres/      Device state + deployments
│       ├── store/clickhouse/    Time-series telemetry
│       └── events/nats/         Event pub/sub
│
├── agent/                       Rust — edge device agent
│   └── src/
│       ├── main.rs              Register → heartbeat → watch → deploy
│       ├── config.rs            CLI/env configuration
│       ├── grpc_client.rs       mTLS gRPC connection
│       ├── model_runtime.rs     Multi-backend runtime (LiteRT, Ollama, Stub)
│       └── telemetry.rs         Streaming telemetry loop
│
├── firmware/esp32-display/      C++ (PlatformIO) — ESP32-S3 status display device
│
├── web/                         SvelteKit — operator dashboard
│   └── src/routes/
│       ├── +page.svelte         Fleet overview
│       ├── deployments/         Deploy form + history
│       └── devices/[id]/        Device detail + telemetry
│
├── monitoring/                  Prometheus + Grafana dashboards
├── scripts/
│   ├── gen-certs.sh             mTLS certificate generation
│   ├── revoke-device.sh         Revoke / un-revoke one device's certificate
│   ├── e2e.sh                   End-to-end test (CI)
│   ├── demo-failures.sh         Failure paths, live (CI)
│   ├── load-test.sh             N agents with real identities (cmd/loadgen)
│   └── fleet-bench.sh           Measured inference numbers as a table
├── artifacts/                   Model artifacts (generated at runtime)
└── docs/
    ├── cami-fleet.html          Complete guide: every part, its role, results
    ├── results.md               Measured results and how to reproduce them
    ├── decisions.md             Design decisions and their costs
    ├── field-notes.md           Problems found on real hardware, and fixes
    └── architecture.html        Component reference: contracts, config, ports
```

---

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `CAMI_API_KEY` | `changeme` | API key for REST endpoints and web UI |
| `ARTIFACTS_BASE_URL` | `http://control-plane:8080` | Base URL for artifact downloads |
| `RUNTIME_BACKEND` | *(auto-detect)* | Force backend: `litert`, `ollama`, or `stub` |
| `LITERT_URL` | *(empty; `http://127.0.0.1:9379` when `litert` is forced)* | `litert-lm serve` endpoint |
| `LITERT_ACCELERATOR` | `cpu` | LiteRT-LM backend: `cpu`, `gpu`, or `npu` |
| `OLLAMA_URL` | *(empty)* | Ollama API endpoint for inference |
| `MODEL_CACHE_DIR` | `/var/lib/cami/models` | Verified artifacts, named by SHA-256 |
| `PROBE_INTERVAL_SECS` | `30` | Seconds between telemetry probes (each runs a short real generation) |
| `DEVICE_NAME` | `device-001` | Unique device name; must equal the CN of the device's certificate |
| `DEVICE_LABELS` | *(empty)* | Comma-separated `key=value` labels |
| `CONTROL_PLANE_URL` | `https://localhost:9090` | gRPC endpoint |
| `CERT_DIR` | `/certs` | This device's `ca.crt`, `device.crt`, `device.key` |

> [!WARNING]
> **Demo defaults are not production settings.** This repository ships
> throwaway credentials so `docker compose up` works with no setup: the API key
> is `changeme`, Postgres and ClickHouse both use `cami`/`cami`, and the mTLS
> certificates are self-signed by `scripts/gen-certs.sh`. They grant access to
> nothing outside a local container. Before exposing any part of this stack to a
> network you don't control, read [SECURITY.md](SECURITY.md) and replace every
> default.

---

## Development

### Prerequisites

| Tool | Version |
|------|---------|
| Docker + Compose | v2+ |
| Go | 1.23+ |
| Rust | stable |
| Node.js | 20+ |

### Running tests

```bash
# Go
cd control-plane && go test ./...

# Rust
cd agent && cargo test

# Web
cd web && npm test

# End-to-end: the whole stack, as a user runs it (also runs in CI)
cp .env.example .env && docker compose up -d --build
scripts/e2e.sh        # deploy, telemetry, requirements, rollback, canary,
                      # ask-a-device, control-plane restart, late-joining device
scripts/demo-failures.sh   # tampered artifact, staged canary, offline, revocation
docker compose down -v

# Load: N agents with their own certificates (results in docs/results.md)
scripts/load-test.sh 1000 && scripts/load-test.sh --cleanup
```

Go tests that need Postgres skip without one. CI gives them a throwaway
Postgres. Locally, set `POSTGRES_DSN` to a database you can throw away, never
the one the stack uses: some tests create deployments.

---

## Service Ports

| Service | Port | Protocol |
|---------|------|----------|
| Web UI | 5173 (dev) / 3000 (prod) | HTTP |
| REST API | 8080 | HTTP |
| Prometheus Metrics | 8080/metrics | HTTP |
| gRPC | 9090 | gRPC / mTLS |
| Device HTTPS API | 8443 | HTTPS / mTLS (`DEVICE_HTTPS_PORT`, `off` disables) |
| Prometheus | 9091 | HTTP |
| Grafana | 3001 | HTTP |
| Postgres | 5432 | TCP |
| ClickHouse | 8123 / 9000 | HTTP / TCP |
| NATS | 4222 | TCP |
| LiteRT | 8000 | HTTP |
| Ollama | 11434 | HTTP |

---

## Monitoring & Observability

The stack includes a full observability layer:

- **Operator Dashboard** (`http://localhost:5173/monitoring`) — fleet-wide telemetry with live charts, device performance table, and alert banners
- **Prometheus** (`http://localhost:9091`) — scrapes control-plane metrics every 15s
- **Grafana** (`http://localhost:3001`) — pre-provisioned dashboards for fleet overview, inference performance, and control-plane health (admin/changeme)
- **Server-Sent Events** (`/api/events/stream`) — real-time push from NATS to browser
- **Webhook Alerts** — optional: set `WEBHOOK_URL` in `.env` to send device-offline and deployment-failed alerts to Slack/Discord/any endpoint

### Exposed Prometheus metrics

| Metric | Type | Description |
|--------|------|-------------|
| `cami_devices_total{status}` | Gauge | Devices by online/offline status |
| `cami_grpc_streams_active` | Gauge | Active gRPC telemetry streams |
| `cami_deployments_total{state}` | Gauge | Deployments by state |
| `cami_rest_request_duration_seconds` | Histogram | REST API latency |
| `cami_telemetry_inserts_total` | Counter | ClickHouse telemetry inserts |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, code style, and PR guidelines.

## Known limitations

This is a reference design. What it does not do yet:

- **One control-plane instance.** Live deployment streams are tracked in memory; a second instance would not see devices connected to the first.
- **Fan-out is serial.** Creating a deployment targets matching devices one at a time, about 10.7 ms each: 10.7 s for 1,000 devices ([measured](docs/results.md#3-control-plane-under-load)). Batched inserts and concurrent pushes would remove it.
- **Revocation is a local list.** `scripts/revoke-device.sh NAME` cuts a device off within seconds, but there is no CRL/OCSP and certificates are long-lived ([why](docs/decisions.md#7-revocation-is-a-serial-list-the-control-plane-re-reads)).
- **Reconciliation happens on connect.** A device that joins or changes labels gets its desired deployment when it (re)connects, not while it stays connected.
- **Rollback needs history.** Devices that never ran an earlier model keep the rolled-back one loaded; there is no "unload" instruction yet.
- **Agent tools are read-only and fixed.** Three built-in tools; there is no per-device tool permission model or tool plugin system yet.
- **Telemetry is a probe.** Numbers come from the agent's own short request against the runtime every `PROBE_INTERVAL_SECS`, not from real user traffic.
- **Some endpoints are open.** `/metrics` and the dashboard's event stream do not require the API key; keep the control plane on a private network.

## Security

This is a reference project, not a hardened product. See [SECURITY.md](SECURITY.md)
for how to report a vulnerability privately and what to change before running it
on an untrusted network.

A lost or compromised device is cut off with `scripts/revoke-device.sh NAME`.
Its certificate's serial goes into `revoked.txt`, which the control plane
re-reads on change. New handshakes are refused at once and open streams are
closed within 5 s. `--undo` lifts it.

## License

[MIT](LICENSE)
