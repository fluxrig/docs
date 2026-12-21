---
slug: /tutorials/quickstart
title: 5-Minute Quickstart
---

# 5-minute quickstart

This guide runs **fluxrig** on one workstation in about five minutes. You start the control plane, enroll an edge node and watch messages flow. You write no code.

> [!TIP]
> **One setting to start**: fluxrig generates its keys and its embedded database files in the `data/` directory of your working directory. The only value you supply is the bearer token of the management API.

## Prerequisites

*   **Linux or macOS**
*   **Go 1.27.5 or later**
*   **Make**
*   **A C compiler** (the Mixer links DuckDB)
*   **[swag](https://github.com/swaggo/swag)**, which regenerates the OpenAPI spec of the Mixer during the build: `go install github.com/swaggo/swag/cmd/swag@v1.16.6`
*   **OpenSSL**, to generate the API token

---

## 1. Get the binaries

Build from source. No published binaries or container images exist yet. Clone the repository. Run `make build-bin`:

```bash
git clone https://github.com/jaab-tech/fluxrig.git
cd fluxrig
make build-bin
```

`make build-bin` writes the binaries to the `./bin` directory. This quickstart uses two of them:

*   `fluxrig-mixer`: The centralized Control Plane (Registry, Telemetry, NATS Bus).
*   `fluxrig`: The unified CLI and Edge Node (The Rack).

---

## 2. Start the Mixer (control plane)

The Mixer acts as the brain of your rig. It manages edge node enrollment. It maintains the system topology. It ingests telemetry.

The Mixer does not start without a bearer token for its management API. For a local run, any random value works. Generate one and export it. The Rack does not need the token: it connects to the Mixer over NATS. The CLI sends the same token from `FLUXRIG_API_TOKEN`, so export that variable in each terminal where you run CLI commands.

This quickstart uses the `getting_started.yaml` scenario and the `--auto-adopt` flag. The `--auto-adopt` flag approves new edge nodes without a manual step. Use it only for local development.

```bash
# In your first terminal window:
export FLUXRIG_API_AUTH_TOKEN=$(openssl rand -hex 16)
echo "$FLUXRIG_API_AUTH_TOKEN"   # keep it for the third terminal
./bin/fluxrig-mixer --auto-adopt examples/scenarios/getting_started.yaml
```

**What just happened?**
1. The Mixer initialized an embedded **DuckDB** telemetry store.
2. It started an embedded **NATS JetStream** server on port `4222`.
3. It imported the `getting_started.yaml` scenario and set it to active.

---

## 3. Start a Rack (edge node)

The Rack is the edge execution node. It connects to the Mixer. It receives its unique Identity (`entity_id`). It downloads the active scenario. It starts processing data.

```bash
# In a new terminal window:
./bin/fluxrig rack
```

**What just happened?**
1. The Rack started the **Deferred Adoption Lifecycle**.
2. Because the Mixer ran with `--auto-adopt`, it approved the Rack instantly.
3. The Rack downloaded its passport (`rack.flux`) and the `getting_started` scenario.
4. It started the local "Gears" (modules) defined in the scenario.

### Under the hood: the scenario configuration

When the Rack connects to the Mixer, it receives the following declarative YAML logic. This scenario tells the Rack to deploy two **Bento Gears** with a **Wire**. This shows a complete message flow through the fluxrig topology.

```yaml
meta:
  name: Getting Started
  version: v1.0.0

# A generator gear produces synthetic telemetry data every 2 seconds,
# sends it through a wire to a sink gear, which logs to the console.

gears:
  - name: generator
    type: bento
    config:
      ports:
        outputs: ["out"]
      bento:
        input:
          generate:
            mapping: |
              root.timestamp = now()
              root.status = "UP"
              root.metrics.cpu_pct = random_int(min:10, max:85)
              root.metrics.mem_mb = random_int(min:512, max:4096)
              root.message = "Hello from fluxrig Getting Started!"
            interval: 2s
        # Output auto-wired via port "out"

  - name: sink
    type: bento
    config:
      ports:
        inputs: ["in"]
      bento:
        # Input auto-wired via port "in"
        output:
          stdout: {}

wires:
  - from: generator.out
    to: sink.in
```

**How it works:**
*   **`type: bento`**: This defines declarative data-processing Gears without compiled Go code.
*   **`generator` gear**: The `generator` gear uses `input.generate` to produce synthetic JSON payloads every 2 seconds. The setup auto-wires its output through the `out` port.
*   **`sink` gear**: The `sink` gear receives messages through the `in` port. It prints them to the console via `output.stdout`.
*   **`wires`**: The `generator.out → sink.in` wire connects two gears on the same Rack, so the message stays in memory. A wire between Racks crosses the bus (NATS JetStream). See [Lanes](../reference/scenario.md#lanes). The Rack counts the messages of each gear in the metrics `flux.gear.messages_in` and `flux.gear.messages_out`.
*   **`mapping`**: The `mapping` uses Bloblang (Bento's mapping language) to inject mock metrics. It injects a simulated CPU percentage (`cpu_pct`) and memory usage (`mem_mb`) with a timestamp. The setup does not set the message's own identity here. fluxrig assigns every message a time-ordered UUID v7 `flux_id`. The bridge reads one from message *metadata* rather than from the payload. Writing a `flux_id` into the body creates an ordinary field with a confusing name.

You should now see periodic logs in the Rack terminal reflecting the received data:
```text
{"flux_id":"...","metrics":{"cpu_pct":42,"mem_mb":1024},"message":"Hello from fluxrig Getting Started!"}
```

---

## 4. Verify node identity

Every Rack receives a **passport** when it enrolls. This file (`data/rack.flux`) holds the signed identity of the node. Inspect it with the CLI:

```bash
# Decode and verify the signed identity
./bin/fluxrig keys inspect data/rack.flux
```

**What you will see:**
*   **MachineID**: The unique hardware identifier assigned to this node.
*   **Status**: The current lifecycle state (e.g., `active`).
*   **Revision**: How many times the Mixer re-issued this identity.
*   **Signature verification**: The CLI verifies the signature on the passport. A changed file fails the verification.

---

## 5. Observe the flow

The Rack sends its telemetry to the Mixer. Query it with the `fluxrig` CLI.

Open a third terminal. Export the token that the first terminal printed. Query the metrics:

```bash
export FLUXRIG_API_TOKEN=<the token from the first terminal>

# The Racks that the Mixer registered
./bin/fluxrig racks

# Messages that the generator gear sent
./bin/fluxrig metrics --name flux.gear.messages_out

# Every metric of the sink gear
./bin/fluxrig metrics --entity sink
```

A metric row names the gear that produced it in the `ENTITY` column.

> [!NOTE]
> The Mixer serves its REST API on port `8090` by default. `fluxrig metrics` calls `GET /api/v1/telemetry/metrics` on that API.

---

## 6. Next steps

You ran a control plane and an enrolled edge node, and a message flow between two gears.

*   **Write a scenario**: see the [scenario reference](../reference/scenario.md).
*   **Prepare for production**: read the [security model](../architecture/security.md). It explains the keys, the approval of new Racks without `--auto-adopt`, and TLS.
*   **Route payments**: build the [ISO 8583 to ISO 20022 bridge](./iso8583_iso20022_bridge.md), or see [all tutorials](./index.md).
*   **See a larger deployment**: open the [live showcase](./showcase.md). Two Racks settle Bitcoin transactions as ISO 8583 messages, and you watch them in fluxrig Studio.
