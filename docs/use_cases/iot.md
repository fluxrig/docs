---
slug: /use_cases/iot
title: Internet of Things (IoT)
---

# Internet of Things (IoT)

**fluxrig** is a distributed runtime for asynchronous data acquisition across unreliable networks. It functions as an **IoT Edge Runtime**. It multiplexes what reaches it into a unified, cloud-native stream. Radio fleets on LoRaWAN, Zigbee, BLE or CAN bus arrive through the network server or concentrator that already terminates them, over TCP, HTTP or WebSocket. fluxrig sits behind that link. It does not speak the radio itself.

The work happens on the node at the edge. A Rack filters readings before they cross the backhaul, so the carrier link carries less. It keeps running the flows that stay inside it while the backhaul is down. The logic stays in your scenarios, under your control.

---

## Deployment patterns

Three patterns cover most field deployments.

### The autonomous field gateway
Use it where the backhaul drops, for example in cold chain or agriculture.

*   **Short outages**: a flow that stays inside the Rack keeps running. While the backhaul is down, messages for the Mixer wait in memory, up to `rack.outbox_max_messages` (10000 by default). They go when the link returns. Past that limit, the oldest is dropped and counted. A restart of the Rack loses what waits.
*   **Long outages**: a store on the disk of the Rack for messages (a NATS leaf node) is **[Roadmap]**. Until it ships, size the outbox for the longest outage you plan for, or keep the data at the source until the link returns.
*   **Edge data filtering**: Analyze data locally at the source. Send only "Significant Events" (e.g., Temperature Variance > 0.5C). Discard redundant heartbeats. This cuts recurring carrier costs.

### The transparent asset proxy
Use it for individual telematic units or industrial vehicles.

*   **Sovereign telemetry**: Use the **[Bento Gear](../reference/gears/bento.md)** to map what the gateway publishes over TCP, HTTP or WebSocket into semantic `fluxMsg` events. A CAN or Modbus segment reaches it through the concentrator that already terminates it.
*   **Identity for each node**: Every Rack holds its own secret and a passport that the Mixer signed. The bus itself does not authenticate it: keep the bus on a network that only the fleet reaches.

### The LPWAN consolidation hub
Multiplex a dense sensor estate, whatever radio it runs on, into one stream. The network server terminates the radio. A Rack takes it from there.

*   **Telemetry aggregation**: The hub collects data from many low-power leaf nodes. It flattens the telemetry into a unified schema. It sends it to the Mixer over the Snake, with TLS.

---

## Visualization: the field gateway flow

<LikeC4 project="iot-gateway" view="flow" height={440} />

### Step-by-step processing
1.  **Radio (1-2)**: the network server or gateway terminates the radio of each sensor.
2.  **Ingress (3)**: it publishes each reading as JSON, and a Bento input on the Rack takes it.
3.  **Filtering (4-5)**: a Bloblang mapping or a Wasm gear maps each reading and drops the redundant ones. Only significant events go into the tunnel.
4.  **Central (6)**: the Mixer receives a normalized stream, over TLS.

---

## Institutional permissive freedom

**fluxrig** is a platform for institutional builders provided under the **Apache 2.0** license.

The licence does not change with the size of a deployment. Define the normalization logic locally rather than in a provider's console:

*   **The same terms at any scale**: ten nodes or ten thousand are the same licence.
*   **A sovereign data layer**: the logic that normalizes your field data lives in your scenarios. Moving between cloud providers does not mean rewriting your field infrastructure.

> [!TIP]
> **Verification strategy**: For large-scale fleet deployments, use **Scenario-Driven Simulation** to verify that your Filtering Logic maintains data integrity across simulated network partitions.

---

## Implementation reference

| Gear | Function | Status |
| :--- | :--- | :--- |
| **[Bento](../reference/gears/bento.md)** | Universal Protocol Bridge | **Stable** (MQTT and CAN need a custom build. See the gear reference) |
| **[io_lorawan](../reference/gears/io_lorawan.md)** | Native LoRaWAN LNS Integration | **Planned** |
| **[Wasm Logic](../reference/gears/wasm_logic.md)** | Custom Parsing & Edge Filtering | **Stable** |
