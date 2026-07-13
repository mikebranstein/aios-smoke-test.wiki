# Foundation Research: Networking Model for Co-op Sync

## Summary
Use a **host-authoritative co-op model** for initial Co-op Sync: one player hosts and simulates shared routine state, the peer acts as client, and the backend performs server-side validation for session metadata and score submission on ranked/competitive surfaces. This best balances rhythm responsiveness, implementation complexity, and anti-cheat needs for an indie-scale, PC-first launch.

## Decision
Adopt **host-authoritative co-op** as the default networking model for the first Co-op Sync release.

Decision boundaries:
- One player host is authoritative for shared co-op routine state during a session.
- Non-host peer uses client-side prediction/input buffering to preserve timing feel.
- Backend authority is applied to post-run validation and ranked-result acceptance rather than full real-time simulation.
- Dedicated fully authoritative servers are deferred unless measured latency/error budgets or abuse rates require escalation.

Confidence: **Medium** (direction is well-supported by genre and cost/latency tradeoffs; final tuning depends on explicit latency/error budgets).

## Alternatives Considered
1. **Fully authoritative dedicated server**
   - Pros: strongest anti-cheat posture and consistency guarantees.
   - Cons: highest infrastructure/operations burden and increased risk to timing feel due to extra network path for real-time rhythm input.
2. **Lockstep/P2P**
   - Pros: lower backend burden and straightforward peer setup.
   - Cons: fragile under jitter/spikes, degraded experience when one peer performs poorly, weaker practical cheat resistance for competitive outcomes.

## Evidence
- Rhythm gameplay requires crisp local input feel; host-authoritative designs preserve immediate local responsiveness better than strict server-roundtrip authority in early-stage implementations.
- Compared with lockstep/P2P, host-authoritative generally tolerates real-world jitter more gracefully when paired with buffering/reconciliation.
- Project constraints indicate indie-scale team/budget and PC-first scope, making dedicated authoritative server operations less attractive for initial delivery.
- Competitive integrity needs can be narrowed to server-validated metadata/score acceptance, reducing real-time infra complexity while protecting ranked surfaces.

## Risks and Mitigations
- **Risk: Host advantage or manipulation.**
  - Mitigation: deterministic scoring windows, periodic reconciliation checks, and server-side post-run validation for ranked submissions.
- **Risk: Host disconnect or migration instability.**
  - Mitigation: explicit host-migration/rejoin rules, bounded pause/recovery windows, and state handoff constraints.
- **Risk: Sync drift in unstable networks.**
  - Mitigation: input buffering, correction thresholds, and reconciliation cadence tuned to acceptable RTT/jitter envelopes.
- **Risk: Assumption mismatch (co-op becomes high-stakes/esports-like).**
  - Mitigation: define escalation triggers for moving to stronger central authority when abuse rate, fairness incidents, or latency budgets demand it.

## Traceability
- Foundation issue: #172
- Research issue: #177
- Research title: [foundation-research] What networking model should co-op sync use (authoritative server, host-authoritative, or lockstep/P2P), and how does that decision align with latency tolerance and anti-cheat needs? for #172
- Related wiki context: `foundation/foundation-research-which-architecture-topology-sh.md` (modular monolith with selective services)
- References provided in source context: dedicated-server, host-authoritative, and lockstep/P2P tradeoff analysis summarized in research issue #177.