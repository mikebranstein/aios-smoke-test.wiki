# Summary
Ship Skyline Rhythm v1 on PC as a **modular monolith** with strict internal boundaries across gameplay simulation, session orchestration, co-op networking, asynchronous competition/leaderboards, progression, and social surfaces, so the team maximizes iteration speed while preserving a low-friction path to service extraction.

# Decision
Adopt a modular monolith for launch and enforce architecture boundaries from day one.

Decision details:
- Keep runtime and backend capabilities in one deployable system at v1, partitioned into explicit modules with owned interfaces.
- Define module ownership and contracts for:
  - Gameplay simulation
  - Session orchestration (solo/co-op lifecycle)
  - Co-op networking coordination
  - Asynchronous competition and leaderboard submission/reads
  - Progression/profile state
  - Social surfaces
- Build extraction seams now (stable interfaces, event contracts, isolated persistence adapters) so hotspot modules can be split into services later without broad rewrites.
- Treat competitive outputs as integrity-sensitive flows with server-authoritative validation for score submissions and replay/event verification.

Extraction triggers (service-split only when evidenced):
- Sustained module-specific scale bottlenecks not solvable inside monolith bounds.
- Reliability/isolation requirements that need independent failure domains.
- Team topology growth requiring independent deploy cadence for specific domains.

# Alternatives Considered
## Early service-split architecture
Not selected for v1. It improves independent scaling and hard isolation potential, but introduces premature complexity in deployment orchestration, observability, API contract/version management, and incident response that slows core gameplay iteration at this stage.

## Backend-light/BaaS-heavy architecture
Not selected as the primary foundation. It can speed initial implementation, but increases vendor lock-in risk and can constrain custom competitive-integrity controls and nuanced co-op/asynchronous rule enforcement.

# Evidence
- Research conclusion for foundation issue scope recommends modular monolith as best fit for a single-title, early-stage PC launch profile.
- Compared to early services, modular monolith minimizes operational overhead and cross-service coordination tax while preserving delivery velocity.
- Compared to BaaS-heavy reliance, it keeps stronger control over integrity-critical gameplay outcomes and domain-specific evolution.
- Confidence: **MEDIUM-HIGH** based on alignment with common early multiplayer game architecture patterns and explicit migration planning.

# Risks and Mitigations
- **Risk: Module boundary erosion (coupling creep).**
  - Mitigations: enforce package/module boundaries, maintain ownership map, and run architecture contract tests in CI.
- **Risk: Scaling hotspots (leaderboards/session coordination) as usage grows.**
  - Mitigations: maintain evented seams and extractable interfaces; instrument per-module SLOs and extraction triggers.
- **Risk: Competitive integrity and cheat surface expansion.**
  - Mitigations: require authoritative server-side validation for submissions, deterministic replay/event verification, and auditable write paths for ranked outcomes.
- **Risk: Delayed extraction causing painful migration later.**
  - Mitigations: keep persistence and transport adapters behind interfaces, version internal contracts, and run periodic extraction-readiness reviews.

# Traceability
- Foundation issue: #180
- Research issue: #181
- Research title: "[foundation-research] Should Skyline Rhythm ship as a modular monolith or early service-split architecture for solo plus co-op plus asynchronous competition features on PC? for #180"
- Related ADR: `docs/adr/adr-00x-adopt-modular-monolith-for-skyline-rhythm.md`
- Wiki page title: "Foundation Decision - Skyline Rhythm Runtime Architecture"