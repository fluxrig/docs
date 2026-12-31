---
slug: /reference/operations/cli
title: CLI reference
---

# CLI reference

The **Command Line Interface (CLI)** is the primary orchestration tool for the **fluxrig** ecosystem. It provides a unified, static binary interface to manage the entire lifecycle of distributed infrastructure. Use it to generate keys, register nodes, and explore telemetry in real time.

## fluxrig (static binary)
The unified tool for operators and edge runtimes.

### Core commands

| Command | Description |
|---------|-------------|
| `fluxrig` | Root command, displays help |
| `fluxrig version` | Display version information |
| `fluxrig rack` | Start the Rack edge node |
| `fluxrig racks` | List the Racks the Mixer has registered |
| `fluxrig run` | Starts the same Rack runtime as `rack`; both call `RunAgent` |

### Key management

| Command | Description |
|---------|-------------|
| `fluxrig keys gen-cluster` | Generate a new Cluster Authority keypair |
| `fluxrig keys inspect <path>` | Inspect a Passport file (`rack.flux` by default) |
| `fluxrig keys store-key [cluster-key-path]` | Print the key that encrypts the message store of the Mixer when `snake.store_key_file` is not set. Save it with mode 0600 and name it in `snake.store_old_key_file` before you replace the cluster key. Without it the store is unreadable. |

**Flags for `gen-cluster`**:

- `-d, --dir` - Output directory (default: `.`)
- `-n, --name` - Filename (default: `cluster.key`)
- `-o, --out` - Full output path (overrides dir/name)

### Wasm catalog operations

Wasm payloads use cryptographic identities to ensure secure edge distribution.

| Command | Description |
|---------|-------------|
| `fluxrig wasm sign <file>` | Sign a `.wasm` file using an Ed25519 vendor key |
| `fluxrig wasm import <file>` | Import and validate a signed Wasm binary into the Mixer catalog |
| `fluxrig wasm list` | List the Wasm modules in the Mixer catalog |
| `fluxrig wasm keys list` | List the trusted vendors of the keyring, with the SHA-256 fingerprint of each key, revoked ones included |
| `fluxrig wasm keys trust <vendor> <key-file>` | Trust a vendor key on every Mixer, or replace it |
| `fluxrig wasm keys revoke <vendor>` | Stop trusting a vendor on every Mixer |

**Usage**:
```bash
# Developer: sign the compiled logic with the vendor key file
fluxrig wasm sign my_logic.wasm ./vendor.key

# Operator: trust the vendor, then import the logic into the catalog
fluxrig wasm keys trust acme ./vendor.key.pub
fluxrig wasm import my_logic.wasm
```

The trusted vendor keys are one keyring on the bus, shared by every Mixer. `trust` takes the 32-byte Ed25519 public key of the vendor in a file whose name ends in `.pub`, or the key file that `fluxrig wasm sign` uses, and sends its public half. It refuses a 32-byte file with another name: `fluxrig wasm sign` also reads 32 bytes, as a private seed. `fluxrig keys gen-cluster --out vendor.key` writes both: `vendor.key` and `vendor.key.pub`. A vendor name is 1 to 64 letters, digits, `-` and `_`. A revoked vendor stays in the keyring as revoked, so a key file in `wasm.trusted_keys_dir` does not add it back. See [Trusted vendor keys](security_reference.md#trusted-vendor-keys).

**Flags for `keys`**:

- `--api-url` and `--api-token` - As in [Administration](#administration).

### Administration

| Command | Description |
|---------|-------------|
| `fluxrig admin racks list` | List all registered racks |
| `fluxrig admin racks approve <id> --name <name>` | Approve a pending rack and assign identity |
| `fluxrig admin racks suspend <id>` | Suspend a rack (blocks traffic, keeps identity) |
| `fluxrig admin racks activate <id>` | Reactivate a suspended rack |
| `fluxrig admin racks remove <id>` | Remove a rack from registry (destroys identity) |
| `fluxrig admin racks shutdown <id>` | Gracefully shutdown a Rack edge node |
| `fluxrig admin racks set-log-level <id> <level>` | Set log level (trace/debug/info/warn/error) |

**Common Flags**:

- `--api-url` - Mixer API URL (default: `http://localhost:8090`)
- `--api-token` - Bearer token for the Mixer API, or set `FLUXRIG_API_TOKEN`. Required unless the Mixer runs with `api.auth_disabled_dangerously`.

`suspend`, `activate`, `remove` and `shutdown` prompt for confirmation before
running. Pass `--force` (`-f`) to skip the prompt, which a script must do
since it has no terminal to answer from.

### Spec management (registry)

Specs are governed by a [Content-Addressable Store (CAS)](spec_manager.md#cas).

| Command | Description |
|---------|-------------|
| **`import <file>`** | Snapshot a local YAML spec or lookup data into the CAS. With `--api`, upload it to the running Mixer. |
| **`list`** | Every spec the store holds, with when each version was filed, its size and its title. |
| **`history <name>`** | Every version of one spec, newest first by version rather than by arrival. |
| **`export <urn> <file>`** | Write a CAS spec back to a local file. |
| **`doc <file>`** | Render the protocol reference from a spec. |

**Usage**:
```bash
fluxrig spec import visa_spec.yaml --name visa --tag v1.0.0
fluxrig spec list --json
fluxrig spec history iso8583-v87-ascii
```

**Flags for `import`**:

- `--name` - Logical name (e.g., `visa`). If you omit it, it comes from `spec.id`.
- `--tag` - Semantic version (e.g., `v1.0.0`). If you omit it, it comes from `spec.version`. Lookup data declares neither, so give both.
- `--store-dir` - CAS store location (default: `~/.fluxrig/store`)
- `--api` - Upload to the running Mixer's store instead. The Mixer checks the artefact and sends it to the Racks with each scenario that names it. See [Uploading to the Mixer](spec_manager.md#upload).
- `--api-url` - Mixer API URL (default: `FLUXRIG_API_URL`, then `http://localhost:8090`)
- `--api-token` - Bearer token for the Mixer API (default: `FLUXRIG_API_TOKEN`)
- `--api-timeout` - How long to wait for the Mixer to answer (default: `30s`)

**Flags for `list` and `history`**:

- `--json` - Machine-readable output.

#### Rendering the protocol reference

`fluxrig spec doc` renders what a spec says about its protocol: the messages,
what each one carries, and what every data element means. The command derives the document on each
render, so the document cannot fall behind the spec.

```bash
fluxrig spec doc examples/specs/iso8583-v87-ascii.yaml --format html --out reference.html
```

- `--format` - `markdown` (default) for a repository or a docs site, `html` for a
  page that you read, print or save as a PDF. The HTML is self-contained: it fetches no
  scripts, stylesheets or fonts, so it works offline.
- `--scope` - `public` (default) omits fields the spec marks `scope: private` and
  says how many it withheld. `complete` carries everything. Only the public
  variant is eligible for publication.
- `--out` - Output file. Defaults to stdout.
- `--title` - Heading. Defaults to the spec's own name.

The command loads the spec before it renders the spec, so one that does not resolve fails
here.

[Protocol reference](./specs/protocol_reference.md) explains what the document
contains and what a spec has to say for it to be worth reading. It links a
rendered example.

The Mixer serves the same document for a spec in its store. See
[Spec manager](spec_manager.md#reading-a-stored-spec).

### Gear catalog

| Command | Description |
|---------|-------------|
| **`gears list`** | Every registered gear type, with its category and status. |
| **`gears doc [type]`** | The manifest as Markdown: identity, ports and configuration fields. `--all` prints one section per gear; `--write <dir>` refreshes the reference pages. |
| **`gears manifest [type]`** | The same manifest, machine-readable. This is what scenario validation and tooling read. |

### Scenario management (simulation)

Scenarios define the operational topology used for testing and simulation. You can import them into the CAS or execute them directly as a standalone test runner.

| Command | Description |
|---------|-------------|
| **`import <file>`** | Snapshot a scenario YAML into the CAS. |
| **`list`** | List all stored scenarios. |
| **`export <urn> <file>`** | Export a CAS scenario for local editing. |
| **`diff <file>`** | Compare local scenario file with the active one. |
| **`permissions <file>...`** | Write one NATS user for each Rack of one or more scenarios, limited to the subjects that the Rack uses. |

**Usage**:
```bash
# Import into CAS
fluxrig scenario import main.yaml --name dev --tag v1.0.0

# Hot-Reload via Mixer API
fluxrig scenario import main.yaml --api

# Import and deploy
fluxrig scenario import main.yaml --api --activate

# Diff local against active
fluxrig scenario diff main.yaml
```

**Flags for `import`**:
- `--api` - Sync with Mixer API immediately
- `--activate` - With `--api`: activate the scenario after the import, which deploys it to its Racks. Upload the specs that it names first.
- `--store-dir` - CAS store location (default: `~/.fluxrig/store`)

**Flags for `permissions`**:

- `--rack` - Rack to write a user for. Repeat it for each Rack. Default: the Racks that the gears are deployed to. A gear that names no Rack runs on every Rack, so a scenario with one needs `--rack`.
- `--user` - NATS user of a Rack, with `{rack}` for its name (default: `{rack}`). With `verify_and_map` in the TLS block of NATS, it is the subject of the certificate of the Rack.
- `-c, --config` - Rack configuration file that the subject names are read from (default: the Rack defaults).

```bash
fluxrig scenario permissions main.yaml --rack rack-a --rack rack-b \
  --user 'CN={rack},O=example' --config rack.toml
```

The command writes the users to stdout. Put them in the authorization block of the external NATS, and generate them again when a scenario changes. See [NATS users for each Rack](security_reference.md#nats-users-for-each-rack).

**Visualising a scenario**:

```bash
fluxrig scenario viz payment_flow.yaml
```

The command generates a LikeC4 model from the scenario, for interactive drill-down and
topology validation. The output is plain text. View it with the `likec4` CLI.

**Describing a scenario in CALM**:

```bash
fluxrig scenario calm payment_flow.yaml
```

The command writes the topology of the scenario as a [CALM](https://calm.finos.org) 1.4 architecture, in `build/calm/payment_flow.architecture.json`. It describes the same topology as `viz`: the Racks, the gears deployed to them, the wires, the sockets and the Mixer.

- A Rack and the Mixer are `system` nodes, and a gear is a `service`. A zone is a `network`: by default one for each value of the `region` label of the Racks, or one for each level that `meta.placement` lists, nested. The outside of the socket of an I/O gear is an `actor`.
- A gear is `deployed-in` its Rack. A gear with no deploy target runs on every Rack and is in a container of its own.
- What joins two nodes is an interface of a node. A gear has one of type `port` for each port that a wire names. An I/O gear has one of type `socket`, with its role, protocol, host and port. The Mixer has one of type `bus`. A `connects` relationship names the interfaces that it joins.
- The socket of an ISO 8583 gear names the exact spec of its messages in `message-specification`: the version that the spec declares and the SHA-256 of its bytes. The spec is the one in the `spec_path` of the codecs wired to the gear. When the codecs name different specs, the socket names none.
- The `metadata` of each node holds what belongs to fluxrig, under the key `fluxrig`: its kind, the type and category of a gear, and the name of the Rack. The `unique-id` of a Rack is its name.
- A wire that names a gear no one defines becomes a node of kind `missing`, and the command reports each irregularity on stderr.

**Flags for `calm`**:

- `-o, --out` - Output directory (default: `build/calm`)
- `--stdout` - Write the architecture to standard output instead of a file
- `--spec-base-url` - Address that the specs are published under. The document then says where each spec can be read

With the address of the spec, the socket also follows the interface definition [`iso8583-tcp.json`](https://fluxrig.org/schemas/calm/iso8583-tcp.json), in `definition-url` and `config`. The definition is a [proposal to CALM](https://github.com/finos/calm-schema/issues/75), and it can change.

```bash
fluxrig scenario calm examples/scenarios/payment_switch_two_regions.yaml \
  --spec-base-url https://raw.githubusercontent.com/jaab-tech/fluxrig/v0.21.0
```

The CALM CLI loads definitions only from hosts that it is told to trust. Allow this one once, and then validate:

```bash
calm init-config --allowed-remote-hosts fluxrig.org
calm validate -a build/calm/payment_switch_two_regions.architecture.json
```

A running Mixer serves the architecture of its active scenario at `GET /api/v1/topology/calm`. It reads each spec from its content store, and gives the address of the spec when [`api.public_url`](configuration.md) is set.

### Operations & simulation examples

Use these patterns to drive a simulation:

```bash
# pull the latest compliance suite [Roadmap]
fluxrig scenario pull github.com/jaab-tech/compliance-tests

# run a specific certification scenario [Roadmap]
# This acts as a standalone runner, injecting traffic and asserting results.
fluxrig scenario run visa-cert:v2.1.0 --target https://my-rack:8583
```

### Audit trail
`fluxrig record query`, `export`, `verify`, `write` and `keygen` read, verify and write the Mixer's audit trail through the API. See the [audit trail reference](audit_trail.md#commands).

### [Planned] Stored tap records
`fluxrig taps storage` and `fluxrig taps purge` read and remove the records that the Mixer keeps for a tap opened with a keep. See [`[Tap.store]`](configuration.md#planned-tapstore).

| Command | Description |
|---------|-------------|
| `fluxrig taps storage` | Show the stored records by Rack, gear and port: the records that have not expired, the files, their size, the oldest and the newest record. |
| `fluxrig taps purge --rack <rack> [--gear <gear> [--port <port>]]` | Remove the stored records of a Rack, of one of its gears, or of one port of a gear. `--port` needs `--gear`. |
| `fluxrig taps purge --before <time>` | Remove the stored records seen before an RFC 3339 time. It can go with `--rack`, `--gear` and `--port`. |
| `fluxrig taps purge --all` | Remove every stored record. A purge with no `--rack` and no `--before` needs it. |

Both commands take `--api-url` and `--api-token`. The Mixer that holds the write lease does the purge. A Mixer without the lease forwards it. The audit trail records each purge.

### Telemetry queries

| Command | Description |
|---------|-------------|
| `fluxrig logs` | Query telemetry logs from Mixer (Remote) |
| `fluxrig metrics` | Query telemetry metrics from Mixer (Remote) |
| `fluxrig tail <node>` | Tail live logs from a specific node in real-time |
| `fluxrig inspect-logs` | Inspect binary WAL files on a Rack (Local) |
| `fluxrig configuration` | Show the runtime configuration for Mixers and Racks |
| `fluxrig check` | Verify connectivity to the bus, the Mixer API and local storage |

**Check flags**:

- `-c`, `--config` - A Rack or Mixer configuration file. The check fails when neither loader accepts it. A misspelled key or a duration that does not parse is enough.
- `--timeout` - How long each network check (the bus, the Mixer API) may take (default: `5s`). Each check makes one attempt.

**Logs flags**:

- `--api-url` - Mixer API URL (default: `http://localhost:8090`)
- `--api-token` - Bearer token for the Mixer API, or set `FLUXRIG_API_TOKEN`. Required unless the Mixer runs with `api.auth_disabled_dangerously`.
- `--limit` - Max records (default: 50)
- `--since` - Start time (e.g., `1h`)
- `--until` - End time (ISO timestamp)
- `--min-level` - Minimum level: shows this level and every level above it (TRACE, DEBUG, INFO, WARN, ERROR)
- `--entity` - Filter by entity name

**Metrics flags**:

- `--api-url` - Mixer API URL (default: `http://localhost:8090`)
- `--api-token` - Bearer token for the Mixer API, or set `FLUXRIG_API_TOKEN`. Required unless the Mixer runs with `api.auth_disabled_dangerously`.
- `--limit` - Max records (default: 50)
- `--since` - Start time
- `--until` - End time
- `--name` - Filter by metric name
- `--entity` - Filter by entity name

### Observability query examples

Use these patterns to link business flows and system traces:

> `fluxrig trace <flux_id>`, to follow one business flow across every Rack, is
> **[Roadmap]**. Until it exists, follow a flow by querying its `flux_id`
> with the commands below.

```bash
# View recent errors for a specific payment Gear
fluxrig logs --entity payment-processor --min-level error --since 5m

# Query a specific metric
fluxrig metrics --name flux.bus.messages_in
```

### Topology queries

| Command | Description |
|---------|-------------|
| `fluxrig topology status` | Show global synchronization status. |
| `fluxrig topology list` | List active deployments (racks and gears). |

---

## fluxrig-mixer (dynamic binary)
The orchestration server (requires CGO for DuckDB).

### `fluxrig-mixer`
Start the Mixer server.

```bash
fluxrig-mixer --config fluxrig-mixer.toml --scenario scenario_01.yaml
```

**Flags**:

- `-c, --config` - Path to TOML configuration file (default: `fluxrig-mixer.toml` or `FLUXRIG_CONFIG`)
- `-s, --scenario` - Scenario reference to load on startup: file path (`./scenario.yaml`) or stored URN (`payment-flow:v1.0.0`). If empty, the Mixer resumes the last active scenario.
- `--auto-adopt` - The Mixer automatically approves and adopts any new Rack that connects. **For development use only.**

**Key configuration settings** (`[mixer]`):

- `api.port` - REST API port (default: `8090`)
- `mixer.data_dir` - Data directory (default: `./data`)
- `mixer.startup_scenario` - Alternative to `--scenario` flag (file path or `name:tag` URN)