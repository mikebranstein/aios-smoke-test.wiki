# Foundation Decision: MVP Architecture Topology for Skyline Rhythm

## Summary
Adopt a client-centric modular monolith for MVP: keep the PC game as a single deployable executable for latency-sensitive gameplay while introducing a thin, separate online service layer for account/profile, co-op session orchestration and presence, leaderboards, UGC metadata/indexing with moderation hooks, and telemetry/admin APIs. This preserves rapid gameplay iteration and avoids a disruptive rewrite as online features become core.

## Decision
Skyline Rhythm will use a **modular monolith with separate online services at MVP**.

Decision boundaries:
1. **Client runtime boundary:** Core gameplay loop and latency-sensitive simulation remain in the single PC executable.
2. **MVP service boundary:** Stand up only the minimum external services required for internet-connected co-op, trusted rankings, and UGC sharing/discovery:
   - account/profile,
   - co-op session orchestration and presence,
   - leaderboard submission/query,
   - UGC metadata/index plus moderation hooks,
   - telemetry/admin APIs.
3. **Decomposition boundary:** Do not adopt microservices at MVP; enforce contracts and module seams so extraction is possible later if scale or ownership pressure demands it.

Confidence: **Medium-High**.

## Alternatives Considered
1. **Single executable client only (no separate services)**
   - Pros: fastest initial delivery, lowest infrastructure and operations overhead.
   - Cons: weak foundation for authoritative co-op/session integrity, global leaderboard trust, and cross-player UGC discoverability.

2. **Fully distributed microservices at MVP**
   - Pros: strong isolation and potential long-term scale flexibility.
   - Cons: excessive operational and delivery complexity for MVP stage; higher coordination and reliability risk.

## Evidence
- Planned MVP capabilities include internet-connected co-op, shared leaderboards, and publish/discover UGC, each requiring online coordination and trust boundaries.
- A modular monolith with thin services is a common MVP topology for game teams balancing rapid client iteration with essential online surfaces.
- Service scope can be constrained to essentials while preserving forward compatibility via explicit module boundaries and service contracts.
- Research confidence is Medium-High given the fit between feature requirements and topology tradeoffs.

## Risks and Mitigations
1. **Risk: Backend scope creep expands beyond MVP capacity.**
   - Mitigation: define strict MVP service boundaries and acceptance criteria; defer non-essential features behind explicit post-MVP gates.

2. **Risk: Online reliability expectations exceed operational readiness.**
   - Mitigation: use managed cloud primitives for identity, storage, and observability; establish minimal SLOs, alerting, and incident runbooks before launch.

3. **Risk: Moderation and security debt in UGC and competitive surfaces.**
   - Mitigation: implement phased trust/safety controls at MVP (report-abuse flow, moderation hooks, basic rate limits, audit logs) and harden iteratively with telemetry.

4. **Risk: Future architecture lock-in.**
   - Mitigation: maintain clear module ownership and API contracts from day one to enable selective service extraction later.

## Traceability
- Foundation issue: **#172**
- Research issue: **#173** — "[foundation-research] Which architecture topology should Skyline Rhythm use at MVP (single executable game client only vs modular monolith with separate online services), given planned co-op, leaderboards, and UGC sharing? for #172"
- ADR: `docs/adr/adr-adopt-client-centric-modular-monolith-with-min.md`
- Related wiki page updated: `foundation/foundation-research-which-architecture-topology-sh.md`