---
slug: /architecture/three-clocks
title: Three clocks
---

# Three clocks: edge, core and data

A transaction crosses three kinds of work. Each kind runs on its own clock, and the clocks are orders of magnitude apart. Speed alone does not separate them. What separates them is what each one must keep and what each one can forget.

| Clock | Time scale | Owns | Where it runs in fluxrig |
|:---|:---|:---|:---|
| **Edge** | Per message | The reply | The Rack: gears, the hot lane and the bus. Available. |
| **Core** | Seconds to months | The workflow | A durable orchestration engine (Temporal). `[Roadmap]` |
| **Data** | Minutes to hours | The record | The Mixer: telemetry storage and the [audit trail](../reference/audit_trail.md). The business message archive is `[Roadmap]`. Today a chain can write its messages to files with a Bento [file output](../reference/gears/bento.md#sink-local-output). |

One engine cannot hold all three clocks. A router that keeps no history loses a workflow that runs for days. An engine that writes every step before it continues cannot answer a terminal inside its budget. fluxrig runs the edge clock. It hands work to the other two clocks and does not try to be them.

## The edge clock: answer now, forget after

The edge clock owns the reply. A card terminal, a scheme link or a PLC waits for an answer inside a fixed budget. Every hop on the path shares that budget.

On this clock a Rack:

*   **Holds the connection.** The I/O gears keep the sockets, the keep-alives and the sequence numbers.
*   **Reads the content.** A codec gear decodes the wire format, for example an ISO 8583 bitmap, against a [spec](../reference/specs/iso8583_sdl.md). The next gear decides on the fields, not on the address.
*   **Routes and correlates.** The [Conductor](../reference/gears/conductor.md) picks a destination by content (a BIN range, for example) and matches the reply to the request. The correlation state stays in the memory of the Rack.
*   **Writes after it answers.** Telemetry leaves the Rack in batches, after the reply, never in front of it.

The edge clock is free to forget. When the reply is out, the Rack keeps nothing that the next message needs. A Rack restarts from its passport and its scenario, with no history to replay.

## The core clock: remember everything, take your time

The core clock owns the workflow: work with several steps. Each step can fail on its own, and the engine compensates a failure instead of a blind retry. Examples are an overnight settlement, a dispute that runs for months, or a reversal that waits for a void before it acts. A transfer whose second leg fails, so that the first leg must be returned, is the typical case.

This work needs durable execution: the engine writes each step, and after a crash it resumes from that record. That write is the price of the guarantee. It is the right price for work that can wait. On the authorization path it is the wrong price, because every message pays it.

fluxrig does not run this clock today. Durable orchestration with [Temporal](https://temporal.io/) is `[Roadmap]`. In that design the edge hands a finished message to the core over the bus. The core does not sit between the terminal and its reply.

## The data clock: completeness over speed

The data clock owns the record: what the edge left behind, for reporting, reconciliation and analytics. Nothing waits on it, so completeness matters more than speed.

In fluxrig this clock is the Mixer side of [observability](observability.md). Racks send logs, spans and metrics in batches. The Mixer stores them in DuckDB and Parquet, or sends them to S3, NATS or an OTLP collector. See [telemetry analytics](../reference/telemetry_analytics.md). The sealed [audit trail](../reference/audit_trail.md) keeps control-plane events and the records that producers write. An archive of the business messages themselves is `[Roadmap]`.

## Why NATS carries the fast messages

Choose a broker by delivery pattern, not by popularity. fluxrig needs these patterns, and NATS with JetStream gives all of them in one server:

| Pattern | What fluxrig uses it for |
|:---|:---|
| **Subject routing** | A wire between gears is a subject. A Rack subscribes to the subjects of the gears it runs, and the server delivers by subject. No routing table lives outside the scenario. |
| **Stored delivery with acknowledgement** | The `guaranteed` [lane](../reference/scenario.md#lanes) stores each message before the emitting gear is told it was accepted. A consumer acknowledges what it processed. |
| **Key-value buckets with a TTL** | The registry and the [Coat Check](../reference/gears/coatcheck.md) context live in KV buckets on the same server. With several Mixers, the shared spec store is a bucket there too. |
| **Outbound connections** | A Rack connects out to the bus. It opens no port for the Mixer. |
| **Embedded or clustered** | The Mixer embeds the NATS server, so a single node needs no separate broker. For [several Mixers](deployment.md), the operator runs a NATS cluster and every Mixer connects to it. |

The fastest message is the one that does not cross the network. Two gears on the same Rack use the **hot lane** by default: the message goes through the memory of the Rack and never touches NATS. The bus carries what must leave the Rack, or what you ask to store. So inside one Rack the edge clock does not depend on the bus. A flow that stays inside a Rack keeps running when the Mixer is away. See [A Rack without the Mixer](../reference/operations.md#a-rack-without-the-mixer).

The bus uses server TLS. It does not authenticate a Rack with a client certificate: keep it on a network that only the fleet reaches. See [security](security.md).

## How this differs from business orchestration tools

Business process engines, durable execution engines and low-code workflow tools work on the core clock. They are good at it, and fluxrig does not replace them.

| | Business orchestration tools | fluxrig |
|:---|:---|:---|
| **Clock** | Core: seconds to months. | Edge: one message at a time. |
| **Unit of work** | A process instance or a workflow run, with its history. | One message, with no history kept after the reply. |
| **State** | Written at each step, so that a run can resume after a crash. | In memory on the Rack. A ticket store holds correlation context until the reply returns. |
| **Interface** | Calls services over HTTP or other APIs, or waits for a person. | Holds raw sockets and speaks the wire format (ISO 8583, ISO 20022, TCP framing, whatever Bento reads). |
| **Model** | A process diagram (BPMN) or code, or a canvas of connected steps. | A [scenario](../reference/scenario.md): gears chained by wires in YAML, versioned in the Mixer and kept by each Rack. |
| **Failure** | Compensation and retry across steps. | A timeout or a reply code inside the budget of the caller. "No answer in time" is an answer. |

The tools fit together. A workflow tool can start from an event that a Bento gear sends to it, for example over HTTP. A process engine can run the settlement that follows an authorization fluxrig switched. Neither sits on the socket where the terminal waits.
