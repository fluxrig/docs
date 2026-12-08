---
slug: /reference/gears/observer
title: Observer gear
category: Observability
excerpt: Watches requests and their replies pass, unchanged, and measures the round trip between them.
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Observer gear

> [!NOTE]
> **Experimental.** The observer is available and tested. Its ports, configuration and emitted data may still change between minor versions, and the changelog names each change.

The `observer` gear watches requests and their replies pass, and measures the
time between them. It never changes a message, never holds one, and never
fails one. It works for generated traffic and for live traffic, and for any
protocol: it reads only the fields that pair a reply with its request and,
when configured, the field that carries the reply's result code.

| Attribute | Details |
| :--- | :--- |
| **Type** | `observer` |
| **Category** | Observability |
| **Status** | Experimental |
| **Source Code** | [pkg/gears/native/observer](https://github.com/jaab-tech/fluxrig/tree/main/pkg/gears/native/observer) |
| **Port IN** | `in` (requests), `in_reply` (replies) |
| **Port OUT** | `out` (the same requests), `out_reply` (the same replies) |
| **Mandatory Consumed** | the `correlation_key` fields |

## Architecture

```mermaid
graph LR
    subgraph observer ["observer"]
        direction LR
        IN((in)) --> TRACK["Keep the key<br/>and the time it passed"]
        TRACK --> OUT((out))
        INR((in_reply)) --> PAIR["Pair by correlation_key,<br/>record the round trip"]
        PAIR --> OUTR((out_reply))
        TRACK -. "in flight<br/>(ttl, max_in_flight)" .-> PAIR
    end
    Req["Requests<br/>(`fluxMsg`)"] ==> IN
    OUT ==> Dest["Toward the destination,<br/>unchanged"]
    Rep["Replies<br/>(`fluxMsg`)"] ==> INR
    OUTR ==> Back["Toward the origin, unchanged<br/>(nothing with terminate_reply)"]
    PAIR -. "metrics" .-> Tel["flux.observer.*"]
    PAIR -. "run report on sim.stop" .-> RS["flux.runstats.&lt;controller&gt;.&lt;rack&gt;"]
```

The observer never holds or changes a message: what it keeps is the
correlation key and the time of each request in flight.

## Ports

| Port | Direction | What passes |
| :--- | :--- | :--- |
| `in` | in | A request to observe. |
| `out` | out | The same request, unchanged. |
| `in_reply` | in | A reply to pair with its request. |
| `out_reply` | out | The same reply, unchanged. Nothing leaves here when `terminate_reply` is set. |

## Configuration

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `correlation_key` | list of strings | required | The fields that pair a reply with its request. Same semantics as the [Conductor](conductor.md)'s `correlation_key`. |
| `code_field` | string | none | The reply field whose value counts as its result code, as the protocol states it. |
| `protocol` | string | none | A label for the protocol observed, carried in the run report. |
| `ttl` | duration | `30s` | How long a request waits for its reply before it counts as expired. |
| `max_in_flight` | integer | `100000` | Requests tracked at once. Past it, a request still passes, untracked, and is counted. |
| `sweep_interval` | duration | `1s` | How often requests past their TTL are expired. |
| `terminate_reply` | boolean | `false` | Observe replies but do not pass them on. Use it for generated traffic whose replies have nowhere to go. |

## Pairing

The observer keeps, for each request in flight, its correlation key and the
time it passed. It never keeps the message. When a reply passes with the same
key, the observer records the round trip and forgets the request.

* A request whose key is already in flight is a duplicate. The first request
  keeps its time, so a retransmission does not shorten the measured round trip.
* A reply with no request in flight is unmatched.
* A request whose reply does not pass within `ttl` is expired.
* A request without its correlation fields passes, and counts as an error.
* Past `max_in_flight`, a request passes untracked, and is counted.

## Metrics

Every instrument carries a `gear` attribute that names the instance. No
attribute carries a correlation key or a field value.

| Instrument | Kind | Attributes |
| :--- | :--- | :--- |
| `flux.observer.requests` | counter | `outcome`: `tracked`, `duplicate`, `untracked`, `no_key` |
| `flux.observer.replies` | counter | `outcome`: `matched`, `unmatched`, `no_key` |
| `flux.observer.expired` | counter | |
| `flux.observer.round_trip_ms` | histogram | |

## Run reports `[Experimental]`

A run controller can start and stop runs on the observer through the control
plane, with `sim.start` (carrying a `run_id`) and `sim.stop`. On `sim.stop`,
the observer publishes a report of what it saw during the run: requests
received, replies matched and unmatched, requests expired, requests still in
flight, duplicates, untracked requests, result codes, and the round-trip
histogram.

The report goes on `flux.runstats.<controller>.<rack>`, where `<controller>` is
the gear that sent `sim.stop` and `<rack>` is the Rack of the observer. With a
NATS user for each Rack, as `fluxrig scenario permissions` writes them, a Rack
can publish there only under its own name, so the subject says which Rack sent
the report. See [Security](../../architecture/security.md).

The report format is in package
[`pkg/runstats`](https://github.com/jaab-tech/fluxrig/tree/main/pkg/runstats).
It carries a version, and it may change until it is marked stable.

## Example

Generated ISO 8583 traffic passes the observer on its way to an authorizer, and
the replies come back to it. A reply pairs with its request by terminal ID
(field 41) and STAN (field 11): a STAN alone repeats across terminals. The
authorizer echoes both, as the reference spec `iso8583-v87-ascii:v3.1.0`
requires in 0110 and 0210. The replies carry their response code in field 39,
and have nowhere to go after the observer, so it ends them.

```yaml
gears:
  - name: watch
    type: observer
    config:
      correlation_key: ["iso8583.field.41", "iso8583.field.11"]
      code_field: "iso8583.field.39"
      protocol: "iso8583"
      ttl: "5s"
      terminate_reply: true

wires:
  - from: scheme.out          # a sim_source
    to: watch.in
  - from: watch.out
    to: issuer.in             # a sim_responder
  - from: issuer.out
    to: watch.in_reply
```

For live traffic, leave `terminate_reply` off and wire `out_reply` to where the
replies go.

## Limits

* State lives in memory, on one Rack. A request and its reply must pass the
  same observer, and a restart forgets the requests in flight.
* The binding walk treats the observer as opaque. A [Conductor](conductor.md)
  that senses a destination's link state through an observer falls back to
  outcome-based sensing for that destination.
* Round-trip quantiles in a run report are upper bounds, at most 25% above the
  true value.
  The metric histogram uses the bucket boundaries of the telemetry pipeline.

## Telemetry export gears `[Roadmap]`

Today the Mixer itself ships the telemetry of the Racks. `[observability.storage]`
keeps it locally, in an S3 or NATS store, or sends it to an OpenTelemetry
collector over OTLP. See the
[configuration reference](../configuration.md#observabilitystorage).

Two gears are planned to take that export out of the Mixer:

* `log_shipper`: reads the Racks' logs from `flux.telemetry.>`, batches them,
  and ships them to a log search backend, with retries when the backend is
  down.
* `metrics_exporter`: reads the Racks' metrics and pushes them to a time
  series backend over OTLP or a Prometheus push gateway.

As gears, they would use the bus as a buffer, so a backend outage does not
block the Mixer, and a new backend would be a new gear rather than a change to
the Mixer.

## Related

* [Conductor gear](conductor.md): switches requests and correlates their replies.
* [Coat Check gear](coatcheck.md): parks fields on a request and restores them on its reply.
