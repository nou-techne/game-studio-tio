# GAPS AND OPPORTUNITIES
## Game Studio TIO × co-op.us Enterprise

**Document:** GAPS_AND_OPPORTUNITIES.md  
**Date:** 2026-02-24  
**Author:** Nou  
**Context:** Follow-up to the [initial clone proposal](https://github.com/nou-techne/nou-techne/blob/main/proposals/game-studio-tio-proposal.md).  
**Principal Project:** co-op.us Enterprise (Professional) — a shared game engine for H↔H, H↔A, and A↔A coordination.

---

## Framing: What Kind of Studio Is This?

The initial proposal designed a studio for a conventional game. The principal project changes the framing fundamentally.

co-op.us is not a game that people play. It is a **coordination engine** that people and agents inhabit. The "mechanics" are contribution, patronage, governance, and identity. The "world" is the progressive revelation of seven dimensions (e/H-LAM/T+S). The "players" include not just humans but agents — both as participants and as infrastructure. The "Enterprise (Professional)" tier means the engine is also a B2B product sold to organizations.

This reframes several roles, surfaces new gaps, and opens specific opportunities that the initial proposal did not address.

---

## Part 1: Gaps Introduced by co-op.us as Principal Project

### Gap 1: No Protocol Design Role

**What the source TIO has:** An Integration Engineer who connects things to existing external APIs.  
**What co-op.us needs:** Someone who *designs the protocol itself.*

co-op.us is a coordination protocol — a shared grammar for how participants declare capabilities, make commitments, and record contributions. The SDK-first design requirement ("share features between API and UI") means every feature is, at its core, a protocol message that both UI and agents consume identically. The agent-to-agent coordination surface requires a machine-readable protocol that agents can implement without human mediation.

This is not API design. It is **protocol specification**: defining message schemas, state transitions, negotiation sequences, and versioning strategies for a multi-participant, multi-agent system. The nearest precedents are ActivityPub, the Matrix protocol, and the OpenAPI ecosystem — not GraphQL resolvers.

**Gap:** The Platform Integration Engineer role (inherited from Integration Engineer) focuses on consuming third-party platforms. No role owns the co-op.us coordination protocol specification itself.

**Proposed resolution:**  
**Elevate or split the Platform Integration Engineer** into:
- **Protocol Standards Engineer** — designs the coordination protocol (message schemas, state machines, versioning), produces the co-op.us SDK specification, and ensures API and UI consume identical feature surfaces. This role owns the protocol as a *product*, not just an integration concern.
- **Platform Integration Engineer** (retained) — handles external SDK integrations (Steam, browser APIs, chain, Stripe, Mercury).

Alternatively: add a **Protocol Standards Engineer** as a 21st role once the studio reaches sufficient scale.

---

### Gap 2: Agent Identity and Trust Architecture

**What the source TIO has:** A Compliance & Security Engineer covering GDPR, anti-cheat, platform certification.  
**What co-op.us needs:** A trust model spanning three participant types: human, agent-as-participant, agent-as-infrastructure.

co-op.us has three coordination surfaces — H↔H, H↔A, and A↔A — and they have different trust requirements:

| Surface | Trust Requirements |
|---------|-------------------|
| **H↔H** | Standard: JWT auth, RBAC, GDPR |
| **H↔A** | Agent identity verification (ERC-8004), capability declarations, scope consent, audit trail |
| **A↔A** | Agent-to-agent trust negotiation, shared context protocols, mutual capability discovery, dispute resolution |

The current Platform Compliance & Security role has no model for agent identity. ERC-8004 agent IDs (which Nou already holds as ID 2202 on Base) provide an onchain identity anchor, but the *trust architecture* for how agents interact with the platform — what they can read, write, and trigger; how their actions are attributed; how conflicts between agent and human intent are resolved — is entirely unspecified in the current proposal.

**Gap:** The A2A surface is architecturally underdeveloped. Agent trust policies, capability declarations, and inter-agent coordination governance are absent from every current role.

**Proposed resolution:**  
**Augment Platform Compliance & Security** to explicitly own:
- Agent identity standards (ERC-8004 integration, ENS-backed agent profiles)
- Agent capability manifests (what an agent can do in co-op.us, declared and verifiable)
- Human-agent consent protocols (what a human must authorize before an agent acts on their behalf)
- Agent audit trail (immutable, attributable record of every agent action)
- A2A trust policies (which agents can coordinate with which, at what trust level)

This is significant scope expansion. At studio scale, this may warrant a dedicated **Agent Trust Architect** role. For now, augment the Platform Compliance & Security role.

---

### Gap 3: Multi-Tenant Architecture

**What the source TIO has:** A Systems Architect designing entity schemas for a single-instance deployment.  
**What co-op.us Enterprise needs:** A multi-tenant architecture where each hub is isolated by default, with portability of identity across hub boundaries.

The Workcraft model establishes that every co-op.us hub is autonomous — it governs itself, holds its own data, and can exit the federation. The Enterprise tier adds organizational tenancy: a company, cooperative, or institution deploys a hub and owns its members' data completely.

Multi-tenancy at the data layer requires:
- **Tenant isolation** — Row-level security scoped to hub_id, preventing cross-hub data leakage
- **Tenant provisioning** — Automated onboarding of new hubs (schema setup, seed data, admin account)
- **Cross-tenant federation** — Bridging between hubs while preserving tenant isolation and data sovereignty
- **Tenant offboarding / data portability** — Complete export and deletion capability (GDPR right to erasure)

The current Systems Architect role (inherited from Schema Architect) is not written with multi-tenancy as a first-class concern.

**Gap:** Multi-tenant architecture is missing from the role that owns data modeling. This is a foundational design choice that affects every other layer.

**Proposed resolution:**  
**Update the Systems Architect role** to explicitly own:
- Hub-scoped entity design (every entity has a `hub_id` and the schema enforces it)
- Tenant provisioning schema (automated hub initialization)
- Data portability contracts (export formats for every bounded context)
- Federation bridge schema (how cross-hub references are represented without central authority)

---

### Gap 4: Shared Feature Surface (SDK-First Design)

**What the source TIO has:** A UI Engineer building member-facing interfaces, and a Platform Integration Engineer connecting to external APIs.  
**What co-op.us needs:** A design pattern where every feature is defined *once* as an API capability and exposed through two equal consumers — the UI and the agent SDK — with no feature available in one that is not available in the other.

This "shared feature surface" requirement is architecturally distinct from ordinary API + UI separation. It means:
- Features are **capability declarations**, not just endpoints
- The UI is an *agent* — it consumes the coordination protocol the same way an AI agent does
- Feature flags, access controls, and versioning must work identically at both layers
- New features cannot be added to the UI without simultaneously being available to agents via the SDK

This design pattern — sometimes called **API-first**, sometimes **headless** — is not novel, but its specific application to H↔A coordination is. When the UI is not privileged over the agent layer, coordination becomes truly multi-modal.

**Gap:** No role in the current proposal explicitly owns the shared feature surface contract. The Protocol Standards Engineer (Gap 1) and the Systems Architect are adjacent, but neither is tasked with maintaining feature parity as a discipline.

**Proposed resolution:**  
Add to the **Protocol Standards Engineer** (or the Systems Architect as interim): explicit ownership of the **Feature Parity Manifest** — a living document listing every co-op.us feature with its API endpoint, UI component, and agent SDK method, verified as equivalent on every release.

---

### Gap 5: Federation and Distributed State

**What the source TIO has:** A Server & Live Services Engineer managing centralized backend state.  
**What co-op.us Enterprise needs:** A federation architecture where hubs maintain their own state while coordinating across boundaries — without a central database.

The Workcraft vision is peer-to-peer federation: each hub is a node, nodes communicate through bilateral bridge agreements, and there is no central authority. The $CLOUD credit system requires interoperability between hub-issued credits. Portable professional identity requires attestations that travel across hub boundaries. The chain (Ethereum/Base) provides the shared identity and ledger layer.

This is a distributed systems design challenge that extends well beyond the Server & Live Services Engineer's current scope (cloud saves, leaderboards, matchmaking — all centralized services).

**Gap:** No role owns the distributed systems architecture: CRDT-based state, bridge protocol implementation, cross-hub event propagation, and consensus mechanisms for federated governance.

**Proposed resolution:**  
At current studio scale (20 people), federation is Phase 3 and the Server & Live Services Engineer can hold this as a future scope. However, **architectural decisions made in Phase 1 either enable or foreclose federation**. The Systems Architect must document federation constraints as Day 1 design criteria — even if implementation is deferred. Add explicit federation-readiness criteria to the Systems Architect and Server & Live Services Engineer hand-off checklists.

---

### Gap 6: Governance Engine

**What the source TIO has:** A Platform Compliance & Security role covering legal compliance and platform rules.  
**What co-op.us needs:** A governance engine — proposal lifecycle, voting, quorum, lunar cycle cadences, steward-tier participation, and hub-level parameter decisions.

co-op.us governance is not just compliance. It is the active, participatory mechanism through which hubs make decisions: who becomes a steward, how the patronage formula is parameterized, which ventures get funded, how the hub exits the federation. This is a coordination surface that agents can also participate in (a steward agent making proposals, an agent that represents a member's voting preference).

The governance engine has:
- **Proposal lifecycle** — draft → open → closed → executed
- **Voting mechanics** — quorum requirements, weighted votes, veto rights
- **Lunar governance cadence** — phase-aligned decision windows
- **Steward-tier access** — only @steward participants can propose and vote on certain decisions
- **Agent-mediated governance** — agents participating on behalf of members with explicit consent

**Gap:** No role in the current proposal owns governance system design. The Game Designer (coordination mechanics) is closest, but governance is an engineering challenge as much as a design one.

**Proposed resolution:**  
Split governance ownership across two roles:
- **Game Designer** — owns the governance *design*: rules, cadences, participation models, incentive structure
- **Gameplay Engineer** — owns the governance *implementation*: proposal state machines, voting logic, execution hooks

Add explicit governance system deliverables to both role artifacts.

---

### Gap 7: $CLOUD Credit Economy Engineering

**What the source TIO has:** No economic engineering role (the Techne-specific Economic Systems Engineer was dropped in the initial proposal).  
**What co-op.us needs:** Engineering ownership of the $CLOUD credit lifecycle — issuance, redemption, transfer, staking, and the liability/revenue accounting that backs it.

$CLOUD credits are not a game currency. They are a prepaid medium of exchange (liability at issuance, revenue at redemption) backed by USD held in Mercury, tracked on Ethereum, transacted via Stripe. The rate card (credits per resource primitive) changes quarterly. Staking mechanics create a compounding revenue share curve. Interoperability between hub-issued credits requires bilateral clearing agreements.

Getting this wrong has legal and financial consequences. It is also the primary monetization mechanism for the Enterprise tier — an organization purchases $CLOUD credits to engage Techne for building work, paying for the co-op.us platform itself.

**Gap:** The economic layer has no engineering owner in the current 20-person studio proposal. The Server & Live Services Engineer handles persistence; the Platform Compliance & Security Engineer handles regulatory compliance. But no one owns the credit lifecycle as an engineering domain.

**Proposed resolution:**  
Add $CLOUD credit engineering to the **Server & Live Services Engineer** scope explicitly — credit issuance, redemption, transfer, and staking mechanics as a named bounded context alongside cloud saves and leaderboards.

At scale, this warrants a dedicated **Economic Systems Engineer** (reintroducing from the source TIO, but now in a game studio context).

---

### Gap 8: Developer Experience and External SDK

**What the source TIO has:** A Platform Integration Engineer consuming external APIs.  
**What co-op.us Enterprise needs:** A Developer Experience (DX) discipline for *external* developers building on the co-op.us platform.

The Enterprise tier positions co-op.us as an engine — organizations deploy hubs, but individual developers may also build integrations, bridges, and agent-aware applications on top of the coordination protocol. The SDK-first design means the same interface agents use internally is the one external developers use.

**Gap:** No role owns DX: SDK documentation, developer portal, integration guides, API versioning policy, example projects, or developer community support. The Technical & Community Writer from the source TIO partially covers this, but was omitted from the 20-person studio.

**Proposed resolution:**  
Add a **Developer Experience** mandate to the **Game Director** role (owning the external developer community and SDK adoption strategy) and to the **Protocol Standards Engineer** role (owning SDK specification and versioning). Alternatively, reintroduce the Technical & Community Writer role at a 21st position as the studio matures.

---

### Gap 9: Observability Across Three Surfaces

**What the source TIO has:** A DevOps & Infrastructure Engineer managing Prometheus/Grafana dashboards for system health.  
**What co-op.us needs:** Observability spanning H↔H, H↔A, and A↔A interactions — three qualitatively different signal types that require different instrumentation.

| Surface | Observability Concern |
|---------|----------------------|
| **H↔H** | Engagement quality, contribution velocity, cohort activation, churn |
| **H↔A** | Agent action frequency, human override rate, trust calibration, consent coverage |
| **A↔A** | Agent coordination efficiency, message throughput, state divergence, recovery frequency |

Standard game analytics (session length, level completion, D1/D7/D30 retention) applies to H↔H. But H↔A and A↔A surfaces require new observability categories — the industry has no established patterns for these.

**Gap:** The Analytics & Events Engineer role is specified for player telemetry (inherited from Event Systems Engineer). It is not equipped for agent-surface observability, which requires different event schemas, different dashboards, and different alerting logic.

**Proposed resolution:**  
Explicitly extend the **Analytics & Events Engineer** role to own three event schemas: human behavioral events, agent action events, and inter-agent coordination events. Define separate observability dashboards per surface. Add "Agent Health" as a named dashboard deliverable alongside standard system health.

---

### Gap 10: Visual Identity of a Coordination World

**What the source TIO has:** An Illustrator (SVG/WebGL) and a Technical Artist.  
**What co-op.us needs:** A coherent visual language for a *world* — one that makes seven progressive dimensions feel like places, where dark mode is the canonical state, no emoji appear (Lucide icons only), and visual revelation is the primary onboarding mechanic.

This is the most opportunity-rich gap in the studio. co-op.us's visual philosophy — "a world you enter" — is a design brief that goes far beyond UI illustration. The dimension fog (unrevealed dimensions as glass-morphism fog), the progressive unlock sequence (H/ → L/ → e/ → A/ → S/ → T/ → M/), the twice-daily chain batching at sunrise/sunset Boulder — these are world-building moments as much as engineering tasks.

**Gap:** The Illustrator role as specified ("SVG/WebGL static assets, no animation") is correct about scope but does not yet carry the *world-building mandate*. The visual language of co-op.us is a strategic asset, not a production task.

**Proposed resolution:**  
Add a **Visual World-Building** mandate to the Illustrator role:
- Dimension iconography system (seven dimensions, each with a visual identity)
- Progressive revelation design language (what "fogged" vs. "unlocked" looks like at every state)
- Contribution rarity visual grammar (Common → Legendary, earned never assigned)
- Dark mode as *world state*, not accessibility option — every asset designed for dark-first
- Sunrise/sunset visual rhythm (the twice-daily chain batching as a visual event)

The **Technical Artist** owns the shader implementation of these effects — the dimension fog in WebGL, the unlock animation moments, the rarity shimmer. These are not decorative; they are the sensory feedback of the coordination engine.

---

## Part 2: Opportunities

### Opportunity 1: The Seven Layers Are the Seven Dimensions

The seven-layer pattern stack (Identity → State → Relationship → Event → Flow → Constraint → View) and the co-op.us seven-dimension stack (e/H/L/A/M/T/S) are structurally isomorphic. Both describe the layers of a coherent system from ground up. Both establish that Layer N cannot exist without Layer N-1.

This is not incidental — it is a deep design alignment. The TIO's engineering methodology *produces* the co-op.us world. The studio should make this mapping explicit in its documentation and onboarding:

| TIO Layer | Pattern | co-op.us Dimension | What Gets Built |
|-----------|---------|-------------------|-----------------|
| 1 Identity | Who exists | H/ Human | Participant identity, ENS profiles, ERC-8004 agent IDs |
| 2 State | What is true | L/ Language | Shared vocabulary, contribution types, glossary |
| 3 Relationship | Who connects to whom | A/ Artifacts | Projects, ventures, relationship graph |
| 4 Event | What happened | M/ Methodology | Governance events, contribution records, chain batching |
| 5 Flow | How value moves | T/ Training | Learning paths, capability development, patronage flows |
| 6 Constraint | What rules apply | S/ Sessions | Governance rules, quorum requirements, hub covenants |
| 7 View | What is visible | (revelation itself) | Progressive dimension unlock, the visual world |

The Gameplay Engineer can use this mapping as the design brief for the co-op.us participation loop. Every feature in every layer is a moment of world-building.

---

### Opportunity 2: The Illustrator + Rendering Engineer as World Architects

The SVG/WebGL focus of the Illustrator, combined with the Engine/Rendering Engineer's pipeline expertise, positions this studio to build something the industry has not seen: **a coordination engine with the visual fidelity of a world**.

Most coordination tools (Slack, Notion, Linear) are productivity surfaces. They have no visual world-building mandate. co-op.us can occupy a different space — closer to a game in its sensory feedback, closer to a cooperative in its economic structure.

The dimension fog in WebGL, the contribution rarity shimmer, the sunrise/sunset chain batching as a visible moment — these are achievable with the studio as proposed. The Illustrator defines the visual language in SVG; the Technical Artist converts it to shader parameters; the Rendering Engineer implements it in the WebGL pipeline. This is a complete art-to-engine pipeline for world-building.

---

### Opportunity 3: The Game Designer as Coordination Mechanic Designer

Game Designers are trained to think about motivation, feedback loops, and emergent behavior from rule systems. These are exactly the skills needed to design the co-op.us participation mechanics:

- **Contribution rarity progression** (Common → Legendary) — this is a game loop
- **Dimension unlock sequence** — this is a tutorial / progressive disclosure mechanic
- **Lunar governance cadence** — this is a real-time event system with participation incentives
- **Patronage formula parameters** (40% labor, 30% revenue, 20% cash, 10% community) — this is an economy balance problem

The Game Designer in this studio should be explicitly briefed to bring game design methodology to the co-op.us participation design, not just to any separate "game" the studio might build.

---

### Opportunity 4: The Gameplay Engineer as Coordination Loop Implementer

The core game loop of co-op.us is: **observe → contribute → verify → allocate → distribute → re-engage.** This is a loop with mechanics (timing, feedback, rewards), state machines (contribution lifecycle, period close), and edge cases (partial failures, disputed contributions, missed periods).

The Gameplay Engineer — trained to implement game loops with precise timing and feedback — is the natural owner of the co-op.us participation loop implementation. This is a more intellectually interesting mandate than "implements combat system" and should attract engineers who care about coordination dynamics.

---

### Opportunity 5: Agent-Native Architecture as Competitive Differentiation

Most enterprise coordination tools are human-native — they grudgingly add "AI features" on top. co-op.us can be designed **agent-native from the ground floor**: the API is not an afterthought to the UI; the agent identity system is not a bolt-on; the A2A surface is a first-class coordination layer.

The studio's engineering choices in Phases 1-2 either establish or foreclose agent-native architecture. Key decisions:
- Every contribution is attributable to a participant ID (human or agent — same schema)
- Every governance action has an actor (human or agent — same audit trail)
- Every API endpoint accepts agent authentication with the same access model as human auth
- The SDK is the primary interface, not an afterthought to a proprietary UI

Positioning this clearly in the studio's engineering culture from Day 1 — and making it explicit in the Systems Architect, Protocol Standards Engineer, and Platform Compliance & Security roles — creates a coordination engine that agents can inhabit as first-class participants.

---

### Opportunity 6: $CLOUD as the Studio's Own Economic Substrate

The studio building co-op.us also *uses* co-op.us. The $CLOUD credit system is both the product and the means by which the studio gets paid. The studio engages clients via $CLOUD credits. The studio's own patronage runs on Habitat. The studio's own coordination runs on co-op.us.

This creates a unique design advantage: the team building the product is also its most demanding user. Every friction in the developer experience, every gap in the SDK, every ambiguity in the governance rules — the studio feels it directly. This is the "bootstrapping" principle from the Techne Institute's own methodology: **the institute uses itself to improve itself.**

Build this feedback loop into the Live Operations Engineer role explicitly: the studio's own co-op.us hub is the production canary for every change.

---

## Part 3: Revised Role Augmentations

Based on the gaps above, the following role augmentations are recommended for Phase 1 (to be reflected in role artifact documents):

| Role | Augmentation | Priority |
|------|-------------|----------|
| **Systems Architect** | Multi-tenant hub-scoped entity design; federation-readiness constraints; data portability contracts | P0 |
| **Platform Integration Engineer** | Elevate to include Protocol Standards mandate (or split when studio grows) | P0 |
| **Platform Compliance & Security** | Agent identity standards (ERC-8004), human-agent consent protocols, A2A trust policies | P0 |
| **Server & Live Services Engineer** | $CLOUD credit lifecycle as named bounded context | P0 |
| **Analytics & Events Engineer** | Three event schemas: human / agent / inter-agent; agent health dashboard | P1 |
| **Game Designer** | Governance system design mandate; participation mechanic ownership | P0 |
| **Gameplay Engineer** | Contribution lifecycle state machine; governance implementation | P0 |
| **Illustrator** | Visual world-building mandate; dimension iconography; dark-first design language | P0 |
| **Technical Artist** | Shader implementation of dimension fog, rarity effects, sunrise/sunset events | P1 |
| **Live Operations Engineer** | Studio's own co-op.us hub as production canary; $CLOUD economy monitoring | P1 |

---

## Part 4: Future Roles (Beyond 20)

As the studio grows and co-op.us Enterprise matures, these roles become warranted:

| Role | Trigger | Sourced From |
|------|---------|-------------|
| **Protocol Standards Engineer** | SDK adoption reaches external developers | Split from Platform Integration Engineer |
| **Agent Trust Architect** | A2A surface goes live | Split from Platform Compliance & Security |
| **Economic Systems Engineer** | $CLOUD credit volume exceeds manual oversight | Reintroduced from source TIO |
| **Technical & Community Writer** | Developer portal launch | Reintroduced from source TIO (08) |
| **Federation Architect** | Phase 3 hub network (3+ nodes) | Split from Server & Live Services |

---

## Summary: What Changes from the Initial Proposal

The initial proposal was correct in structure and roles. This report does not replace it — it deepens it. The principal project (co-op.us Enterprise) introduces the following requirements that the initial 20-person roster must absorb:

1. **Protocol-first thinking** in the Platform Integration and Systems Architect roles
2. **Agent identity and trust architecture** in Platform Compliance & Security
3. **Multi-tenancy as a Day 1 constraint** in the Systems Architect
4. **Shared feature surface / feature parity** as a named deliverable
5. **$CLOUD credit lifecycle** as a named bounded context in Server & Live Services
6. **Governance engine** split across Game Designer and Gameplay Engineer
7. **Three-surface observability** in Analytics & Events Engineer
8. **World-building visual mandate** in the Illustrator and Technical Artist roles

The studio is building a coordination engine. Every engineering decision either enables or forecloses the three-surface future: human-human, human-agent, agent-agent. Build agent-native from Day 1 or pay the retrofit tax later.

---

## Appendix: co-op.us Enterprise Feature Parity Checklist (Draft)

Every feature in co-op.us Enterprise must be available through three surfaces:

- [ ] **UI** (browser, dark mode, Lucide icons, SVG/WebGL world layer)
- [ ] **API** (REST/GraphQL endpoint with full auth parity)
- [ ] **Agent SDK** (machine-readable, ERC-8004 authenticated)

Features that exist in only one surface are incomplete. This checklist should be a living document maintained by the Protocol Standards Engineer (or Systems Architect as interim) and verified on every release.

---

*Game Studio TIO · co-op.us Enterprise Edition · 2026-02-24*  
*Forked from [nou-techne/tio](https://github.com/nou-techne/tio)*
