---
slug: /reference/platform/scenarios
title: Orchestration scenarios
---

# Orchestration scenarios

A **Scenario** is a declarative YAML file. It defines the operational topology for the entire environment: which Gears run, how they connect, and what specs they reference.

## Lifecycle

1. **Author** a scenario YAML (locally or in version control).
2. **Import** into the [content-addressable store](spec_manager.md#cas) with a `name:tag` reference:

   ```bash
   fluxrig scenario import payment_flow.yaml --name payment-flow --tag v1.0.0
   ```

3. **Load** at Mixer startup via CLI flag or configuration:

   ```bash
   fluxrig-mixer -s payment-flow:v1.0.0     # From store
   fluxrig-mixer -s ./scenarios/test.yaml    # From file
   fluxrig-mixer                             # Resume last active
   ```

4. **Activate**: the Mixer validates the scenario. It persists it. It wires it.

### Hot-reloading & rollbacks

> [!IMPORTANT]
> **A scenario update restarts every gear on the Rack.** The Rack does these steps in this order:
>
> 1. It delivers what is queued between gears on the hot lane. It waits up to `rack.stop_quiesce_timeout` (5 seconds by default) for this.
> 2. It closes the subscriptions of the wires and stops each gear. It does not drain the gears, so `rack.drain_timeout` does not apply. An I/O gear closes its connections (TCP sessions included). A request that waits for its reply when the gear stops gets no reply.
> 3. It starts the gears of the new scenario and subscribes their wires again.
>
> Each wire on the bus reads through a durable consumer of its own, named for the Rack, the source subject and the input. The consumer stays on the server when the wire stops. The new scenario can keep a wire: the same source port and the same input. That wire binds the same consumer again and starts at the first message that the old wire did not complete. A message that reaches the bus while the gears restart thus arrives at the new gear, if the stream still holds it (`snake.stream_max_age`). One message can arrive two times. The same occurs when the Rack process restarts.
>
> A wire whose consumer does not exist yet starts at the time of the activation. The Mixer sends that time with every push of the scenario. Another Rack can apply the activation first and send at once: what it sends before this Rack subscribes also arrives. This is also true for a Rack that receives the scenario when it connects, after the activation.
>
> The Mixer deletes the consumer of a wire that the active scenario no longer reads, every `mixer.wire_consumer_prune_interval`. It does not delete a consumer that a Rack still reads. The server deletes a consumer that no Rack reads for `snake.wire_consumer_inactive_threshold` on the Rack, by default the `snake.stream_max_age` of the stream.
>
> A gear acknowledges a message from the bus when its `Process` returns, or later when the gear defers the acknowledgement. The [Bento gear](gears/bento.md#acknowledgement) defers it until its output writes the message. A message that the old gear did not acknowledge arrives again at the new gear.

**Reload with no downtime** `[Roadmap]`: gears that the update does not change keep running while the Rack swaps in the new configuration.

If you import a broken scenario with invalid wires or missing specs, the Mixer performs **pre-flight validation**. It rejects the transition. The cluster thus remains on the last known good state.

### What the Mixer checks in a gear configuration

The Mixer checks the `config` of every gear when it imports a scenario. A dry run (`dry_run=true` on `POST /scenario/import`) makes the same check and stores nothing. The Rack checks again when it applies the scenario. The reference is the schema of the gear. The **Manifest reference** table on the page of each gear lists its keys, their types and their allowed values.

The check refuses three things:

*   A value of the wrong type, or outside the allowed values.
*   A required key that is missing.
*   **A key that the gear does not declare.** This applies at the top level of `config`. It also applies in each nested object that the gear page lists with its own keys. The check never ignores a misspelt option.

The answer to the import is HTTP 400. It names the gear and the key:

```text
Import failed: invalid gear config: gear "server_io": gear "io_iso8583": invalid config: (root): Additional property stric_connection_routing is not allowed
```

Three things are exceptions:

*   The key `labels` is always allowed at the top level of `config`.
*   An object that the gear page shows with no keys of its own accepts any keys. The `bento` section of a `bento` gear is one.
*   A gear with a free-form configuration says so in its schema.

The check does not find a value that has the right type and is wrong for the gear. A path to a spec file that does not exist is one example. The Rack finds these errors when it applies the scenario.

## Startup resolution

When the Mixer starts, it resolves the `startup_scenario` reference with three strategies:

| Reference Format | Example | Behavior |
| :--- | :--- | :--- |
| *(empty)* | `""` | Resume the last active scenario from the store (non-fatal if none found). |
| File path (contains `/`) | `./scenario.yaml` | Read YAML from file, import, and activate. Fatal on error. |
| `name:tag` URN | `payment-flow:v1.0.0` | Resolve from the CAS store via `manager.Load()`, import, and activate. |

The `file://` prefix is optional for file paths (e.g., `file://./scenario.yaml`).

## YAML schema

```yaml
meta:
  name: Payment Processing       # Required. Human-readable name.
  version: 1.0.0                 # Required. Semantic version.

racks:
  - name: rack-prod-01           # Explicit target.
    config:
      location: "montevideo-dc1"

  - group: edge-gateways         # Target group.
    match:
      labels:
        role: "gateway"
    defaults:
      log_level: "info"

gears:
  - name: iso-inbound
    type: io_iso8583
    deploy: edge-gateways        # References a group or specific rack.
    config:
      mode: "server"
      bind: ":8583"

wires:
  - from: iso-inbound.out
    to:   router.in
```

> [!NOTE]
> **Wires are unidirectional.** Each entry moves messages one way: from an **output** port (`from`) to an **input** port (`to`). External TCP sockets are bidirectional, but that duality ends at the I/O gear boundary. A request/response exchange always requires a **pair** of wires. One carries requests away from the I/O gear's `out` port. One delivers responses back to its `in` port. See [the port model](../architecture/gear.md#the-port-model).

## Labels the diagram reads

`fluxrig scenario viz` and `fluxrig scenario calm` derive a topology from gears
and wires. They cannot derive three things: where each Rack is, who is on the
far side of a socket, and what a Rack is for. A scenario can state all three.
The runtime ignores these labels.

### Placement

`meta.placement` lists the label keys that nest Racks into containers. The
outermost level comes first. The list can have any number of levels, and the
words are yours: `[region, zone]` for a cloud, `[site, hall]` for a data
centre.

```yaml
meta:
  name: payment-switch
  version: 1.0.0
  placement: [site, hall]
  mixer:
    labels: {site: north}                # the Mixer is in site north

racks:
  - name: rack-a
    labels: {site: north, hall: h1}
  - name: rack-b
    labels: {hall: h1}                   # completed to site north, hall h1
  - name: rack-lab                       # no placement labels: outside every container
```

- Without `meta.placement`, the one level is `region`.
- A label whose key is not in `meta.placement` is an ordinary label. The
  diagram shows it as a tag, never as a container.
- The full path identifies a container. Hall `h1` in site `north` and hall
  `h1` in site `south` are two halls.
- A Rack can give a lower level and omit the levels above it. The diagram
  completes the path from the other Racks of the scenario:
    - If the Racks that give a site put `h1` in one site only, the Rack goes
      in that site.
    - If no Rack gives a site for `h1`, the hall has no site around it.
    - If `h1` is in two or more sites, the Rack cannot be placed. The diagram
      reports a problem that names the sites, and draws the Rack outside every
      container.
- `meta.mixer.labels` places the Mixer with the same keys and rules as a Rack.
  `meta.mixer_region: east` is the short form: it sets the outermost level
  only. If you set both, the diagram uses `meta.mixer` and reports a problem.

### The far side of a socket

A client whose `connect` is a server's `bind` in the same scenario is one
socket, drawn as one line between the two gears. Across Racks, a client dials
the Rack of the server by its name: `connect: "rack-issuer:18583"` reaches a
server on `rack-issuer` that binds every interface (`0.0.0.0:18583` or
`:18583`). A server that binds `127.0.0.1` is not reachable from another Rack,
so the diagram does not match it this way. The name of the Rack has to be its
host name on the network that the Racks share.

When an I/O gear's socket leads out of the scenario, the diagram draws a box
for the far side. Labels on the gear describe that box:

```yaml
gears:
  - name: scheme-in
    type: io_iso8583
    deploy: rack-a
    labels:
      name: "Card scheme"                # the title of the box
      played_by: "iso8583-tool"          # who stands in for it, if anyone
      hall: h1                           # where the box is
    config:
      mode: "server"
      bind: ":8583"
```

- `name` is the title of the box. Without it, the box shows the socket, for
  example `External clients (:8583)`. That describes a socket, not who is on
  it.
- `played_by` is for test topologies. A reader who decides whether a suite
  proves anything needs to know which participants are real and which are
  simulated. That information belongs on the box.
- The keys of `meta.placement` place the box, with the same rules as a Rack.
  Without them, the box is outside every container. The diagram does not
  place the box from the Rack of its gear: the far side can be in a different
  place.
- A box goes only into a container that a Rack declares. For a value that no
  Rack uses, the diagram reports a problem and keeps the box outside. A typo
  cannot create a new container.
- On an I/O gear that leads out of the scenario, and on a source or a sink
  that names its far side (below), these labels describe the far side, so the
  diagram does not show them as tags of the gear. On every other gear they
  are ordinary labels. A gear is always drawn in the Rack it deploys to.
- `peer` and `peer_played_by` are the old spellings of `name` and
  `played_by`, and a later release removes them. The diagram reads them and
  reports a problem that names the new key. If a gear has both spellings, the
  diagram uses the new key.

### The far side of a source or a sink

A gear that reads from outside without a socket, such as a `bento` input that
polls a public API, can name what it reads with the same `name` and
`played_by` labels. So can a gear that writes outside.

```yaml
gears:
  - name: public-source
    type: bento
    deploy: rack-switch
    labels:
      name: "Bitcoin mempool"            # the title of the box
      played_by: "mempool.space"         # who provides it
```

- A source, with wires out and none in, gets a line in from the box. A sink,
  with wires in and none out, gets a line out to it.
- A gear with wires both in and out has no single direction to its far side.
  The diagram reports a problem and draws no box for it.
- The diagram does not read the address from the gear's configuration, and
  claims no protocol for the line. The labels are the only source.

### What a Rack is for

```yaml
racks:
  - name: rack-fluxrig
    labels:
      role: "the switch under test"      # becomes the Rack's description
```

### Rendering the diagram

`fluxrig scenario viz <scenario>.yaml -o <dir>` writes a self-contained
[LikeC4](https://likec4.dev) model (specification, model and views) into `<dir>`.
The view ids are stable: `index` for the whole scenario, `of_rack_<name>` for one
Rack expanded, `gear_<name>` for a gear's neighbourhood. Point LikeC4 at the
directory to render or export it. Because the command generates the model from the same
YAML the Racks run, the diagram and the wiring cannot drift apart.

You need neither when both ends are in the scenario. The diagram draws a client whose `connect`
matches a server's `bind` as one relationship between those two gears,
with no external box on either side.

## Gear deployment

The `gears` section defines which logic units are active and where they run.

```yaml
gears:
  - name: iso-inbound
    type: io_iso8583
    deploy: rack-alpha           # Optional. Target Rack name.
```

### Global gears

If a gear does not specify a `deploy` target, the system treats it as a **Global Gear**. 

*   **Behavior**: The gear runs on **every active Rack**. When you activate the scenario, the Mixer pushes it to every Rack that is active at that moment. A Rack that enrolls later receives it when it enrolls.
*   **Use case**: Use this for "Zero-Config" Getting Started scenarios. Use it to deploy universal monitoring/diagnostic gears across a distributed cluster without knowing the dynamic Rack names in advance.

The Mixer validates a gear that names a `deploy` target at activation. The target must
exist as an active Rack in the registry. If not, activation fails. The failure names the target. Import
stays permissive, so you can file a scenario before its Racks enroll. A scenario
with no push targets activates into nothing, which the Mixer logs as a warning. A
scenario with global gears and no active Rack is the exception: it waits for the
first Rack to enroll.

### [Planned] Tapping a port

A gear can declare taps, one for each port that it taps. The Rack copies each message that crosses the port, from the moment the Rack applies the scenario. The Mixer stores each copy for the keep. Any port can be tapped. A gear that declares `config.ports` can be tapped on those ports and on `in` and `out`. A gear that can describe its messages (`codec_iso8583`) names their fields and masks the values that its spec marks sensitive. For any other gear, a masked record has no payload.

```yaml
gears:
  - name: encode-request
    type: codec_iso8583
    deploy: rack-switch
    taps:
      out:                       # The port. Here, the side that carries the ISO 8583 frame.
        keep: 24h                # Required. How long the Mixer stores each record.
        clear: false             # Optional. Store the values that the spec marks sensitive unmasked.
```

*   **Keep**: The Mixer refuses the scenario, at import and at activation, when the keep is longer than its `tap.store.max_keep`, or when `tap.store.enabled` is off. See [`[Tap.store]`](configuration.md#planned-tapstore).
*   **Clear**: The Mixer refuses `clear: true` unless its `tap.store.keep_clear` is on. The Rack also needs `rack.tap.allow_clear`. Without it, the Rack stores the records masked and logs a warning.
*   **Viewers**: A tap that a viewer opens through the API on the same port joins the scenario's tap. The viewer gets live records while it watches. The Mixer keeps each record for the longer of the two keeps. A viewer cannot shorten the scenario's keep or close its tap: its close ends only its own part.
*   **Cost**: With nobody watching, the Rack publishes one copy of each message, to store. The tap shares the rate cap `rack.tap.max_rate` with its viewers. Over the cap, the Rack drops copies and gives the count in the next record.
*   **End**: A new version of the scenario that does not declare the tap closes it, unless a viewer still has it open.

## Pipe configuration

The `wires` (or `pipes`) section defines how data flows between Gears.

> [!NOTE]
> **Endpoint grammar.** A wire endpoint is `gear.port` (the system takes the rack from the gear's `deploy`) or `rack.gear.port` (an explicit rack / replica instance). Every segment is dot-free (**port names use underscores for roles**, as in `in_reply` and `out_scheme_a`, never dots), so `a.b.c` is always `rack.gear.port`. The Mixer rejects at import a wire that names an undefined rack/gear or a port that a gear does not declare. See [the port model](../architecture/gear.md#wire-endpoint-naming).

### Lanes

Each wire travels on one of two lanes. The optional `lane` field of a wire chooses it.

| `lane` | Where the messages go | Delivery | Needs the Mixer |
| :--- | :--- | :--- | :--- |
| `hot` | Through the memory of the Rack, from the gear that emits to the gear that consumes. Nothing is stored and nothing is sent to the Mixer. | At most once, in order. A message still queued when the Rack process ends is lost. | No |
| `guaranteed` | Over the bus, the NATS JetStream server embedded in the Mixer, which stores each message before the emitting gear is told it was accepted. | Stored, encrypted at rest by default (see [data at rest](../architecture/security.md#data-at-rest-and-in-logs)). | Yes |
| not set | `hot` when both gears run on the same Rack, `guaranteed` when they run on different Racks. | | |

A wire between gears on different Racks is always on the guaranteed lane. The Mixer rejects at import a wire that asks for `hot` between gears on different Racks.

The hot lane changes this for an operator:

*   **Nothing rests on a disk**. A message on a hot wire, a card number included, is in the memory of the Rack and nowhere else. The Mixer stores a wire that asks for `guaranteed` inside one Rack.
*   **It keeps running while the Mixer is away**. A hot wire needs no bus, so a flow that stays inside one Rack keeps processing when the Mixer is unreachable. See [A Rack without the Mixer](operations.md#a-rack-without-the-mixer).
*   **A slow consumer slows the emitter.** Each hot wire holds `rack.lane_queue_size` messages (1024 by default). A gear that emits into a full queue waits `rack.lane_send_timeout` (5 seconds by default). It then gets an error, as it would from a bus that does not answer. Gears that hand messages to each other in a cycle can fill each other's queues. The timeout turns that into an error and not a stall.
*   **A stop that you ask to be graceful delivers what the queue holds**, within `rack.drain_timeout`. A crash does not.

### Retries on the guaranteed lane

When a gear fails on a message of a guaranteed wire, the bus delivers the message again, five deliveries in all. After the fifth it goes to the dead letter stream. By default each retry comes at once, so all five can pass while the peer of a gear is away for a moment.

The optional `retry_wait` field of a wire puts a pause before each retry. The pause doubles each time: with `retry_wait: "1s"` the retries come after 1, 2, 4 and 8 seconds. The maximum is `30s`.

*   **Use it for a flow that can arrive late**, such as advices, notifications or settlement records.
*   **Leave it out for a request that somebody waits for.** An authorization delivered 15 seconds later reaches the issuer after the terminal gave up.
*   **Later messages do not wait.** They pass the one that waits for its retry, so the order of the wire changes.

The Mixer rejects at import a `retry_wait` on a hot wire, which delivers each message once.

```yaml
wires:
  - from: "gateway.advice"
    to: "host.in"
    lane: "guaranteed"
    retry_wait: "1s"
```

### Example: choosing a lane

```yaml
wires:
  # Inside the Rack: through memory. This is the default, and `lane: "hot"` says the same.
  - from: "gateway.out"
    to: "gateway.in"

  # Storage is asked for even though both gears are on one Rack.
  - from: "gateway.out"
    to: "audit.in"
    lane: "guaranteed"
```

## Versioning & storage

Scenarios live in the same Content-Addressable Store (CAS) as Specs. Each imported scenario is:

- The system hashes it (SHA-256) and stores it as an immutable blob.
- The system indexes it under `name → tag → hash`.
- You can get it via `name:tag` or `sha256:hash`.

The special tag `latest` resolves to the highest SemVer tag for a given name.

See [Spec & Scenario Manager](spec_manager.md) for details on CAS internals and the `fluxrig scenario` CLI.