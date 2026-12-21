---
slug: /reference/tech-stack
title: Technical stack
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Technical stack

The project licenses every dependency below permissively (Apache 2.0, MIT, BSD, ISC or MPL-2.0). This is a constraint this project holds rather than a preference. A copyleft dependency would reach the Apache 2.0 codebase.

> **Stand on the Shoulders of Giants**: **fluxrig** builds upon the open source ecosystem. The projects below do the work this one builds on, and the communities that maintain them deserve the credit for it.

## Mixer & Rack (OSS)
*   **Language**: [Go (golang) 1.27.5+](https://go.dev/)
    - **Stability policy**: the project builds with the latest stable Go release.
    - **Rationale**: current integrations (Bento, Wasm) and language features (iterators) need it. The cost is that an older toolchain cannot build the project.
    - **Deployment targets**: the **Rack** is pure Go and builds fully static with `CGO_ENABLED=0`. It ships as a native Linux executable or in a `scratch` container. The **Mixer** requires **CGO** (the embedded DuckDB store), so do not build it with `CGO_ENABLED=0`.

### Rack build variants

The Rack ships in two variants. The build strips binaries (`-ldflags "-w -s"`) and sets `CGO_ENABLED=0`. The sizes are for linux/amd64, built with Go 1.27.5:

| Variant | Build | Size | Contents |
| :--- | :--- | :--- | :--- |
| **Full** | `make build` | **41 MB** | All built-in gears, including [`bento`](../reference/gears/bento.md) |
| **Lean** | `make build-lite` (`-tags nobento`) | **25 MB** | Everything except the `bento` gear |

The `bento` gear accounts for **16 MB (~39%)** of the full Rack, because it links Bento's engine plus protobuf, cue, avro and gojq transitively. Deployments that do not use `type: bento` can drop all of it with the lean build.

The tag also decides the licences in the binary. Bento reaches `hashicorp/golang-lru` and `hashicorp/go-uuid`, the only Mozilla Public License code in either binary. A lean build links 80 modules, each under the Apache, MIT or BSD license.

> [!IMPORTANT]
> On a lean Rack, a scenario declaring `type: bento` fails at activation with `unknown gear type: bento`. This is deliberate and loud, rather than a silent no-op. Use `make build-all-variants` to produce both, and check which variant a binary is by the gear types it registers.

The **Mixer** is **139 MB**, and **124 MB** with `-tags nobento`, built the same way but with cgo. The statically linked DuckDB engine accounts for most of it. It does link the gear factory, so the tag applies to it as well.

*   **Orchestration**: [Temporal.io](https://temporal.io/) (Go SDK) - **[Roadmap]**, for durable long-running business workflows. Scenario orchestration today is NATS subject-push from the Mixer, with no Temporal dependency.
*   **Wasm sandbox**: **[Roadmap]** Secure, polyglot execution of custom business logic in Rust, Go, or TypeScript. (The Wasm *filter* gear itself is already available, see the gear runtime below.)

*   **ISO8583 library**: [Moov-io/iso8583](https://github.com/moov-io/iso8583) (apache 2.0) - core parsing engine that both the native core and Wasm gears use.
*   **API architecture**: [cbor](https://cbor.org/) (data plane) + [Rest](https://restfulapi.net/) (control plane).
    - **Interface definition**: Go structs (serialized via cbor).
    - **Control plane**: Rest API (served by Mixer).
    - **Internal transport**: cbor messages over NATS (snake protocol).

*   **Messaging & streaming**:
    *   **Transport**: [NATS JetStream](https://nats.io/) ([Synadia](https://nats.synadia.com)) - The project chose it for high-performance, distributed persistence (snake protocol).
        - **Streams**: See **[wire protocols](../reference/protocols.md)** for the detailed subject topology (`flux.ctrl.>`, `flux.msg.>`, `flux.telemetry.>`).
    *   **Library**: [Watermill](https://watermill.io/) (mit) - Go library for building event-driven applications.
        - **Role**: Standardizes the "publisher/subscriber" interface. Current: **NATS** (durable). Planned: **gochannel** (RAM) for "turbo wire".
        - **Benefits**: Middleware (OTel, pivot tracing), mockability, and router pattern.

*   **CLI framework**: [Cobra](https://github.com/spf13/cobra) (apache 2.0) - standard library to build CLI applications.
    *   **Key commands**: `Run`, `inspect config`, `inspect logs`, `logs`, `data query`

*   **Configuration**: [Koanf](https://github.com/knadh/koanf) (mit) - lightweight, extensible configuration management (toml/yaml/env) replacing viper.
*   **Logging**:
    *   **Library**: [Log/slog](https://pkg.go.dev/log/slog) (Go stdlib) - structured, high-performance logging.
    *   **Rotation**: [Lumberjack](https://github.com/natefinch/lumberjack) (mit).
    *   **Environment overrides**:
        *   `FLUXRIG_TRACE=1` - Override all log levels to `trace` (useful for debugging).
        *   `FLUXRIG_DISABLE_TELEMETRY=1` - Disable telemetry shipping.

*   **Gear runtime**: [Wazero](https://wazero.io/) (apache 2.0) - zero-dependency WebAssembly runtime for Go that enables secure, platform-independent gear execution. Available today for the Wasm **filter** gear. Polyglot **source** gears are **[Roadmap]**.

## Integration & ecosystem
*   **Universal I/O engine**: [Bento](https://github.com/warpstreamlabs/bento) (mit)
    - **Fork**: the project uses the **WarpStream Labs** fork (MIT) for its permissive license.
    - **Role**: Provides the [bloblang](https://warpstreamlabs.github.io/bento/docs/guides/bloblang/about) mapping language and connectors. The shipped binary registers the pure and local I/O sets (file, csv, socket, websocket, HTTP, subprocess). The ecosystem's institutional connectors (Kafka, S3, AMQP) need a custom build.
    - **Integration**: The project wraps it as a **native Gear** (`pkg/gears/native/bento`).

## Data & analytics
*   **Registry**: JetStream key-value buckets on the bus hold Rack records, scenarios and the write lease. See [Identity & registry](registry.md).
*   **Telemetry store**: [DuckDB](https://duckdb.org/) (MIT), embedded in the Mixer. It holds the telemetry that arrived since the last flush and the topology of the active scenario.
*   **Telemetry archive**: [Parquet](https://parquet.apache.org/) (Apache 2.0) files, on the Mixer disk, in an S3-compatible bucket, or in a NATS object store. See [`[Observability.storage]`](configuration.md#observabilitystorage).
*   **Message store encryption**: the embedded NATS server encrypts its JetStream store with ChaCha20-Poly1305 (the default) or AES-GCM. See [security](../architecture/security.md).
*   **Visualization** `[Roadmap]`: dashboards. Today, export the telemetry to an OpenTelemetry collector and use the dashboards of its backend, for example [Grafana](https://grafana.com/).
*   **Key management** `[Roadmap]`: [HashiCorp Vault](https://developer.hashicorp.com/vault) or [AWS KMS](https://aws.amazon.com/kms/) for the keys that the platform reads from files today.

## Scenario visualization & management UI
*   **Topology model & viewer**: [LikeC4](https://likec4.dev/) (mit) - architecture-as-code model with interactive drill-down diagrams. The CLI generates a model from any scenario (`fluxrig scenario viz`). Viewing uses the likec4 toolchain at development time, never in the shipped binaries.
*   **fluxrig Studio**: [React](https://react.dev/) (mit) with [React Router](https://reactrouter.com/) (mit), built with [Vite](https://vite.dev/) (mit) and styled with [Tailwind CSS](https://tailwindcss.com/) (mit) and [daisyUI](https://daisyui.com/) (mit). The topology is drawn by the diagram of [FINOS CALM](https://github.com/finos/architecture-as-code) (apache-2.0) and placed by [elkjs](https://github.com/kieler/elkjs) (epl-2.0). Charts use [uPlot](https://github.com/leeoniya/uPlot) (mit). The scenario editor and the diff use [CodeMirror](https://codemirror.net/) (mit). The build is embedded in the Mixer of fluxrig-ent: no external toolchain at runtime. See [fluxrig Studio](/docs/enterprise/studio).

## AI & analytics (local) (future / research)
*   **Inference engine**: [ONNX Runtime](https://onnxruntime.ai/) / [llama.cpp](https://github.com/ggerganov/llama.cpp) - for running AI models locally within the container.
*   **Models**:
    *   [Scikit-Learn](https://scikit-learn.org/) (BSD) (Isolation Forest) for Anomaly Detection.
    *   Quantized LLMs (e.g., Llama-3) (Community License) for the Natural Language Assistant.


## Observability, tracing & ID generation

**fluxrig** records telemetry with **OpenTelemetry**. The Mixer keeps it in Parquet files or sends it to a collector:

| Where | Backend | Status |
| :--- | :--- | :--- |
| Mixer disk | DuckDB, flushed to Parquet | **Stable** |
| Shared store | Parquet in an S3-compatible bucket or a NATS object store | **Stable** |
| Collector | OTLP/HTTP to an OpenTelemetry collector | **Stable** |
| Log search | [OpenSearch](https://opensearch.org/) | **[Roadmap]** |
| Large-fleet analytics | [ClickHouse](https://clickhouse.com/) | **[Roadmap]** |

| Category | Tool/Library | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Telemetry SDK** | **[OpenTelemetry Go](https://opentelemetry.io/)** (Apache 2.0) | Library | Metrics, logs and distributed tracing. |
| **Query engine** | **[DuckDB](https://duckdb.org/)** (MIT) | OLAP | Answers the telemetry queries of the API from the Parquet files. |
| **OTLP export** | **[OTLP](https://opentelemetry.io/docs/specs/otlp/)** | Standard | Export to any OpenTelemetry-compatible backend, over HTTP with JSON bodies. OTLP over gRPC is not built. |
| **ID generation** | **[google/uuid](https://github.com/google/uuid)** (BSD) | Library | 128-bit UUID v7 (RFC 9562) identifiers. |

> **Ref**: See [Observability Architecture](../architecture/observability.md) for detailed tier documentation.

## Testing, security & compliance

> **Security First**: **fluxrig** development follows strict security standards (PCI-DSS, OWASP, SSF) from the very beginning. The project audits all architectural decisions, dependency choices, and coding practices to ensure compliance.

*   **Testing frameworks**:
    *   **[Robot framework](https://robotframework.org/)** (Apache 2.0): Keyword-driven testing for E2E and Acceptance testing.
    *   **[Python](https://www.python.org/)** (PSF): Scripting language for advanced test scenarios and the **fluxrig** SDK.
    *   **[Testcontainers](https://testcontainers.com/)** (MIT): Ephemeral Docker containers for integration testing.

*   **Static analysis (SAST)**:
    *   **[Gosec](https://github.com/securego/gosec)** (Apache 2.0): Go security checker (SQLi, credentials, etc.).
    *   **[Govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)** (BSD): Go vulnerability database checker.
    *   **[Bandit](https://github.com/pycqa/bandit)** (Apache 2.0): Python security linter.

*   **Container & secret security**:
    *   **[Trivy](https://github.com/aquasecurity/trivy)** (Apache 2.0): Comprehensive container and filesystem vulnerability scanner.
    *   **[Trufflehog](https://github.com/trufflesecurity/trufflehog)** (AGPL - External CLI): Scans git history for high-entropy secrets.

*   **Code coverage**:
    *   **Go cover**: Built-in `Go test -coverprofile` for tracking unit test coverage.
    *   **Standards**:
        *   **Core Libraries (`pkg/*`)**: **> 70%** required.
        *   **Overall project**: **> 60%** required.
    *   **Coverage.py**: Code coverage measurement for Python scripts.

## Utility libraries

**fluxrig** also uses these key utility libraries:

*   **[Gin](https://github.com/gin-gonic/gin)**: High-performance http web framework.
*   **[Google/uuid](https://github.com/google/uuid)**: uuid generation.
*   **[Gopkg.in/yaml.v3](https://github.com/go-yaml/yaml)**: Strict yaml marshaling/unmarshaling.

## Documentation & build

The documentation site and PDF generation use:

*   **[Docusaurus](https://docusaurus.io/)**: Static site generator (Web version).
*   **[MkDocs](https://www.mkdocs.org/)**: Static site generator (PDF Core version).
*   **[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)**: Theming and UX for the PDF pipeline.
*   **[Mike](https://github.com/jimporter/mike)**: Versioning management for MkDocs (git-based).
*   **Docusaurus OpenAPI**: OpenAPI reference renderer (Scalar/Redocusaurus).
*   **[Mkdocs-with-pdf](https://github.com/orzih/mkdocs-with-pdf)**: PDF generation plugin (using **weasyprint**).
*   **[Mermaid](https://mermaid.js.org/)**: Diagramming and visualization (rendered via `mmdc` CLI).
*   **[Python](https://www.python.org/)**: Pre-processing scripts for validation and layout.