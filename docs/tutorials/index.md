---
slug: /tutorials
title: Tutorials
---

# Tutorials

Each tutorial builds one worked example from start to end. Start with the quickstart if you have not run fluxrig before. It starts a Mixer and enrolls a Rack in about five minutes.

## Start here

| Tutorial | What you build |
|:---|:---|
| [5-minute quickstart](./quickstart.md) | A local Mixer, one enrolled Rack and a first scenario. |
| [Explore the live showcase](./showcase.md) | Nothing to build: a payment switch on two Racks that runs all the time, seen in fluxrig Studio from a browser. |

## Payments

| Tutorial | What you build |
|:---|:---|
| [Bridge ISO 8583 and ISO 20022](./iso8583_iso20022_bridge.md) | A bill payment that enters as ISO 8583 and leaves as a `pacs.008` credit transfer. |
| [Building a multi-region payment switch](./payment_switch_conductor.md) | A two-region switch with BIN routing, reply correlation and failover between regions. The scheme hosts and TLS files are placeholders: replace them with your own. |
| [Enriching an authorization with a network signal](./roaming_enrichment.md) | An issuing switch that asks a mobile operator where the handset is before the authorizer decides. |

## Testing

| Tutorial | What you build |
|:---|:---|
| [Robot Framework testing](./iso8583_robot_suite.md) | A Robot Framework suite that drives a scenario and checks its replies. |
| [Traffic from the spec](./simulation.md) | Load and replies generated from a spec. This tutorial uses commercial gears. |

## Extending

| Tutorial | What you build |
|:---|:---|
| [Developing specialized gears](./writing_gears.md) | A native gear in Go, and when to use Bento or Wasm instead. |
| [Building polyglot gears with WebAssembly (Zig)](./building_wasm_gears_zig.md) | A Wasm gear written in Zig. |

## Operating

| Tutorial | What you build |
|:---|:---|
| [Verify failover in a lab](./ha_failover_lab.md) | Three Mixers and two Racks on one host. The lab stops the lease holder and checks that no message is lost. |
