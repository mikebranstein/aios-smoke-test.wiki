## Summary
Adopt authoritative server simulation as the canonical co-op networking model for Skyline Rhythm, with client-side input buffering/prediction for responsiveness and server reconciliation for correctness. This best balances synchronized shared-combo timing integrity, fairness, and anti-cheat credibility for 2-player internet-based PC co-op.

## Decision
Use **authoritative server simulation** for co-op sync.

Implementation direction:
- Clients submit timestamped input commands; clients do not author score-relevant outcomes.
- Server owns authoritative simulation of shared co-op state, rhythm/timing judgments, combo/stamina, and score integrity.
- Clients render local prediction and reconcile to server-validated snapshots.
- Use bounded, abuse-resistant lag-compensation windows only where server-validated.
- Apply region-aware matchmaking and input-delay tuning to preserve timing feel under normal broadband variance.

Scope constraints for MVP:
- Prioritize synchronization correctness for timing events, shared combo/stamina, and score-relevant state.
- Defer non-critical cosmetic sync fidelity until core synchronization stability is demonstrated.
- Start with a scoped tick-rate/hosting profile sized for 2-player sessions and expand from telemetry.

## Alternatives Considered
1. **Host-authoritative peer model**
   - Pros: lower early infrastructure cost, faster bootstrap.
   - Cons: weak anti-cheat posture, host advantage, host migration complexity, reduced ranked/leaderboard trust.
   - Outcome: Rejected for MVP baseline because fairness and integrity are core retention constraints.

2. **Deterministic lockstep**
   - Pros: strong deterministic consistency under ideal conditions.
   - Cons: high latency sensitivity, brittle under jitter/desync, poor fit for timing-heavy action feel over consumer internet.
   - Outcome: Rejected for internet co-op MVP due to responsiveness risk and operational brittleness.

## Evidence
- Research analysis for foundation issue #200 concludes authoritative server simulation provides the strongest balance of fairness, consistency, and anti-cheat for this game’s co-op/rhythm constraints.
- Comparative tradeoff review shows host-authoritative undermines trust/integrity, while lockstep over-penalizes latency and jitter for timing-heavy play.
- Assumptions used: 2-player co-op sessions, standard consumer broadband conditions, and meaningful importance of leaderboard/co-op integrity.
- Confidence: **MEDIUM-HIGH** given alignment with common action-rhythm networking practice under these constraints.

## Risks and Mitigations
1. **Latency can degrade rhythm feel**
   - Mitigations: client-side prediction, input-buffer tuning, region-aware matchmaking, and server-validated compensation windows.

2. **Backend complexity and hosting cost increase**
   - Mitigations: MVP-scoped tick rates/session scale, managed hosting where possible, phased optimization driven by usage telemetry.

3. **Reconciliation artifacts (snaps/corrections) can hurt UX**
   - Mitigations: strict state ownership boundaries, rollback-safe event design, interpolation smoothing, and telemetry-based tuning of correction thresholds.

## Traceability
- Foundation issue: #200
- Research issue: #204 — "[foundation-research] What is the authoritative multiplayer/networking model for co-op sync (authoritative server, host-authoritative, or lockstep), and how does that choice constrain latency handling and anti-cheat posture?"
- ADR linkage: `docs/adr/adr-00x-adopt-server-authoritative-co-op-sync-mode.md`
- Updated wiki path: `foundation/foundation-research-what-is-the-authoritative-mult.md`