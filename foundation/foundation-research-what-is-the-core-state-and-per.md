## Summary
Adopt a hybrid local-first, event-sourced profile persistence model: each player keeps an authoritative local save composed of SQLite state plus an append-only event log for progression, unlocks, routines/replays metadata, and a local leaderboard cache, with a staged path to cloud-backed continuity.

## Decision
Use a **hybrid local-first event-sourced model** as the core state and persistence approach.

Implementation direction:
- Keep a per-player local authoritative store (SQLite + append-only event log) for offline-capable progression and profile state.
- Persist cloud synchronization as **versioned snapshots + incremental event uplinks**.
- Require idempotent operation IDs for uplinks and server-assigned sequence numbers for canonical ordering.
- Apply deterministic merge rules by domain:
  - **Server-authoritative:** global leaderboards, ranked/anti-cheat-relevant fields.
  - **Client-authoritative:** offline cosmetic/preferences and other explicitly local-first fields.
  - **Conflict resolution:** logical clock ordering plus domain-specific reducers for progression fields.
- Version save schema explicitly and ship forward-only migration scripts.
- Treat replay payloads as chunked/compressed artifacts with retention controls to bound storage growth.

This preserves instant offline play and low-friction startup while enabling a controlled migration from local-first to cloud-backed continuity.

## Alternatives Considered
1. **Pure cloud-authoritative state:** stronger online integrity, but fails offline-first responsiveness and introduces early infrastructure dependency.
2. **Single local JSON blob with periodic upload:** simpler MVP implementation, but weak for schema migration safety, corruption recovery, and conflict handling (especially for co-op/replay metadata).

## Evidence
- The hybrid local-first event-sourcing pattern is widely used in progression-heavy game systems where offline responsiveness and later online continuity are both required.
- Versioned snapshots plus incremental events reduce sync bandwidth while preserving recoverability and replayable state transitions.
- Domain-scoped authority rules align with product constraints: anti-cheat integrity for ranked surfaces and immediate UX for offline player customization/progression.
- Deterministic reducers and idempotent sync semantics materially reduce duplicate-apply and conflict ambiguity risks.
- The approach matches current assumptions: PC-first launch, staged account/auth rollout, and moderate leaderboard concurrency.

## Risks and Mitigations
- **Risk:** Schema drift across client versions can break restore/sync.
  **Mitigation:** explicit save schema versioning, forward-only migration scripts, and migration test fixtures for each version step.
- **Risk:** Sync conflict edge cases can cause inconsistent progression projections.
  **Mitigation:** contract tests for merge reducers, deterministic conflict policies per domain, and replayable event audit trails.
- **Risk:** Replay payload growth can inflate local/cloud storage and transfer costs.
  **Mitigation:** chunked/compressed replay storage, retention/TTL policy, and metadata-first indexing with lazy payload fetch.
- **Risk:** Authority-boundary mistakes could leak cheatable fields to client authority.
  **Mitigation:** explicit field-level authority map enforced in sync contracts and server validation for ranked submissions.

## Traceability
- Foundation issue: #200
- Research issue: #205 — "[foundation-research] What is the core state and persistence model for player progression, unlocks, routines/replays, and leaderboards, including migration and backup strategy from local-first to cloud-backed data? for #200"
- ADR reference: `docs/adr/adr-00x-local-first-event-sourced-progression-stat.md`
- Related foundation pages:
  - `foundation/foundation-research-what-identity-account-model-is.md`
  - `foundation/foundation-research-what-is-the-authoritative-mult.md`
  - `foundation/foundation-research-what-architecture-topology-sho.md`