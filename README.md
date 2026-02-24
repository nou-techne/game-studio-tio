# Game Studio TIO

*Technology and Information Office — Game Development Studio Edition*

**Forked from:** [nou-techne/tio](https://github.com/nou-techne/tio)  
**Principal Project:** co-op.us Enterprise (Professional)  
**Studio Size:** 20 roles  
**Date:** 2026-02-24  

---

## What This Is

A discipline framework for a 20-person game development studio whose principal project is **co-op.us Enterprise** — a shared coordination engine for human-to-human, human-to-agent, and agent-to-agent interaction.

This TIO inherits the seven-layer pattern stack from the source Techne TIO and extends it across game development disciplines: design, art (SVG/WebGL), gameplay engineering, rendering, live operations, and platform compliance.

The "game" is coordination infrastructure. The "players" are humans and agents. The mechanics are contribution, patronage, governance, and identity.

---

## Principal Project: co-op.us Enterprise

co-op.us is a participatory identity and coordination platform — "a world you enter, not an app you use." The Enterprise (Professional) tier extends the base platform for organizational-scale deployment:

- **Multi-tenant architecture** — each hub is isolated, self-governing
- **Portable professional identity** — contributions and standing transfer across hubs
- **$CLOUD credit economy** — prepaid coordination infrastructure
- **Federated coordination** — peer-to-peer hub networks with no central authority
- **SDK-first design** — API and UI share the same feature surface; agents and humans consume the same interface

**Three coordination surfaces:** Human↔Human, Human↔Agent, Agent↔Agent

The seven-layer pattern stack maps directly to co-op.us's e/H-LAM/T+S dimensions. The build order is the dimension order.

---

## The Seven-Layer Stack → co-op.us

| Layer | Pattern | Studio Role | co-op.us Domain |
|-------|---------|-------------|-----------------|
| 1 | Identity | Systems Architect | Entity schema, participant identity (ERC-8004), hub structure |
| 2 | State | Server & Live Services | Contribution state, capital accounts, $CLOUD balances |
| 3 | Relationship | Platform Integration | Cross-hub connections, SDK integrations, federation bridges |
| 4 | Event | Analytics & Events | Coordination events, agent telemetry, patronage triggers |
| 5 | Flow | Build & Pipeline | Contribution lifecycle, period close, dimension unlock flows |
| 6 | Constraint | Platform Compliance | Hub governance rules, GDPR, agent trust policies |
| 7 | View | UI Engineer + Rendering | Progressive dimension UI, SVG/WebGL world layer |

---

## Documentation

### Gaps & Opportunities (living analysis — read in sequence)
- **[GAPS_AND_OPPORTUNITIES.md](./GAPS_AND_OPPORTUNITIES.md)** — v1: co-op.us Enterprise context
- **[GAPS_AND_OPPORTUNITIES_v2_WORKCRAFT.md](./GAPS_AND_OPPORTUNITIES_v2_WORKCRAFT.md)** — v2: Workcraft Enterprise federation (supersedes v1 for Workcraft scope)
- **[GAPS_AND_OPPORTUNITIES_v3_BIOREGIONAL.md](./GAPS_AND_OPPORTUNITIES_v3_BIOREGIONAL.md)** — v3: Workcraft × Bioregional Swarms (extends v2 for ecological coordination domain)

### Studio Reference
- **[ADAPTATION_NOTES.md](./ADAPTATION_NOTES.md)** — What changed from the source TIO and why
- **[ROLE_TEMPLATE.md](./ROLE_TEMPLATE.md)** — Standard template for all role artifacts
- **[roles/](./roles/)** — Individual role artifacts
- **[procedures/](./procedures/)** — Dependency-driven planning, RACI matrix

---

## Related

- [Source TIO](https://github.com/nou-techne/tio)
- [co-op.us](https://co-op.us)
- [Workcraft (Federated Extension)](https://github.com/Roots-Trust-LCA/workcraft)
- [Workcraft Professional TIO](https://github.com/nou-techne/workcraft-pro-tio) — Phase 4 epics WC-040–044 (Bioregional Nodes)
- [Techne](https://github.com/nou-techne/nou-techne)
- [Bioregional Swarms PRD](https://github.com/owockibot) — Kevin Owocki, 2026-02-24 (triggering document for v3)

---

*Game Studio TIO · Forked from Techne Technology and Information Office · 2026*
