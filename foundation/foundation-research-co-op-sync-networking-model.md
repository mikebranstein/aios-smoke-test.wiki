# Foundation Research - Co-op Sync Networking Model

## Summary
For Skyline Rhythm Co-op Sync (2-player), adopt a relay-assisted peer model (listen-host with managed relay/NAT traversal fallback) for launch. This provides lower latency and lower operating cost than dedicated authoritative servers while improving connection reliability and fairness compared with pure direct peer/listen-server approaches.

## Decision
Adopt **relay-assisted peer networking** as the launch networking model for Co-op Sync.

Implementation guardrails:
- Use host-based session simulation with managed relay fallback for NAT traversal/connectivity resilience.
- Keep score authority shared but validated through strict timing/input windows and deterministic state checks.
- Enforce deterministic routine state synchronization and bounded reconciliation behavior.
- Require host migration and rejoin rules with explicit session-state handoff constraints.
- Instrument fairness/connectivity telemetry and schedule post-MVP reassessment gates.

This decision is scoped to launch/MVP and should be revisited after production telemetry and abuse signals are available.

## Alternatives Considered
1. **Authoritative dedicated server**
   - Pros: strongest anti-cheat posture, consistent authority model, reduced host advantage.
   - Cons: higher recurring infrastructure/operations cost, additional latency for a 2-player rhythm loop, greater early-stage operational complexity.

2. **Pure listen-server / direct peer-to-peer**
   - Pros: lowest direct hosting cost, simpler early setup.
   - Cons: weaker NAT/connectivity reliability, increased host advantage risk, weaker fairness and abuse resistance without managed relay support.

3. **Relay-assisted peer (selected)**
   - Pros: best launch balance of responsiveness and cost, better practical connectivity than pure direct peer, workable fairness with validation guardrails.
   - Cons: still has host-advantage and migration complexity risks versus full authority servers.

## Evidence
- Research conclusion for #159 recommends relay-assisted peer as the best launch tradeoff for responsiveness, fairness controls, and sustainable cost in a 2-player rhythm title.
- Dedicated authority was assessed as strongest for fairness/anti-cheat but disproportionate in latency/ops burden for early-stage launch scope.
- Pure direct peer/listen-host was assessed as insufficiently reliable/fair without relay/NAT traversal and additional controls.
- Existing foundation direction is local-first with bounded online services, which aligns with relay-assisted peer as an incremental online model.

## Risks and Mitigations
- **Risk: Host advantage affecting fairness.**
  - Mitigation: validated scoring windows, deterministic sync checks, conservative acceptance rules, and anomaly telemetry.
- **Risk: Disconnects and host migration complexity.**
  - Mitigation: explicit host-migration state machine, rejoin constraints, relay fallback paths, and recovery timeout policies.
- **Risk: Cheating/abuse vectors in host-influenced sessions.**
  - Mitigation: anti-abuse validation rules, suspicious event logging, server-verified competitive submissions where applicable, and periodic policy tuning.
- **Risk: Model may not scale to future competitive requirements.**
  - Mitigation: milestone-based reassessment with criteria for upgrading portions of authority to dedicated services.

## Traceability
- Foundation issue: #156
- Research issue: #159 — "[foundation-research] What multiplayer networking model should power Co-op Sync (authoritative dedicated server, listen-server, or relay-assisted peer model) to balance responsiveness, fairness, and operational cost? for #156"
- ADR reference: `docs/adr/adr-adopt-relay-assisted-peer-networking-for-co-op-sync.md`
- Related foundation pages:
  - `foundation/skyline-rhythm-foundation-architecture-topology-for-mvp-and-near-term-scale.md`
  - `foundation/foundation-research-161-canonical-state-and-persistence-strategy.md`
  - `foundation/foundation-decision-160-identity-and-account-model.md`