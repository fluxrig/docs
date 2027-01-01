---
slug: /reference/operations/telemetry
title: Telemetry & analytics
---

# Telemetry & analytics

Every Rack sends its logs, spans and metrics over the bus to the Mixer in batches. This page tells where the Mixer keeps them and how to query them.

## Where telemetry goes

`observability.storage.type` decides where the Mixer keeps telemetry. See [`[Observability.storage]`](configuration.md#observabilitystorage).

| `type` | Where the telemetry goes |
| :--- | :--- |
| `local` (default) | DuckDB tables on the Mixer, flushed to Parquet files under `store.dir/telemetry`. |
| `s3` | The same Parquet files, in a bucket of an S3-compatible object store. |
| `nats` | The same Parquet files, in an object store on the NATS of the Mixers. |
| `otlp` | An OpenTelemetry collector, over OTLP/HTTP. The Mixer keeps no copy. |

With `local`, `s3` and `nats`, the files have one directory for each hour (UTC):

```
telemetry/logs/2026/12/13/14/logs_<unix-nanoseconds>.parquet
telemetry/spans/2026/12/13/14/spans_<unix-nanoseconds>.parquet
telemetry/metrics/2026/12/13/14/metrics_<unix-nanoseconds>.parquet
```

The columns of each file are in the [embedded storage schema](configuration.md#embedded-storage-schema). The Mixer does not archive business messages. An archive of `fluxMsg` traffic is **[Roadmap]**.

## Query from the command line or the API

`fluxrig logs` and `fluxrig metrics` ask the Mixer API. They take `--since`, `--until`, `--entity` and `--limit`. `fluxrig logs` also takes `--min-level`, and `fluxrig metrics` takes `--name`. See the [CLI reference](cli.md#telemetry-queries).

```bash
export FLUXRIG_API_TOKEN=<the Mixer's api.auth_token>
fluxrig logs --since 1h --min-level WARN
fluxrig metrics --name flux.gear.messages_in --since 15m
```

`--min-level` keeps that level and every level above it: `WARN` shows the warnings and the errors. The levels are `TRACE`, `DEBUG`, `INFO`, `WARN` and `ERROR`, in upper or lower case.

The same queries are `GET /api/v1/telemetry/logs` and `GET /api/v1/telemetry/metrics`. `GET /api/v1/telemetry/logs/stats` takes the same filters and counts the logs of the window: the total, the count by severity and the count by entity. See the [API reference](api.mdx). With `otlp`, the Mixer keeps no telemetry and these queries answer 501.

## Query the Parquet files

[DuckDB](https://duckdb.org/) reads the Parquet files directly. Run it on a copy of `store.dir/telemetry`, or on the Mixer host:

```sql
-- Errors in the last four hours, by Rack
SELECT entity_name, count(*) AS errors
FROM read_parquet('telemetry/logs/**/*.parquet')
WHERE severity = 'ERROR'
  AND timestamp > now() - INTERVAL 4 HOUR
GROUP BY entity_name
ORDER BY errors DESC;
```

```sql
-- Every metric that a Rack reported in the last hour
SELECT name, type, count(*) AS points
FROM read_parquet('telemetry/metrics/**/*.parquet')
WHERE entity_name = 'rack-east'
  AND timestamp > now() - INTERVAL 1 HOUR
GROUP BY name, type
ORDER BY name;
```

```sql
-- Messages that a gear did not process, from their spans
SELECT start_time, entity_name, name, trace_id
FROM read_parquet('telemetry/spans/**/*.parquet')
WHERE status_code = 'Error'
ORDER BY start_time DESC
LIMIT 20;
```

The rows that the Mixer received after its last flush are still in its DuckDB tables, not in a file. `telemetry.batch_interval` sets how often it flushes.

## Metrics

The Racks and the Mixer record these metrics with OpenTelemetry:

* `flux.gear.messages_in`, `flux.gear.messages_out`: messages into and out of each gear.
* `flux.gear.processing_time_ms`: gear processing time, as a histogram.
* `flux.gear.errors`, `flux.gear.messages_dropped`: gear errors and dropped messages.
* `flux.port.messages_in`, `flux.port.messages_out`: messages through each port of a gear. The entity of a port has the name `gear.port`, for example `router.out_scheme`.
* `flux.wire.messages_received`: messages that each wire delivered to its target gear. A wire between two Racks is counted on the Rack that delivers, so it is counted once. The entity of a wire has the name of its two ends, for example `router.out_scheme->issuer.in`.
* `flux.wire.errors`: messages of a wire that its target gear did not process.
* `flux.port.bytes_in`, `flux.port.bytes_out`, `flux.port.connections_active`, `flux.port.connections_total`: bytes and connections at the socket gears, by gear type.
* `flux.nats.publish_latency_ms`: how long a publish to the bus takes.
* `flux.nats.publish_errors`, `flux.bus.publish_errors`: publishes that failed.
* `flux.telemetry.spans_unsent`: spans that did not get to the bus. It is a minimum: it does not count an export that timed out, which can still arrive.
* `flux.tap.records_lost`: tap records to store that did not get to the bus.

A count is a delta: each point holds what was counted since the point before it. To get a total, add the points. A gear with no messages sends no point, so a gap in a count means zero.

A Rack exports its metrics every `telemetry.batch_interval`, in batches of at most `telemetry.max_batch_size` points. The Mixer applies each batch to its live metrics in one step. When the points of a Rack fit in one batch, a read of the live metrics shows all its counts from one export. Thus the count of a wire and the count of its target gear agree.

Bus counters, by subject:

* `flux.nats.messages_published`, `flux.nats.bytes_published`: what the Rack or Mixer put on the bus. The byte counter covers the raw publish path (where the size is in hand). The message counter covers every publish.
* `flux.nats.messages_received`, `flux.nats.bytes_received`: what a subscriber took off the bus, including raw subscriptions (the Coat Check daemon). The byte counter covers the raw path, where the payload carries its own length.

Neither process serves a Prometheus scrape endpoint. To put the metrics on a Prometheus dashboard, set `observability.storage.type = "otlp"` and send them to an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) that exports to Prometheus. The Mixer sends counts to the collector as delta sums. Prometheus takes cumulative sums, so add the `deltatocumulative` processor to the collector.

## How many traces to record

`telemetry.trace_sample_ratio` sets the share of traces that a Rack records, from `0` to `1`. The default is `1`: every trace.

```toml
[telemetry]
trace_sample_ratio = 0.1   # one trace in ten
```

`FLUXRIG_TELEMETRY_TRACE_SAMPLE_RATIO` sets it from the environment. The Rack reads it when it starts.

### Why the setting exists

A metric has one point for each gear and interval, however many messages pass. A trace has several spans for **each message**: one when a gear processes it and one when a gear emits it. So the volume of metrics depends on the scenario, and the volume of spans depends on the traffic. At high volume, spans are most of the telemetry. The Rack must build them, the bus must carry and store them, and the Mixer must write them to disk.

This is the CPU of the Mixer, as a share of one core, in one measurement:

| Messages a second | All traces (`1`) | One in ten (`0.1`) |
| ---: | ---: | ---: |
| 500 | 59% | 33% |
| 2,000 | 81% | 24% |

Conditions: one Mixer and two Racks on one Intel Core i7-6800K host, an ISO 8583 request and its reply for each message, 16 spans for each message, average of 25 seconds. The host changes its clock speed with the load, so compare the two columns of a row, not the rows. Measure your own scenario before you size a host.

### Why the default is every trace

At low volume, spans cost little and a missing trace costs an investigation. A share below `1` is a decision to not have some of the traces, so it is yours to make. The Rack never lowers the share by itself.

### What a lower share changes

* **Counts stay exact.** Metrics do not come from spans. `flux.gear.messages_in`, `flux.gear.errors` and the processing times cover every message.
* **Logs stay complete.** A message that a gear does not process is in the log with its `flux_id`, whether its trace was recorded or not.
* **Every message keeps its trace ID.** The ID is still in the message and in its tap records.
* **Most failed messages have no trace.** The Rack decides when the trace starts, before it knows how the message ends. It cannot keep only the traces with an error. To keep every trace with an error, record all of them, export with `otlp`, and use tail sampling in the collector.
* **Do not count messages from spans.** With a share of `0.1`, a query on the spans sees about one message in ten.

### Which Rack decides

The Rack where a trace starts decides for the whole trace. The decision travels with the message, and the next Racks follow it, whatever their own share is. So a trace is recorded on every Rack or on none. Set the same share on every Rack that can start a trace.

A message that leaves through a socket and comes back starts a new trace, and that trace has a decision of its own. With a share below `1`, you can have the trace of a request and not the trace of its reply.

### Which value to use

1. Keep `1` while you develop and test, and in production while the Mixer has CPU and disk to spare.
2. Look at `flux.telemetry.spans_unsent`. When it grows while the bus is available, the Rack makes more spans than it can send.
3. Lower the share until it stays at zero and the store grows at a rate you accept. `0.1` and `0.01` are common first values.
4. Use `0` only when nobody reads the traces.

## The TRACE log level

`TRACE` is a log level below `DEBUG`. The socket gears use it for detail that is too large for production. An example is one line for each frame that they read. With `unsafe_raw_frame_log` on, the `io_iso8583` gear also logs the raw frame bytes at `TRACE`. Raw frames carry card data, so never turn that option on inside a cardholder data environment.

There are three ways to turn it on:

* In `fluxrig.toml`, set `level = "trace"` in `[logging]`.
* Start the process with `FLUXRIG_TRACE=true`.
* Change a running Rack with `fluxrig admin racks set-log-level <id> trace`.

> [!CAUTION]
> `TRACE` on a gear that handles more than about a thousand messages a second can write gigabytes of logs a minute. Turn it on for a diagnostic session, then turn it off.

## Search backends

A log search backend (OpenSearch) and an analytics database for large fleets (ClickHouse) are **[Roadmap]**. The release keeps telemetry in Parquet files, or sends it to an OpenTelemetry collector.

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
