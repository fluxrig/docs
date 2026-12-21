---
slug: /
title: fluxrig
hide_title: true
---

# fluxrig

**fluxrig** is a connectivity and protocol orchestration platform for distributed mission-critical infrastructure.

It provides a unified control plane to route, transform, and monitor data streams
across heterogeneous environments, from industrial IoT sensors to global payment
networks. Declarative configuration defines the routing and transformation logic.
This applies to a flow that engineers design now.
It also applies to one in production for a decade.

A **Rack** is an edge node that runs a **scenario**: a YAML description of
processing steps and how the scenario wires them. The **Mixer** enrolls Racks.
It deploys scenarios to them. It collects their telemetry. A Rack keeps its identity and its
last scenario in local state, and reconnects to the Mixer by itself after an outage.

> [!TIP]
> Start with the **[5-Minute Quickstart](./tutorials/quickstart.md)**. To see a deployment at work first, open the **[live showcase](./tutorials/showcase.md)** in a browser. For background, read the **[Architecture Overview](./architecture/overview.md)** and the **[use cases](./use_cases/index.md)**.

---

## Why fluxrig?

**fluxrig** serves environments where data integrity and edge resilience are non-negotiable.

1. **One control plane for many edge nodes**. Racks enroll themselves. They receive scenarios. They report telemetry to a single Mixer.
2. **Protocol agnostic**. A native ISO 8583 codec reads its dialects from a spec, not from code. Generic TCP framing handles binary protocols. Bento mappings handle JSON and the rest.
3. **Configuration over code**. Deploy complex routing and transformation logic with declarative YAML. Standard integrations need no custom code.
4. **Edge resilience**. A Rack keeps its identity and last scenario in local state. It reconnects by itself after a backhaul outage. It keeps running the flows that stay inside it. It can start without the Mixer.

### Design philosophy: the professional audio logic

fluxrig borrows its names from professional audio engineering to describe complex data flows with both precision and scale:

*   **The Gear**: A Gear is a modular unit of logic (an ISO 8583 codec, a Bloblang mapping, a Wasm module of your own).
*   **The Rack**: A Rack is an edge node that hosts and executes multiple Gears (like a stage rack).
*   **The Mixer**: The Mixer is the central Front of House (FOH) control plane that manages the fleet and aggregates telemetry.

> **[Read more about the professional audio logic →](./overview/philosophy.md)**

---

## Technical architecture

```mermaid
flowchart LR
    subgraph Southbound ["The Edge (Southbound)"]
        Terminal[POS terminal]
        Device[Field device or gateway]
        subgraph Rack_A [**fluxrig** Rack]
            GearISO[ISO 8583 gear]
            GearIO[I/O gear]
        end
        Terminal -->|ISO 8583 over TCP| GearISO
        Device -->|TCP, HTTP| GearIO
    end
    subgraph Cloud ["Control Plane (Northbound)"]
        Mixer[fluxrig Mixer]
        Warehouse[\Parquet Archives\]
        subgraph Ops ["Management"]
            CLI[fluxrig CLI]
            Studio["fluxrig Studio <br/><i>(fluxrig-ent)</i>"]
        end
    end
    Rack_A == "Snake (TLS)" ==> Mixer
    CLI --> Mixer
    Studio --> Mixer
    Mixer --> Warehouse
```

### Core entities

| Entity | Technical Role | Analogy |
| :--- | :--- | :--- |
| **Mixer** | Central control plane and entity registry. | Mixing Console |
| **Rack** | Distributed edge node executing local logic. | Equipment Rack |
| **Gear** | Modular functional unit (Native or Wasm). | Effect Pedal |
| **Wire** | Persistent, ordered message queue (NATS). | Signal Path |
| **Snake** | Multiplexed bus connection, over TLS. | Audio Snake |
| **fluxMsg** | Standardized internal data structure (CBOR). | High-Fi Signal |

---

## Choose your journey

### For operators & SREs
**Maintain uptime** and operational visibility. **fluxrig** provides the tools to orchestrate distributed racks. It manages immutable snapshots. It analyzes telemetry in real time.

*   **[Deployment architecture & binaries →](./architecture/deployment.md)**
*   **[Operations & CLI reference →](./reference/cli.md)**
*   **[Technical configuration (Mixer/Rack) →](./reference/configuration.md)**
*   **[Telemetry & analytics guide →](./reference/telemetry_analytics.md)**

### For developers & SDK users
**Build specialized processing logic**. Use the Native Go SDK to create custom protocol drivers. Use the declarative Bento Gear for message transformation.

*   **[Writing your first Native Gear →](./tutorials/writing_gears.md)**
*   **[SDK reference & contract →](./reference/sdk.md)**
*   **[Bento Gear declarative logic →](./reference/gears/bento.md)**
*   **[Gears ecosystem reference →](./reference/gears/index.md)**

### For architects & security teams
**Design resilient, sovereign data planes.** With **fluxrig**, design complex, multi-actor topologies. They enforce strict data isolation. They enforce zero-trust connectivity. They enforce deterministic execution.

*   **[System foundation & core principles →](./overview/foundation.md)**
*   **[Security & identity architecture →](./architecture/security.md)**
*   **[Network & message flow integrity →](./architecture/message_flow.md)**
*   **[Industry use case spectrums →](./use_cases/index.md)**

---

<div class="pdf-center">
  <a href="https://fluxrig.org">fluxrig</a> is made with ❤️ in Uruguay 🇺🇾 by <a href="https://jaab.tech">JAAB Tech</a>
  <br /><br />
  <a href="https://jaab.tech" style={ { display: 'block', margin: '20px auto', textAlign: 'center' } }>
    <div class="flux-logo-small">
      ![JAAB Tech](assets/jaab_logo.svg)
    </div>
  </a>
</div>
