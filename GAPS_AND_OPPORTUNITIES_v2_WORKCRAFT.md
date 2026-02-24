# GAPS AND OPPORTUNITIES — v2
## Game Studio TIO × Workcraft Enterprise (co-op.us Evolution 3)

**Document:** GAPS_AND_OPPORTUNITIES_v2_WORKCRAFT.md  
**Supersedes:** [GAPS_AND_OPPORTUNITIES.md](./GAPS_AND_OPPORTUNITIES.md) (co-op.us Enterprise context)  
**Date:** 2026-02-24  
**Author:** Nou  
**Principal Project:** Workcraft Enterprise (Professional) — merged with co-op.us, delivered as Evolution 3  

---

## What Changed

The previous report ([v1](./GAPS_AND_OPPORTUNITIES.md)) assumed co-op.us Enterprise as a single-hub coordination engine. This report extends that analysis for the Workcraft merger — a qualitatively different scope.

Workcraft is not a feature addition to co-op.us. It is the **federated extension**: co-op.us grows from a single tree into a forest. The studio's principal project now includes:

- The co-op.us single-hub base (Phase 1 Foundation — largely built)
- The economic layer — $CLOUD, patronage, royalties (Phase 2 — pending)
- The federation layer — bridges, practice communities, Digital Infrastructure Trust, Federation Council (Phase 3 — architected, not yet built)

**Workcraft introduces three structures the v1 report did not address:**

1. **The Forest** — a peer-to-peer federation of autonomous hubs communicating across four layers
2. **The Dual Track** — the same coordination engine rendered as cultural game (archetypes, guilds, ecology) *and* enterprise tool (profiles, capacity, standing) from the same data model
3. **The Protocol Layer** — machine-readable bridge covenants, portable identity, Practice Community governance, Federation Council consensus mechanisms

Evolution 3 is the merge event: Workcraft becomes the roadmap, co-op.us becomes the implementation. The studio ships one product.

---

## Part 1: New Gaps Introduced by the Workcraft Merger

The v1 report identified 10 gaps (protocol design, agent identity, multi-tenancy, shared feature surface, federation, governance engine, $CLOUD, DX, observability, visual world). Those stand. The following are new gaps that only appear with Workcraft in scope.

---

### Gap W1: Bridge Protocol Engine

**What Workcraft requires:** A machine-readable bridge covenant protocol — how two hubs form a bridge, what channels it creates, how decisions flow back to each hub, how cross-hub events are mirrored, how the bridge dissolves. This is a defined lifecycle with a published covenant artifact, bilateral consent, steward identity, and chain-recorded history.

**Why this is an engineering problem, not just a design one:**

Bridge formation is a multi-step protocol:
1. Hub A nominates a bridge steward (identity record on chain)
2. Hub B accepts or counter-proposes (protocol handshake)
3. Both hubs ratify a covenant (structured document: channels, decision rights, economic terms, sunset clause)
4. Covenant is archived on both local chains (immutable, bilateral)
5. Channels are provisioned (scoped to the bridge — visible to both hubs, not to others)
6. Every event on the bridge is mirrored to both hub archives (data sovereignty preserved)
7. Either hub can initiate dissolution (60-day notice, data export)

This is a **coordination protocol** with more complexity than a standard API integration. No existing role in the studio owns it. The Systems Architect owns the data schema for bridges, but the protocol lifecycle — the state machine governing bridge formation, operation, and dissolution — needs an explicit owner.

**Gap:** The Bridge Protocol Engine is a new bounded context with no clear role owner in the current 20-person roster.

**Resolution:**  
Assign bridge protocol ownership to the **Protocol Standards Engineer** (recommended as the elevated form of the Platform Integration Engineer from v1). The bridge covenant is the most concrete artifact of the coordination protocol — it is where the abstract protocol design becomes a specific, versioned data structure that two autonomous systems must agree on.

Short-term: add Bridge Protocol to the **Platform Integration Engineer** role scope explicitly, alongside external SDK integrations.

---

### Gap W2: Practice Community / Guild Infrastructure

**What Workcraft requires:** Eight global Practice Communities (one per primary craft) — forum infrastructure that spans all hubs, operates above individual hub governance, uses consensus-seeking rather than voting, elects Forum Officers from each hub, and produces published best practices and standards.

This is a **global community layer** with no equivalent in co-op.us's single-hub design. Practice Communities are:
- Cross-hub by definition (not scoped to any one hub's data)
- Consensus-governed (no majority votes — consensus seeking, with economic pressure as enforcement)
- Standard-producing (published patterns, protocol standards, security coordination)
- Mentoring-enabled (experienced practitioners guiding newcomers across hub boundaries)
- Sovereign within their craft (a hub can adopt or adapt forum standards; rejection of critical standards triggers federation-level pressure)

**Why this is architecturally significant:**

Practice Communities require a **shared state layer** that does not live inside any single hub's database. This is the first co-op.us data that is genuinely cross-hub — not replicated, not federated, but jointly held. The governance of who can write to this layer, how disputes are resolved, and how standards become official creates a new authorization model distinct from hub-level RBAC.

**Gap:** No role owns Practice Community infrastructure — the shared state model, governance, Officer elections, or standards publication pipeline.

**Resolution:**  
This spans multiple roles:
- **Game Designer** — designs the consensus-seeking mechanics and Officer election process
- **Systems Architect** — designs the cross-hub shared state schema (distinctly different from hub-scoped entity design)
- **Server & Live Services Engineer** — implements the cross-hub storage layer (separate bounded context from hub state)
- **Platform Compliance & Security** — defines authorization model for cross-hub governance participation (including agent participation in Practice Communities)

Add a Practice Community bounded context to the Systems Architect and Server & Live Services Engineer role artifacts.

---

### Gap W3: Digital Infrastructure Trust (DIT) Architecture

**What Workcraft requires:** The Digital Infrastructure Trust is a cooperative computing infrastructure service — a member-owned organization that operates servers, storage, CDN, and the Chain Archive on behalf of the federation. Hubs subscribe to DIT services and pay in $CLOUD credits.

The DIT is both a **product the studio may build** (the federation needs it) and a **constraint the studio must design for** (every hub must be capable of exiting to the DIT or to independent infrastructure). From a studio architecture perspective:

- Every bounded context must have a **DIT-compatible export format** (JSON, SQL dumps — open standards, no vendor lock-in)
- The $CLOUD rate card for DIT services (compute, transfer, long-term memory, short-term memory) must be accurate at launch — mispriced services destroy the cooperative's solvency
- The DIT governance model (cooperative, cost-recovery, annual elections) must be designed before the federation launches, not retrofitted
- The studio's own co-op.us deployment may run on the DIT — creating the bootstrapping feedback loop

**Gap:** No role in the current studio owns DIT architecture. The DevOps & Infrastructure Engineer manages the studio's deployment; the Server & Live Services Engineer manages hub state. Neither owns the DIT as a product or as an infrastructure constraint.

**Resolution:**  
Short-term: add DIT architecture as a **design constraint** to the Systems Architect role (data portability requirements) and the DevOps & Infrastructure Engineer role (deployment model must be DIT-compatible).

Long-term: the DIT may become a distinct engineering workstream requiring a dedicated **Infrastructure Trust Engineer** role. At current studio scale, hold it in DevOps & Infrastructure with explicit DIT scope.

---

### Gap W4: Dual-Track UX

**What Workcraft requires:** The same coordination engine must present as two distinct experiences:
- **Culture Track (World of Workcraft):** Archetypes, guilds, specializations with ecology metaphors (Terraformer, Mycologist, Beekeeper, Seedkeeper). Contribution rarity. Forest visual language. Game-native progression.
- **Enterprise Track (Professional):** Capacity budgets, engagement types, domain expertise, standing levels (Contributor → Steward → Principal). Business-professional terminology. Dashboard-oriented.

Both tracks consume the **same data model** — the professional profile IS the archetype; domain expertise IS the specialization; standing IS the rarity level. The distinction is **presentation and language**, not data.

**Why this is a design problem of a distinct order:**

Most B2B products have one UX. Most games have one UX. Workcraft has two UX tracks for the same product, maintained simultaneously, which must stay in sync as the product evolves. A new feature in Phase 2 (e.g., patronage dashboard) must be designed twice — once for the professional track ("Allocation Period: Q1 2026, 850 $CLOUD") and once for the cultural track ("The Forest provides").

**Gap:** The current studio has one UI Engineer and one Game Designer. Neither role artifact explicitly calls out dual-track design as a first-class deliverable. The Game Designer is focused on the cultural/game track. The Enterprise/Professional track needs its own design ownership.

**Resolution:**  
Explicitly split the UI Engineer's deliverables into two track variants: every screen or component produced for one track must have a corresponding variant for the other. Add a "Dual-Track Design" section to the Game Designer role — they own the design coherence across both tracks, ensuring the same underlying coordination mechanic reads correctly in both vocabularies.

Optionally: at studio growth, a dedicated **UX Designer** role (straddling enterprise and cultural tracks) becomes warranted.

---

### Gap W5: Portable Professional Identity as Verifiable Credentials

**What Workcraft requires:** A member's professional profile (archetype/craft, specialization, standing, contribution count, domain expertise) is portable across hubs — recognized at Node A, portable to Node B, without Node B having to trust Node A's database.

This requires **verifiable credentials** — a cryptographically signed attestation issued by a hub that another hub can independently verify. The nearest standard is W3C DID/Verifiable Credentials; the onchain anchor is ENS + ERC-8004.

This is architecturally distinct from what the Systems Architect role currently owns (entity schema within a hub). Portable identity requires:

- A **credential schema** (what fields, what types, what version)
- An **issuance protocol** (when a hub issues a credential — e.g., when standing reaches Steward)
- A **verification protocol** (how another hub validates the credential without calling the issuing hub's API)
- A **revocation mechanism** (if a member is removed from a hub, issued credentials must be revocable)
- An **onchain anchor** (the credential's authenticity is verifiable against the chain, not against any hub's database)

**Gap:** The Systems Architect role (inherited from Schema Architect) is designed for relational entity schema, not verifiable credential schema. The Platform Compliance & Security role handles auth but not cross-hub identity portability. No role owns portable identity as a distinct engineering discipline.

**Resolution:**  
Add **Portable Identity** as a named deliverable to the Systems Architect role: credential schema definition, issuance protocol, and verification protocol. Add **Cross-Hub Identity Verification** to the Platform Compliance & Security role's scope. These two roles together own portable identity — the Architect defines the structure, Security defines the trust model.

---

### Gap W6: Federation Consensus Engine

**What Workcraft requires:** A multi-level consensus mechanism for the Federation Council:
- **Unanimous** — all affected hubs must agree
- **Substantial Consensus** — 80%+ hubs agree; dissenters can opt out
- **Simple Majority** — 50%+ hubs agree; all must implement
- **Single Hub Veto** — any hub can block decisions threatening autonomy

Plus: the Hub Bridge process (bilateral consent), Practice Community consensus-seeking (no voting, only consensus), and local hub governance (proposals, steward voting, lunar cadences).

This is four distinct governance mechanisms — each with different state machines, participant sets, and resolution protocols. The v1 report identified the governance engine gap at single-hub level. Workcraft multiplies it: the same game studio now needs to implement governance at hub level, bridge level, practice community level, and federation council level.

**Gap:** Four governance layers, each requiring distinct state machines and UI. The Game Designer and Gameplay Engineer identified in v1 can hold this, but the scope is materially larger than anticipated. A single Game Designer designing four governance systems while also designing the cultural track, enterprise track, capacity system, and engagement classification is significantly overloaded.

**Resolution:**  
Prioritize governance implementation by phase:
- Phase 1: Local hub governance only (proposals, steward voting, lunar cadence)
- Phase 2: Bridge formation protocol (bilateral consent, covenant, dissolution)
- Phase 3: Practice Community consensus + Federation Council mechanics

Assign phase-gated governance ownership: Game Designer owns the design for all four levels but implements in phase order. Gameplay Engineer implements behind the design. This is still achievable within 20 roles if scope is phase-gated.

---

### Gap W7: Evolution 3 Migration Architecture

**What Workcraft requires:** co-op.us Phase 1 (Foundation) is largely built and deployed at co-op.us. Evolution 3 merges the Workcraft roadmap into co-op.us's evolution history. Existing users, existing data, existing sessions must be preserved and migrated forward.

This is a **software migration engineering** problem that no role in the current studio explicitly owns:

- Feature flags for Workcraft features being introduced incrementally (dual-track UI, bridge system, Practice Communities) without breaking existing users
- Database migrations from the current co-op.us schema to the Workcraft-extended schema (adding `hub_id` as universal tenant key, adding bridge covenant tables, adding practice community tables)
- Backward compatibility for any existing co-op.us API consumers (agents or integrations already using the current API)
- Communication plan: existing co-op.us members see "Evolution 3" framing on `/app/progress`

**Gap:** No role explicitly owns Evolution 3 migration strategy. The Systems Architect owns schema design; the Server & Live Services Engineer owns backend. But migration *strategy* — the sequencing of incremental changes that preserves existing user experience while introducing Workcraft features — requires a plan that spans both roles.

**Resolution:**  
Assign Evolution 3 migration ownership jointly to the **Lead Engineer** (migration strategy, technical decision-making) and the **Systems Architect** (schema migration design). Add a named deliverable to both role artifacts: "Evolution 3 Migration Plan" — feature flag strategy, schema migration scripts, backward compatibility matrix.

---

### Gap W8: Capacity Management System

**What Workcraft's Enterprise track requires:** A per-member capacity budget system:
- **Weekly capacity budget** (e.g., 100 units)
- **Engagement capacity costs** (each engagement type has a declared resource requirement)
- **Real-time utilization** (allocated vs. available)
- **Recovery mechanics** (rest period renewal bonus — game mechanic in the cultural track, sustainability feature in the enterprise track)
- **Burnout prevention logic** (alerts when a member is over-allocated)

This is not standard CRUD. Capacity management is a **resource scheduling problem** — it touches engagement creation (reserves capacity), engagement completion (releases capacity), period boundaries (resets budgets), and the recovery mechanic (time-based bonus after rest). The Gameplay Engineer is the natural owner (it's a resource system with game-mechanical properties), but it has enterprise reporting implications (the capacity dashboard is a significant Product deliverable for the Enterprise track).

**Gap:** Capacity management is not named as a system in any current role artifact. It exists in the Workcraft Professional document as a specified feature but has no ownership in the studio.

**Resolution:**  
Add **Capacity Management System** as a named deliverable to the **Gameplay Engineer** role (engine: budget tracking, cost reservation, recovery mechanics) and to the **UI Engineer** role (capacity dashboard: personal view in enterprise track, resource visualization in cultural track).

---

### Gap W9: Guild Charter and Content Management

**What Workcraft requires:** Eight Practice Communities (Guilds), each with:
- A charter (governance rules, contribution standards, mentoring norms)
- Internal channels (standards, innovation, mentoring, security, convergence)
- Elected Forum Officers (one per hub, per guild)
- Published best practices and patterns
- An annual convergence event

Guilds are not just a data model — they are **living communities** that require content management, moderation, Officer management, and standards publication infrastructure. This creates a content management challenge at a scale the current studio has no role equipped for.

**Gap:** No community management role exists in the current 20-person studio. The Live Operations Engineer handles patches and events; the Game Director handles external community. But Guild management — fostering the eight Practice Communities, supporting Officer elections, publishing guild standards — has no home.

**Resolution:**  
Short-term: add Guild Community Infrastructure to the **Live Operations Engineer** role as a named responsibility (guild charter templates, Officer election mechanics, standards publication pipeline).

Long-term: as the federation grows to 3+ hubs and guilds become active, a dedicated **Community & Guild Steward** role becomes warranted — effectively reintroducing the Technical & Community Writer from the source TIO, extended with community management scope.

---

### Gap W10: Forest Visualization as World Map

**What Workcraft's cultural track requires:** The federation as a forest — a visual representation of the hub network where each hub is a tree, bridges are root connections, Practice Communities are clearings, and the Federation Council is the forest canopy. This is the "map" that the cultural/game track presents to players.

This is a **WebGL world-building challenge** that directly leverages the Illustrator + Technical Artist + Rendering Engineer combination already in the studio:
- Hub nodes as trees: distinct visual identities per hub's ecological context (Boulder hub looks different from Nairobi hub)
- Bridge connections: visible root networks between trees, pulsing with $CLOUD flow
- Practice Community clearings: gathering places for craft guilds
- Real-time updates: new contributions appearing as leaves, new bridges as new root connections, governance events as light changes

**Gap:** This is specified in the Workcraft cultural design but has no engineering owner in the current studio. The Illustrator owns static SVG assets; the Technical Artist owns shader effects; but the **forest world map as a data-driven, real-time WebGL scene** requires a dedicated scoping conversation between the Rendering Engineer, Technical Artist, and Game Designer — it is not captured in any current role artifact.

**Resolution:**  
Add the **Forest World Map** as a named deliverable to the Engine & Rendering Engineer role (real-time WebGL scene, data-driven hub visualization), the Illustrator role (hub visual identity system, biome design), and the Technical Artist role (data-to-visual mapping: contribution events → leaf generation, bridge formation → root animation). Frame it in role artifacts as a Phase 3 deliverable (requires multiple hubs to be meaningful), but architectural decisions in Phase 1 should account for it.

---

## Part 2: Updated Opportunities

The v1 opportunities still hold. These are new or significantly extended by the Workcraft context.

---

### Opportunity W1: The Game IS the Coordination System

Workcraft removes any ambiguity about what the studio is building. The cultural track of Workcraft is explicitly designed *as a game* — archetypes, specializations, ecology metaphors, guild structures, contribution rarity, seasonal respec. The studio building Workcraft is a game studio building a real coordination game.

This means the Game Designer's expertise in motivation, feedback loops, and emergent behavior from rules is not a metaphorical asset — it is the direct design discipline for the product. The Game Designer should be deeply engaged with the Workcraft cultural track documents, treating them as a game design specification.

The game has:
- **Character classes:** 64 archetypes × 6 specializations = 384 builds
- **Progression system:** Common → Legendary contribution rarity, gated by verified work
- **Guild system:** 8 craft guilds with elected leaders and standards production
- **World map:** Forest of hubs, bridges as root connections, seasonal cycles
- **End game:** Federation Council — ecosystem governance for players who've reached Principal standing
- **Multiplayer:** H↔H, H↔A, A↔A — three modes of play on the same field

No game studio is building anything like this. The studio's unique position is: the product itself is a game, and the studio building it is playing it.

---

### Opportunity W2: Agents as First-Class Guild Members

If an agent (ERC-8004 identity, ENS profile) can hold a craft specialization, contribute to a Practice Community, and earn standing — the A2A surface becomes a multi-agent guild where agents specialize and coordinate by craft. An agent specializing in "Mycologist" (Terraformer → Network Systems) can:
- Hold a standing level (Contributor → Steward)
- Join the Code Practice Community
- Propose standards for agent-to-agent coordination protocols
- Earn patronage proportional to verified contributions

This is not an abstract future state. The Workcraft data model already supports it — agents just need a first-class participant_type alongside humans. The Platform Compliance & Security role needs to define the agent membership rules, but the game mechanics already accommodate it.

**The industry implication:** most multi-agent systems have agents that interact with each other through APIs. Workcraft proposes agents that interact with each other through *coordination culture* — crafts, guilds, standing, governance. This is a fundamentally different design pattern.

---

### Opportunity W3: The Dual Track as a Competitive Moat

The dual-track UX (cultural game + enterprise professional) is difficult to copy. Building two coherent UX vocabularies over the same data model requires:
- Consistency discipline (the same mechanic must read clearly in both vocabularies)
- Design depth (the cultural track is not a "fun mode" — it has its own design integrity)
- Engineering coherence (both tracks render from the same API, same events, same state)

Most enterprise software tries to add "gamification" as a bolt-on. Workcraft starts from game design and adds enterprise presentation. The direction of derivation matters: the cultural track is primary, the enterprise track is a professional framing of the same thing.

The studio should resist pressure to "drop the game stuff" for enterprise adoption. The game design IS the coordination design. The cultural track is what makes the system legible in ways that dry enterprise tools are not.

---

### Opportunity W4: Bridge Covenants as Smart Contracts

The bridge covenant — bilateral, chain-recorded, machine-readable — is structurally a smart contract. The covenants already specify:
- Parties (Hub A ↔ Hub B, identified by onchain addresses)
- Terms (channels, decision rights, economic flows, sunset clause)
- Execution (dissolution with 60 days notice, data export in open format)
- Verification (Merkle hash archived on both chains)

With minimal extension, bridge covenants can be **onchain agreements** — executed on Base or another EVM chain, with $CLOUD settlement via SuperFluid streams. The studio already has onchain identity (ENS, ERC-8004), onchain settlement ($CLOUD on Ethereum), and the TIO expertise to implement smart contract logic.

This is an opportunity to make federation coordination **trustless** — two hubs that have never met can form a bridge without requiring a central authority to verify either party.

Add this as a Phase 3 opportunity to the Platform Integration Engineer and Platform Compliance & Security role artifacts.

---

### Opportunity W5: The Federation Council as Governance Laboratory

The Federation Council's multi-level consensus mechanics (unanimous, 80%, 50%, veto) span a rich design space that game studios almost never explore. Designing governance that:
- Scales from 2 hubs to 50+ without becoming centralized
- Allows a single hub to veto decisions threatening its autonomy (without gridlock)
- Produces consensus on infrastructure standards through Practice Communities
- Handles conflict resolution without a central authority

...is a governance design problem with direct applications in decentralized autonomous organizations, cooperative governance platforms, and any multi-stakeholder system.

The studio's Game Designer will develop genuine expertise in this problem domain. That expertise is its own intellectual property — and the Workcraft governance design documented in the studio's TIO artifacts becomes a referenceable pattern library for future engagements.

---

## Part 3: Role Augmentations Summary (Cumulative, v1 + v2)

All v1 augmentations stand. Additional v2 augmentations:

| Role | v2 Augmentation | Priority |
|------|----------------|----------|
| **Platform Integration Engineer** | Bridge Protocol Engine scope (covenant schema, lifecycle state machine) | P0 |
| **Systems Architect** | Cross-hub shared state schema (Practice Communities); bridge covenant schema; portable credential schema | P0 |
| **Server & Live Services Engineer** | Practice Community bounded context (cross-hub storage layer) | P1 |
| **Game Designer** | Dual-track design ownership (cultural + enterprise); four-level governance design; capacity system design; guild mechanics | P0 |
| **Gameplay Engineer** | Capacity Management System (budget, reservation, recovery); bridge formation state machine | P0 |
| **UI Engineer** | Dual-track component system (cultural + enterprise variants per component); capacity dashboard | P0 |
| **Illustrator** | Hub visual identity system (biome design per hub's ecological context); forest world map assets | P1 |
| **Technical Artist** | Data-to-visual mapping for forest world map (contributions → leaves, bridges → roots); guild clearing environments | P1 |
| **Engine & Rendering Engineer** | Forest World Map — real-time, data-driven WebGL scene (Phase 3) | P2 |
| **DevOps & Infrastructure Engineer** | DIT-compatible deployment model; data portability export formats | P1 |
| **Lead Engineer** | Evolution 3 migration strategy ownership | P0 |
| **Live Operations Engineer** | Guild Community Infrastructure (charter templates, Officer elections, standards publication) | P1 |

---

## Part 4: Phase-Gated Implementation Map

The Workcraft roadmap (Phase 1 Foundation → Phase 2 Economic → Phase 3 Federation) provides natural scope gates for the studio's role augmentations.

### Phase 1: Foundation (Now — co-op.us Evolution 3 baseline)
*Roles fully active: Game Director, Lead Engineer, Systems Architect, Server & Live Services, Platform Integration, Analytics & Events, Build & Pipeline, Platform Compliance & Security, UI Engineer, DevOps, QA*

- Single-hub architecture, multi-tenant by design
- Workcraft cultural + enterprise dual-track UX (dual-track as core from Day 1)
- Professional profile system (64 archetypes = 64 co-op.us roles)
- Contribution and engagement classification (4 engagement types)
- Standing system (Contributor → Steward → Principal)
- Evolution 3 migration from existing co-op.us Phase 1
- H↔H + H↔A surfaces only; A↔A deferred to Phase 2

### Phase 2: Economic ($CLOUD, Patronage, Royalties)
*Adds active scope: Game Designer (capacity + governance), Gameplay Engineer (patronage loop), Analytics & Events (3-surface observability), Platform Compliance & Security (agent trust policies)*

- $CLOUD credit lifecycle (issuance, redemption, transfer, staking)
- Patronage engine (40/30/20/10 formula, period close, capital accounts)
- Capacity Management System
- Single-hub governance engine (proposals, lunar cadence, steward voting)
- A↔A surface (agent guild membership, agent standing, inter-agent patronage)
- Bridge covenant schema (design only — no live bridges yet)

### Phase 3: Federation (Forest, Bridges, Practice Communities, DIT)
*Adds active scope: Engine & Rendering Engineer (forest map), Technical Artist (forest effects), Live Operations Engineer (guild infrastructure), DevOps (DIT-compatible deployment)*

- Bridge Protocol Engine (covenant, bilateral consent, channels, dissolution)
- Practice Community infrastructure (cross-hub shared state, Forum Officers, standards)
- Federation Council mechanics (multi-level consensus)
- Portable professional identity (verifiable credentials)
- Digital Infrastructure Trust (architecture + possible studio operation)
- Forest World Map (WebGL, data-driven, real-time)
- Bridge covenants as onchain agreements (optional, if smart contract path chosen)

---

## Part 5: The Workcraft Studio Identity

The game studio building Workcraft occupies a unique position: **the studio is a hub in the forest it is building.** Every engineering decision is tested immediately on the team's own coordination. Every governance mechanic is experienced before it is shipped.

This is the Engelbart bootstrapping principle made concrete: the institute uses itself to improve itself. The studio's own Workcraft hub is the highest-fidelity test environment in existence — because the people running the test are also the people feeling the product's friction and flow.

The TIO's role artifacts should reflect this. Every role in the studio is simultaneously a professional in the Workcraft system:
- The Game Director is a **Principal** (Catalyst archetype, organizational transformation specialization)
- The Lead Engineer is a **Steward** (Terraformer archetype, infrastructure architecture)
- The Illustrator is a **Contributor** developing toward the Poet's visual specialization
- Every QA sprint generates a verified contribution, logged on the studio's local chain

The studio does not need to simulate Workcraft. It needs to live it.

---

## Summary: What Workcraft Adds to v1

| Dimension | v1 (co-op.us Enterprise) | v2 (Workcraft Enterprise) |
|-----------|------------------------|--------------------------|
| Architecture | Single hub, multi-tenant | Forest of autonomous hubs, federated |
| UX | One track (professional) | Dual track (cultural + enterprise) |
| Identity | Hub-scoped + ERC-8004 | Portable verifiable credentials across hubs |
| Governance | Single-hub proposals + voting | Four-level: hub, bridge, practice community, federation council |
| Community | Hub members | Eight craft guilds (Practice Communities) |
| Infrastructure | Studio-hosted | DIT-compatible, data-sovereign, exit-capable |
| Visual world | Seven dimension revelation | Forest world map (hub trees, bridge roots, guild clearings) |
| Economic scope | $CLOUD within one hub | Cross-hub $CLOUD flows, bilateral economic terms in covenants |
| Agent scope | H↔H, H↔A | + A↔A via guild membership and Practice Community participation |
| Unique challenge | Protocol-first API + UI parity | All of the above + migration from live co-op.us Phase 1 |

---

*Game Studio TIO · Workcraft Enterprise Edition · v2 · 2026-02-24*  
*Forked from [nou-techne/tio](https://github.com/nou-techne/tio)*  
*Principal project: [Workcraft](https://github.com/Roots-Trust-LCA/workcraft) merged into [co-op.us](https://github.com/Roots-Trust-LCA/co-op.us) as Evolution 3*
