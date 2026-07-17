## Summary
For co-op synchronization, Skyline Rhythm should use an authoritative server simulation model where clients submit inputs and receive server-validated state snapshots with reconciliation. This provides the best balance of gameplay integrity, anti-cheat credibility, and multiplayer consistency for internet-based PC co-op.

## Decision
Adopt **authoritative server simulation** as the canonical networking model for co-op sync.

Implementation direction:
- Clients send time-stamped input commands, not trusted gameplay outcomes.
- Server owns authoritative simulation for shared co-op state, timing-critical judgments, combo/stamina, and score-relevant events.
- Clients render with prediction for local responsiveness and interpolate/extrapolate remote entities from snapshots.
- Server reconciliation/rollback corrects client divergence for timing-critical events.
- Lag compensation is allowed only within bounded, abuse-resistant server-validated windows.

Scope guardrails for MVP:
- Prioritize core synchronized systems first: rope/shared state, timing events, combo/stamina, and score integrity.
- Defer non-critical cosmetic synchronization until core sync stability and budget targets are met.
- Keep host-authoritative mode out of ranked/progression-trusted paths; allow only as an experimental fallback for private/offline-like scenarios if needed.

## Alternatives Considered
1. **Host-authoritative peer model**
   - Pros: lower initial infrastructure and operational cost, faster implementation.
   - Cons: host advantage, weaker trust for scores/replays, weaker anti-cheat posture, reduced fairness under variable network conditions.
   - Why not chosen: fails integrity and trust requirements for progression/leaderboard-sensitive co-op.

2. **Deterministic lockstep**
   - Pros: strong simulation consistency when determinism assumptions hold.
   - Cons: brittle under real-world jitter/packet loss, high complexity for strict determinism across content/runtime, poor responsiveness risk for consumer internet conditions.
   - Why not chosen: too operationally and technically fragile for this game’s latency/profile constraints.

## Evidence
- Research conclusion for issue #204 recommends authoritative server simulation as the strongest fit for integrity, anti-cheat posture, and consistency in PC internet co-op.
- Architecture tradeoffs align with established multiplayer patterns: server authority improves trust in score/timing outcomes and reduces exploitable client trust boundaries.
- Latency handling strategy is technically coherent with this model: client prediction for feel, interpolation/extrapolation for remote smoothing, and reconciliation for correctness.
- Readiness dependencies identified by research directly support this choice: auth/session trust, regional non-prod environments, sync/determinism CI checks, and runtime observability for RTT/jitter/reconciliation.
- Confidence is medium-high, with acknowledged need for implementation tuning (tick rate, snapshot cadence, reconciliation buffers, judgment windows).

## Risks and Mitigations
- **Risk: Higher backend and operations cost**
  - Mitigations: region-scoped non-production rollout first, autoscaling, explicit tick/bandwidth budgets, staged capacity planning.

- **Risk: Responsiveness regressions from server authority**
  - Mitigations: tune client prediction and reconciliation thresholds, calibrate rhythm judgment UX windows, instrument perceived latency metrics.

- **Risk: Increased implementation complexity**
  - Mitigations: narrow MVP sync scope to core gameplay-critical state, defer cosmetic sync, enforce milestone-based integration with measurable sync quality gates.

- **Risk: Abuse of lag compensation windows**
  - Mitigations: server-side validation bounds, anomaly detection for timing outliers, conservative caps for rewinds and acceptance windows.

## Traceability
- Foundation issue: [#200](https://github.com/mikebranstein/aios-workshop-instructions/issues/200)
- Research issue: [#204](https://github.com/mikebranstein/aios-workshop-instructions/issues/204)
- Research title: **[foundation-research] What is the authoritative multiplayer/networking model for co-op sync (authoritative server, host-authoritative, or lockstep), and how does that choice constrain latency handling and anti-cheat posture? for #200**
- Related foundation page: `foundation/foundation-research-what-architecture-topology-sho.md` (complements backend topology by defining the co-op authority model)
- ADR link: Not applicable