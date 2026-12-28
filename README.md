# Nodemetry

Nodemetry collects sensor readings from ESP32 devices over MQTT, stores them in PostgreSQL and streams updates to a SvelteKit dashboard. A Python simulator publishes the same message format so you can test the full ingestion path without hardware.

[Architecture](#architecture) · [Load tests](#load-tests) · [Run locally](#run-locally) · [Component guides](#component-guides)

In a 10-minute test with **250 virtual nodes**, the backend handled **49.9 messages/s**. MQTT delivery reached 99.8% and the backend stored every unique reading it received. In a separate test, **1,161 repeated deliveries** produced **zero duplicate rows**.

![Physical sensor readings and node health in the Nodemetry dashboard](docs/screenshots/dashboard.png)

## Architecture

```mermaid
flowchart TD
    A[ESP32 sensors] -->|MQTT over TLS| B[MQTT broker]
    C[Python simulator] -->|MQTT over TLS| B
    B -->|Telemetry and status| D[Spring Boot subscriber]
    D -->|Telemetry| E[In-memory queue]
    E --> F[Batch validation and deduplication]
    F -->|Readings and node health| G[(PostgreSQL)]
    F -->|WebSocket / STOMP| H[SvelteKit dashboard]
    G --> I[Spring Boot REST API]
    I -->|History and run metrics| H
```

The backend subscribes to `nodemetry/+/telemetry` and `nodemetry/+/status`. It ignores retained messages and queues incoming telemetry for periodic batch writes. The dashboard loads recent history over REST and subscribes to live updates over STOMP.

### How the backend handles duplicates

MQTT QoS 1 allows redelivery. Each reading carries a `messageId` that stays the same across retries. The backend skips IDs it has already stored and counts them as duplicates. A PostgreSQL uniqueness constraint on `sensor_readings` prevents a second row for the same ID.

A separate `runId` groups readings for analysis. Virtual nodes share one run ID per test, so the dashboard can report results across the whole simulation.

## Load tests

Each virtual node published once every five seconds at QoS 1. The nodes shared **10 MQTT connections**. The table uses backend run metrics.

| Scenario           | Nodes | Duration | Delivery | Persistence | Throughput |
| ------------------ | ----- | -------- | -------- | ----------- | ---------- |
| Baseline           | 100   | 5 min    | 99.7%    | 100.0%      | 19.9 msg/s |
| 20% duplicate rate | 100   | 5 min    | 99.8%    | 100.0%      | 16.1 msg/s |
| Sustained load   | 250   | 10 min   | 99.8%    | 100.0%      | 49.9 msg/s |
| Higher load         | 300   | 5 min    | 99.6%    | 94.8%       | 56.6 msg/s |

**Delivery and persistence measure different stages.** Delivery tracks messages reaching the backend. Persistence tracks how many unique received readings reached PostgreSQL. A persistence rate of 100% therefore applies only to readings the backend received.

At 300 nodes, delivery remained at 99.6% while persistence fell to 94.8%. The gap points to a problem after receipt. These measurements alone cannot isolate the cause within the queue, batch processing or database writes.

The duplicate test deliberately reused message IDs. The backend identified 1,161 repeated deliveries (19.4% of received messages) and stored no duplicate rows.

[View ingestion metrics](docs/screenshots/ingestion-metrics.png) · [View load-test results](docs/screenshots/load-test-results.png)

## Run locally

You need Java 21, PostgreSQL, an MQTT broker with TLS, Node.js 20, npm and Python 3. Start each component in a separate terminal from the repository root.

### 1. Configure the services

Copy each template once on a fresh checkout. Keep credentials in the local `.env` files.

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
cp simulator/.env.example simulator/.env
```

- **Backend** — Set `DB_URL` to the JDBC URL of your PostgreSQL database and supply `DB_USERNAME` and `DB_PASSWORD`. Set `MQTT_ENABLED=true`, configure the broker host, port, credentials and client ID, and allow `http://localhost:5173` in `FRONTEND_ALLOWED_ORIGINS`.
- **Frontend** — Set `PUBLIC_API_BASE=http://localhost:8080`, `PUBLIC_WS_URL=ws://localhost:8080/ws` and `PUBLIC_USE_MOCK=false`.
- **Simulator** — Use the same broker and TLS port as the backend. Set `MQTT_TLS=true` and `BACKEND_API_BASE=http://localhost:8080`. If the backend uses `HTTP_API_WRITE_TOKEN`, copy its value to the simulator’s `BACKEND_API_WRITE_TOKEN` and the frontend’s server-side `HTTP_API_WRITE_TOKEN`.

### 2. Start the backend

```bash
cd backend
./run-local.sh
```

### 3. Start the dashboard

```bash
cd frontend
npm install
npm run dev
```

### 4. Send simulated readings

```bash
cd simulator
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "paho-mqtt>=2.0" python-dotenv
python simulator.py --nodes 5 --interval 5 --qos 1 --duration 60
```

Open [Load Tester](http://localhost:5173/load-tester) to inspect the virtual run. The [main dashboard](http://localhost:5173/) focuses on physical devices and filters out virtual nodes by default.

### Repeat the 250-node workload

With the simulator environment active, run the following against a broker you control or have permission to load-test. Throughput depends on the broker, network, backend and database configuration.

```bash
python simulator.py --nodes 250 --interval 5 --qos 1 --shared --connections 10 --duration 600
```

## Component guides

- [Backend README](backend/README.md)
- [Frontend README](frontend/README.md)
- [Simulator README](simulator/README.md)
- [Physical node 001 README](hardware/esp32-node-001-jaehee/README.md)
- [Physical node 002 README](hardware/esp32-node-002-sungmin/README.md)

## Contributors

- [Hyowon Ahn](https://github.com/Hyowon-A) - backend, database, simulator, load testing, dashboard integration
- [Jaehee Kim](https://github.com/jaeheewritescode) - ESP32 node 001, sensor integration and hardware experiments
- [Sungmin Cho](https://github.com/sungmincho207) - ESP32 node 002, sensor integration and hardware experiments
