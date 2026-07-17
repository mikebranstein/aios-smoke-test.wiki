## Summary
Skyline Rhythm should adopt a modular backend services topology, fronted by a single API gateway/BFF, to support co-op synchronization, asynchronous ranking integrity, and sharing features with sustainable long-term evolution.

## Decision
Use a modular backend architecture instead of a pure client with minimal backend. The recommended topology is:
- API gateway/BFF for client-facing aggregation and auth boundary.
- Authoritative session/co-op service for match/session state and synchronization.
- Profile/progression service for player identity, unlocks, and progression data.
- Leaderboard/season service for ranked submissions, season logic, and anti-abuse controls.
- Sharing/content metadata service for user-generated sharing references and metadata workflows.

This structure is selected because it best protects competitive integrity and co-op correctness while allowing incremental scale of live features without replatforming core online flows.

## Alternatives Considered
1. Pure client + thin backend
   - Pros: fastest initial delivery, lower early infrastructure overhead.
   - Cons: weak anti-cheat posture, poor control of ranked integrity, fragile synchronized co-op consistency, harder live-ops evolution.

2. Monolithic backend
   - Pros: simpler initial implementation and deployment model.
   - Cons: tighter coupling across domains, growing change risk as feature surface expands, harder to scale teams and services independently.

## Evidence
- Product requirements emphasize co-op sync reliability and asynchronous rankings integrity, both of which benefit from server authority and domain-separated services.
- Sharing features imply durable metadata and moderation-compatible data boundaries, better handled in a dedicated domain service.
- Common multiplayer architecture patterns for similar constraints favor service modularity with a unified gateway/BFF to keep client complexity manageable.
- Confidence is MEDIUM-HIGH under stated assumptions (PC-only launch, small team, staged complexity, integrity-critical co-op/ranked modes).

## Risks and Mitigations
- Operational complexity increases with multiple services.
  - Mitigation: start with a slim MVP slice, minimize initial service count to the recommended core domains, and standardize platform primitives.
- Higher initial delivery cost versus thin backend.
  - Mitigation: phased rollout by critical path (session/co-op and leaderboard first), defer non-critical expansions.
- Latency/regression risk in co-op pathways.
  - Mitigation: observability-first rollout, strict SLOs for session paths, contract testing, and performance budgets at gateway/service boundaries.
- Boundary drift or unclear ownership between services.
  - Mitigation: explicit domain contracts, versioned APIs/events, and architecture governance checkpoints.

## Traceability
- Foundation issue: #200
- Research issue: #203
- Research title: [foundation-research] What architecture topology should be used across game client and online services (pure client + minimal backend vs modular backend services), given co-op sync, asynchronous rankings, and sharing features? for #200
- ADR link: Not applicable
- Source summary: Modular backend services topology recommended with gateway/BFF and domain-separated services to balance integrity, reliability, and scalable live operations.