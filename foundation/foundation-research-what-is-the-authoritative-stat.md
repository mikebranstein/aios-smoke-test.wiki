# Summary
Adopt an event-sourced, server-authoritative canonical progression ledger with mode-specific projections so scoring and progression remain consistent across offline solo play, co-op sessions, and async rivalry seasons while preserving responsiveness and competitive integrity.

# Decision
Use a canonical **server-authoritative progression ledger** as the system of record for scoring facts, progression mutations, and season-eligible outcomes.

Operational model:
- During offline and co-op runtime, clients write to a **local append-only event journal** for low-latency gameplay continuity.
- On reconnect or session close, clients submit a **signed session manifest** plus event stream metadata.
- The backend performs deterministic validation/merge and commits accepted facts to the canonical ledger.
- Leaderboards are **season-scoped projection views** derived from the canonical ledger, gated by anti-cheat validation tiers.
- Separate immutable scoring facts from mutable read models (progression and leaderboard projections) to allow projection evolution without rewriting historical facts.

This replaces ambiguous hybrid authority by making canonical authority explicit at the server ledger while retaining offline-first capture and deterministic reconciliation.

# Alternatives Considered
1. Fully server-authoritative live runtime for all modes.
   - Pros: maximal central control and anti-cheat posture.
   - Cons: poor offline behavior and degraded playability under unreliable connectivity.

2. Primarily client-authoritative progression with asynchronous upload.
   - Pros: simplest offline UX and low infrastructure burden.
   - Cons: weak trust model for competitive outcomes and high tamper risk.

3. Per-mode disconnected state models (separate logic for offline/co-op/rivalry).
   - Pros: local optimization per mode.
   - Cons: consistency drift, duplicated rules, and complex cross-mode reconciliation.

# Evidence
- Research conclusion recommends a server-authoritative canonical ledger with mode-specific projections as the best fit for cross-mode consistency and offline-first requirements.
- Signed session manifests and deterministic merge semantics support reconnect reconciliation without blocking local progression during offline/co-op play.
- Season leaderboard integrity improves when only anti-cheat-validated canonical facts are eligible for projection into ranked views.
- Event-sourcing cleanly separates immutable scoring events from derived read models, enabling projection changes across seasons without historical data loss.

# Risks and Mitigations
- Risk: Manifest spoofing or tampered local journals.
  - Mitigation: Signature verification, replay/hash validation, monotonic sequence checks, and rejection/quarantine pipelines.

- Risk: Merge conflicts or nondeterministic reconciliation after reconnect.
  - Mitigation: Deterministic ordering rules, idempotent event ingestion, and strict schema/versioned manifest contracts.

- Risk: Projection lag causing player-visible leaderboard delay.
  - Mitigation: Bounded-latency projection workers, freshness SLOs, and UI states that distinguish pending vs validated standings.

- Risk: Rule evolution across seasons invalidates comparability.
  - Mitigation: Season-scoped projection definitions, explicit ruleset versioning, and immutable historical season snapshots.

# Traceability
- Foundation issue: #180
- Research issue: #183
- Research title: "[foundation-research] What is the authoritative state model for scoring, progression, and seasonal leaderboards across offline play, co-op sessions, and async rivalry modes? for #180"
- ADR: `docs/adr/adr-authoritative-state-model-for-scoring-progress.md`
- Supersedes/updates prior content at: `foundation/foundation-research-what-is-the-authoritative-stat.md`