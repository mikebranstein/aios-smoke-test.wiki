## Summary
Adopt an event-sourced, local-first progression persistence model that stores an append-only gameplay event log plus periodic player-state snapshots, with immutable content IDs for routines/replays and derived leaderboard views, and a staged path to cloud-backed sync.

## Decision
Use an **event-sourced local-first core state model** for MVP and early live phases:
- Persist gameplay/progression changes as an append-only event log.
- Materialize current player state (profile, progression, unlocks) via deterministic projection and periodic snapshots.
- Store routines/replays with immutable content IDs and metadata references.
- Treat leaderboards as derived views from submitted/validated score events.
- Version all persistence schemas and migrations with deterministic, tested upgrade steps.
- Enable cloud migration via dual-write sync once authentication/account-linking is enabled, keeping local-first responsiveness as baseline behavior.

This decision optimizes for instant offline play, low early operational complexity, replay/audit fidelity, and a controlled migration path to cloud-backed backups and online features.

## Alternatives Considered
1. Pure normalized relational save-state model.
   - Pros: straightforward querying and familiar CRUD patterns.
   - Cons: brittle long-term migrations, weaker replay/audit fidelity, and poorer event history traceability for progression and leaderboard derivation.
2. Cloud-authoritative persistence from day one.
   - Pros: stronger consistency and anti-cheat posture immediately.
   - Cons: conflicts with local bootstrap speed, increases auth/deployment/ops complexity too early, and degrades offline-first MVP goals.

## Evidence
- The project is PC-first and early-stage, favoring low-latency local responsiveness and low ops burden.
- Event sourcing plus snapshots is a proven pattern for reconstructable history, deterministic state projection, and migration resilience.
- Immutable IDs for routines/replays improve reproducibility, sharing integrity, and auditability.
- Dual-write cloud sync after auth provides a practical bridge from single-device local use to account-backed continuity.
- Readiness impact is positive for CI and delivery: deterministic fixtures, migration testability, and observability hooks for migration/sync/compaction.

## Risks and Mitigations
- Migration bugs across schema versions.
  - Mitigations: explicit migration contract tests, version-gated rollout, rollback snapshots, and forward-only migration discipline.
- Leaderboard trust/cheat exposure in local-first mode.
  - Mitigations: server-side score validation tiers when cloud services are enabled, provenance tagging, and suspicious-score review controls.
- Event log growth and storage pressure.
  - Mitigations: compaction policies, snapshot retention windows, archival strategy, and bounded replay retention by policy.
- Sync conflicts after account linking/multi-device expansion.
  - Mitigations: deterministic conflict rules, idempotent event ingestion, and reconciliation telemetry.

## Traceability
- Foundation issue: #200
- Research issue: #205
- Research title: [foundation-research] What is the core state and persistence model for player progression, unlocks, routines/replays, and leaderboards, including migration and backup strategy from local-first to cloud-backed data? for #200
- Related foundation page: `foundation/foundation-research-what-architecture-topology-sho.md` (aligns service boundaries with progression/profile and leaderboard domains)
- Confidence: Medium, pending final anti-cheat strictness and replay retention target decisions.