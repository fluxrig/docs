---
slug: /development/standards
title: Engineering standards
---

# Technical engineering standards

This document defines the technical standards and **Technical Invariants** for the **fluxrig** ecosystem. Adhere to these rules to keep the platform deterministic, secure, and maintainable across disparate edge environments.

## Go idioms and style

The code follows standard Go conventions ([Effective Go](https://go.dev/doc/effective_go)). `golangci-lint` enforces them.

### Formatting and imports
*   **Auto-format**: All code must represent the output of `gofmt`.
*   **Imports**: Organize imports into four groups separated by whitespace:
    1.  Standard Library.
    2.  Third-party libraries.
    3.  Internal generic packages (e.g., `pkg/idgen`).
    4.  Internal specific packages (e.g., `pkg/mixer`).

## Error handling and the trace standard
Error handling is an architectural component of system reliability, not an afterthought.

*   **The Contextual Wrap**: Always wrap errors using `%w`, so the chain of causes survives to the caller that reports it.
    - `return fmt.Errorf("failed to process signal %s: %w", signalID, err)`
*   **The Double-Log Policy**: Never log an error *and* return it to the same caller. Log at the architectural boundary or the highest possible consumer to avoid signal duplication.
*   **Structured Attributes**: When returning an error, ensure the error type itself is verifiable using `errors.Is` or `errors.As`.

## Concurrency and lifecycle
*   **Context propagation**: Pass `context.Context` as the first argument to all hardware, I/O, or long-running operations.
*   **Goroutine hygiene**: Never start a goroutine without a clear termination plan. Use `sync.WaitGroup` or `golang.org/x/sync/errgroup` to manage lifecycles.

## Design for testability
Code depends on **interfaces**, so a test can replace a collaborator with a test double.

- **Dependency Injection**: Never hardcode global singletons (e.g., a DB connection) inside a package. Pass interfaces via constructors (`New...` functions).
- **Mocks & Fakes**: Packages must provide internal "Fakes" for their primary interfaces to support unit testing in downstream modules without external dependencies.

## Observability and structured logging
Logging is an architectural component for signal auditing, not a debugging output.

*   **Slog**: All logging must use the standard `log/slog` package. Never use `fmt.Printf` or `log.Print` for operational events.
*   **Structured Context**: Attribute the `flux_id`, `gear_id`, and `trace_id` as structured fields.
*   **Trace level**: `logger.LevelTrace` is a level below debug. Use it for detailed logs of the signal path.

---

## Signal integrity (Deterministic CBOR)
To keep **fluxMsg** encoding stable, the data plane uses **[Deterministic CBOR (RFC 8949)](https://www.rfc-editor.org/rfc/rfc8949.html)**.

*   **Map Sorting**: Sort all map keys lexicographically by their encoded bytes.
*   **Binary Identicalité**: The same logical structure must result in an identical byte-for-byte signature. This is mandatory for the **Passport (`rack.flux`)** to remain cryptographically stable.
*   **Unknown Field Persistence**: Gears must preserve and forward unknown fields to maintain architectural compatibility.

---

## Documentation-as-code

Documentation is an engineering artifact.

### Godoc standards
The code follows the standard Godoc conventions. Every exported symbol **must** have a comment.

- Comments must be full sentences starting with the symbol name.
- Describe the *intent* and any critical constraints (e.g., "Thread-safe", "Blocking").

### Technical diagrams
Use **Mermaid.js** for all architectural and message flow diagrams.

- **Standardize** on `graph LR` (Left to Right) for sequence and topology views.
- Use portable `A == Label ==> B` thick-arrow syntax for maximum rendering fidelity.

---

## Build invariants (CGo)

When you build binaries manually or via CI, the project strictly enforces the following **Build Invariants** to ensure cross-platform compatibility:

*   **The Rack / CLI (`fluxrig`)**: Pure Static Go. You must compile it with **`CGO_ENABLED=0`** to ensure compatibility with **Distroless Scratch** images and various Linux distributions. `make lint` fails if the Rack imports DuckDB.
*   **The Mixer (`fluxrig-mixer`)**: Embedded Performance. You must compile it with **`CGO_ENABLED=1`** to link the **DuckDB** C++ engine for embedded OLAP analytics.

---

## Technical references
To implement these standards effectively, cross-reference the following technical guides:

- **[Mixer API Reference](../reference/api.mdx)**: REST definitions and lifecycle management.
- **[Wire Protocol (Snake)](../reference/protocols.md)**: Low-latency NATS transport layer specifics.
- **[Developing Specialized Gears](../tutorials/writing_gears.md)**: Authoritative SDK lifecycle.
