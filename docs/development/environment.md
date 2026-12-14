---
slug: /development/environment
title: Environment & layout
---

# Engineering environment and layout

This guide shows the layout of the **fluxrig** repository and how to set up a workstation for development. One workstation runs the full system: the Mixer, a Rack, the unit tests and the integration suites.

## Standard Go project layout

**fluxrig** follows the common Go layout. `cmd/` holds the entrypoints. `pkg/` holds the library code.

### Repository map

```text
/
├── cmd/                # Entrypoints (Platform Binaries)
│   ├── fluxrig/        # The Rack / Admin CLI
│   └── fluxrig-mixer/  # The Control Plane (Orchestration & API)
│
├── pkg/                # Public Libraries ("The Kit")
│   ├── sdk/            # The Gear contract: NativeGear, GearContext
│   ├── gears/          # The gear factory and every built-in gear
│   ├── fluxmsg/        # The FluxMsg primitive (CBOR, UUID v7 ids)
│   ├── runtime/        # Data plane: gear lifecycle on a Rack
│   ├── mixer/          # Control plane: app, REST API, controllers
│   ├── manager/        # The content-addressable store for specs and scenarios
│   ├── snake/          # The embedded NATS JetStream server
│   ├── bus/            # The Bus interface over it, mockable in tests
│   ├── pki/            # Ed25519 cluster key, passports, envelopes
│   ├── store/          # DuckDB telemetry and topology persistence
│   ├── telemetry/      # OpenTelemetry provider, batching, WAL
│   ├── viz/            # Generated views: protocol reference, LikeC4
│   ├── wasm/           # Wasm catalog and signature verification
│   ├── config/         # koanf loaders and every default
│   └── idgen/          # UUID v7 (RFC 9562) time-ordered ids
│
├── examples/           # Working scenarios, specs and config samples
└── test/               # E2E (shell) and integration (Robot Framework)
```

`pkg/` holds more than this. `go list ./pkg/...` gives the full list. The only `internal/` package
is `internal/natstest`, a test helper. Every package under `pkg/` is importable. The project keeps
that API surface deliberate, and the compiler does not enforce it.

### Core philosophy
1.  **Clean Core**: The primary repository contains only the build artifacts and protocol libraries.
2.  **Deliberate API surface**: everything under `pkg/` is importable, so what goes there is a decision rather than an accident.

---

## Local "dual head" environment

For development, run the **Mixer** (control plane) and a **Rack** (data plane) on one workstation.

### Architecture diagram

```mermaid
graph LR
    subgraph Workstation ["The Developer Workstation"]
        subgraph Control_Plane ["The Control Plane (Mixer)"]
            API["Management API (:8090)"]
            Snake["Snake Transport (NATS :4222)"]
        end
        Rack["The Rack (Data Plane)"]
        CLI["fluxrig CLI"]
        
        Rack == "Bus link" ==> Snake
        Rack == "Status Stream" ==> Snake
        CLI == "Management (REST)" ==> API
    end

    %% Institutional Palette
    style Control_Plane fill:#f1f3f4,stroke:#3c4043,stroke-width:2px;
    style Rack fill:#f1f3f4,stroke:#3c4043,stroke-width:2px;
    style CLI fill:#f1f3f4,stroke:#3c4043,stroke-width:2px;
```

### Setup orchestration
The Mixer provides the transport layer locally by embedding NATS JetStream.

1.  **Start Control Plane**:
    ```bash
    cp examples/configs/fluxrig-mixer.toml.example fluxrig-mixer.toml
    export FLUXRIG_API_AUTH_TOKEN=$(openssl rand -hex 16)
    ./bin/fluxrig-mixer -c fluxrig-mixer.toml
    ```
    *The Mixer starts the embedded NATS server and the management API. It does not start without an API token.*

2.  **Start Data Plane (Rack)**:
    ```bash
    cp examples/configs/fluxrig.toml.example fluxrig.toml
    ./bin/fluxrig rack -c fluxrig.toml
    ```
    *The Rack completes the **Snake Link** handshake and enters the operational state.*

3.  **Manage Fleet**:
    ```bash
    export FLUXRIG_API_TOKEN=<the value of FLUXRIG_API_AUTH_TOKEN>
    ./bin/fluxrig racks                    # what the Mixer has registered
    ./bin/fluxrig admin racks approve <id>  # let a pending one in
    ```

---

## Institutional stack (Tooling invariants)

Every workstation uses the same tools, so that builds give the same result:

*   **Compiler**: Go 1.27.5 or later. `go.mod` sets the version.
*   **C compiler**: the Mixer links DuckDB through cgo.
*   **[swag](https://github.com/swaggo/swag)**: `make build` regenerates the OpenAPI spec of the Mixer with it.
*   **Linter**: [golangci-lint](https://golangci-lint.run/) v2. CI uses v2.12.2. `make build` runs `make lint` first. `make build-bin` builds without the linters.
*   **Integration suites**: Python 3. `make test-robot` creates a virtual environment and installs [Robot Framework](https://robotframework.org/) in it. `make regression` also needs the `duckdb` CLI.
*   **Artifact signing** `[Planned]`: [Cosign](https://github.com/sigstore/cosign). No release or CI step signs artifacts yet. See the [security roadmap](../architecture/security.md).

> [!NOTE]
> **Offline builds**: the repository does not vendor its dependencies. To build without network access, fill the Go module cache first with `go mod download`.

---

## Toolchain and automation

`make` runs every developer task.

| Command | Role |
| :--- | :--- |
| **`make build`** | Compiles binaries (Rack, Mixer, CLI) and generates catalog. |
| **`make test`** | Execution of the Go unit test suite with race detection. |
| **`make test-robot`** | Execution of the Robot Framework protocol validation suites. |
| **`make regression`** | Execution of the full system E2E regression suite. |
| **`make lint`** | Runs `golangci-lint` and the repository guards, including the check that the Rack links no cgo. |
| **`make openapi`** | Generates the OpenAPI YAML spec from Mixer code. |
| **`make clean`** | Wipes build artifacts, test logs, and local persistence data. |

### Compilation flags (CGo)
When you build binaries manually, note the following environment variable invariants:

*   **The Rack / CLI (`fluxrig`)**: Pure static Go. Compile it with **`CGO_ENABLED=0`**. `make build` does this. `make lint` fails if a change makes the Rack import DuckDB.
*   **The Mixer (`fluxrig-mixer`)**: Embedded databases. Compile it with **`CGO_ENABLED=1`** to link the DuckDB engine.
*   **The regression suite**: needs the **`duckdb` CLI** on the PATH. Some suites read the Mixer's store with it to check what was actually persisted. `make regression` refuses to start without it rather than reporting a Rack that never registered.
