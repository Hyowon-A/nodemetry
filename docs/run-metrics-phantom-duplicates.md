# Note: run history phantom duplicates (fixed 2026-07-15)

## Symptom

Run history showed `duplicates_skipped > 0` and `total_saved < total_received` even
though every received message had a row in `sensor_readings`, with simulator
`duplicateRate=0`.

Example (run `20260715T052239Z-b3218232`): received=236, DB rows=236, saved=141,
dupes=95. Every affected run satisfied `saved + dupes == received`.

## Root cause

At the time of the test, the local and deployed backends shared a HiveMQ
Cloud broker and a PostgreSQL database. Both subscribed to
`nodemetry/+/telemetry`. Each instance received the same publications.

The local instance registered the run and inserted 141 rows first. The
other instance inserted the remaining 95 first. When the local instance
checked those IDs, it correctly skipped the existing rows but counted them
as duplicate deliveries. The other instance had no local counters for this
run. PostgreSQL contained all 236 unique readings.

## Fix

Run totals are now **reconciled against the database** instead of trusting
single-instance in-memory event counts:

- `RunRegistry.flushCounters()` / `endRun()` set
  `total_saved = count(sensor_readings where run_id = ?)` (DB truth) and
  `duplicates_skipped = max(0, locallyProcessedEvents − dbCount)`.
  A message another instance saved first cancels out (one local dupe event, one DB
  row); a *real* duplicate send still counts (event without a row).
- The hard "freeze counters at end" became a grace window
  (`run.metrics.end-grace-ms`, default 15s): totals keep settling from the DB
  after a run ends (late queue drains, the other instance's in-flight batches),
  then the run is evicted from the registry.
- `SensorReadingRepository.countByRunId` added (cheap via the existing
  `(run_id, received_at)` index); `VirtualNodeRunRepository.updateCounters` no longer
  skips ended runs so grace-window updates can land.

## Verification with two active instances

- `duplicateRate=0`, 98 messages: received=98, saved=98, dupes=0, DB rows=98.
- `duplicateRate=0.3`, stopped mid-flight, 156 sent incl. 50 re-sends:
  received=156, saved=106 (= DB rows), dupes=50.

## Limits of reconciliation

This corrects the saved count for shared writes. Both instances still process
the same traffic, so use separate brokers or topic namespaces to isolate
environments. A local processed count cannot establish how many messages
reached every subscriber.

At run end, the simulator can supply a queued count as `totalReceived`.
A later counter update can replace it with saved rows plus inferred duplicates.
See the [metric definitions](../simulator/README.md#simulator-metric-definitions).
