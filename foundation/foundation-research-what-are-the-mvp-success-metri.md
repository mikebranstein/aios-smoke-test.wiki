## Summary
Adopt a single-PC-first MVP operating envelope as the go/no-go gate for Skyline Rhythm foundation decisions, with explicit thresholds for performance, responsiveness, online operating cost, privacy/compliance, and target hardware.

## Decision
Use the following hard constraints and success metrics for MVP scope decisions:

- **Performance budget:** 60 FPS locked at 1080p on target hardware in gameplay arenas.
- **Frame-time budget:** scene/frame-time p95 <= 16.7 ms in gameplay arenas.
- **Responsiveness budget:** input-to-feedback latency p95 <= 100 ms.
- **Target hardware floor:** GTX 1060 / RX 580 class GPU, 16 GB RAM, and 4-core CPU equivalent (Windows PC-first), with controller and keyboard support.
- **Online cost ceiling:** <= USD $0.05 DAU/day for MVP, favoring asynchronous leaderboard/event flows and limited optional co-op sessions over always-on authoritative simulation for all modes.
- **Privacy/compliance baseline:** data minimization, no biometric/sensitive data collection, COPPA-safe age-gating posture, GDPR/CCPA user-rights workflows, and encrypted telemetry identifiers.

Any foundation or feature proposal that cannot satisfy these constraints is **no-go for MVP** unless re-scoped and explicitly re-approved.

## Alternatives Considered
1. **120 FPS / ultra-low-latency target immediately**
   - Pros: stronger competitive feel and future-ready performance posture.
   - Cons: substantially higher optimization risk and QA burden for MVP timeline.
2. **Cloud-heavy synchronous services for progression/co-op by default**
   - Pros: richer live-service feature set earlier.
   - Cons: exceeds MVP cost/operations readiness and increases delivery risk.
3. **Broad low-spec target at 30 FPS**
   - Pros: wider potential hardware reach.
   - Cons: undermines rhythm precision and core gameplay promise.

## Evidence
- Project vision prioritizes rhythm feel and expressive mastery; low latency and stable frame pacing are first-order quality constraints.
- A single-PC-first envelope aligns with current team/stage assumptions (PC-only MVP, small team, no real-money economy, limited-scope co-op).
- Explicit numeric gates improve go/no-go decision quality and reduce ambiguity in architecture tradeoffs.
- Cost ceiling and asynchronous-first online posture reduce risk of premature backend and operations complexity.
- Early privacy/compliance baselines reduce late-stage rework risk while keeping MVP scope practical.
- Confidence is **medium**: thresholds are defensible now and should be revalidated with prototype telemetry.

## Risks and Mitigations
- **Risk:** Low-end frame spikes violate frame-time/latency targets.
  - **Mitigation:** enforce frame-time budgeting per subsystem, add CI perf gates, and block merges that regress p95 thresholds.
- **Risk:** Online costs creep above ceiling as features expand.
  - **Mitigation:** set per-feature cost budgets, instrument DAU-cost telemetry, and define kill switches for cost-heavy features.
- **Risk:** Privacy/compliance obligations discovered too late.
  - **Mitigation:** perform early data-mapping, implement compliance checklist before telemetry/auth rollout, and keep data collection minimal by default.

## Traceability
- Foundation issue: #200
- Research issue: #201 — "[foundation-research] What are the MVP success metrics and hard constraints (performance budget, online cost ceiling, privacy/compliance, and target hardware spec) that define go/no-go for Skyline Rhythm foundation decisions? for #200"
- ADR reference: `docs/adr/adr-00x-mvp-success-metrics-and-hard-constraints-f.md`
- Source basis: foundation research synthesis for MVP operating envelope and alternatives in issue #201.