---
slug: /reference/operations/upgrading
title: Upgrading fluxrig
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Upgrading fluxrig

This page lists what you do to move a running fleet from one release to the next. Each section covers one step between two releases. The [changelog](../changelog.md) explains each change. This page gives the order in which you act on them.

The page starts at v0.13. For an upgrade from an earlier release, read the BREAKING entries of each release you cross in the changelog.

## From v0.17 to v0.18 {#v017-to-v018}

### Generate the NATS users of the Racks again

Do this if an external NATS gives each Rack its own user, from `fluxrig scenario permissions`.

- Each wire that a Rack reads from the bus has a durable consumer with a fixed name. The Rack creates it, looks it up, and resets it when it binds it again.
- The users that v0.17 wrote do not allow the reset. Without it the Rack still runs, but a message that was left unacknowledged arrives again only after `snake.ack_wait`, not at once.
- Generate the users again with the v0.18 binary, and load them into the NATS before the Racks start.

### Read the database of a new Mixer with DuckDB 2.0

Do this if a tool outside fluxrig reads `flux.duckdb`.

- The Mixer links DuckDB 2.0.1. A database that it creates is in a format that DuckDB 1.5 cannot open.
- A database that an earlier Mixer created keeps its format. An earlier Mixer can still open it after this one wrote to it.
- Read the database of a new Mixer with DuckDB 2.0 or later.

### Expect the first activation to set the start of new wires

A scenario activated before v0.18 has no activation time in the registry. Until the next activation, a Rack that creates the consumer of a wire starts it at new messages. Activate the scenario again after the upgrade to set the time.

## From v0.16 to v0.17 {#v016-to-v017}

Upgrade the Mixer, then every Rack, in the same maintenance window. A Rack of v0.16 still stores a binary field as hex text, and the mixed-version behaviour of this change was not tested.

### Check the gears and mappings that read a binary field

Do this if a gear, a script or a mapping reads a field of type `Binary` or `Hex` from a message.

- A `Binary` or `Hex` element now arrives as bytes. In v0.16 it arrived as the hex text of those bytes.
- A check that compared the value with hex text, or decoded it from hex, must read bytes now. Remove the decode step.
- Each mapping that reads such a field must be checked against bytes before the upgrade goes into production.
- Text fields are unchanged.

### Check the specs that repeat an alias

Do this if a spec gives two elements the same alias, or an alias that starts with `iso8583.`.

v0.17 refuses such a spec when it loads. In v0.16 the encoder wrote one value into every element that shared the alias. Give each element its own alias before the upgrade.

### Check the message rules without a usage

Do this if a message rule in a spec omits `usage`.

v0.17 reads such a rule as `optional`. A `usage` outside `mandatory`, `optional` and `forbidden` is refused when the spec loads. Set `usage` explicitly on every rule that must be present.

### Move to the reference spec v3.1.0, if you use it

Do this if a scenario or a translation spec names `iso8583-v87-ascii:v3.0.0`.

- The reference spec is now `iso8583-v87-ascii:v3.1.0`. Its 0110 and 0210 carry DE 41, the terminal ID, echoed from the request, so a reply pairs with its request by terminal and STAN.
- Its 0410 and 0810 echo the STAN (DE 11) of their request. A responder that answers a reversal or a network request returns that STAN, not a new one.
- Its `correlate_on` is `[stan, terminal_id]`: the keys a response carries.
- A store that holds `v3.0.0` keeps it, and the scenarios pinned to it run as before.
- To use the new version, import `examples/specs/iso8583-v87-ascii.yaml`, and change each `iso8583-v87-ascii:v3.0.0` reference to `iso8583-v87-ascii:v3.1.0`.

### What does not change

- The reference spec `iso8583-v87-ascii:v3.0.0` of v0.16 loads unchanged.
- A field's attributes may now go under a `wire:` subsection of its own entry. The v0.16 form, with the attributes in `spec.wire.fields`, still loads.
- The [audit trail](audit_trail.md) is new and off by default. A Mixer configuration of v0.16 starts unchanged.
- The NATS users that `fluxrig scenario permissions` wrote for v0.16 stay valid. Generate them again only for a scenario with a gear that controls load runs, which needs the new run report subjects.
- The Conductor's metrics and the observer gear are new. No existing key changes.

## From v0.15 to v0.16 {#v015-to-v016}

No existing configuration key changes. The `coatcheck` gear has one new key, `delete_on_restore`, which is off by default. The NATS users that `fluxrig scenario permissions` wrote for v0.15 stay valid, also with the new key on. The changes are in the Rack: the `coatcheck` gear and the ISO 8583 codec.

### Check what acts on a Coat Check timeout

Do this if a wire leaves the `out` port of a `coatcheck` gear in `daemon` mode.

- `flux.event.timeout` means that an entry expired. It does not mean that no reply came. By default, as in v0.15, a restored entry stays until its TTL and then sends the event. Do not send a reversal from this event alone.
- The daemon takes up the entries parked before it started, and it does not lose an event to the expiry of the bucket. The pipeline can receive more events than it received on v0.15.
- An entry that expired while no daemon ran has no event, as in v0.15. This includes the restart of the gears at an activation.
- `timeout.key` repeats when a key is used again. Do not discard an event only because you saw its key before.

### Decide if a restore removes its entry

Do this if an answered transaction must not time out.

Set `delete_on_restore: true` on the `restore` gear after the Mixer and every Rack run v0.16. A repeated reply, or a second restore of the same key, then follows `on_missing` (default `"error"`). A reply at the expiry, or a removal that fails, can still give a timeout event.

### Check the lifetime of parked data

Do this if a `coatcheck` gear parks regulated data, such as a PAN.

An entry that v0.15 parked a second time under the same key has no TTL of its own. It stays in the bucket for up to `max_ttl` (default `"5m"`) if no daemon removes it. The upgrade does not shorten it. An entry that v0.16 parks has the TTL of its last park, rounded up to whole seconds.

### Check who refuses a short Track 2

Do this if you count on the codec to refuse a Track 2 that ends after the service code.

The codec accepts such a Track 2, with no discretionary data, when the expiry is a valid year and month. A host behind fluxrig can receive messages that v0.15 refused. Add a rule to the spec or to the pipeline if the host does not accept them.

### Upgrade the Mixer, then every Rack

1. Upgrade the Mixer.
2. Upgrade every Rack. Upgrade all the Racks that use the same Coat Check bucket in the same maintenance window. A Rack of v0.15 still stores a second park with no TTL.
3. `fluxrig admin racks list` shows every Rack as `active` and `online`.

## From v0.14 to v0.15 {#v014-to-v015}

Upgrade the Mixer and every Rack in the same maintenance window. The Mixer sends a Rack its status, its commands and its passport on `flux.agent.notify.<rack>.<machine-id>`. A Rack of v0.14 listens on a different subject, so a Rack and a Mixer of different versions do not receive these messages from each other. The gears of a Rack continue to run during the window.

### Check the trusted Wasm keys

Do this if you run the `wasm` gear with signed modules.

- The name of each key file in `wasm.trusted_keys_dir`, without `.pub`, is the vendor name. It must have 1 to 64 letters, digits, `-` and `_`. The Mixer ignores a file with a different name, and writes a warning. A module signed with that key is then refused at import. Rename the files before the upgrade.
- The trusted keys are on the bus after the upgrade. At startup a Mixer adds each key of `wasm.trusted_keys_dir` that the bus does not have. To stop the trust in a vendor, use `fluxrig wasm keys revoke <vendor>`. When you delete the key file, the vendor stays trusted.

### Check the operation timeout

`snake.ack_wait` (default `"10s"`) must be longer than `snake.operation_timeout`. The Mixer and the Rack do not start otherwise. If you set `snake.operation_timeout` to `"10s"` or more, set `snake.ack_wait` to a longer value.

### Upgrade the Mixer, then every Rack

1. Upgrade the Mixer.
2. Upgrade every Rack.
3. `fluxrig admin racks list` shows every Rack as `active` and `online`.

### Move to several Mixers

This step is optional. The external mode runs several Mixers on a NATS cluster that you operate. See [High availability](high_availability.md).

A Mixer in the external mode does not copy what the NATS server inside it holds. The registry, the scenarios and the Wasm catalog start empty on the external NATS. Only the specs of each Mixer go to the shared spec store, one time. Record your Racks and your scenarios before the move, as for the [upgrade to v0.13](#v012-to-v013). This release has no tested procedure to move a running fleet from the embedded mode to the external mode.

## From v0.13 to v0.14 {#v013-to-v014}

Do these steps in the order of this section. The Mixer goes first: it creates the stream of durable events, and it checks your scenarios before any Rack refuses one.

### Check the stream subjects

The Mixer creates a stream that captures `flux.evt.>`. If `snake.stream_subjects` includes those subjects, the two streams overlap, and the Mixer starts without the new one. Remove them from the list. The default list does not include them.

### Upgrade the Mixer

The Mixer provisions `flux-events` at startup, with `snake.events_max_age` and `snake.events_max_bytes`. A Rack on v0.13 works under a v0.14 Mixer.

### Check each scenario

A gear option that the schema of the gear does not declare is now refused, at the top level and in each object that the schema describes. Before, the option was ignored. A Rack applies the same check, so a scenario that is active today can fail on a Rack after the upgrade. Check each scenario on the upgraded Mixer before you upgrade a Rack:

```bash
fluxrig scenario import --api --dry-run ./scenario.yaml
```

`--api` sends the file to the Mixer at `FLUXRIG_API_URL` (default `http://localhost:8090`), with the token in `FLUXRIG_API_TOKEN`. The answer names the gear and the key. Remove the key, or correct its spelling. One known case is `name` in the configuration of `codec_iso8583`, which nothing reads.

### Check your Wasm modules

Do this if you run the `wasm` gear.

- The gear now applies `memory_limit_pages`, and its default is 256 pages (16 MiB). A module that declares more memory than the limit does not load, and a `memory.grow` over the limit fails. A scenario that sets `memory_limit_pages: 16` fails with a module that has a 1 MiB stack, as the Zig tutorial module has. Raise the value, or remove the key.
- A module from `snake://` must have a valid cluster signature. Before, a module with none ran with a warning. Import each module with `fluxrig wasm import`, and do not write to the catalog by hand. A module from `file://` can still run unsigned, for development.

### Upgrade every Rack

Each Rack now publishes an event when a connection of `io_iso8583` opens and when it closes. That is two writes to the Mixer's disk for each connection. If your clients connect for each transaction and no gear reads the events, you can set `publish_events: false` on the gear.

## From v0.12 to v0.13 {#v012-to-v013}

Do these steps in the order of this section. Later steps need the earlier ones: the scenarios, for example, are imported only after the Mixer runs and the spec is uploaded.

### Record what the Mixer will forget

The registry moved from the Mixer's database file to the bus, and nothing is migrated. After the upgrade, the Mixer does not know your Racks or your scenarios. Before you start, record what you will re-create:

- The name of each Rack: `fluxrig admin racks list`.
- The scenario files that you run.

### Check the configuration

A key that maps to no setting, for example a misspelled one, now stops the Mixer or the Rack at startup. A duration that does not parse, for example `"5 seconds"`, also stops it, and the error names the field. Before, both were ignored, and the process ran with a default. Read your configuration files for keys and durations like these before you upgrade. Do not start the new Mixer to test its configuration: it migrates the registry when it starts, and the Racks must be upgraded first. In the upgrade step below, a process that refuses to start names the key or the field. Correct it and start the process again.

### Give the Mixer its API

The Mixer refuses to start when `api.auth_token` is not set, and it stops when its API stops. Set `api.auth_token`. For a test setup only, you can set `api.auth_disabled_dangerously = true` instead.

### Upgrade every Rack first, then the Mixer

The order matters. A v0.13 Rack works under a v0.12 Mixer. A v0.12 Rack under a v0.13 Mixer stops authenticating, because the new Mixer does not send the Rack's secret again.

1. Upgrade every Rack. Each one keeps its secret in a file beside its passport (`base.state_file` with a `.secret` suffix).
2. Upgrade the Mixer. It starts with an empty registry, and the upgrade deletes the old Rack, Mixer and Snake rows from its database file.
3. Each Rack enrolls again by itself. The Mixer logs `Registration denied: bootstrap secret mismatch`, and the Rack logs `Registration denied; dropping cached identity`. The Rack then enrolls with its `rack.bootstrap_secret`. You do not change anything on the Rack if its `rack.bootstrap_secret` matches the Mixer's `enrollment.bootstrap_secret`. Both default to `fluxrig`, so if you changed one of them, make them match.
4. Each Rack comes back with a new MachineID. It waits in `pending` unless `enrollment.auto_adopt` is on. Approve each Rack with the name you recorded: `fluxrig admin racks approve <id> --name <name>`.

Telemetry from before and after the upgrade carries different entity IDs.

### Move to the reference spec 3.0.0

The reference spec `iso8583-v87-ascii` now packs a standard ISO 8583 bitmap, and its version is `3.0.0`. The spec store keeps every version unchanged, so a Mixer that holds `v2.2.0` keeps serving the old layout under that name.

- Upload the new spec: `fluxrig spec import --api examples/specs/iso8583-v87-ascii.yaml`.
- Change each `iso8583-v87-ascii:v2.2.0` reference in your scenarios and translation specs to `iso8583-v87-ascii:v3.0.0`.
- A peer that you built against the old layout must change with it. The new layout has a primary bitmap of 16 characters. It has a secondary bitmap only when a field above 64 is present.

### Update a scenario based on the roaming example

If a scenario comes from the roaming enrichment example, set `await_store: true` on its correlation store. Its reply needs the stored entry to find its connection. A failed or slow write now fails the authorization, bounded by `store_timeout`.

### Import and activate each scenario

Import each scenario again, with the changes from the spec and roaming steps, and activate it: `fluxrig scenario import --api --activate <file>`. From now on, a restarted Mixer restores its active scenario by itself.

### Check afterwards

`fluxrig admin racks list` shows every Rack as `active` and `online`. A Rack that is still not online after `registry.liveness_ttl` (90 s by default) is not heartbeating. Read its log for the two `Registration denied` lines of the Rack and Mixer upgrade.
