# Foundation Research: Authoritative State and Persistence Model for Progression, Routines, Replays, and Seasonal Rankings

## Summary
Adopt a **hybrid persistence model**: keep progression, routines, and replay artifacts authoritative on the player’s local PC for instant, offline-resilient play, while using cloud-backed synchronization for account-linked progression snapshots, metadata, and seasonal ranking submissions. This preserves responsiveness and reliability for rhythm gameplay while enabling trusted asynchronous competition and cross-device continuity.

## Decision
Use a **local-first, cloud-backed hybrid authority model**.

Decision boundaries:
- Local authoritative domains: player progression state, routine configurations, and full replay artifacts.
- Cloud-backed domains: account-linked progression snapshots for backup/continuity, replay/score metadata needed for discovery and ranking workflows, and seasonal ranking submissions.
- Ranking trust boundary: seasonal rankings are determined from server-validated submissions, not raw local leaderboard writes.

Operational policy:
1. Gameplay writes state locally first to avoid latency and preserve offline UX.
2. Sync uploads deltas/snapshots when connectivity is available.
3. Seasonal score/replay submissions are wrapped in signed envelopes and evaluated by server-side validation heuristics before ranking inclusion.
4. Conflicts are resolved deterministically by domain using last-writer semantics where safe plus event-merge rules where needed.
5. Save formats are versioned with explicit forward migrations and rollback-safe backup steps.

Confidence: **Medium-High**.

## Alternatives Considered
1. **Fully cloud-authoritative state**
   - Pros: strongest central control and anti-cheat posture, single source of truth.
   - Cons: degraded responsiveness for latency-sensitive rhythm loops, poor offline behavior, higher infrastructure and operational complexity/cost.

2. **Fully local-only persistence**
   - Pros: lowest operational cost, excellent offline responsiveness, simplest runtime architecture.
   - Cons: no trustworthy seasonal rankings, weak cross-device continuity, limited account-linked recovery/backup guarantees.

## Evidence
- Product mode mix (single-player/co-op with asynchronous seasonal rivalry) favors local responsiveness for core play while requiring selective cloud trust for competition surfaces.
- PC-first platform assumptions with intermittent connectivity make offline-safe local authority a practical requirement.
- Incremental live-ops constraints for a small team are better aligned with selective cloud authority than a fully cloud-authoritative design.
- Risk analysis indicates key threats (tampered local data, sync conflicts, schema drift) are manageable with signed submissions, deterministic conflict handling, and explicit schema migration/versioning.

## Risks and Mitigations
- **Risk: Tampered local data affecting seasonal rankings.**
  - Mitigation: signed score/replay submission envelopes, server validation heuristics, and competition-scoped trust boundary that excludes unvalidated local writes.

- **Risk: Sync conflicts across devices.**
  - Mitigation: deterministic conflict policy by domain (last-writer where appropriate plus event-merge for mergeable records), with auditable sync metadata.

- **Risk: Schema drift across seasons and patches.**
  - Mitigation: versioned save schemas, explicit forward migrations, and tested rollback-safe backups before migration steps.

- **Risk: Operational complexity creep over time.**
  - Mitigation: keep cloud scope limited to account continuity and ranking-critical workflows; defer broader cloud authority unless telemetry and abuse patterns justify expansion.

## Traceability
- Foundation issue: #172
- Research issue: #176
- Research title: [foundation-research] What is the authoritative state and persistence model for player progression, routines, replays, and seasonal rankings (local-first, cloud-backed, or hybrid), including backup and migration strategy? for #172
- Related foundation pages:
  - `foundation/foundation-research-which-architecture-topology-sh.md`
  - `foundation/foundation-research-which-pc-runtime-engine-is-the.md`
  - `foundation/foundation-research-what-language-and-core-framewo.md`