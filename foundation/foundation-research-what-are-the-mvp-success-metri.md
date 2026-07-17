## Summary
Define explicit MVP go/no-go constraints for Skyline Rhythm so foundation decisions remain measurable, cost-bounded, and compliant while preserving core rhythm gameplay quality.

## Decision
Adopt the following MVP hard constraints and success metrics for all foundation-level technical and product decisions:
- Performance: sustain a minimum of 60 FPS at 1080p on medium settings on the agreed baseline target hardware.
- Responsiveness: keep p95 input-to-feedback latency under 100 ms.
- Frame pacing: maintain stable frame time under 16.7 ms without sustained spikes.
- Operating cost: enforce an online/service cost ceiling per monthly active player and prioritize offline-first core playability.
- Privacy/compliance: implement privacy-by-default telemetry and do not collect sensitive personal data beyond account and operational requirements.

Any proposal that cannot meet these constraints must be treated as no-go for MVP scope unless explicitly re-scoped and re-approved.

## Alternatives Considered
1. No explicit hard constraints during MVP: rejected because it increases delivery and operating risk and weakens go/no-go decision quality.
2. Performance-first only (ignore cost/privacy constraints): rejected because it can create unsustainable live-service costs and compliance exposure.
3. Aggressive live-only feature emphasis: rejected because it undermines offline resilience and raises dependence on online spend before product-market fit.

## Evidence
The foundation research summary for issue #201 recommends these exact constraints as the best fit for the early stage: preserving rhythm feel (performance and latency), controlling operating risk (cost ceiling and offline-first), and keeping compliance manageable (privacy-by-default telemetry).

## Risks and Mitigations
- Risk: baseline hardware target is underspecified and teams optimize for different machines.
  Mitigation: publish and version a single baseline hardware profile tied to this page.
- Risk: latency budget regressions occur late in development.
  Mitigation: add continuous measurement gates for p95 latency and frame pacing in regular performance checks.
- Risk: online cost ceiling is set without realistic usage assumptions.
  Mitigation: review MAU cost model monthly and adjust feature rollout behind cost guardrails.
- Risk: telemetry scope creep introduces compliance risk.
  Mitigation: require telemetry schema review with data-minimization checks before release.

## Traceability
- Foundation issue: #200
- Research issue: #201
- Research title: [foundation-research] What are the MVP success metrics and hard constraints (performance budget, online cost ceiling, privacy/compliance, and target hardware spec) that define go/no-go for Skyline Rhythm foundation decisions? for #200
- Source summary: Recommend explicit MVP constraints for 60 FPS baseline performance, p95 latency <100 ms, stable frame pacing, MAU-linked online cost ceiling with offline-first core playability, and privacy-by-default telemetry.