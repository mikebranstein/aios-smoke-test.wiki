# Authoritative State Model for Scoring, Progression, and Seasonal Leaderboards

## Summary
This page defines the authoritative state model for scoring, progression, and seasonal leaderboards across offline play, co-op sessions, and async rivalry modes. The selected approach combines local deterministic event-sourcing for responsive gameplay with server-authoritative validation and canonical storage for competitive outcomes.

## Decision
Adopt a hybrid authoritative state model:

- Use local deterministic event-sourcing as the runtime authority for moment-to-moment scoring and progression during offline and co-op sessions.
- Require signed run manifests, deterministic replay hashes, and server-side validation for seasonal leaderboard submissions and async rivalry outcomes.
- Persist validated competitive outcomes to a server-authoritative canonical ledger before any leaderboard write.

This balances low latency and offline resilience with competitive integrity.

## Alternatives Considered
1. Fully server-authoritative runtime state across all modes.
   - Pros: Strong integrity and centralized control.
   - Cons: Poor offline support, higher latency, increased operational complexity and cost.
2. Fully client-authoritative state with periodic sync.
   - Pros: Best responsiveness and simpler implementation.
   - Cons: Weak trust for competitive systems and higher exploit/tampering risk.

## Evidence
- The mode mix includes offline play, co-op sessions, and async rivalry, which requires both responsiveness and anti-tamper controls.
- Industry practice for mixed offline/competitive games commonly uses deterministic local simulation plus server validation for ranked outcomes.
- Confidence is MEDIUM-HIGH based on fit to project constraints: PC-first deployment, available account identity, and moderate anti-cheat budget.

## Risks and Mitigations
- Co-op desync or replay divergence.
  - Mitigation: Lockstep tick protocol, versioned simulation contract, and divergence detection.
- Fraudulent leaderboard submissions.
  - Mitigation: Hardware/account-bound signing, anomaly detection, and audit queue review.
- Seasonal migration errors.
  - Mitigation: Immutable season snapshots, migration rehearsals, and rollback scripts.

## Traceability
- Foundation issue: #180
- Research issue: #183
- Research title: [foundation-research] What is the authoritative state model for scoring, progression, and seasonal leaderboards across offline play, co-op sessions, and async rivalry modes? for #180
- Source summary: Hybrid model recommendation with comparative alternatives, risk analysis, assumptions, and confidence assessment from issue #183.