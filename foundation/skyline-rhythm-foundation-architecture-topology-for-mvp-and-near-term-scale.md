# Skyline Rhythm Foundation: Architecture Topology for MVP and Near-Term Scale

## Summary
Skyline Rhythm should use a hybrid architecture: a local-first, authoritative standalone game client for all moment-to-moment rhythm gameplay, plus a thin optional online backend for identity/profile sync, asynchronous leaderboards, progression backup, and telemetry ingestion.

## Decision
Adopt a **local-first client with bounded online services** for MVP and near-term scale.

Service boundaries for near-term scope:
- **Local authoritative client (required):** input handling, timing windows, scoring, combo logic, rope physics, simulation/state resolution, and core progression behavior during play sessions.
- **Auth/Profile service (optional online):** account identity and profile synchronization.
- **Leaderboards service (optional online):** asynchronous score submission and retrieval.
- **Cloud Save service (optional online):** progression backup and restore.
- **Telemetry service (optional online):** event ingestion for product/ops insight.

Design constraints:
- Core gameplay must remain fully playable offline.
- Service outages must not block local gameplay.
- Online interactions must be explicit integrations rather than hidden dependencies in gameplay loops.

## Alternatives Considered
1. **Fully standalone client only (no backend):** maximizes simplicity and offline resilience, but limits persistence portability, competitive ranking, and operational visibility.
2. **Client plus broad online backend with gameplay coupling:** enables richer online capabilities sooner, but increases MVP delivery risk, latency sensitivity, and operational dependency for core game feel.
3. **Hybrid local-first with bounded services (chosen):** preserves deterministic low-latency gameplay and offline support while enabling selective online value and a controlled path to expansion.

## Evidence
- Research recommendation for issue #156 concludes hybrid topology best matches MVP constraints and near-term growth needs.
- Rhythm gameplay quality depends on deterministic, low-latency local processing for timing and input response.
- Optional online services for identity, leaderboards, backup, and telemetry provide product value without introducing hard runtime dependency into core play.
- The ADR captures the same boundary model and evolution path: `docs/adr/adr-local-first-client-with-bounded-online-services.md`.

## Risks and Mitigations
- **Risk:** Boundary erosion causes gameplay to depend on online services.
  **Mitigation:** Enforce explicit interface boundaries and prohibit online calls on frame-critical paths.
- **Risk:** Data inconsistency between local progression and cloud backup.
  **Mitigation:** Use versioned save metadata, conflict policy, and clear user-facing reconciliation behavior.
- **Risk:** Leaderboard trust/abuse concerns with client-side score generation.
  **Mitigation:** Add score validation heuristics, anomaly detection, and staged anti-cheat hardening over time.
- **Risk:** Added operational complexity from introducing backend services.
  **Mitigation:** Keep service scope thin, deploy independently, and define failure-tolerant client behavior.

## Traceability
- Foundation issue: #156
- Research issue: #157
- Research title: "[foundation-research] What architecture topology should Skyline Rhythm use for MVP and near-term scale (standalone game client only vs client plus online backend services, and where to draw service boundaries)? for #156"
- ADR reference: `docs/adr/adr-local-first-client-with-bounded-online-services.md`