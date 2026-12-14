---
slug: /reference/development/go-sdk
title: Native Go SDK contract
---

# Native Go SDK contract

The **fluxrig Native Go SDK** is the authoritative framework to build deterministic signal processing modules (Gears). It provides the primitives that you need to interact with the `fluxMsg` data stream and the sovereign control plane.

## The Gear interface

Every Native Gear must implement the standard `NativeGear` interface. This contract ensures that the Rack runtime can orchestrate initialization, signal processing, and graceful shutdown.

```go
type NativeGear interface {
    // Init loads configuration and prepares the gear.
    Init(ctx GearContext) error

    // Start begins the active lifecycle of the Gear.
    // 'emit' is used by Source Gears to inject signals into the Bus.
    Start(ctx context.Context, emit func(*fluxmsg.FluxMsg)) error

    // Process handles an incoming signal and returns a response signal (optional).
    Process(ctx context.Context, msg *fluxmsg.FluxMsg) (*fluxmsg.FluxMsg, error)

    // Drain signals the gear to stop accepting new input.
    Drain(ctx context.Context) error

    // Stop performs a final cleanup of Gear resources.
    Stop() error
}
```

### Key primitives

| Primitive | Purpose |
| :--- | :--- |
| **`GearContext`** | Provides access to the system Bus, Registry, and Telemetry Tap. |
| **`fluxMsg`** | The canonical, CBOR-ready data structure for all internal signals. |
| **`FluxID`** | Deterministic 128-bit UUID v7 identifiers for signal tracing. |

### Acknowledgement on the bus

On a wire over the bus, the Rack acknowledges a message when `Process` returns nil. If `Process` returns an error, the bus delivers the message again. A gear that hands the message to work that ends later calls `sdk.DeferAck` in `Process`, with the context that `Process` received:

```go
settle, ok := sdk.DeferAck(ctx)
// Hand msg to the work. When the work ends, call settle(nil),
// or settle(err) to have the bus deliver msg again.
```

Until the gear calls `settle`, the message is not delivered for the bus: a scenario update gives it again to the next gear. Call `settle` once. `ok` is false on a wire through memory, which has no acknowledgement.

## Signal flow lifecycle

1.  **Ingestion**: A southbound Gear (e.g., `io_tcp`) consumes raw wire bytes and wraps them in a `fluxMsg` envelope.
2.  **Processing**: The signal passes through a chain of Logic Gears (Native or Wasm) which modify the metadata or payload.
3.  **Outgestion**: A northbound Gear (e.g., `registry-sink`) persists the final signal or routes it to an external endpoint.

## Development workflow

The build compiles Native Gears directly into the `fluxrig` binary for maximum performance. For third-party extensibility without recompilation, organizations should use the **[Wasm Logic Gear](../reference/gears/wasm_logic.md)**.

---

> [!NOTE]
> You can find the complete Go source for the SDK in the **[`pkg/sdk`](https://github.com/jaab-tech/fluxrig/tree/main/pkg/sdk)** directory. 
> 
> For implementation templates, see the **[`examples/`](https://github.com/jaab-tech/fluxrig/tree/main/examples)** folder in the official repository.
