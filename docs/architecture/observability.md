---
title: Observability architecture
slug: /architecture/observability
---

# Observability architecture

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->



The **fluxrig** observability strategy follows a non-intrusive model: **Native Telemetry Tapping**. The Rack takes telemetry from the execution path itself, on the same code path the message travels. No separate process observes it from outside.

## The zero-agent advantage

There is no sidecar and no collector to install: instrumentation compiles into the Rack and Mixer binaries.

*   **No second process**: nothing else competes for CPU or memory on the node, and nothing else has to be deployed, upgraded or firewalled.
*   **Unified Transport**: Telemetry, logs, and control signals share the existing secure tunnels. This simplifies firewall rules and reduces network overhead.
*   **W3C TraceContext**: **fluxrig** natively implements the **W3C TraceContext** standard, allowing it to participate in distributed traces started by upstream load balancers or client applications.

### Resource efficiency

The telemetry tap lives embedded in the single Rack binary. No separate sidecar/collector process runs. Fluxrig therefore avoids the memory, CPU, and operational overhead of a multi-process observability stack. The tap shares the Rack process. No second process runs.

| Dimension | Industry Standard (Sidecar/Collector) | fluxrig (Embedded Tap) |
| :--- | :--- | :--- |
| **Footprint** | Separate collector process(es) | In-binary, no extra process |
| **Operational Surface** | Multi-process / Sidecar | Single Binary (reduced attack surface) |

> [!NOTE]
> This page gives no resource figures, because no reproducible benchmark measures them yet.

---

## Operational telemetry (OpenTelemetry)

**fluxrig** achieves broad visibility by generating three distinct telemetry types for every transaction, fully compliant with the **OpenTelemetry (OTel)** standard.

1.  **Traces**: Distributed spans following a request across the entire system. The Rack records all of them by default, or [the share you set](../reference/telemetry_analytics.md#how-many-traces-to-record).
2.  **Metrics**: Latency and throughput as histograms rather than averages (latency, throughput, error rates).
3.  **Logs**: Structured, context-rich events attached directly to the transaction trace span for surgical root-cause analysis.

### Multi-dimensional correlation
To bridge the gap between business operations and technical troubleshooting, every event correlates across three axes:

*   **`flux_id`**: The **Business Context** (The Transaction ID).
*   **`trace_id`**: The **Operational Context** (The OTel Trace ID).
*   **`entity_id`**: The **Source Context** (The specific Rack/Gear origin, utilizing UUID v7).

---

## Telemetry during an outage

The Rack writes logs to a local write-ahead log. It ships them to the Mixer
when the bus is reachable. The log is capped at `store.wal_max_size_mb` (500 by
default): past the cap, the Rack drops the oldest lines. The Rack exports
metrics and traces over the bus. While the bus is away it keeps metrics in
memory, up to 20,000 points, and sends them when the bus is back. It keeps only
a short queue of spans.

When the Mixer starts again, it stores the telemetry that was in the stream when
it stopped.

```mermaid
graph LR
    subgraph Rack ["The Rack"]
        direction TB
        Gears["Gears"]
        WAL[("Local WAL: logs only")]
    end

    subgraph Mixer ["The Mixer"]
        direction TB
        NATS{{"Telemetry stream"}}
        Store[("DuckDB tables")]
        NATS --> Store
    end

    subgraph Sink ["Where telemetry rests"]
        direction LR
        Files[("Parquet: Mixer disk, S3 or NATS object store")]
        OTLP[("OpenTelemetry collector")]
    end
    Store -->|"flush"| Files
    NATS -.->|"type = otlp"| OTLP

    Gears -.->|"Metrics and traces"| NATS
    Gears -.->|"Logs"| WAL
    WAL == "Ship when the bus is reachable" ==> NATS

    classDef gear fill:#ffffff,stroke:#3c4043,stroke-width:2px;
    class Gears gear;
```

---

## Traffic prioritization and backpressure

The **Transactional Hot-Path** (Business Logic) always takes absolute precedence over the **Telemetry Path** (Observability).

### Traffic prioritization
Messages and telemetry travel apart, so telemetry does not slow a message down:

| Traffic | Path | While the bus is away |
| :--- | :--- | :--- |
| Messages between gears on one Rack | The `hot` lane, through the memory of the Rack | Not affected. They do not use the bus. |
| Messages to another Rack, or on a `guaranteed` wire | The bus, stored by JetStream before the emitting gear is told it was accepted | Parked in the outbox of the Rack, in memory, up to `rack.outbox_max_messages` (10000 by default). Past that, the oldest is dropped and counted. A parked message does not survive a restart of the Rack. |
| Logs | The local WAL, then the bus | Kept in the WAL up to `store.wal_max_size_mb`. Past that, the oldest lines are dropped. |
| Metrics | Batches over the bus | Kept in memory, up to 20,000 points. Past that, the oldest are dropped and the Rack logs a warning. |
| Spans | Batches over the bus | A queue of 2,048. Past that, new spans are dropped. The Rack logs how many, and counts them in `flux.telemetry.spans_unsent`. |
| Tap records to store | Batches over the bus, confirmed by the stream | Kept in memory, up to 32 MiB. Past that, new records are dropped. The Rack logs how many, and counts them in `flux.tap.records_lost`. |

See [lanes](../reference/scenario.md#lanes) and the [`[Rack]` settings](../reference/configuration.md#rack) for the outbox.

### A crash and a power cut
A process that stops or crashes loses nothing the bus accepted: the operating system still writes it to the disk. A power cut also loses what was not on the disk yet:

*   **Stored tap records and local telemetry files**: The Mixer forces them to the disk before it confirms the records to the stream, or deletes the rows from its database.
*   **The bus**: The embedded NATS forces its data to the disk every 2 minutes, so a power cut can lose the newest messages. On an external NATS cluster with `snake.replicas` above 1, each message has a copy on other servers, which covers a power cut at one of them. The cluster operator can also set `sync_interval` there.

### Rate limits

The Rack ships its logs at most `logging.throttling.rate` lines a second (500 by default), with bursts of `logging.throttling.burst`. After an outage it sends the backlog of the WAL at that rate, so the backlog does not compete with messages for the link.

---

## Compliance and governance

### Deterministic sanitization
Deterministic masking `[Roadmap]` will scrub sensitive information at the infrastructure boundary before data enters the persistent observability bus. Sensitive fields (like PANs) then never reach the centralized telemetry backend. This sharply reduces the audit scope of the central infrastructure. Until it ships, a logic gear (for example a `bento` mapping) placed before the telemetry path handles scrubbing.

> [!CAUTION]
> **Production Logging**: Enabling `DEBUG` or `TRACE` log levels may output raw hex payloads to the log stream. In production environments, restrict these levels to verify compliance with institutional "No Storage" security requirements.
