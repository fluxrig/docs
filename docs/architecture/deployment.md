---
slug: /architecture/deployment
title: Deployment Architecture
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Deployment architecture

**fluxrig** scales from a single developer workstation to a multi-region institutional network. The deployment model enforces a strict separation between the **Stateless Execution Edge** (The Rack) and the **Centralized Control Plane** (The Mixer).

## Architecture tiers

1.  **The Control Plane (Mixer)**: A central orchestration node that manages policy, identity (Registry), and telemetry aggregation. In the current release, the Mixer is a **Sovereign Single Node**. A multi-node **HA Cluster** implementation is on the engineering roadmap.
2.  **The Data Plane (Racks)**: A fleet of decentralized execution nodes. Racks scale horizontally as independent nodes today. **Native Rack Clustering** is planned to enable multi-node coordination at the edge.

---

## Technical reference: ports & protocols

For network administrators and SREs, the following table summarizes the project's **standard default** port and messaging mapping. All ports are fully configurable via the `fluxrig.toml` configuration or the Scenario specification.

| Component | Default Port | Proto | Purpose | Direction |
| :--- | :--- | :--- | :--- | :--- |
| **Mixer API** | `8090` | TCP (HTTP) | Centralized Control & Observability API | Inbound to Mixer |
| **Snake (NATS)** | `4222` | TCP (TLS) | Distributed Message Bus (The Snake) | Inbound to Mixer |
| **ISO8583 IO** | `8583` | TCP | Standard Financial Industry Port | Inbound/Outbound |
| **Generic TCP** | `9000` | TCP | Standard fluxrig Demo Port | Inbound/Outbound |

All internal platform communications follow two primary subject hierarchies to ensure absolute isolation between the management plane and the operational data plane.

| Subject | Plane | Description |
| :--- | :--- | :--- |
| **`flux.agent.>`** | **Management** | Orchestration signals: Hello, Heartbeats, Scenario Updates. |
| **`flux.telemetry.>`** | **Telemetry** | High-resolution OTel signals (traces, logs, metrics). |
| **`flux.msg.>`** | **Data** | Primary data-plane business signals between gears. |
| **`flux.ctrl.>`** | **Control** | Secure control-plane signaling (Kill Switch, Hot Reload). |

## Binary strategy

To simplify operations and reduce the maintenance surface, **fluxrig** ships as two focused binaries.

### `fluxrig` (the sovereign node)
*   **Role**: The stateless execution edge. Contains the **Rack** runtime and the operational CLI.
*   **Build**: Pure Go, built with `CGO_ENABLED=0`. The binary is static and needs no system library, not even glibc.
*   **Target**: Edge gateways, industrial IoT devices, and secure CI/CD runners.
*   **Footprint**: A 41 MB static binary (stripped, linux/amd64). Nothing else is installed, which is the property that matters at the edge more than the size.

### `fluxrig-mixer` (the orchestrator)
*   **Role**: The centralized control plane. Contains the **Mixer**, the entity registry, and the high-resolution analytics hub.
*   **Build**: Go with embedded C-extensions (DuckDB), which is why it is the larger of the two at 119 MB (stripped, linux/amd64). It is not deployed to the edge.
*   **Target**: Private data centers, cloud regions, or local management hubs.
*   **Embedded Services**: NATS JetStream (Message Bus) and DuckDB (SQL Analytics).

---

## Deployment shapes

### Single node
For development and for one small site. One Mixer runs the embedded NATS server (the Snake), and the Racks connect to it.

*   **Dependencies**: none. The Mixer embeds NATS JetStream and DuckDB.
*   **State**: the registry is in JetStream key-value buckets on the Mixer disk. Each Rack keeps its Passport and its last scenario on its own disk.
*   **Telemetry**: DuckDB and Parquet files on the Mixer disk (`observability.storage.type = "local"`).

### Distributed
For high availability and for several regions. Several Mixers share a NATS cluster that the operator runs (`snake.external`), and a write lease picks the one that writes. See [high availability](../reference/high_availability.md).

*   **Topology**: Racks connect outbound, over TLS, to the NATS cluster. A Rack keeps running the flows that stay inside it while the cluster is away.
*   **Telemetry**: one copy for all the Mixers, in an S3-compatible bucket or a NATS object store, or exported to an OpenTelemetry collector. An analytics database for large fleets (ClickHouse) is **[Roadmap]**.
*   **Isolation**: nothing in the platform needs the public internet, so it runs in an air-gapped data center.

```mermaid
graph LR
    subgraph Edge ["The Sovereign Edge (Execution)"]
        direction LR
        RackA[Rack Node A]
        RackB[Rack Node B]
    end
    subgraph Core ["The Control Plane (Mixer Cluster)"]
        Mixer[fluxrig Mixer]
        Registry[(Registry DB)]
        Archive[(Analytics Sink)]
    end
    
    %% Traffic Flow
    External((External Signal)) ==> RackA
    External ==> RackB
    
    %% Control Flow (The Snake)
    RackA == "Snake (TLS)" ==> Mixer
    RackB == "Snake (TLS)" ==> Mixer
    
    %% Persistence
    Mixer --- Registry
    Mixer --- Archive
```

---

## Clustered resilience [roadmap]

To ensure **Zero-Downtime** operations at the edge, institutional deployments use **Rack Clustering**.

*   **Stateless Scaling**: Racks share no local execution state except for the **Scenario** blueprint. Any node in a cluster can therefore handle any incoming signal path.
*   **Failover**: If a node fails, the Layer 4 Load Balancer or the NATS mesh re-routes traffic to healthy nodes.
*   **Transactional Consistency**: The Mixer coordinates **Saga Orchestration** to ensure eventually consistent states during node failures. It manages required reversals or compensations automatically.

## Rack behavior without the mixer

The Snake, the NATS server that carries messages between Racks, runs inside the Mixer.

*   **Identity survives**: the signed Passport (`rack.flux`) lets a Rack start and prove its identity without contacting the Mixer.
*   **Scenario survives**: a Rack keeps a local copy of the last scenario it applied. It starts the copy on its own, without the Mixer, when none of its wires uses the bus. A scenario that uses the bus waits for the bus.
*   **Recovery is automatic**: a Rack that loses the Mixer reconnects by itself. A Rack that started without the Mixer probes the bus. It joins the Mixer when the bus answers, without stopping the gears it runs.
*   **Flows inside one Rack keep running**: a wire between two gears of the same Rack goes through the Rack memory (the hot lane). It needs no Mixer.
*   **What crosses between Racks waits for the Mixer**, and so does every wire on the guaranteed lane. See [A Rack without the Mixer](../reference/operations.md#a-rack-without-the-mixer).

A guaranteed lane local to each Rack, over a NATS leaf node, is `[Roadmap]`.

---

## Operational lifecycle: hot-reload

**fluxrig** supports dynamic update of execution topologies (Scenarios) without a full binary restart. For audit transparency, users understand the current state-transition model.

### The hot-reload gap (current limitation)
In the current release, hot-reload of a Scenario involves a **coordinated restart of the internal Gear pipeline**.

*   **Downtime**: Signal processing stops while the new topology connects and the I/O gears bind their ports again. The gears are stopped, not drained: see [hot-reloading](../reference/scenario.md#hot-reloading--rollbacks) for what a reload delivers and what it loses.
*   **Signaling**: The Mixer pushes the new scenario to each Rack on `flux.rack.<rack>.scenario` (see [NATS subject topology](../reference/protocols.md#nats-subject-topology)). The push triggers the reload.
*   **Shadow swap** `[Roadmap]`: a reload with no downtime. The new pipeline starts in parallel, and traffic moves to it in one step.

---

## Deployment roadmap

| Feature | Status | Goal |
| :--- | :--- | :--- |
| **Rack Clustering** | Planned | Hardware redundancy for high-load sites. |
| **In-memory lane for wires inside a Rack** | Available | A flow that stays inside one Rack keeps running while the Mixer is away. |
| **Start without the Mixer** | Available | A Rack that starts while the Mixer is away runs its saved scenario when none of its wires uses the bus, and joins the Mixer later without stopping it. |
| **Guaranteed lane local to a Rack** | Planned | A NATS leaf node in each Rack keeps on-disk storage for the wires that ask for it while the Mixer is away. |
| **Several Mixers (HA)** | Available | Several Mixers on a NATS cluster that the operator runs. A write lease picks the one that writes, and another takes over when it stops. See [high availability](../reference/high_availability.md). |
| **Published container images** | Planned | Images for container platforms. The static Rack runs from a `scratch` image today, and the HA lab builds its own images. |

---

## Hybrid-cloud orchestration

Organizations minimizing infrastructure overhead can use the **Hybrid-Cloud** model. In this configuration, **JAAB Tech** operates the centralized Mixer and Analytics hub while you retain absolute ownership of the **Edge Racks**.

*   **Sovereignty**: Your business data remains on-premise (The Rack), while the complex orchestration and lifecycle management are handled as a service.
*   **Connectivity**: Racks connect to the managed Mixer via the **Snake Tunnel**, requiring no inbound firewall modifications at the edge site.

> [!NOTE]
> For institutional onboarding or hybrid-cloud architecture reviews, please **[contact the JAAB Tech engineering team](https://jaab.tech/contact)**.
