# Foundation Research: Networking Model for Co-op Sync

## Summary
Adopt a **host-authoritative co-op sync model** for Skyline Rhythm: one player hosts the authoritative session simulation while the peer sends timestamped inputs, with short local prediction/correction windows to preserve rhythm feel. This approach best fits latency-sensitive two-player co-op on PC-first scope, balancing responsiveness, implementation complexity, and moderate anti-cheat needs.

## Decision
Use **host-authoritative networking** as the default model for initial Co-op Sync.

Decision boundaries:
1. One player host is authoritative for real-time shared co-op simulation during a session.
2. The non-host peer sends timestamped inputs and uses short buffering/prediction with bounded correction windows.
3. Real-time dedicated server authority is out of MVP scope for co-op sync.
4. Competitive integrity is enforced outside host trust boundaries: ranked/seasonal outcomes rely on server-validated asynchronous submissions and replay/sanity validation workflows.

Operational expectations:
- Define explicit latency/jitter budgets and tune input buffer/correction windows to keep timing cadence stable.
- Capture network quality and correction telemetry to detect poor session quality and desync trends.
- Keep escalation criteria documented for when dedicated authoritative infrastructure becomes necessary.

## Alternatives Considered
1. **Dedicated authoritative servers (real-time):**
   - Pros: strongest cheat resistance and consistent authority model.
   - Cons: extra RTT harms beat-precision feel for latency-sensitive rhythm interactions; materially higher infrastructure and operational cost at MVP.

2. **Lockstep/P2P deterministic model:**
   - Pros: low infra cost and simple hosting assumptions.
   - Cons: highly sensitive to packet delay/loss; stalls/desync behavior is disruptive for timing-critical cadence and player experience.

## Evidence
- Research outcome for issue #177 recommends host-authoritative co-op as best fit for tight timing gameplay and small-session PC scope.
- Comparative tradeoff analysis indicates dedicated server authority improves anti-cheat but adds latency/cost pressure inappropriate for initial co-op goals.
- Lockstep/P2P was assessed as insufficiently tolerant to jitter/loss for rhythm-critical responsiveness and cadence stability.
- Existing foundation decisions emphasize preserving low-latency gameplay while applying server trust boundaries where integrity requirements are highest.

## Risks and Mitigations
- **Risk: Host trust can be abused (score/session tampering).**
  **Mitigation:** keep ranked/seasonal acceptance server-validated; require replay/sanity checks and flag suspicious runs.

- **Risk: Host-client desync under jitter or packet loss.**
  **Mitigation:** enforce bounded prediction/correction windows, add rollback/reconciliation safeguards where needed, and track correction frequency telemetry.

- **Risk: Variable player experience based on host network quality.**
  **Mitigation:** gate matchmaking/session quality with minimum network thresholds, surface quality indicators, and provide host handoff/reconnect policies where feasible.

- **Risk: Future competitive real-time modes may outgrow host-authoritative limits.**
  **Mitigation:** document measurable migration triggers (abuse rate, latency/error budget misses, concurrency scale) and maintain a path to dedicated authority for future phases.

## Traceability
- Foundation issue: #172
- Research issue: #177
- Research title: "[foundation-research] What networking model should co-op sync use (authoritative server, host-authoritative, or lockstep/P2P), and how does that decision align with latency tolerance and anti-cheat needs? for #172"
- ADR reference: `docs/adr/adr-co-op-sync-networking-uses-host-authoritative.md`
- Related foundation pages:
  - `foundation/foundation-research-which-architecture-topology-sh.md`
  - `foundation/foundation-research-what-is-the-authoritative-stat.md`