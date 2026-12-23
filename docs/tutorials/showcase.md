---
slug: /tutorials/showcase
title: Explore the live demo
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Explore the live demo

The demo at [demo.fluxrig.org](https://demo.fluxrig.org) is a fluxrig
deployment that runs all the time. You open it in a browser and watch it in
[fluxrig Studio](../enterprise/studio.md). You install nothing.

The demo runs on fluxrig Cloud, the service that JAAB hosts. fluxrig Cloud
is fluxrig Studio, plus the sign-in, the limits per visitor, and features
that only the hosted service has, such as the decoder.

**The demo can only read.** You see what the deployment does, and you
change nothing. An installation of your own does more: there, Studio also
edits and runs the deployment. See
[What your own installation adds](#what-your-own-installation-adds).

> **The showcase is fictional.** It exists only to show what fluxrig can do,
> and nobody uses it for real payments. No money moves, and no bank, card
> network or issuer takes part. The Bitcoin transactions and the price are
> real public data. The payment switch, the ISO 8583 messages, the settlement
> in US dollars and the issuer that approves or declines are a simulation
> built on that data. A result in the showcase says nothing about a real
> payment or about Bitcoin.

In the scenario, a simulated payment switch settles each new transaction of
the public Bitcoin network in US dollars. One scenario and one spec make the
whole flow. Studio draws the
topology from the scenario and names every field of every message from the
spec.

## What runs

<LikeC4 project="showcase" view="index" height={520} />

`fluxrig scenario viz` generates this topology from
[`examples/showcase/scenarios/showcase.yaml`](https://github.com/jaab-tech/fluxrig-ent/blob/main/examples/showcase/scenarios/showcase.yaml),
the scenario that the demo runs. Click a Rack to see its gears, and a
gear to open its configuration.

- **The source.** A gear reads the newest transactions of the Bitcoin mempool
  from the public API of [mempool.space](https://mempool.space/docs/api), and
  the price of one bitcoin in US dollars.
- **The switch.** The `rack-switch` Rack makes an ISO 8583 0200 settlement
  instruction from each new transaction. DE 4 holds its value in US dollars.
  DE 48 holds the facts of the transaction in parts: the fee, the value in
  satoshis, the price and the reference on the network.
- **The issuer.** The `rack-issuer` Rack receives the instruction over one TCP
  connection. It plays a second party of a payment network, and no real
  issuer stands behind it. Its responder approves a
  transaction up to 10,000.00 US dollars. It declines a transaction above
  that limit with response code 61.

The account number in each message is a test number.

## Sign in

1. Open [demo.fluxrig.org](https://demo.fluxrig.org).
2. Type your email address and ask for a sign-in link. Then open the link
   in the email. If the page shows a Google button, you can continue with
   Google instead.
3. Accept the agreement. The
   [privacy page](https://demo.fluxrig.org/showcase/privacy) has the details.

The session lasts 8 hours and can only read. Studio shows a **Read only**
badge in its header. You see no write controls, and the Mixer refuses every
write from a read session.

## What to look at

The start page of the demo gives five steps. Each step opens a part of
Studio.

### Watch it run

The topology shows each gear of the scenario with its live rate. Each Rack is
a frame around its gears.

### Read a message

The traffic view lists the instructions and the decisions as they cross the
codecs. Open one message to see each field with its name, its value and its
meaning, as the spec gives them. DE 48 shows each part with its position in
the field.

The instruction shows the account number masked, because the spec marks it
sensitive. The decision shows it clear, so you also see a whole message. The
Mixer keeps a masked copy of each message for one hour, so the list is not
empty when you open it.

Each message has its own page. The page shows each port that saw the
message, on either Rack, and the path of the message, hop by hop.

### Decode a message of your own

The demo has a decoder, on the Decode screen. The decoder is part of
fluxrig Cloud, the service that JAAB hosts. The fluxrig Studio that you
install does not include it.

The decoder reads one ISO 8583 message that you paste, or one of its sample
messages. Paste the message as text, hex, base64, JSON fields, or a hexdump
as Wireshark, `tshark -x`, `xxd`, `hexdump`, `od` or `tcpdump -X` write it.
The decoder recognises a captured packet (Ethernet, IP, TCP or UDP) and reads
its payload. It also finds a length prefix or a TPDU in front of the message.
A frame can be up to 16 KiB. A paste can be up to 64 KiB, and a hexdump
takes about five characters for each byte, so a hexdump can show a frame of
about 13 KiB.

By default the decoder finds the spec. It tries the latest version of each
ISO 8583 spec of the store, and keeps the spec that reads the whole message
with the fewest rules broken. When no spec reads all of it, the decoder keeps
the spec that reads the most. **Specs tried** shows how far each spec read. You can also choose the
spec, and a message written as JSON needs one.

The result shows each field with its name and its meaning from the spec,
where each element sits in the bytes, and the rules of the spec that the
message breaks.

When no spec reads the whole message, the decoder still shows the header, the
MTI, the bitmaps and the fields that the bitmaps mark. It also reads the value
of each field with the generic layout of ISO 8583:1987. That read is a best
effort, and the screen marks it as one. Each network sets the length and the
encoding of its fields. A field that a network sets another way gives a wrong
value, for that field and for each field after it.

The samples are the 23 frames of the test data of
[moov-io/iso8583](https://github.com/moov-io/iso8583), under Apache-2.0, at a
fixed commit. Each sample links to its file at that commit.

The Mixer reads the message in memory and keeps nothing of it. Each session
can decode 2 messages a second. **Copy a link** puts the message in the
fragment of the link, which a browser does not send to a server. Do not paste
real card data.

### Read the two documents

The spec gives every field its name, its meaning and its rule. Its protocol
reference is a document that you can read in the browser. The scenario places
each gear and each wire. Studio keeps each earlier version of both, and
compares two versions.

### Read the other examples

The demo also holds the example scenarios and specs of fluxrig, for
example the scenario of
[Building a multi-region payment switch](./payment_switch_conductor.md). Only
the Bitcoin scenario runs. You can read each example, and each version of it.

The page of a scenario has two views: **Document** and **Topology**. The
Topology view draws the design of the version that you select, with its
Racks, its gears and its wires. A version does not have to run for Studio to
draw it. The drawing shows no live state: the rates and the taps are on the
Topology screen, for the scenario that runs.

## What your own installation adds

The demo gives each visitor a read session. In your own installation, a
session from the API token of the Mixer can also write. There, fluxrig Studio
does these things, which the demo does not let you do:

| Screen | What a write session does |
|:---|:---|
| Topology | Pauses, resumes or restarts a gear, and injects a message into one of its input ports. Approves, suspends or removes a Rack, sets its log level, or shuts it down |
| Traffic | Opens a tap on a port. On a Rack with `rack.tap.allow_clear = true`, it sees clear values |
| Taps | Closes the part of a tap that viewers hold |
| Scenarios | Edits the YAML of a scenario, with the checks of the Mixer, edits its test cases, and activates a version. Retires a version or restores it |
| Specs | Edits the YAML of a spec, and retires a version or restores it |
| Runs | Starts a run of a test case, follows its rates and opens its result |
| Audit | Reads the audit trail and checks its chain |

The audit trail records each of these actions with the session that made it.
[Acting on a deployment](../enterprise/studio.md#acting-on-a-deployment)
tells what each action on a running deployment does.

The [fluxrig Studio](../enterprise/studio.md) page tells how to start it, and
[The read session](../enterprise/studio.md#the-read-session) tells what a read
session cannot do.

## Run it yourself

The spec, the scenario and a test of the showcase are in
[`examples/showcase`](https://github.com/jaab-tech/fluxrig-ent/tree/main/examples/showcase)
of the fluxrig-ent repository. Its README tells what to change before you run
them on your own Racks.

The issuer uses `sim_responder`, a commercial gear. The
[licence](../enterprise/licensing.md) lets you use it free for any use that is
not production.

To start with fluxrig on your machine, run the
[quickstart](./quickstart.md). To build a switch of your own, follow
[Building a multi-region payment switch](./payment_switch_conductor.md).
