# Adaptation Notes

*What changed from the source TIO ([nou-techne/tio](https://github.com/nou-techne/tio)) and why.*

---

## Dropped Roles

| Role | Reason |
|------|--------|
| 09-bio-regional-data-steward | Techne/Boulder-specific. Ecological grounding absorbed into co-op.us `e/` dimension design. |
| 10-venture-architect | Techne venture studio model. Not applicable to a game studio structure. |
| 11-economic-systems-engineer | Techne $CLOUD/patronage modeling. Absorbed into Server & Live Services (credit lifecycle) at current scale; reinstate when warranted. |
| 12-tax-accountant | Advisory/external role. Retained as external engagement via Platform Compliance & Security. |

## Split Roles

| Source Role | Split Into | Reason |
|-------------|-----------|--------|
| 07-frontend-devops | UI Engineer + DevOps & Infrastructure | Distinct disciplines at studio scale; UI Engineer is design-adjacent, DevOps is infrastructure-adjacent |

## New Roles

| Role | Rationale |
|------|-----------|
| Game Designer | Core game mechanics, governance design, participation loop design — no TIO equivalent |
| Level Designer | Spatial/world design; co-op.us dimension environments |
| Narrative Designer | Story systems, dialogue, lore — no TIO equivalent |
| Audio Engineer | Sound design, music, Web Audio API — no TIO equivalent |
| Illustrator | SVG/WebGL static assets; visual world-building; no animation scope |
| Technical Artist | Art-to-engine pipeline bridge; shader authoring; dimension fog effects |
| Gameplay Engineer | Core loop implementation, state machines, A2A coordination mechanics |
| Engine & Rendering Engineer | WebGL pipeline, GLSL/WGSL shaders, GPU performance |
| Live Operations Engineer | Post-launch coordination: patches, events, $CLOUD economy monitoring |

## Renamed / Re-scoped Roles

| Source Role | Studio Role | Key Scope Change |
|-------------|-------------|-----------------|
| Product Engineer | Game Director | Holds creative vision, not just product roadmap |
| Technical Lead | Lead Engineer | Same scope; terminology normalized to studio context |
| Schema Architect | Systems Architect | Explicitly multi-tenant; federation-readiness as Day 1 constraint |
| Backend Engineer | Server & Live Services Engineer | $CLOUD credit lifecycle added as bounded context |
| Integration Engineer | Platform Integration Engineer | Protocol standards mandate added (interim, until Protocol Standards Engineer role splits off) |
| Event Systems Engineer | Analytics & Events Engineer | Three-schema model: human / agent / inter-agent events |
| Workflow Engineer | Build & Pipeline Engineer | Asset pipeline + game build pipeline + CI/CD |
| Compliance & Security | Platform Compliance & Security | Agent identity (ERC-8004), human-agent consent, A2A trust policies added |
| Frontend & DevOps | UI Engineer (split) | UI half only; DevOps is separate |
| QA Test Engineer | QA & Playtesting Lead | Playtesting added as explicit scope |

## Retained Procedures

| Procedure | Status |
|-----------|--------|
| DEPENDENCY_DRIVEN_PLANNING.md | Retained; examples to be updated to game domain |
| RACI-MATRIX.md | Rebuilt for 20-person studio + co-op.us feature surface |

---

*ADAPTATION_NOTES.md is a living document. Update when role scope changes.*
