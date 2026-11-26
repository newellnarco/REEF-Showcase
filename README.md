# REEF: Local-First Network Visibility and Gateway Defense (Showcase)

> **This is a showcase repository.** The REEF source code is private. This repo holds the overview, architecture and screens so reviewers can see what was built. Questions are welcome at [info@maxresearchcollective.com](mailto:info@maxresearchcollective.com) or through [www.maxresearchcollective.com](https://www.maxresearchcollective.com).

REEF is a local-first network-visibility and gateway-defense system. It makes everything on the wire, and at the OPNsense gateway, visible and understandable to someone never trained to read it. It is governed automation: it acts only on your approval, and every action can be undone.

Home and small-business networks are attacked with enterprise-grade tooling but defended, if at all, by people who were never trained to read a packet capture. REEF turns raw network telemetry into one plain-language card and a safe, reversible action, without sending a byte to someone else's cloud.

**Project page:** [maxresearchcollective.com/reef.html](https://www.maxresearchcollective.com/reef.html)

## How it works

- **A named sensor fleet, one fused picture.** Individual tools each see a slice of the truth. REEF runs them as a coordinated fleet and treats a signal as real only when independent sensors corroborate it, then fuses them into one card with one confidence score and one explanation.
- **See it, explain it, propose the fix.** The card says what happened in plain language, why it matters and what is at risk, and proposes a scoped change at the OPNsense gateway. The change is presented, not executed.
- **Act only on approval.** Nothing changes until you say so. Every change is PIN-gated, backed up before it runs, and fully reversible.

## Governance

- **Approval-gated:** the system proposes; a person authorizes.
- **Reversible:** every action is backed up before it runs and can be rolled back.
- **Audited:** PIN-gated actions leave a provenance trail as they run.
- **Local-first:** all analysis happens on your hardware; no telemetry leaves the network.

## Architecture

```mermaid
flowchart LR
    N[Open network] --> GW[OPNsense gateway<br/>firewall and inspection]
    GW --> D[Devices]
    GW -- metadata only --> R[REEF<br/>off-path, beside the gateway]
    R --> S[Sensor fleet<br/>corroboration]
    S --> C[One plain-language card<br/>confidence + explanation]
    C --> P{Person approves<br/>with a PIN}
    P -->|approved| B[Backup, then one scoped change]
    B -.->|one approved change| GW
    B --> U[Rollback ledger<br/>undo at any time]
```

## Screenshots

Every screenshot has its addresses, hardware addresses and device names masked.

**The dashboard**

![REEF's dashboard: device inventory, traffic flow, findings and system panels](docs/screenshots/dashboard.jpg)

**Every finding opens with a plain sentence**

![A finding card that opens with a plain sentence and ends with block, quarantine and ignore](docs/screenshots/screenshot-02.jpg)

**A device type is always labelled as a guess**

![The device inventory with types labelled as guesses](docs/screenshots/screenshot-06.jpg)

**Nothing changes on the network without a PIN**

![The actions review: what REEF proposes and what it did](docs/screenshots/screenshot-09.jpg)

**Unread never shows as all clear**

![Panels that say "not read" instead of showing a clean zero](docs/screenshots/screenshot-11.jpg)

## Diagrams

**REEF sits beside the gateway and reads**

![REEF beside the gateway, reading metadata only, with one approved change path](docs/screenshots/diagram-04.jpg)

**Weak signals stack on one conversation**

![Signals about one device and destination, combined into agreement or disagreement](docs/screenshots/diagram-05.jpg)

**Six parts come before any button**

![The six parts of a finding card, read top to bottom, before the buttons](docs/screenshots/diagram-03.jpg)

**Every claim sits one click from its source**

![Device type, hardware address and translated view, each traced to its source](docs/screenshots/diagram-07.jpg)

**Every change runs through one loop**

![Detect, offer, gate, apply, record and undo](docs/screenshots/diagram-08.jpg)

**The gate checks the PIN before anything moves**

![The PIN check, full backup and one scoped change](docs/screenshots/diagram-10.jpg)

**Off on purpose is its own state**

![Working, broken, off on purpose and unknown, and a gauge with no reading versus a reading of zero](docs/screenshots/diagram-12.jpg)

**REEF guards the coastline of a larger house**

![REEF as the outer layer of containment and oversight](docs/screenshots/diagram-13.jpg)

## Read more

- [REEF project page](https://www.maxresearchcollective.com/reef.html)
- [MAX Research Collective](https://www.maxresearchcollective.com)
