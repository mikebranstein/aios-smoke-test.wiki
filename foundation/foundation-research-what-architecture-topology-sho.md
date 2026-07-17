## Summary
Adopt a modular backend services topology with authoritative online services for co-op session orchestration, asynchronous rankings, and sharing APIs, while keeping the game client responsive offline for solo play.

## Decision
Use a **modular backend services architecture** as the foundation topology across game client and online services.

Recommended topology for MVP and early scale:
- **Client (gameplay-first, offline-capable):** local gameplay loop remains playable without continuous online dependency for solo mode.
- **API gateway/BFF:** single client-facing boundary for auth context, request shaping, and aggregation.
- **Session/Co-op orchestration service (authoritative):** coordinates multiplayer session lifecycle, shared state timing windows, and reconciliation contracts.
- **Leaderboard/Season service (authoritative for ranked submissions):** validates and stores score submissions, season metadata, and anti-abuse/anti-cheat controls.
- **Sharing service:** handles shared-content metadata and discovery APIs.
- **Profile/Progression service (modular boundary):** manages identity-linked progression and account-scoped profile data when online features are enabled.

Decision rationale:
- Preserves client responsiveness and offline-first solo play.
- Establishes strong trust boundaries for ranked integrity and co-op consistency.
- Enables independent evolution of online capabilities without requiring full client releases for each backend feature increment.

## Alternatives Considered
1. **Pure client + minimal backend**
   - Pros: fastest initial implementation, lower short-term infrastructure cost.
   - Cons: higher desync risk in co-op, weak trust boundaries for rankings, brittle long-term growth for social/sharing features.

2. **Monolithic backend**
   - Pros: centralized logic and simpler initial service inventory.
   - Cons: tighter coupling, slower team iteration as feature surface expands, increased change risk for unrelated capabilities.

## Evidence
- Research conclusion for foundation issue #200 recommends modular services based on required capabilities: co-op synchronization, asynchronous competitive rankings, and sharing workflows.
- Authoritative online boundaries are necessary to support anti-cheat posture and leaderboard integrity in seasonal rivalry scenarios.
- Modular service decomposition aligns with staged delivery: MVP boundaries can stay narrow while preserving migration paths to higher scale.
- Confidence is **MEDIUM** due to absent empirical load profile, but recommendation is defensible from first-principles analysis and explicit mode requirements.
- Readiness impact is direct: CI baseline (client + services), non-production deployment path, auth skeleton, observability baseline, feature-flag mechanism, and MVP-to-scale migration planning all depend on this topology choice.

## Risks and Mitigations
- **Risk: Backend scope creep** as service boundaries expand too early.
  - **Mitigation:** enforce narrow MVP service contracts and phase additional capabilities behind explicit readiness gates.

- **Risk: Live-ops complexity** from running multiple services.
  - **Mitigation:** start with managed cloud services, standardize observability and runbooks early, and introduce services incrementally.

- **Risk: Latency sensitivity in co-op interactions.**
  - **Mitigation:** region-aware session placement, bounded reconciliation windows, and graceful degradation behavior when network quality drops.

- **Risk: Over-engineering for a small team.**
  - **Mitigation:** keep initial topology modular but minimal, with clear ownership and explicit non-goals for MVP.

## Traceability
- Foundation issue: **#200**
- Research issue: **#203** — *[foundation-research] What architecture topology should be used across game client and online services (pure client + minimal backend vs modular backend services), given co-op sync, asynchronous rankings, and sharing features? for #200*
- ADR reference: `docs/adr/adr-00x-adopt-modular-backend-services-topology-fo.md`
- Related foundation pages:
  - `foundation/foundation-research-what-is-the-authoritative-mult.md`
  - `foundation/foundation-research-what-identity-account-model-is.md`
  - `foundation/foundation-research-what-is-the-core-state-and-per.md`