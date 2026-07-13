# Foundation Research: Authoritative State and Persistence Model for Progression, Routines, Replays, and Seasonal Rankings

## Summary
Adopt a **hybrid persistence model**: cloud authority for competitive and account-critical state, with local-first cached progression/routine state and replay files for responsive play and offline continuity. Reconnect reconciliation uses versioned timestamps plus deterministic conflict rules by domain. Replay artifacts are immutable, hash-addressed blobs to preserve integrity and deduplicate storage.

## Decision
Use a **cloud-authoritative + local-first hybrid model** with explicit authority boundaries.

Authority boundaries:
1. **Cloud-authoritative domains:**
   - seasonal rankings and competitive submissions,
   - economy/trust-sensitive account state,
   - canonical account profile needed for cross-device continuity.
2. **Local-first domains (with cloud backup/sync):**
   - active progression cache used during gameplay,
   - routine/configuration metadata for low-latency iteration,
   - replay artifact files stored locally and synced as immutable blobs.

Conflict-resolution policy:
1. **Rankings/economy:** server wins (client values never override accepted authoritative records).
2. **Personal routine metadata:** deterministic merge when fields are non-overlapping; otherwise latest valid write by versioned timestamp.
3. **Progression cache:** apply latest valid record version, preserving monotonic counters and rejecting stale regressions.
4. **Replay artifacts:** immutable content-hash blobs; duplicates are deduped by hash, and metadata updates reference blob IDs without mutating blob content.

Backup and migration policy:
1. Account-scoped encrypted cloud backups for recoverability.
2. Schema-versioned records/blobs with forward migration steps and compatibility gates.
3. Migration execution is idempotent, auditable, and blocked from ranked submission paths until required versions are met.

Operational expectations:
1. Gameplay writes local cache first for responsiveness and offline resilience.
2. Sync jobs reconcile on reconnect using domain rules above.
3. Ranked outcomes are accepted only from server-validated submission flows.

## Alternatives Considered
1. **Fully local authoritative model** (including rankings): rejected due to weak competitive integrity and high tamper risk.
2. **Fully cloud authoritative model for all gameplay writes:** rejected due to latency/offline degradation and poor creator workflow for routine iteration.
3. **Host/device-authoritative rankings with delayed moderation:** rejected because post-hoc moderation does not provide strong trust guarantees for seasonal ladders.

## Evidence
1. Research #176 recommends hybrid persistence with cloud authority for competitive surfaces and local-first continuity for progression/routines/replays.
2. Product context (PC-first, asynchronous rivalry, seasonal ladders) requires both low-latency local play and strong anti-cheat/trust boundaries for rankings.
3. Immutable replay blobs plus hash-based dedupe support integrity, reproducibility, and storage efficiency.
4. Versioned reconciliation and deterministic conflict rules reduce ambiguity during reconnect and migration.

## Risks and Mitigations
1. **Risk:** Reconciliation bugs create user-visible state regressions.
   **Mitigation:** deterministic per-domain conflict rules, monotonic counter guards, migration/version checks, and audit logs for merge outcomes.
2. **Risk:** Local cache corruption or device loss.
   **Mitigation:** encrypted account-scoped backups, periodic sync checkpoints, and recovery tooling keyed by canonical player identity.
3. **Risk:** Replay tampering or mismatch between replay and metadata.
   **Mitigation:** immutable hash-addressed blobs, server-side verification of metadata/blob references, and rejection of inconsistent hashes.
4. **Risk:** Migration introduces incompatible client/server states.
   **Mitigation:** schema version gates, idempotent migrations, staged rollout, and ranked-flow hard blocking until compatibility is confirmed.

## Traceability
- Foundation issue: **#172**
- Research issue: **#176** — *[foundation-research] What is the authoritative state and persistence model for player progression, routines, replays, and seasonal rankings (local-first, cloud-backed, or hybrid), including backup and migration strategy?*
- ADR: `docs/adr/adr-hybrid-authoritative-persistence-for-progressi.md`
- Supersedes prior wording on this page where local authority was overstated for competitive/account-trust domains; this update clarifies cloud authority boundaries and reconciliation policy.