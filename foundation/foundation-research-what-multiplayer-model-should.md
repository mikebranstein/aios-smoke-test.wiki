# Summary
For Co-op Sync, the recommended multiplayer model is a **hosted authoritative client-server** approach using lightweight dedicated match instances (or small pooled relay-backed servers) per session, because it best preserves timing fairness, anti-cheat integrity, and session reliability for 2-player rhythm gameplay.

# Decision
Adopt **hosted authoritative client-server** as the default multiplayer model for Co-op Sync.

Implementation direction:
- Run each co-op match on a short-lived authoritative server instance (or equivalent pooled authoritative worker) in-region where possible.
- Keep clients responsible for responsive local feedback, but treat server simulation and validation as canonical for shared combo, score-relevant state, and match outcomes.
- Use client-side prediction and server reconciliation tuned to rhythm timing windows to balance feel and integrity.

This decision is based on the assumption that score trust and fairness matter for progression and leaderboard-connected outcomes, and that the team can operate basic backend infrastructure.

# Alternatives Considered
## Listen server (player-hosted authority)
Not selected. It reduces infrastructure spend but introduces host advantage, host migration/session fragility, and additional NAT/connectivity friction that weakens fairness and consistency for timing-critical co-op play.

## Pure P2P
Not selected. It minimizes server cost but has the largest cheat/tamper surface and the hardest path to consistent deterministic-feeling synchronization across heterogeneous consumer networks.

# Evidence
- Rhythm/timing-centric co-op mechanics depend on stable shared timing and predictable conflict resolution; authoritative server arbitration improves consistency under jitter and packet variance.
- Anti-cheat and score-integrity goals are materially stronger when canonical state and outcome validation are server-side.
- Hosted authoritative models are the common pattern for multiplayer experiences where fairness and trust outweigh minimal infra cost.
- Research confidence is **MEDIUM-HIGH** given assumptions: 2-player sessions, progression/leaderboard relevance, and basic backend ops capability.

# Risks and Mitigations
- **Operating cost growth**: Use short-lived micro-instances, strict CPU/bandwidth budgets, and autoscaling/pooling policies.
- **Backend complexity**: Start with a narrow match-service surface and explicit observability from day one (session lifecycle, disconnect reasons, reconciliation metrics).
- **Regional latency variance**: Place sessions regionally, expose RTT/jitter telemetry, and tune prediction/reconciliation thresholds to rhythm judgment windows.
- **Perceived input delay under poor networks**: Apply client-side responsiveness techniques with bounded correction policies to avoid disruptive state snaps.

# Traceability
- Foundation issue: [#180](https://github.com/mikebranstein/aios-workshop-instructions/issues/180)
- Research issue: [#185](https://github.com/mikebranstein/aios-workshop-instructions/issues/185)
- Related foundation context: `foundation/foundation-research-what-engine-runtime-and-networ.md` (engine/runtime + networking stack baseline), `foundation/foundation-research-what-is-the-authoritative-stat.md` (authoritative scoring/progression model).