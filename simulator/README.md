# Nodemetry Simulator

Python MQTT load simulator for Nodemetry. It creates virtual sensor nodes that
publish the same telemetry schema as physical ESP32 devices, allowing backend
ingest, idempotency, and dashboard behavior to be tested without hardware.

## Requirements

- Python 3
- `paho-mqtt>=2.0`
- `python-dotenv`

From `simulator/`, create the environment once. The frontend development
server looks for this exact directory when starting a simulation.

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install "paho-mqtt>=2.0" python-dotenv
```

In later sessions, run `source venv/bin/activate` before using the CLI.

## Environment Variables

The simulator loads `.env` from the simulator directory; use `.env.example` as
the template.

```text
MQTT_BROKER
MQTT_HOST
MQTT_PORT
MQTT_TLS
MQTT_USERNAME
MQTT_PASSWORD
BACKEND_API_BASE
BACKEND_API_WRITE_TOKEN
```

For the broker address, `--broker` takes precedence over `MQTT_BROKER`, then
`MQTT_HOST`, then `localhost`. The template sets both variables to `localhost`.
Update `MQTT_BROKER` or remove it before relying on `MQTT_HOST`.
Normal CLI runs register and end a virtual run through `BACKEND_API_BASE`
(`http://localhost:8080` by default), so the run appears in backend run metrics.
If the backend has `HTTP_API_WRITE_TOKEN` set, set `BACKEND_API_WRITE_TOKEN` to
the same value.
Frontend-controlled warmup mode leaves registration to the frontend API route.

## Basic Command

```bash
python simulator.py --nodes 100 --interval 10 --qos 1 --tls \
  --broker YOUR.hivemq.cloud --port 8883 --username U --password P
```

## Major CLI Options

| Option | Purpose |
|---|---|
| `--nodes` | Number of virtual nodes to create |
| `--interval` | Seconds between publishes per node |
| `--qos` | MQTT QoS level: `0`, `1`, or `2` |
| `--broker` | MQTT broker host |
| `--port` | MQTT broker port |
| `--tls` | Enable TLS |
| `--username` | MQTT username |
| `--password` | MQTT password |
| `--prefix` | Topic root, default `nodemetry` |
| `--node-prefix` | Prefix for generated node IDs |
| `--test` | Use `test-node` prefix |
| `--run-id` | Explicit run ID |
| `--duration` | Stop after N seconds; `0` means until interrupted |
| `--duplicate-rate` | Fraction of publishes that reuse the previous `messageId` |
| `--shared` | Multiplex many virtual nodes over fewer MQTT connections |
| `--connections` | Number of shared MQTT connections |
| `--start-gate-stdin` | Warm up connections, print `READY`, then wait for `start` on stdin |
| `--api-base` | Backend API base used to record CLI runs |
| `--api-token` | Backend write API token |

## Dedicated Mode

Dedicated mode is the default. Each virtual node gets its own MQTT connection:

```bash
python simulator.py --nodes 100 --interval 5 --qos 1 --duration 120
```

Use this when you want behavior closest to real devices, including per-node
connections and Last Will handling. It can hit broker connection limits at high
node counts.

## Shared Mode

Shared mode spreads many virtual nodes across a smaller number of MQTT
connections:

```bash
python simulator.py --nodes 250 --interval 5 --qos 1 --shared --connections 10 --duration 120
```

Use this for throughput testing on connection-capped brokers. Shared mode still
emits per-node telemetry and status messages, but it does not model one physical
MQTT connection per node.

## Duplicate-Rate Testing

`--duplicate-rate` intentionally republishes some readings with the previous
`messageId`. This tests backend idempotency:

```bash
python simulator.py --nodes 100 --interval 5 --qos 1 --duplicate-rate 0.2 --duration 120
```

The backend should count repeated `messageId` values as duplicates and persist
only unique readings.

## QoS Comparison Testing

Run the same scenario with different QoS levels:

```bash
python simulator.py --nodes 100 --interval 5 --qos 0 --duration 120
python simulator.py --nodes 100 --interval 5 --qos 1 --duration 120
python simulator.py --nodes 100 --interval 5 --qos 2 --duration 120
```

QoS 1 is the primary target for Nodemetry because it provides at-least-once
delivery while relying on `messageId` idempotency to avoid duplicate rows.

## Example Commands

Baseline:

```bash
python simulator.py --nodes 100 --interval 5 --qos 1 --duration 120
```

Benchmark:

```bash
python simulator.py --nodes 250 --interval 5 --qos 1 --shared --connections 10 --duration 180
```

Saturation:

```bash
python simulator.py --nodes 300 --interval 5 --qos 1 --shared --connections 10 --duration 180
```

Duplicate delivery:

```bash
python simulator.py --nodes 100 --interval 5 --qos 1 --duplicate-rate 0.2 --duration 120
```

Soak test:

```bash
python simulator.py --nodes 250 --interval 5 --qos 1 --shared --connections 10 --duration 1800
```

Frontend-controlled warmup mode:

```bash
python simulator.py --nodes 100 --interval 5 --qos 1 --start-gate-stdin
```

The process prints `READY warmup_connected=N/N`, then waits for `start` on
stdin.

## Run ID and Message ID Format

Default `runId` is an online UTC timestamp when available, falling back to local
UTC:

```text
YYYYMMDDTHHMMSSZ
```

Each virtual node emits sequential message IDs in this shape:

```text
{nodeId}-{runId}-{sequence}
```

Example:

```text
vnode-0001-20260706T132045Z-000001
```

## Simulator Metric Definitions

The simulator reports local publish-call counters:

- `queued`: publish calls accepted by the local MQTT client.
- `duplicate_queued`: queued publish calls that reused a previous `messageId`.
- `failures`: publish calls rejected by the local MQTT client.
- `queued_rate`: local queued publish calls per second.

A queued publish can still fail to reach the subscriber. When the CLI ends
a run, it sends `total_queued` as `totalReceived`. The frontend controls can
also send a count parsed from the simulator log. During reconciliation,
the backend can replace that value with the sum of saved and duplicate counts.

| Dashboard metric | Calculation |
| --- | --- |
| Expected | Node count × elapsed seconds ÷ publish interval in seconds, rounded down |
| Delivery | 100 × totalReceived ÷ expected |
| Persistence | 100 × totalSaved ÷ (totalReceived − duplicatesSkipped) |
| Throughput | totalSaved ÷ elapsed seconds for a completed run |

The dashboard omits percentages with a zero denominator. If reconciliation
sets `totalReceived` to saved rows plus duplicates, persistence is 100% by
construction whenever at least one row was saved.

## Limitations of Shared Mode

- Fewer MQTT connections than virtual nodes, so it is not a physical connection
  model.
- Last Will behavior is connection-level, not one connection per virtual node.
- Shared connections are best for throughput and persistence testing, not
  device-offline realism.

## Interpreting Results

Allow the backend’s reconciliation window to pass (15 seconds by default)
before comparing results. Compare saved rows per second across equivalent
workloads. To measure delivery independently, compare publisher message IDs
with subscriber observations and stored rows. The dashboard alone cannot
identify the cause of a shortfall.

See the [historical load tests](../README.md#load-tests).
