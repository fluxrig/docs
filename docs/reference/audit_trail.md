---
slug: /reference/platform/audit-trail
title: Audit trail
---

# Audit trail

The Mixer can keep an audit trail: a record of what happened on the control plane, and of the evidence that producers write to it, sealed so that a reader can tell an altered record from an intact one. The trail is off by default. A deployment that does not audit pays for no stream.

## How the trail works

The trail uses two JetStream streams on the Mixer's NATS.

- The raw stream (`record.stream`, default `flux-record`) takes records under `record.subjects` (default `flux.record.>`). Producers publish to it directly, or through the API and the CLI.
- The seal stream (`record.seal_stream`, default `flux-record-seals`) holds sealed batches. With `registry.lease_enabled`, only the lease holder appends to it.

Every `record.seal_interval` (default `60s`), the Mixer reads the new raw records and appends one seal. A seal carries:

- its entries, each with its subject, sequence and time,
- the hash of the previous seal, so the seals form a chain,
- the digest of its entries,
- an Ed25519 signature by the issuer, and the issuer's public key.

A seal holds at most `record.seal_max_entries` entries and `record.seal_max_bytes` bytes. The raw stream keeps records for `record.max_age` (default 90 days). The seal carries its entries, so the trail does not depend on the raw stream after sealing.

Every read and write of the trail through the API is itself recorded. A query, an export, a verification or a write records an `access` event with its actor and its filter or subject before it runs, and a second event with its result. The Mixer refuses the operation when it cannot record the first event.

With `record.emit_control_plane` (required when the trail is on), the Mixer also records each control-plane change it makes. The action of the record names the change:

| Change | Action |
|:--|:--|
| A scenario is uploaded, imported or activated | `scenario.upload`, `scenario.import`, `scenario.activate` |
| A Rack is approved, suspended, activated or removed, its log level is set, or it is shut down | `rack.approve`, `rack.suspend`, `rack.activate`, `rack.remove`, `rack.log-level`, `rack.shutdown` |
| A gear of a Rack is paused, resumed or restarted, or a message is injected into one of its ports | `rack.gear.pause`, `rack.gear.resume`, `rack.gear.restart`, `rack.gear.inject` |
| A version of a scenario or a spec is retired or restored | `scenario.retire`, `scenario.restore`, `spec.retire`, `spec.restore` |
| A spec is imported | `spec.import` |
| A Wasm module is imported, or a Wasm signing key is trusted or revoked | `wasm.import`, `wasm.key.trust`, `wasm.key.revoke` |
| A tap is opened or closed on a port of a gear of a Rack | `rack.tap.open`, `rack.tap.close` |
| A gear acknowledges a start, stop, rate change or reset of a load run | `sim.start`, `sim.stop`, `sim.rate`, `sim.reset` |

A change that fails is not recorded. Five cases need a note:

- An activation that no Rack receives yet is active. It is recorded with the outcome `pending_delivery`.
- A tap that is opened again while it is open only renews it. The renewal is not recorded again.
- A load-run command that no gear acknowledges changes nothing. It is not recorded.
- A gear action and an injection are recorded before they are sent, and again with their outcome. An injection records the size and the SHA-256 of its payload, not the payload.
- A viewer that leaves a tap that another viewer still holds does not close it. Only the close that ends the tap is recorded.

### Sign-in and browser sessions

A browser session starts with `POST /api/v1/session` and the API token. The Mixer records each sign-in, sign-out and refusal as an `access` event with the object `api`:

| Event | Action | Outcome |
|:--|:--|:--|
| A session starts | `session.create` | `ok` |
| A sign-in with a wrong token | `session.create` | `refused`, reason `wrong token` |
| The first sign-in refused by a sign-in limit in a window | `session.create` | `refused`, attribute `limit` (`global` or `address`) |
| The count of those refusals, after the window | `session.create` | `refused`, attributes `limit` and `refused` (the count) |
| A session ends | `session.end` | `ok` |
| A write with the session cookie and without the header `X-Fluxrig-Console` | `session.write` | `refused` |

A refusal past a limit is not recorded one by one: one record marks the start of the refusals, and one record gives their count. See `api.signin_limit` in the [configuration](configuration.md).

Every record of a request made in a browser session carries two attributes:

- `auth` is `session`.
- `session` is a short reference of the session. It is the same for every record of one session, and it does not let a reader rebuild the session cookie.

A session made from the API token has the actor `api`, as the token does. Two people who sign in with the same token have the same actor and different `session` values. Search for the records of one session with `--attr session=<reference>`.

## What a seal proves, and what it does not

A seal proves that its entries did not change after the seal was made, and that an issuer the operator trusts made it. `fluxrig record verify` replays the whole chain: index order, hash links, entry digests and signatures. It exits non-zero on the first seal that does not verify.

A seal does not prove who wrote a record. In the embedded mode, a client that reaches the bus port can write records under any subject. See [Security](../architecture/security.md) for who can write to the trail in each mode.

## The copy outside the Mixer

`record.sink = "storage"` copies each seal to the store that `[observability.storage]` configures: local, S3, NATS or OTLP. A local copy is per Mixer. Use S3, NATS or OTLP for a copy outside the Mixer. The S3, NATS and OTLP stores need `registry.lease_enabled`.

A seal goes to the key `<sink_prefix>/YYYY/MM/DD/records_<first_seq>.jsonl`, where the date is the time of its first entry. A remote sink (S3 or OTLP) may reach only the hosts in `record.sink_hosts`. The list is per environment, and the Mixer refuses to start when the sink's host is not in it.

When the sink is S3 or NATS, `fluxrig record verify` also reads the newest seal in the sink. The check passes when the trail holds that seal with the same hash. It fails with 409 when the sink holds a seal that the trail does not, or a seal with another hash at the same index. That catches a trail cut below the copy. An empty trail beside a sink that holds seals also answers 409.

An S3 or NATS sink writes each key once. The same seal written again by a second lease holder leaves the object as it is, and another seal under the same key is refused.

### After a Mixer loses its trail

A Mixer that loses its JetStream store starts with an empty trail. Before its first seal, the sealer reads the newest seal of an S3 or NATS sink and makes the same check as `verify`. When the sink holds a seal that the trail does not, the sealer seals nothing:

- It logs `not sealing, the sink does not match the trail`, and `flux.mixer.record.sink_mismatches` counts each held-back attempt.
- New records wait in the raw stream, within `record.max_age`.
- `fluxrig record verify` answers 409.
- The seals of the old chain stay in the sink as they were.

To start a new chain, set a new `record.sink_prefix` and restart the Mixer. The new chain goes under the new prefix, and the old prefix keeps the old chain for an auditor to read. A sink that cannot be read when the Mixer starts also holds back sealing, until the sink answers.

The check needs a sink that can be read back. An OTLP sink cannot, and a local copy sits on the same host as the trail.

## Keys

The issuer signs seals with an Ed25519 key that is not the cluster key. A signature made with the cluster key would let a Rack sign a seal.

```bash
fluxrig record keygen --out /etc/fluxrig/record.key
```

The command writes the private key as PKCS 8 PEM, readable by its owner only, and the public key in hex to `--pub-out` (default: `<out>.pub`). Mount the private key as `record.signing_key_file` on every Mixer, since any Mixer may become the lease holder. Put the public key in `record.trusted_signers_file`, one key per line, on every Mixer. After a rotation, keep the old public keys in the file, so earlier seals still verify.

### Key rotation

1. Run `fluxrig record keygen` to write a new key pair.
2. Add the new public key to `record.trusted_signers_file` on every Mixer. Keep every old public key in the file.
3. Restart the Mixers one at a time, still with the old private key, so every Mixer loads the new trust file.
4. Set `record.signing_key_file` to the new private key on every Mixer.
5. Restart the Mixers one at a time. The lease holder signs new seals with the new key, and the chain continues from the previous seal.
6. Keep the old public keys while the trail holds seals that they signed.

## Configuration

The `[record]` section of `fluxrig-mixer.toml`.

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `bool` | `false` | Turns the trail on. |
| `stream` | `string` | `"flux-record"` | The raw stream. Must differ from `seal_stream`. |
| `subjects` | `[]string` | `["flux.record.>"]` | The subjects of the raw stream. |
| `max_age` | `string` | `"2160h"` | Retention of the raw records. Must be longer than `seal_interval`. |
| `max_bytes` | `int` | `1073741824` | Size limit of the raw stream. |
| `seal_stream` | `string` | `"flux-record-seals"` | The stream of seals. |
| `seal_subject` | `string` | `"flux.record-seal"` | The subject of a seal. A concrete subject, outside `subjects`. |
| `seal_interval` | `string` | `"60s"` | How often the Mixer appends a seal. |
| `seal_max_bytes` | `int` | `1048576` | Largest seal. A write larger than this is refused with 413. |
| `seal_max_entries` | `int` | `1000` | Most entries in one seal. |
| `query_max_entries` | `int` | `10000` | Most entries one query or export keeps in memory. |
| `query_max_bytes` | `int` | `67108864` | Most payload bytes one query or export keeps in memory. |
| `signing_key_file` | `string` | `""` | The issuer's Ed25519 private key. Required when the trail is on. |
| `trusted_signers_file` | `string` | `""` | The trusted public keys, one per line in hex. Required when the trail is on. Use the same file on every Mixer. |
| `sink` | `string` | `"none"` | `none` keeps the chain only on the bus. `storage` copies each seal to `[observability.storage]`. |
| `sink_prefix` | `string` | `"records"` | Key prefix of a seal in the sink. |
| `sink_hosts` | `[]string` | `[]` | The hosts a remote sink may reach: the host of the S3 endpoint or of the OTLP collector. A local, DuckDB or NATS sink needs no entry. |
| `emit_control_plane` | `bool` | `true` | Records each control-plane change. Must be `true` when the trail is on, since reads of the trail are recorded through it. |

```toml
[record]
  enabled = true
  signing_key_file = "/etc/fluxrig/record.key"
  trusted_signers_file = "/etc/fluxrig/record-trusted-signers.txt"
  sink = "storage"
  sink_hosts = ["s3.internal.example"]

[registry]
  lease_enabled = true

[observability.storage]
  type = "s3"

[observability.storage.s3]
  endpoint = "s3.internal.example"
  bucket = "fluxrig-audit"
```

## Commands

The `record` commands ask the Mixer API, so they work from any host that reaches a Mixer. They answer from the sealed chain, never from the raw stream. Each one except `keygen` takes `--api-url` (default `http://localhost:8090`) and `--api-token`, or `FLUXRIG_API_TOKEN`.

| Command | What it does |
| :--- | :--- |
| `fluxrig record query` | Searches the sealed trail by `--from`, `--to` (RFC 3339, inclusive), `--subject` (a prefix) and `--attr key=value` (repeatable). `--limit` bounds the answer. |
| `fluxrig record export` | Exports the sealed trail as JSON Lines, with the same filters. `--out` writes to a file. |
| `fluxrig record verify` | Replays the chain and checks every signature, and the sink head when the sink is S3 or NATS. Exits non-zero when something does not verify. |
| `fluxrig record controls` | Verifies the trail and evaluates the controls of the FINOS Common Cloud Controls. `--out` writes each evaluation to a file. See [evaluating the controls](#evaluating-the-controls). |
| `fluxrig record write` | Writes one JSON object (`--file`, or `-` for stdin) under one concrete subject (`--subject`) of `record.subjects`. |
| `fluxrig record keygen` | Creates the issuer's key pair. |

```bash
fluxrig record write --subject flux.record.test.run42 --file result.json
fluxrig record query --subject flux.record.test --from 2026-12-01T00:00:00Z
fluxrig record verify
```

A healthy verification with an S3 or NATS sink answers:

```text
ok: 2 seal(s), 17 record(s), sequences 1 to 17
ok: the sink's newest seal, 1, is in the trail with the same hash
signer: 5fd21c5af2f2b00fdbf7aae115f0ae189a888f272b72b93b5f657f4b4a8bf9f6
```

The same operations are in the [API](api.mdx): `GET /api/v1/records`, `GET /api/v1/records/export`, `POST /api/v1/records/verify`, `POST /api/v1/records/controls` and `POST /api/v1/records?subject=...`. A query or verification answers 409 when the chain does not verify, and every endpoint answers 501 when the trail is off.

## FINOS Common Cloud Controls

The table maps the trail to the Logging catalog of the [FINOS Common Cloud Controls](https://github.com/finos/common-cloud-controls) (CCC.Logging, v2026.11), and to the Core controls it imports that concern the trail. A control is met only where the code meets every requirement that the catalog states for it. Where the control is the operator's to configure, the table says so.

| Control | Status | What fluxrig does |
| :--- | :--- | :--- |
| CCC.Logging.CN01 Centralized log aggregation | Partial | Control-plane events and producer records share one raw stream. Rack and cloud provider logs reach the trail only through their own producers. |
| CCC.Logging.CN02 Retention | Partial | `record.max_age` bounds the raw records before sealing, 2160h by default. Seals have no age limit, so a query can return records older than the retention period of the organisation. |
| CCC.Logging.CN03 Object lock | Operator | The sink writes to S3, a NATS object store or an OTLP collector. The lock on that store is configured outside the Mixer. With no sink, or a local copy, the control is not met: that copy has no write-once protection. |
| CCC.Logging.CN04 Restrict field access | Not met | The trail has no field masking, and the API authenticates with one token, so there is no per-user field restriction. |
| CCC.Logging.CN05 Bucket not public | Operator | The Mixer does not check the access policy of the S3 bucket. Without an S3 sink the control has nothing in scope. |
| CCC.Logging.CN06 Exfiltration alert | Partial | Queries and exports are counted, and each read is an `access` event. The Mixer runs no alert rule. |
| CCC.Logging.CN07 Tamper alert | Partial | The Mixer logs a repair of the record streams. It raises no alert. |
| CCC.Logging.CN08 Sink in the trust perimeter | Met for S3 and OTLP | A remote S3 or OTLP sink starts only when its host is in `record.sink_hosts`, which is per environment. Any other sink has nothing in scope. |
| CCC.Logging.CN09 Ingestion failure alert | Partial | Sink and raw publish failures are counted. No alert is raised. A gap in the raw stream is stated as missing in the next seal. |
| CCC.Logging.CN10 Entry boundaries | Met for sealing | A raw record that is not one JSON object is left out of the seal, its sequence is stated as missing, and `rejected_entries` counts it. The write endpoint takes only one JSON object. |
| CCC.Core.CN04 Log all access and changes | Partial | Control-plane changes, reads of the trail and writes to it are recorded, and an action that cannot be recorded is refused. Some changes that fail, and reads of other data, are not recorded. |
| CCC.Core.CN09 Integrity of access logs | Partial | Seals are signed and chained. Verification and the sealer compare the trail with the newest seal of an S3 or NATS sink, and the sink never replaces a seal: see [after a Mixer loses its trail](#after-a-mixer-loses-its-trail). The control also asks that the Mixer has no access to its own trail and that the trail cannot be turned off, and neither holds: the Mixer writes and serves the trail, and it can start with `record.enabled = false`. |
| CCC.Core.CN11 Protect encryption keys | Operator | The signing key is a file the operator mounts. The Mixer does not check its permissions or its age. |
| CCC.Core.CN16 Alert on protective configuration changes | Not met | |

### Evaluating the controls

The Mixer evaluates the controls against its own trail and configuration.

```bash
fluxrig record controls --out evidence/
```

The command verifies the trail, prints the result of each control with what is missing, and writes one file for each evaluation to the directory of `--out`. The API has the same operation: `POST /api/v1/records/controls`. The trail records each evaluation, as it does each verification.

Each file is a decorator of the [control evaluation standard](https://github.com/finos/calm-schema/tree/main/standards/control-evaluation) of CALM. It names the control, and it targets the CALM document of the active scenario, where the node of the Mixer has the same controls.

- The status is `met`, `not-met` or `not-applicable`. The standard has no partial status. A control that the table calls partial is `not-met`: `findings` says what is missing, and `passed` says what holds.
- A trail that does not verify is a finding of CCC.Core.CN09, with its cause. The command does not fail for it. Use `fluxrig record verify` to stop a pipeline.
- A control of the operator has no evaluation, because the Mixer cannot see how it is met.
- The command needs an active scenario. Without one there is no architecture to evaluate, and the API answers 404.

NATS replicas do not replace a backup of the trail.

## Metrics

The Mixer exports these counters.

| Metric | What it counts |
| :--- | :--- |
| `flux.mixer.record.seals` | Sealed batches. |
| `flux.mixer.record.entries` | Records included in sealed batches. |
| `flux.mixer.record.seal_failures` | Seal attempts that failed. |
| `flux.mixer.record.sink_failures` | Seal copies that the sink refused. |
| `flux.mixer.record.sink_mismatches` | Seal attempts held back because the sink holds a seal the trail does not. |
| `flux.mixer.record.verify_attempts` | Verification requests. |
| `flux.mixer.record.verify_failures` | Verifications that failed. |
| `flux.mixer.record.query_attempts` | Query requests. |
| `flux.mixer.record.queries` | Queries answered. |
| `flux.mixer.record.query_entries` | Records returned by queries. |
| `flux.mixer.record.export_attempts` | Export requests. |
| `flux.mixer.record.exports` | Exports answered. |
| `flux.mixer.record.raw_publish_failures` | Records of the Mixer itself that failed to publish. |
| `flux.mixer.record.rejected_entries` | Raw records left out of a seal because they are not one JSON object. The seal states their sequences as missing. |

The Mixer sends no alerts on the trail. Alert on `seal_failures`, `sink_failures`, `sink_mismatches` and `verify_failures` in your monitoring.
