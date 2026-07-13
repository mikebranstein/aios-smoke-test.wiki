# Foundation Research #161 - Canonical State and Persistence Strategy

## Summary
Adopt a hybrid authority model: local-first canonical state for offline progression and customization, and server-authoritative canonical state for competitive/ranked domains. Persist all domains through versioned save envelopes with deterministic merge rules, encrypted backups, and a migration pipeline to preserve player trust, competitive integrity, and operational recovery.

## Decision
Use a **domain-split authoritative persistence strategy**.

1. **Canonical authority by domain**
- **Local-first canonical:** solo/co-op progression state, non-competitive unlock progression, settings, and cosmetic preferences for offline responsiveness.
- **Server-authoritative canonical:** ranked/competitive outcomes, seasonal standings, anti-cheat-sensitive metrics, and leaderboard records.

2. **Save envelope standard (versioned and auditable)**
- Persist save payloads in a versioned envelope with fields: `player_id`, `domain`, `schema_version`, `revision` (monotonic), `checksum`, `timestamp`, and `source`.
- Require monotonic revision checks and checksum validation before acceptance.

3. **Deterministic conflict resolution by domain**
- **Competitive domains:** never accept client authority; client data is advisory only.
- **Progression domains:** merge at field level with monotonic counters; use last-writer-wins only for cosmetics/preferences.
- **Inventory/unlocks:** resolve through an append-only entitlement ledger to prevent item loss and support replay/audit.

4. **Backup and migration policy**
- Maintain encrypted local backups plus cloud backups where available.
- Use schema-versioned migrators with deterministic transforms and rollback checkpoints.
- Require migration validation against checksums and revision continuity.

## Alternatives Considered
1. **Full local authority for all data**
- Pros: maximum offline usability, minimal backend dependency.
- Cons: weak competitive integrity, high cheat/tamper risk, difficult authoritative dispute resolution.

2. **Full cloud authority for all data**
- Pros: centralized consistency and easier anti-cheat governance.
- Cons: poor offline experience, degraded resilience during outages, higher latency sensitivity.

3. **Hybrid authority by domain (chosen)**
- Pros: balances offline UX with competitive trust, supports auditable recovery and controlled migration.
- Cons: higher implementation complexity and stricter domain-boundary enforcement requirements.

## Evidence
- Research indicates the product must support strong offline play while enabling asynchronous rivalry and ranked trust.
- Competitive systems require server-side authority to maintain leaderboard integrity and anti-cheat posture.
- Versioned envelopes with monotonic revisions and checksums provide deterministic reconciliation and forensic traceability.
- Append-only entitlement ledgers are a proven pattern to avoid inventory loss during merge, replay, and migration operations.

## Risks and Mitigations
- **Risk:** Domain boundary mistakes can leak client-authoritative data into competitive systems.  
  **Mitigation:** Enforce explicit domain contracts, server-side validation gates, and reject-by-default ingestion for competitive writes.

- **Risk:** Merge complexity may introduce edge-case progression regressions.  
  **Mitigation:** Use deterministic merge specs per field class, golden test vectors, and telemetry on conflict outcomes.

- **Risk:** Migration errors can corrupt historical saves.  
  **Mitigation:** Versioned migrators, pre/post checksum verification, reversible checkpoints, and staged rollout with canary cohorts.

- **Risk:** Backup restore divergence between local and cloud copies.  
  **Mitigation:** Revision-based restore precedence rules, explicit operator runbooks, and user-visible recovery state markers.

## Traceability
- Foundation issue: #156
- Research issue: #161
- Research title: "[foundation-research] What is the canonical state and persistence strategy across local progression, cloud sync, and online competitive data (save authority, conflict resolution, backup, and migration)? for #156"
- ADR reference: `docs/adr/adr-hybrid-save-authority-and-persistence-domains.md`
- Alignment: Extends foundation architecture and identity decisions by defining authority boundaries and persistence mechanics for offline-first play with trusted competitive services.