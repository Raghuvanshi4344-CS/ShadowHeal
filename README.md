# ShadowHeal 🛡️

**Autonomous Telemetry Ingestion, Deduplication & AI-Powered Self-Healing Platform**

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/release/python-3120/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110.0-009688.svg?logo=fastapi)](https://fastapi.tiangolo.com)
[![Redis 7](https://img.shields.io/badge/redis-7--alpine-red.svg?logo=redis)](https://redis.io)
[![Pydantic v2](https://img.shields.io/badge/pydantic-v2-e92063.svg)](https://docs.pydantic.dev)
[![Docker Compose](https://img.shields.io/badge/docker--compose-ready-2496ed.svg?logo=docker)](https://www.docker.com/)
[![Tests](https://img.shields.io/badge/tests-72%20passed-brightgreen.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 Executive Summary

Modern cloud architectures and microservices suffer from severe alert fatigue, cryptic stack traces, and slow incident recovery. When runtime crashes occur in production, developers spend hours sifting through repetitive logs, correlating traces, and manually writing trivial bug fixes.

**ShadowHeal** is an end-to-end, multi-tier autonomous observability and self-healing system designed to automate the entire lifecycle of software failure recovery:
1. **Zero-Overhead Client Telemetry:** Intercepts runtime errors, computes deterministic SHA-256 crash fingerprints, and deduplicates identical failures in-memory before network dispatch.
2. **Ultra-Low Latency Ingestion Gateway:** Validates incoming error payloads against strict Pydantic v2 schemas and enqueues them into an asynchronous Redis buffer within milliseconds (`HTTP 202 Accepted`).
3. **High-Throughput Streaming Bus:** Buffers and fans out raw events into decoupled worker pools via FIFO queue contracts.
4. **LangGraph Multi-Agent AI Engine:** Triages incident severity, retrieves source code and semantic context via vector RAG, diagnoses root causes in plain language, and synthesizes verifiable, human-gated patches validated in ephemeral sandbox microVMs.
5. **Real-Time Developer Dashboard & CLI:** Delivers live error streams, diagnostic rationales, and one-click patch reviews via a modern web interface and command-line tooling.

---

## 🏗️ System Architecture

The following architecture illustrates the end-to-end telemetry lifecycle from application crash to AI diagnosis and patch synthesis:

```
[ Developer's Application / Microservice ]
   │
   ├─► [ Layer 1: ShadowHeal Python SDK ]
   │     ├─ sys.excepthook Interceptor & Source Frame Reader
   │     ├─ In-Memory Duplicate Suppression Cache (SHA-256 / 60s TTL)
   │     └─ Non-Blocking Daemon Transport (Background HTTP POST)
   │
   ▼ (HTTP POST /v1/events/ingest)
[ Layer 2: Public Ingestion Gateway (FastAPI) ]
   │
   ├─► Liveness & Readiness Probes (/health, /ready)
   ├─► Pydantic v2 Schema Validation Contract (Strict RFC 3339 timestamps, hex hashes)
   ├─► Async Redis Connection Pool
   │
   ▼ (Async LPUSH shadowheal:events:raw)
[ Layer 3: In-Memory Buffer & Streaming Bus (Redis / Kafka) ]
   │
   ├─► Raw Ingestion Buffer (FIFO LPUSH ──► RPOP / BRPOP)
   ├─► Sliding-Window Rate Limiting & API Key Auth Validation
   │
   ▼ (Consumer Groups A, B, C)
[ Layer 4: Multi-Agent AI Diagnostic Engine (LangGraph) ]
   │
   ├── Agent 1: Triage Agent (Incident severity classification)
   ├── Agent 2: Context Agent (S3 source snapshots + Vector DB RAG)
   ├── Agent 3: Diagnosis Agent (Root Cause Analysis - RCA)
   ├── Agent 4: Evaluation Critic (Confidence scoring; circuit breaker < 70%)
   └── Agent 5: Fix Synthesis Agent (Human-gated patch generation + Sandbox Docker verification)
   │
   ▼
[ Layer 5 & 6: Data Persistence & Developer Interfaces ]
   ├─ PostgreSQL (Issues, Projects, Diagnoses, Audit logs)
   ├─ MinIO / S3 (Raw trace blobs & source snapshots)
   ├─ ChromaDB / pgvector (Codebase embeddings for RAG)
   └─ Next.js Web Dashboard & shadowheal CLI Tooling
```

---

## 👥 Team Contribution & Work Distribution Chart

The ShadowHeal platform is developed collaboratively with clean modular boundaries, decoupled layers, and strict API contracts across team members:

### 📊 Work Distribution Matrix

| Team Member | GitHub Handle | System Layer | Core Responsibility & Deliverables | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Priyanshu Raghuvanshi** | [`@Raghuvanshi4344-CS`](https://github.com/Raghuvanshi4344-CS) | **Layer 1: SDK Transport & Deduplication** | SDK transport primitives, deterministic SHA-256 fingerprint hashing, thread-safe `DuplicateErrorCache`, non-blocking daemon thread `ErrorReporter`, repository ownership & CI setup. | ✅ Complete |
| **Rai Singh** | [`@Raii-singh`](https://github.com/Raii-singh) | **Layer 2: Ingestion Gateway & Redis Buffer** | FastAPI application architecture, strict Pydantic v2 validation contracts, async Redis connection pooling, `POST /v1/events/ingest` HTTP 202 FIFO queue pipeline, liveness/readiness probes, 55-test suite, and capstone demo walkthrough. | ✅ Complete |
| **Prashanth Hosamani** | [`@PrashanthHosamani`](https://github.com/PrashanthHosamani) | **Layer 0/1: SDK Core & System Architecture** | Project skeleton and folder hierarchy, `sys.excepthook` exception interception, AST source file reader, end-to-end Graphviz system architecture blueprint (`shadowheal_architecture.dot`). | ✅ Complete |
| **Rishav & Harshita** | *Core Platform Team* | **Layer 2 & 6: Auth, Rate Limiting & Storage** | PostgreSQL database schema design, ORM models & Alembic migrations, project API key validation middleware, and Redis sliding-window rate limiting (100 req/min/project). | 🔄 In Progress |
| **AI Diagnosis Squad** | *Full Team Collaboration* | **Layer 4 & 5: AI Engine & Worker Streams** | Celery/Kafka consumer groups, LangGraph multi-agent diagnostic state machine, ChromaDB vector indexing for source RAG, and ephemeral Docker sandbox patch verification. | 📅 Planned |

---

### 🔄 Modular Interaction & Handover Flow

The following sequence diagram details how each team member's module interfaces with the rest of the system:

```mermaid
sequenceDiagram
    autonumber
    actor DevApp as Client App (Developer)
    participant SDK_Core as [Prashanth]<br/>SDK Core & Interceptor
    participant SDK_Trans as [Priyanshu]<br/>SDK Transport & Cache
    participant Ingest_API as [Rai]<br/>FastAPI Ingestion Gateway
    participant Redis_Buf as [Rai / Platform]<br/>Redis FIFO Buffer
    participant Auth_Lim as [Rishav & Harshita]<br/>Auth & Rate Limiter
    participant Workers as [AI Squad]<br/>Downstream Workers & LangGraph

    Note over DevApp, SDK_Trans: Layer 0 & 1: Client Environment
    DevApp->>SDK_Core: Runtime Exception Raised (e.g. ZeroDivisionError)
    SDK_Core->>SDK_Trans: Capture traceback & extract source frames
    SDK_Trans->>SDK_Trans: Compute SHA-256 Fingerprint & Query Cache
    alt Duplicate Error within 60s
        SDK_Trans-->>DevApp: Suppress duplicate in-memory (0ms network cost)
    else Unique / Expired Error
        SDK_Trans->>SDK_Trans: Enqueue in thread-safe queue
        SDK_Trans-->>DevApp: Return execution control immediately
        SDK_Trans-)Ingest_API: Async HTTP POST /v1/events/ingest (Background Daemon)
    end

    Note over Ingest_API, Auth_Lim: Layer 2: Network Edge & Ingestion Gateway
    Ingest_API->>Auth_Lim: Validate API Key & check sliding-window rate limit
    Ingest_API->>Ingest_API: Validate payload against strict Pydantic v2 schemas
    Ingest_API->>Redis_Buf: Asynchronous LPUSH shadowheal:events:raw
    Redis_Buf-->>Ingest_API: ACK (Buffer accepted)
    Ingest_API-->>SDK_Trans: HTTP 202 Accepted {event_id, queued_at}

    Note over Redis_Buf, Workers: Layer 3 & 4: Processing & Self-Healing
    Workers->>Redis_Buf: BRPOP shadowheal:events:raw (FIFO)
    Redis_Buf-->>Workers: Dequeue raw event payload
    Workers->>Workers: Execute LangGraph Multi-Agent State Machine
    Workers->>Workers: Ephemeral Sandbox Verification (pytest)
```

---

## 📂 Repository Structure

```
ShadowHeal/
├── backend/                        # Layer 2: Telemetry Ingestion Gateway & Platform
│   ├── app/
│   │   ├── api/
│   │   │   └── api.py              # Endpoints: /health, /ready, /v1/events/ingest
│   │   ├── core/
│   │   │   ├── config.py           # Application settings & environment parsing
│   │   │   └── redis.py            # Async Redis connection pool & health checks
│   │   ├── schemas/
│   │   │   └── s.py                # Strict Pydantic v2 schemas (ErrorDetail, IngestRequest)
│   │   ├── database.py             # PostgreSQL connection placeholder (Rishav & Harshita)
│   │   ├── models/                 # Relational ORM models (future)
│   │   ├── worker.py               # Downstream consumer worker placeholder (future)
│   │   ├── ai_engine/              # LangGraph multi-agent diagnostic engine (future)
│   │   └── main.py                 # FastAPI application factory & lifespan context
│   ├── tests/                      # Ingestion test suite
│   │   ├── test_app.py             # Application foundation & OpenAPI docs tests
│   │   ├── test_schemas.py         # Schema boundary and strict type validation tests
│   │   ├── test_redis.py           # Redis connection lifecycle & mock failure tests
│   │   ├── test_ingest_api.py      # Ingestion API endpoint unit tests (mocked Redis)
│   │   ├── test_ingest_integration.py # Real Redis concurrency, burst & FIFO ordering tests
│   │   └── test_sdk_e2e.py         # Full end-to-end integration test (SDK -> FastAPI -> Redis)
│   └── README.md                   # In-depth backend architecture guide
├── sdk/                            # Layer 1: Python Client SDK
│   ├── shadowheal_sdk/
│   │   ├── __init__.py             # Public SDK API exports
│   │   ├── fingerprint.py          # Deterministic SHA-256 error fingerprinting
│   │   ├── cache.py                # Thread-safe in-memory duplicate suppression cache
│   │   └── reporter.py             # Daemon background HTTP worker & error dispatcher
│   ├── tests/
│   │   └── test_sdk.py             # SDK transport, caching, and hashing unit tests
│   └── README.md                   # SDK usage guide
├── docs/
│   └── ingestion-demo.md           # Step-by-step reproducible Capstone demo guide
├── scripts/
│   └── demo_ingestion.py           # Live runnable demonstration script (SDK -> API -> Redis)
├── docker-compose.yml              # Local infrastructure orchestration (Redis)
├── shadowheal_architecture.dot     # Complete multi-layer system architecture blueprint
├── pytest.ini                      # Pytest runner configuration & test markers
├── requirements.txt                # Pinned production & development dependencies
└── .env.example                    # Environment variable template
```

---

## ⚡ Quickstart Guide

### 1. Prerequisites
- **Python 3.12+**
- **Docker & Docker Compose** (for Redis service)
- **Git**

### 2. Clone the Repository
```bash
git clone https://github.com/Raghuvanshi4344-CS/ShadowHeal.git
cd ShadowHeal
```

### 3. Setup Virtual Environment
```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Start Infrastructure (Redis)
Launch the Redis container via Docker Compose:
```bash
docker compose up -d redis
```
Verify the container is healthy and listening on `127.0.0.1:6379`:
```bash
docker compose ps redis
```

### 5. Launch the FastAPI Ingestion Server
```bash
PYTHONPATH=. .venv/bin/python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload
```

The interactive OpenAPI documentation is now accessible at:
- **Swagger UI:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc:** [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

---

## 🧪 Testing & Verification

The project includes a comprehensive 55-test verification suite covering schema validation boundaries, async connection pooling, concurrent burst handling, FIFO ordering guarantees, and end-to-end SDK delivery:

### Run Fast Unit Tests (No Redis dependency required):
```bash
PYTHONPATH=.:sdk .venv/bin/pytest -v -m "not integration"
```
*Result: 47 passed in ~0.5s*

### Run Integration & E2E Tests (Requires running Redis):
```bash
PYTHONPATH=.:sdk .venv/bin/pytest -v -m "integration"
```
*Result: 8 passed (Concurrent 50-event burst, FIFO ordering, Unicode fidelity, SDK E2E)*

### Run the Full Verification Suite:
```bash
PYTHONPATH=.:sdk .venv/bin/pytest -v
```

---

## 🚀 Live Capstone Demonstration

Run the automated demonstration script to see the Layer 1 SDK capture a live exception, suppress 499 duplicate iterations in memory within 0.3 ms, and dispatch a single unique event asynchronously to the Layer 2 Ingestion Gateway:

```bash
PYTHONPATH=.:sdk .venv/bin/python scripts/demo_ingestion.py
```

**Expected Terminal Output:**
```text
=================================================================
 ShadowHeal: Layer 1 SDK -> Layer 2 Ingestion Demonstration
 Target Ingestion Gateway: http://127.0.0.1:8000/v1/events/ingest
=================================================================

1. Initializing SDK ErrorReporter with background daemon worker...
2. Simulating application execution and triggering ZeroDivisionError...
   [Captured Error] Type: ZeroDivisionError
   [Captured Error] Message: division by zero
   [Captured Error] Timestamp: 2026-11-30T01:45:00.000000+00:00

3. Testing error dispatch and in-memory duplicate suppression (500 iterations)...
   - Total Loop Iterations: 500
   - Accepted for Dispatch: 1 (Expected: 1)
   - Suppressed by Cache:   499 (Expected: 499)
   - Client Loop Latency:   0.31 ms (non-blocking)

4. Flushing queued items and shutting down SDK worker thread...
[SUCCESS] Event dispatched and successfully accepted by the ingestion gateway.
```

Inspect the buffered event inside Redis:
```bash
docker compose exec redis redis-cli LLEN shadowheal:events:raw
docker compose exec redis redis-cli LINDEX shadowheal:events:raw -1
```

For a full step-by-step presentation walkthrough, see [Capstone Demonstration Guide](docs/ingestion-demo.md).

---

## 📡 API Contract Specification

### `POST /v1/events/ingest`
Ingests an unhandled exception or telemetry error event.

#### Request Body
```json
{
  "fingerprint": "a3b1c2d3e4f5061728394a5b6c7d8e9f0123456789abcdef0123456789abcdef",
  "error": {
    "type": "ZeroDivisionError",
    "message": "division by zero",
    "traceback": "Traceback (most recent call last):\n  File 'app.py', line 12, in <module>\nZeroDivisionError: division by zero",
    "timestamp": "2026-11-30T01:45:00.000000+00:00",
    "context": {
      "environment": "production",
      "service": "checkout-service",
      "version": "1.4.2"
    }
  }
}
```

#### Successful Response (`HTTP 202 Accepted`)
```json
{
  "status": "accepted",
  "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "fingerprint": "a3b1c2d3e4f5061728394a5b6c7d8e9f0123456789abcdef0123456789abcdef",
  "queued_at": "2026-11-30T01:45:00.123456+00:00"
}
```

#### Status Codes
- `202 Accepted`: Event passed strict schema validation and is buffered in the Redis queue for downstream processing.
- `422 Unprocessable Entity`: Malformed request, invalid/non-hex fingerprint, non-RFC 3339 timestamp, or whitespace error type.
- `503 Service Unavailable`: Downstream buffer (Redis) connection timed out or unavailable.

---

## 🗺️ Project Roadmap

- [x] **Milestone 1: Core Ingestion Gateway & SDK Foundation (Completed)**
  - Python SDK error interception, deterministic SHA-256 hashing, and thread-safe duplicate cache.
  - FastAPI asynchronous ingestion gateway with Pydantic v2 validation contracts.
  - Shared async Redis connection pool with liveness (`/health`) and readiness (`/ready`) endpoints.
  - End-to-end integration and concurrent burst test suite (55 tests).
- [ ] **Milestone 2: Database Persistence & Rate Limiting (In Progress)**
  - PostgreSQL schema and Alembic migrations for projects, API keys, and incident records.
  - API Key authentication middleware (`X-API-Key`).
  - Redis sliding-window rate limiter per project tier.
- [ ] **Milestone 3: Streaming Consumers & Multi-Agent Diagnosis (Planned)**
  - Celery / Kafka consumer groups for aggregation and blob persistence in MinIO / S3.
  - LangGraph multi-agent orchestration (Triage -> Context -> Diagnosis -> Evaluation -> Fix).
  - ChromaDB code repository semantic vector indexing.
  - Ephemeral Docker sandbox container for automated patch validation via pytest.
- [ ] **Milestone 4: Developer Web Dashboard & CLI Tooling (Planned)**
  - Next.js 14 real-time incident triage web dashboard with WebSocket error stream.
  - Interactive patch review, diff inspector, and human-in-the-loop approval mechanism.
  - Terminal CLI (`shadowheal watch`, `shadowheal explain`, `shadowheal fix`).

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
