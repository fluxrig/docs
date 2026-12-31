---
slug: /overview/roadmap
title: Product roadmap
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Product roadmap

This roadmap outlines the strategic direction for **fluxrig**. It defines the journey from an orchestration foundation to a high-fidelity, AI-orchestrated patchbay for mission-critical infrastructure.

## Phase 0: proof of concept

| Version | Status | Goal | Description |
| :--- | :--- | :--- | :--- |
| POC | Delivered | Architecture Validation | Validated gRPC vs NATS JetStream, Wasm loading, and protocol parsing. |

## Phase 1: architecture & foundation

| Version | Status | Goal | Description |
| :--- | :--- | :--- | :--- |
| v0.1.x | Delivered | Core Data Physics | Defined the fluxMsg model, time-ordered identity (UUID v7, RFC 9562), and Snake Protocol. |

## Phase 2: core runtime

| Version | Status | Goal | Description |
| :--- | :--- | :--- | :--- |
| v0.2.x | Delivered | Autonomous Execution | Single-binary Rack engine, self-healing connectivity, and DuckDB storage. |

## Phase 3: open & flexible logic

| Version | Status | Goal | Description |
| :--- | :--- | :--- | :--- |
| v0.3.x | Delivered | Universal I/O | Bento wrapped as a gear: Bloblang mapping, with the pure and local I/O connector sets. |
| v0.4.x | Delivered | Public Release & Native Gears | Open-source launch; ISO 8583 I/O and codec gears, Coat Check correlation, distributed state (NATS KV), and secure enrollment. |
| v0.5.x | Delivered | Sovereign Identity | UUID v7 (RFC 9562) identity plane and telemetry hardening. |
| v0.6.x | Delivered | Polyglot Logic | Wasm runtime (wazero) with signed, supply-chain-secure modules. |

## Phase 4: scale & hardening

| Version | Status | Goal | Description |
| :--- | :--- | :--- | :--- |
| v0.7.x | Delivered | Payment Switching | Conductor gear: connection routing + reply correlation over the valet ticket store, gear manifests, and native ISO 8583 TLS/mTLS. |
| v0.8.x | Delivered | EMV Chip Data | BER-TLV composite parsing, with tags the spec does not declare carried through untouched. |
| v0.9.x | Delivered | Enrichment & Correlation | Enrichment from outside the message under a hard deadline, and correlation keys that survive a bus hop. |
| v0.10.x | Delivered | The Semantic Layer | A protocol spec states its rules, and the codec enforces them: per-message field usage, conditions, value domains and cross-field checks. A protocol reference is generated from the spec. |
| v0.11.x | Delivered | Store Encryption & Enterprise Gears | The message store is encrypted at rest, wires choose a lane (hot or guaranteed), and the first licensed enterprise gears ship alongside the core release. |
| v0.12.x | Delivered | Authentication Hardening | The Mixer's API and a Rack's enrollment and heartbeat require authentication, a Rack pins the Mixer's signing key, and guaranteed-lane messages ack only once handled. |
| v0.13.x | Delivered | ISO 20022 & Delivery Resilience | ISO 20022 codec and spec-to-spec translation (the bridge tutorial). A spec store on the Mixer and the registry on the bus. An outbox that keeps messages while the bus is away. |
| v0.14.x | Delivered | Strict Configuration | The Mixer refuses a gear option that the gear does not declare. The Wasm gear applies its memory cap and refuses an unsigned module from the catalog. |
| v0.15.x | Delivered | Mixer High Availability | Several Mixers on a NATS cluster that the operator runs, with a write lease. One spec store and one Wasm catalog for all of them. Shared telemetry storage (S3, NATS, OTLP). |
| v0.16.x | Delivered | Coat Check Hardening | Timeouts and TTLs that survive a daemon restart, `delete_on_restore`, and updated ISO 8583 and ISO 20022 libraries. |
| v0.17.x | Delivered | Audit Trail & Observation | A sealed, hash-chained audit trail with an optional external sink, Conductor metrics, and the observer gear and run reports (both experimental). |
| v0.18.x | Delivered | Stored Scenarios & Sessions | Scenario versions in the content store, browser sessions on the API, and wires that keep their place across a reload. A scenario can be written as a CALM architecture. |
| v0.20.x | Delivered | Reading Outside a Scenario | An ISO 8583 frame can be read with a stored spec outside any scenario. A part's value set and the first rule that holds are enforced. EMV data in DE 55 reads as BER-TLV with the reference spec v3.1.2. |
| Future | Planned | Differential Analysis | Correlator gear: parallel shadow mastering and reconciliation against the immutable archives. |
| Future | Planned | Guaranteed Local Lane | A NATS leaf node in each Rack keeps guaranteed delivery on disk when the Mixer is unreachable, with retention limits and durable delivery between Racks. |
| Future | Planned | Hardened Integrity | Forensic analytics (DuckLake). At-rest encryption for the Mixer's analytics database (DuckDB and Parquet). Durable and shared ticket stores (`local_durable`, `shared`). A per-destination circuit breaker, and peer heartbeats. |

## Phase 5: enterprise control

| Version | Status | Goal | Description |
| :--- | :--- | :--- | :--- |
| v0.19.x | Delivered | fluxrig Studio | The web interface of a deployment, in fluxrig-ent: the topology with its live state, the traffic read by its spec, the scenarios with their versions and checks, the load runs and their sealed results, the logs and the audit trail. |
| Future | Planned | Global Management | A visual scenario builder in fluxrig Studio, Remote Fleet Management (OTA), and HSM/KMS security integration. |
| Future | Planned | Durable Workflows | Integration with Temporal for long-running business processes. |

## Phase 6: autonomous engineering

| Version | Status | Goal | Description |
| :--- | :--- | :--- | :--- |
| Future | Planned | AI Orchestration | AI-driven configuration and deterministic anomaly detection. |