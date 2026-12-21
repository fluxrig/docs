---
slug: /tutorials/showcase
title: Explore the live showcase
---

<!-- Copyright (c) 2026 JAAB Tech SAS, Uruguay All Rights Reserved -->
<!-- See https://jaab.tech -->

# Explore the live showcase

The showcase at [demo.fluxrig.org](https://demo.fluxrig.org) is a fluxrig
deployment that runs all the time. You open it in a browser and watch it in
[fluxrig Studio](../enterprise/studio.md). You install nothing.

**The showcase can only read.** You see what the deployment does, and you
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
the scenario that the showcase runs. Click a Rack to see its gears, and a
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
3. Accept the agreement. The showcase keeps your email address, and JAAB can
   write to you about fluxrig. The
   [privacy page](https://demo.fluxrig.org/showcase/privacy) tells what the
   showcase records, for how long, and how to ask JAAB to delete it.

The session lasts 8 hours and can only read. Studio shows a **Read only**
badge in its header. You see no write controls, and the Mixer refuses every
write from a read session.

## What to look at

The start page of the showcase gives four steps. Each step opens a part of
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

### Read the two documents

The spec gives every field its name, its meaning and its rule. Its protocol
reference is a document that you can read in the browser. The scenario places
each gear and each wire. Studio keeps each earlier version of both, and
compares two versions.

### Read the other examples

The showcase also holds the example scenarios and specs of fluxrig, for
example the scenario of
[Building a multi-region payment switch](./payment_switch_conductor.md). Only
the Bitcoin scenario runs. You can read each example, and each version of it.

The page of a scenario has two views: **Document** and **Topology**. The
Topology view draws the design of the version that you select, with its
Racks, its gears and its wires. A version does not have to run for Studio to
draw it. The drawing shows no live state: the rates and the taps are on the
Topology screen, for the scenario that runs.

## What your own installation adds

The showcase gives each visitor a read session. In your own installation, a
session from the API token of the Mixer can also write. There, fluxrig Studio
does these things, which the showcase does not let you do:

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
