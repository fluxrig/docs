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

The same queries are `GET /api/v1/telemetry/logs` and `GET /api/v1/telemetry/metrics`. See the [API reference](api.mdx). With `otlp`, the Mixer keeps no telemetry and these queries answer 501.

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

The rows that the Mixer received after its last flush are still in its DuckDB tables, not in a file. `telemetry.batch_interval` sets how often it flushes.

## Metrics

The Racks and the Mixer record these metrics with OpenTelemetry:

* `flux.gear.messages_in`, `flux.gear.messages_out`: messages into and out of each gear.
* `flux.gear.processing_time_ms`: gear processing time, as a histogram.
* `flux.gear.errors`, `flux.gear.messages_dropped`: gear errors and dropped messages.
* `flux.port.messages_in`, `flux.port.messages_out`, `flux.port.bytes_in`, `flux.port.bytes_out`: traffic at each port.
* `flux.port.connections_active`, `flux.port.connections_total`: connections at the socket gears.
* `flux.nats.publish_latency_ms`: how long a publish to the bus takes.
* `flux.nats.publish_errors`, `flux.bus.publish_errors`: publishes that failed.

Bus counters, by subject:

* `flux.nats.messages_published`, `flux.nats.bytes_published`: what the Rack or Mixer put on the bus. The byte counter covers the raw publish path (where the size is in hand). The message counter covers every publish.
* `flux.nats.messages_received`, `flux.nats.bytes_received`: what a subscriber took off the bus, including raw subscriptions (the Coat Check daemon). The byte counter covers the raw path, where the payload carries its own length.

Neither process serves a Prometheus scrape endpoint. To put the metrics on a Prometheus dashboard, set `observability.storage.type = "otlp"` and send them to an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) that exports to Prometheus.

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
