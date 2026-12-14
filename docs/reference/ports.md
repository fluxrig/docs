---
slug: /reference/protocol/ports
title: Ports and nomenclature
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Ports and nomenclature

This document serves as the authoritative reference for network port assignments and naming conventions within the **fluxrig** project.

## Network ports

The two processes listen on these ports by default:

| Port | Process | Setting | What it serves |
| :--- | :--- | :--- | :--- |
| `8090` | Mixer | `api.port` | The REST API. |
| `4222` | Mixer | `snake.port` | The embedded NATS server (the Snake), for client connections. Not used with `snake.external`. |

The embedded NATS server has no monitoring port: its HTTP monitoring is off. A Rack listens on no port of its own. Its gears listen only where a scenario tells them to.

Gear ports come from the scenario, not from a default. The examples use `8583` for ISO 8583 (`io_iso8583` `bind`). A Bento HTTP input listens on the `address` of its `http_server` block.

### Ports in the test suites

The Robot Framework suites start a real Mixer on the default ports, `8090` and `4222`, so run one suite at a time. The spec suites use `8095`/`4232` and `8096`/`4233` instead. The ISO 8583 suites bind their gears on `8583` and on ports near it. In a suite, refer to the API port as `${MIXER_PORT}`.

---

## Nomenclature standards

### Project branding
*   **Formal Name**: `fluxrig` (Always lowercase in text, headings, and filenames).
*   **Avoid**: `Flux`, `FluxRig` (PascalCase), and `FLUXRIG` (uppercase, except in ENV var names like `FLUXRIG_*`).

### Technical identifiers
The abbreviated `flux.` prefix names internal system primitives, to keep names brief in high-volume streams:

*   **NATS Subjects**: `flux.msg.>`, `flux.telemetry.>`, `flux.ctrl.>`, `flux.evt.>`
*   **Log Attributes**: `flux.type`, `flux.name`, `flux.id`
*   **File Extensions**: `.flux` (e.g., `rack.flux` for Rack Passports)
*   **Data Structures**: `fluxMsg`, `FluxID` (PascalCase in Go code, camelCase in serialized JSON/CBOR).

---

## Environment variable standards

An environment variable overrides one configuration key. Its name is `FLUXRIG_` and the key in upper case, with each dot replaced by an underscore:

*   `FLUXRIG_API_PORT` for `api.port`
*   `FLUXRIG_SNAKE_PORT` for `snake.port`
*   `FLUXRIG_LOGGING_LEVEL` for `logging.level`

See [configuration precedence](configuration.md#configuration-precedence--environment-variables).
