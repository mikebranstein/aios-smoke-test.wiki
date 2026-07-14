# Summary
Adopt **hosted client-server (dedicated authoritative servers)** as the default multiplayer model for Co-op Sync because it best balances latency tolerance, anti-cheat integrity, and sustainable operations for a rhythm-coordination experience.

# Decision
Use **hosted authoritative client-server** for Co-op Sync by default, with dedicated authoritative match servers (or equivalent pooled authoritative workers) as the canonical simulation authority.

Decision details:
- The server is authoritative for shared gameplay state, score-relevant events, combo-linked outcomes, and final match results.
- Clients prioritize responsive local feel with prediction/latency masking, then reconcile to server truth.
- Regional placement and session admission rules should minimize avoidable RTT variance for 2-player synchronization quality.
- Anti-cheat posture assumes server-side validation for critical events and rejects trust-based client claims for competitive or progression-sensitive outcomes.
- Infra cost is accepted as a strategic tradeoff for fairness, consistency, and player trust in a flagship co-op mode.

# Alternatives Considered
## Listen server (player-hosted authority)
Not selected. Lower operating cost, but introduces host advantage, host migration/disconnect fragility, and inconsistent session quality tied to player hardware and uplink conditions.

## Pure peer-to-peer (P2P)
Not selected. Lowest central hosting cost, but materially weaker cheat resistance and state consistency for score/progression-linked outcomes, with greater complexity in trust and arbitration.

## Hybrid fallback where non-critical sessions use listen/P2P
Partially considered. Could reduce cost in constrained scenarios, but not selected as default because mixed authority models increase complexity, player expectation mismatch, and quality variance.

# Evidence
- Research conclusion for issue #185 recommends hosted authoritative client-server as the best balance for Co-op Sync latency tolerance, anti-cheat needs, and operating cost.
- Co-op Sync is rhythm-coordination sensitive; synchronization quality and fairness directly affect perceived gameplay trust.
- Hosted authority eliminates host advantage and avoids most trust-based exploit classes present in listen/P2P approaches.
- Dedicated authority avoids listen-server migration/disconnect instability and improves consistency across heterogeneous player networks.
- Higher infrastructure spend is justified for a flagship co-op experience where reliability and integrity are core product values.

# Risks and Mitigations
- **Risk: Higher infrastructure and operations cost.**  
  **Mitigation:** Right-size capacity with short-lived match workers, autoscaling, and regional demand shaping; monitor cost-per-match and optimize server density.

- **Risk: Perceived input delay under poor network conditions.**  
  **Mitigation:** Use client prediction, reconciliation tuned to rhythm timing windows, jitter buffers, and strict region/quality gates for matchmaking.

- **Risk: Operational complexity and service reliability burden.**  
  **Mitigation:** Start with narrow authoritative scope for score-critical state, enforce SLOs, add robust observability, and stage rollouts with fallback admission controls.

- **Risk: Residual cheat vectors on clients (automation, memory tampering).**  
  **Mitigation:** Keep server validation for authoritative outcomes, add anomaly detection and enforcement pipelines, and protect high-value events with integrity checks.

# Traceability
- Foundation issue: #180
- Research issue: #185
- Research title: **[foundation-research] What multiplayer model should Co-op Sync use (hosted client-server, listen server, or P2P) to balance latency tolerance, anti-cheat needs, and operating cost? for #180**
- ADR reference: `docs/adr/adr-adopt-hosted-authoritative-client-server-model.md`
- Updated wiki page path: `foundation/foundation-research-what-multiplayer-model-should.md`