# Ping Pong Event Pipeline

A distributed telemetry pipeline for a multiplayer Pong game. Collector agents capture gameplay events from desktop and Android clients, a queue manager batches and delivers them with acknowledgements and a dead-letter queue, a FastAPI backend stores them in PostgreSQL, and a React dashboard charts them per match.

[![Live dashboard](https://img.shields.io/badge/dashboard-ise--coc--app--dev.vercel.app-000000?logo=vercel)](https://ise-coc-app-dev.vercel.app)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React_19-TypeScript-3178C6?logo=react&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Android_%7C_Compose_Desktop-7F52FF?logo=kotlin&logoColor=white)

## Context

This is a team project from the Immersive Software Engineering (ISE) programme at the University of Limerick, built for the COC App Dev module. This repository is [TyuDaniel](https://github.com/TyuDaniel)'s fork of the team repository, [CiaranLy/ISE-COC-AppDev](https://github.com/CiaranLy/ISE-COC-AppDev). The desktop Pong client is maintained separately at [Bocksa/Pong](https://github.com/Bocksa/Pong) and is included here as a git submodule.

The game is the event source. The project is mostly about what happens to those events afterwards: getting them off the client, delivering them reliably, storing them per match session and presenting them.

## What it does

- **Captures gameplay telemetry** from three sources: the desktop client, the Android app (through Firebase Firestore) and a matchmaking/game server.
- **Normalises every event** into one payload shape (`collector_name`, `content`, `unit`, `timestamp`, `session_id`) so the backend does not need to know which client produced it.
- **Delivers events reliably.** The queue manager batches events, sends them over a thread pool, retries failures, tags each message with a UUID and waits for the backend to echo it back as an acknowledgement. Critical events (session start/end and final scores) that are never acknowledged go to a JSON dead-letter queue. Unacknowledged per-tick snapshots are dropped.
- **Stores time series per match.** The backend creates collectors and graphs on first use. A graph is unique per (collector, unit, session), so each match gets its own set of series.
- **Shows the data** on a dashboard with one tab per collector, matches newest first, paginated loading, auto-refresh and a full-screen chart view.
- **Sends alerts back to clients (stretch goal).** A user can set a maximum-ping threshold on a latency chart. When the latest value goes over it, the dashboard records an alert, and a collector can poll for pending alerts and push a `high_ping_alert` message to connected game clients.

## Architecture

```mermaid
flowchart LR
    subgraph Clients["Game clients"]
        D["Pong desktop client<br/>(Bocksa/Pong submodule)"]
        M["Android app<br/>(Mobile_App)"]
        MM["Matchmaking / game server"]
    end

    FS[("Firebase Firestore<br/>game_sessions/*/snapshots")]

    subgraph CA["collectorAgent (Python)"]
        DC["desktop_collector.py"]
        TP["third_party_collector.py"]
        MC["mobile_collector.py"]
        QM["queue_manager.py<br/>batching · retries · ACK tracking"]
        DLQ[("dead_letter_queue.json")]
    end

    API["FastAPI backend<br/>/api/v1"]
    DB[("PostgreSQL")]
    WEB["React dashboard<br/>(Vercel)"]

    D -->|"WebSocket :6790"| DC
    MM -->|"WebSocket :9091 ?session_id="| TP
    M -->|"session + snapshot documents"| FS
    FS -->|"on_snapshot listener"| MC
    DC -->|"NDJSON over TCP :15555"| QM
    TP -->|"NDJSON over TCP :15555"| QM
    MC -->|"NDJSON over TCP :15555"| QM
    QM -->|"POST /aggregator (message_id)"| API
    API -->|"acknowledged + message_id"| QM
    QM -.->|"unacknowledged critical events"| DLQ
    API --> DB
    WEB -->|"GET /graphs, /collectors"| API
    WEB -->|"PUT threshold, POST /alerts"| API
```

### Event flow

1. **Source.** The desktop client streams JSON messages of type `snapshot`, `session_start` and `session_end` over WebSocket. The Android app writes a `game_sessions/{matchId}` document in Firestore, adds `snapshots` sub-documents during play, and sets `endedAt`/`durationMs` when the match ends.
2. **Collection.** Each collector turns source messages into `DataPoint`s with collector-specific unit names (for example `latency_ms`, `paddle_y`, `collision_count`, `session_start`, `session_duration_ms`, `final_score_player1`). The desktop and third-party collectors throttle snapshot metrics to `snapshot_interval_seconds`.
3. **Queueing.** Collectors send newline-delimited JSON to the queue manager over TCP (`localhost:15555` by default). If the queue manager is not running, a collector refuses to start.
4. **Delivery.** The queue manager flushes when a batch fills (`batch_size`), when `flush_interval_seconds` passes, or immediately when a flush-trigger unit arrives (session markers, final scores, `latency_ms`, `paddle_y`, `collision_count`). Batches are posted concurrently by `num_sender_workers` threads, each data point to `POST /api/v1/aggregator`, with up to `max_retries` attempts.
5. **Acknowledgement.** The backend echoes `message_id` with `acknowledged: true`. A background thread checks pending messages every 5 seconds. Critical units that exceed `ack_timeout_seconds` go to the DLQ, as do critical units still pending at shutdown.
6. **Storage.** The backend finds or creates the collector and the (collector, unit, session) graph, inserts the data row and keeps the 50 most recent events in an in-memory cache, which `GET /` exposes.
7. **Presentation.** The dashboard asks for graphs a few sessions at a time (`session_offset` / `session_limit`) and redraws them on its refresh interval.

### Event payload

Every event that reaches the backend has this shape (`backend/schemas/schema.py`):

```json
{
  "collector_name": "desktop_pong",
  "content": 23.5,
  "unit": "latency_ms",
  "timestamp": "2026-03-05T14:30:00+00:00",
  "session_id": "match-abc-123",
  "message_id": "added by the queue manager"
}
```

| Collector | `collector_name` | Units emitted |
|---|---|---|
| `desktop_collector.py` | `desktop_pong` | `latency_ms`, `paddle_y`, `collision_count`, `session_start`, `session_duration_ms`, `final_score_player1`, `final_score_player2` |
| `third_party_collector.py` | `third_party_pong` | `paddle_y_player1/2`, `latency_ms_player1/2`, `collision_count`, `score_player1/2`, `session_start`, `session_duration_ms`, `final_score_player1/2` |
| `mobile_collector.py` | `mobile_pong` | `latency_ms`, `paddle_y`, `collision_count`, `session_start`, `session_duration_ms` |

The full payload reference is in [`notes/metric_payloads.md`](notes/metric_payloads.md).

## Components

| Directory | Language | Role |
|---|---|---|
| [`Pong/`](https://github.com/Bocksa/Pong) | Kotlin (Compose Desktop) | Git submodule. Desktop Pong client with a standalone game server and matchmaking server. |
| [`Mobile_App/`](Mobile_App) | Kotlin (Android, Jetpack Compose) | Android Pong with single-player against an AI, online matchmaking, settings and a local match history (Room). Writes telemetry to Firebase Firestore. |
| [`collectorAgent/`](collectorAgent) | Python | Collectors for each source, the TCP queue manager, the dead-letter queue and a DLQ viewer CLI. Configuration is in `config.json`, which is reloaded when the file changes. |
| [`backend/`](backend) | Python (FastAPI, SQLAlchemy async) | REST API for ingestion, querying, thresholds and alerts. Uses the repository pattern over PostgreSQL via `asyncpg`. |
| [`website/`](website) | TypeScript (React 19, Recharts) | "Pong Analytics" dashboard, deployed to Vercel. |
| [`notes/`](notes) | Markdown | Design notes written during development: data model, collector agent, DLQ, metric payloads and website. Some describe earlier iterations, so check them against the code. |

### Backend API

All routes except `/` and `/health` are under `/api/v1`. When the server is running, interactive docs are at `/docs`.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness check |
| `GET` | `/` | API name and the 50 most recently ingested events |
| `POST` | `/api/v1/aggregator` | Ingest one event; returns IDs plus `message_id` / `acknowledged` |
| `GET` | `/api/v1/collectors` | List collectors |
| `GET` | `/api/v1/graphs` | Graphs with data points for a window of sessions (`session_offset`, `session_limit` ≤ 100, optional `collector_name`). Returns 404 past the last page. |
| `GET` | `/api/v1/graphs/by-session` | All graphs for one `session_id` |
| `PUT` | `/api/v1/graphs/{graph_id}/threshold` | Set or clear a graph's `max_value` |
| `POST` | `/api/v1/alerts` | Record a threshold breach |
| `GET` | `/api/v1/alerts/pending` | Unacknowledged alerts for a `collector_name` |
| `POST` | `/api/v1/alerts/{alert_id}/acknowledge` | Mark an alert as delivered |

Tables: `collectors`, `graphs` (`collector_id`, `unit`, `session_id`, `max_value`), `data` (`collector_id`, `graph_id`, `timestamp_utc`, `content`, `session_id`) and `alerts`. Tables are created on startup, and deleting a collector cascades to its graphs and data.

## Tech stack

- **Game clients:** Kotlin 2.1, Compose Multiplatform (desktop) and Jetpack Compose (Android), Java-WebSocket, kotlinx.serialization, Room, Firebase Firestore
- **Collectors:** Python, `websockets`, `aiohttp`, `requests`, `firebase-admin`, raw TCP sockets, `ThreadPoolExecutor`
- **Backend:** FastAPI, Uvicorn, SQLAlchemy 2 (async), asyncpg, Pydantic v2 / pydantic-settings
- **Storage:** PostgreSQL for metrics, Firebase Firestore as the mobile event source, and a JSON file for the DLQ
- **Frontend:** React 19, TypeScript, Recharts, Create React App
- **Hosting:** Vercel for the dashboard. The frontend's default API URL points to a backend on Render (`ise-coc-appdev.onrender.com`).

## Getting started

Clone with the submodule:

```bash
git clone --recurse-submodules https://github.com/TyuDaniel/ping-pong-event-pipeline.git
cd ping-pong-event-pipeline
# already cloned? git submodule update --init
```

Start the components in this order: database and backend, then queue manager, then collectors, then the game clients and dashboard.

### 1. Backend

Prerequisites: Python 3.10+ and a running PostgreSQL instance.

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

export DATABASE_URL="postgresql+asyncpg://user:password@localhost:5432/isecocdb"
uvicorn main:app --reload       # http://localhost:8000, docs at /docs
```

`python main.py` starts Uvicorn with the host, port and worker count from settings. Tables are created at startup. `python setup_db.py` creates them without starting the server.

Settings are read from environment variables. Most are defined in `backend/config.py` (pydantic-settings, case-insensitive). The logging variables are read in `backend/log_config.py`.

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg:///isecocdb` | Async SQLAlchemy URL. The default uses a local Postgres socket. |
| `DB_ECHO` | `false` | Log SQL statements |
| `CORS_ORIGINS` | `["*"]` | JSON list |
| `UVICORN_HOST` / `UVICORN_PORT` / `UVICORN_WORKERS` | `0.0.0.0` / `8000` / `4` | Used by `python main.py` |
| `LOG_LEVEL` / `LOG_FILE` | `INFO` / `backend.log` | Logs go to the console and to `backend/logs/` (rotating, JSON lines) |

### 2. Collector agent

Prerequisites: Python 3.10+.

```bash
cd collectorAgent
pip install -r requirements.txt
```

The committed `config.json` sends events to the hosted backend. To use a local backend, set `"api_base_url": "http://localhost:8000/api/v1"`. Other useful keys include `queue_port`, `batch_size`, `flush_interval_seconds`, `max_retries`, `ack_timeout_seconds`, `num_sender_workers`, `desktop_collector_ws_port` and `snapshot_interval_seconds`. Defaults for missing keys are in `config_manager.py`.

Start the queue manager first, then any collectors in separate terminals:

```bash
python queue_manager.py                                   # listens on localhost:15555

python desktop_collector.py [--host localhost] [--port 6790]
python third_party_collector.py --session-id <match-id> \
       [--matchmaking-host localhost] [--matchmaking-telemetry-port 9091]
python mobile_collector.py --key serviceAccountKey.json   # Firebase Admin service-account key
```

Inspect the dead-letter queue:

```bash
python dlq_viewer.py            # list messages
python dlq_viewer.py --count    # count only
python dlq_viewer.py --retry    # export to dlq_retry.json
python dlq_viewer.py --clear    # empty the DLQ
```

`serviceAccountKey.json` is not in the repository. Download one from the Firebase console and keep it out of version control.

### 3. Dashboard

Prerequisites: Node.js and npm.

```bash
cd website
npm install --legacy-peer-deps   # same install command as the Vercel config
REACT_APP_API_URL=http://localhost:8000/api/v1 npm start   # http://localhost:3000
npm run build                    # production build in website/build
```

If `REACT_APP_API_URL` is not set, the dashboard uses `https://ise-coc-appdev.onrender.com/api/v1`.

### 4. Android app

Prerequisites: Android Studio, JDK 17, Android SDK 35 (min SDK 26).

1. Open `Mobile_App/` in Android Studio. The repository does not include a Gradle wrapper script, so let Android Studio sync with Gradle 8.9 as configured in `gradle/wrapper/gradle-wrapper.properties`.
2. Put your Firebase project's `google-services.json` in `Mobile_App/app/`. It is git-ignored and the build needs it for the `com.google.gms.google-services` plugin.
3. Run on an emulator or device. The game server and matchmaking hosts default to `10.0.2.2` (the emulator's alias for the host machine) and can be changed in the app's settings screen.

### 5. Desktop client (submodule)

Prerequisites: JDK 21. See [Bocksa/Pong](https://github.com/Bocksa/Pong) for full details.

```bash
cd Pong
./gradlew run                     # desktop client
./gradlew runMatchmakingServer    # matchmaking server (default port 9090)
./gradlew runGameServer           # standalone game server (default port 8080)
```

## Deployment

The dashboard is deployed on Vercel at **https://ise-coc-app-dev.vercel.app**. [`website/vercel.json`](website/vercel.json) sets the Create React App framework preset, `npm install --legacy-peer-deps`, `npm run build` and the `build` output directory, so the Vercel project's root directory should be `website/`. Set `REACT_APP_API_URL` in the Vercel project to point the dashboard at a different backend.

The backend can run on any host that provides Python and PostgreSQL: set `DATABASE_URL` and start `python main.py` or `uvicorn main:app --host 0.0.0.0 --port $PORT`. The repository has no backend deployment manifest.

## Status and known gaps

This was coursework, and a few integration points were still changing when development stopped:

- The `Pong` submodule is pinned to `54902fe`, which predates the desktop client's telemetry code. Upstream `Bocksa/Pong` adds a `TelemetryClient` that connects out to a collector WebSocket server on port 6790 and receives `high_ping_alert` messages. `desktop_collector.py` is also a WebSocket client, while the server side (including alert forwarding) is in the `Collector` base class in `collectorAgent/collector.py`, which none of the shipped collectors extend yet.
- `third_party_collector.py` expects a matchmaking telemetry WebSocket on port 9091. That endpoint is not in the Pong source in this repository.
- There are no automated tests for the backend, collectors or dashboard.

## Project structure

```
.
├── Pong/                     # submodule → github.com/Bocksa/Pong (desktop client, game & matchmaking servers)
├── Mobile_App/               # Android app (Kotlin, Compose, Room, Firestore telemetry)
│   └── app/src/main/java/com/pong/mobile/
│       ├── game/             # engine, game server, AI client, network protocol
│       ├── matchmaking/      # matchmaking client/server
│       ├── telemetry/        # Firestore TelemetryService
│       ├── data/             # Room match history
│       └── ui/               # Compose screens
├── collectorAgent/
│   ├── queue_manager.py      # TCP server, batching, retries, ACK tracking
│   ├── queue_client.py       # TCP client used by collectors
│   ├── desktop_collector.py  # desktop client → queue
│   ├── third_party_collector.py  # matchmaking telemetry → queue
│   ├── mobile_collector.py   # Firestore → queue
│   ├── collector.py          # WebSocket-server collector base with alert polling
│   ├── dlq.py, dlq_viewer.py # dead-letter queue and CLI
│   ├── config_manager.py     # hot-reloading config.json
│   └── config.json
├── backend/
│   ├── main.py               # FastAPI app and routes
│   ├── config.py             # pydantic-settings
│   ├── schemas/              # request/response models
│   └── DB/                   # async engine, models, repositories
├── website/
│   ├── src/components/       # Dashboard, GraphCard
│   ├── src/services/api.ts   # backend client
│   └── vercel.json
└── notes/                    # design notes
```

## Team

| Contributor | Main areas (from commit history) |
|---|---|
| [Daniel](https://github.com/TyuDaniel) (@TyuDaniel) | Backend API, database models and repositories, session-scoped graphs, Firebase telemetry in the Android app, dashboard redesign, pagination and Vercel deployment |
| [Ciaran Lynch](https://github.com/CiaranLy) (@CiaranLy) | Initial data model, collector agent and queue manager, dead-letter queue, sender worker pools, Android app, React dashboard setup, alert back-messaging (stretch goal) |
| [Cian McNamara](https://github.com/Bocksa) (@Bocksa) | Pong desktop client, WebSocket telemetry integration, unified desktop/mobile networking protocol, per-player collector metrics, metric payload specification |

The upstream team repository is [CiaranLy/ISE-COC-AppDev](https://github.com/CiaranLy/ISE-COC-AppDev).

## License

No license has been specified. All rights are reserved by the contributors.
