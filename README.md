# Nodemetry

Nodemetry collects sensor readings from ESP32 devices over MQTT, stores them in PostgreSQL and streams updates to a SvelteKit dashboard. A Python simulator publishes the same message format so you can test the full ingestion path without hardware.

[Architecture](#architecture) · [Load tests](#load-tests) · [Run locally](#run-locally) · [Component guides](#component-guides)

In a 10-minute test with **250 virtual nodes**, Nodemetry saved **49.9 readings per second**, about **99.8%** of the 50 per second expected. A separate test deliberately reused message IDs. The run reported **1,161 duplicates** with **zero duplicate rows** in PostgreSQL.

![Physical sensor readings and node health in the Nodemetry dashboard](docs/screenshots/dashboard.png)

## Architecture

![ESP32 sensors and a Python simulator publish via MQTT to Spring Boot, which stores readings in PostgreSQL and serves the SvelteKit dashboard.](docs/images/system-architecture.drawio.svg)

The backend subscribes to `nodemetry/+/telemetry` and `nodemetry/+/status`. It ignores retained messages and queues incoming telemetry for periodic batch writes. The dashboard loads recent history over REST and subscribes to live updates over STOMP.

The project was deployed with the backend as a Docker container on Render, the dashboard on Vercel, PostgreSQL on Supabase and HiveMQ Cloud as the MQTT broker. This README covers running it locally.

### How the backend handles duplicates

MQTT QoS 1 allows redelivery. Each reading carries a `messageId` that stays the same across retries. The backend skips IDs it has already stored and counts them as duplicates. A PostgreSQL uniqueness constraint on `sensor_readings` prevents a second row for the same ID.

A separate `runId` groups readings for analysis. Virtual nodes share one run ID per test, so the dashboard can report results across the whole simulation.

## Load tests

Each virtual node published once every five seconds at QoS 1. The nodes shared **10 MQTT connections**. The table shows historical dashboard results. Throughput counts saved readings per second.

| Scenario           | Nodes | Duration | Delivery | Persistence | Throughput |
| ------------------ | ----- | -------- | -------- | ----------- | ---------- |
| Baseline           | 100   | 5 min    | 99.7%    | 100.0%      | 19.9 msg/s |
| 20% duplicate rate | 100   | 5 min    | 99.8%    | 100.0%      | 16.1 msg/s |
| Sustained load     | 250   | 10 min   | 99.8%    | 100.0%      | 49.9 msg/s |
| Higher load        | 300   | 5 min    | 99.6%    | 94.8%       | 56.6 msg/s |

The dashboard divides the reported received count by the expected message count for **delivery**. For **persistence**, it divides saved rows by the reported received count after subtracting duplicates. At 300 nodes, reported persistence fell to 94.8%. The figures alone cannot establish where the gap arose.

### Why duplicate counts changed

In one run, the dashboard showed 141 saved readings and 95 duplicates. PostgreSQL held all 236 readings. Two backend instances shared a broker and database, and the local counters missed writes made by the other instance. The backend now reconciles saved counts against PostgreSQL.

[Read the investigation and verification results](docs/run-metrics-phantom-duplicates.md)

[View ingestion metrics](docs/screenshots/ingestion-metrics.png) · [View load-test results](docs/screenshots/load-test-results.png)

## Limitations

- The backend buffers telemetry in memory and does not retry failed batches. A crash or failed database write can lose readings.
- Sharing 10 connections across 250 nodes tests message volume, not 250 independent client connections.
- At run end, the simulator can supply its local queued count as `totalReceived`. Later reconciliation can change it. A reported 100% persistence rate cannot establish end-to-end delivery. See [how the counters work](simulator/README.md#simulator-metric-definitions).

## Run locally

You need Java 21, Zsh for the backend launcher, PostgreSQL, an MQTT broker with TLS, Node.js 20, npm and Python 3 with `venv`. Start each component in a separate terminal from the repository root.

### 1. Configure the services

Copy each template once on a fresh checkout. Keep credentials in the local `.env` files.

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
cp simulator/.env.example simulator/.env
```

- **Backend** — Set `DB_URL` to the JDBC URL of your PostgreSQL database and supply `DB_USERNAME` and `DB_PASSWORD`. Set `MQTT_ENABLED=true`, configure the broker host, port, credentials and client ID, and allow `http://localhost:5173` in `FRONTEND_ALLOWED_ORIGINS`.
- **Frontend** — Set `PUBLIC_API_BASE=http://localhost:8080`, `PUBLIC_WS_URL=ws://localhost:8080/ws` and `PUBLIC_USE_MOCK=false`.
- **Simulator** — Set `MQTT_BROKER` to the backend’s `MQTT_HOST` and match the TLS port and credentials. The simulator checks `MQTT_BROKER` before `MQTT_HOST`, so replace the template’s `localhost` value. Set `MQTT_TLS=true` and `BACKEND_API_BASE=http://localhost:8080`. For run registration, set a private `HTTP_API_WRITE_TOKEN` in the backend and copy its value to the simulator’s `BACKEND_API_WRITE_TOKEN` and the frontend’s server-side `HTTP_API_WRITE_TOKEN`.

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
python3 -m venv venv
source venv/bin/activate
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

- [Hyowon Ahn](https://github.com/Hyowon-A) - team lead, backend, database, simulator, load testing, dashboard integration
- [Jaehee Kim](https://github.com/jaeheewritescode) - ESP32 node 001, sensor integration and hardware experiments
- [Sungmin Cho](https://github.com/sungmincho207) - ESP32 node 002, sensor integration and hardware experiments
