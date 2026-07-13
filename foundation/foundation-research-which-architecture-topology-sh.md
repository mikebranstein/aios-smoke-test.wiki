# Summary
Skyline Rhythm should use a modular monolith at MVP: keep core gameplay and authoritative simulation in the PC client while introducing minimal online services for identity/session orchestration, asynchronous leaderboards, and UGC metadata/storage indexing. This balances near-term delivery speed with clear support for planned co-op, leaderboard, and sharing capabilities.

# Decision
Adopt a **modular monolith with selective external services** for MVP.

1. Keep latency-sensitive game loop and authoritative simulation in the single executable game client.
2. Stand up minimal separate services for:
   - identity and session orchestration,
   - asynchronous leaderboard submission/query,
   - UGC metadata and storage indexing.
3. Avoid microservice decomposition at MVP; enforce module boundaries and service contracts so components can be extracted later if scale or team topology demands it.

# Alternatives Considered
## Single executable client only (no separate services)
Pros: fastest initial implementation, minimal ops overhead.
Cons: weak fit for co-op/session orchestration, brittle leaderboard integrity, and poor foundation for UGC sharing/discovery.

## Full microservices at MVP
Pros: maximal isolation and independent scaling.
Cons: high operational and coordination overhead, increased delivery risk, and premature complexity for MVP scope.

## Modular monolith with minimal services (chosen)
Pros: preserves MVP speed while covering roadmap-critical online features; keeps future extraction path open.
Cons: still introduces some backend and operational responsibilities.

# Evidence
- Research conclusion recommends modular monolith at MVP with limited service surface area.
- Planned features (co-op, leaderboards, UGC sharing) require online capabilities that are awkward or risky in a pure client-only architecture.
- MVP constraints favor reducing distributed-system complexity versus adopting microservices too early.
- Selective service carve-out targets asynchronous and coordination-heavy domains where online separation provides immediate value.

# Risks and Mitigations
- **Risk:** Service scope creep turns MVP into accidental distributed architecture.  
  **Mitigation:** Define strict MVP service boundaries and a hard feature gate for post-MVP additions.
- **Risk:** Operational burden for small team.  
  **Mitigation:** Use managed hosting/storage, minimal runtime count, and straightforward deployment topology.
- **Risk:** Inconsistent contracts between client modules and services.  
  **Mitigation:** Versioned API schemas, contract tests, and explicit ownership per module/service.
- **Risk:** Security/privacy gaps in identity or UGC flows.  
  **Mitigation:** Baseline authn/authz, moderation hooks, audit logging, and data retention policy from MVP start.

# Traceability
- Foundation issue: #172
- Research issue: #173
- Research title: [foundation-research] Which architecture topology should Skyline Rhythm use at MVP (single executable game client only vs modular monolith with separate online services), given planned co-op, leaderboards, and UGC sharing? for #172
- Source summary: Recommend modular monolith at MVP with client-authoritative core simulation plus minimal services for identity/session orchestration, asynchronous leaderboards, and UGC metadata/storage indexing.