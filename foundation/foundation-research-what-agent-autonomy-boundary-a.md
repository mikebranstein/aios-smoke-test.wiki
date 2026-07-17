## Summary
Adopt a guardrailed agent-autonomy policy that preserves execution speed for implementation-local decisions while requiring ADR escalation for irreversible or cross-cutting architectural decisions during foundation and feature-generation phases.

## Decision
Use **guardrailed autonomy with mandatory ADR escalation**.

Agents may decide without prior approval when all of the following are true:
- The decision is implementation-local and reversible.
- The change stays within locked foundation constraints and existing ADRs.
- It does not alter system boundaries, cross-team contracts, or governance standards.

Agents must escalate through an ADR before implementation when a change affects any of these architecture surfaces:
- Runtime/engine/platform choices.
- Data contracts and externally consumed schemas.
- Persistence model and migration strategy.
- Security/authentication/authorization model.
- CI/CD and deployment architecture.
- Observability standards and SLO instrumentation baselines.
- Feature-flag strategy and rollout governance.
- Any migration approach with irreversible operational impact.

Operational policy controls:
- Apply a decision-classification checklist in PR/issue workflow to classify "local" vs "architectural" decisions.
- Use a lightweight ADR template with an explicit response SLA so escalation does not stall delivery.
- Enforce policy via CI checks on changed architecture-sensitive files and configuration areas.

## Alternatives Considered
1. Full agent autonomy for architecture and implementation decisions.
   - Pros: maximal speed, minimal human gating.
   - Cons: high architecture drift risk, costly rework, inconsistent long-term system coherence.

2. Human approval for nearly all architectural and technical decisions.
   - Pros: high control and consistency.
   - Cons: throughput bottlenecks, reduced agent utility, slower foundation and feature delivery.

3. Guardrailed autonomy with ADR escalation (selected).
   - Pros: balances speed and coherence; preserves local execution velocity while protecting high-impact architecture.
   - Cons: requires clear boundaries and disciplined enforcement.

## Evidence
- The research synthesis recommends guardrailed autonomy with mandatory ADR escalation for irreversible or cross-cutting decisions.
- The approach aligns with common software governance practice: local autonomy plus explicit architecture governance for high-impact surfaces.
- It matches current assumptions: small team, rapid iteration, and no externally mandated compliance framework.
- Confidence is **medium**: fit is strong for current phase, with planned tuning after initial implementation cycle.

## Risks and Mitigations
- **Risk: Boundary ambiguity** may cause inconsistent escalation behavior.
  - **Mitigation:** maintain a concrete decision-classification checklist with examples and periodic calibration.

- **Risk: ADR overhead** may slow delivery.
  - **Mitigation:** enforce lightweight ADR template, strict scope for required ADR fields, and response SLA.

- **Risk: Inconsistent enforcement** across contributors and agents.
  - **Mitigation:** add CI policy checks on architecture-sensitive paths and require traceable ADR references in PRs.

- **Risk: Under-escalation of hidden cross-cutting effects**.
  - **Mitigation:** require explicit impact statement in PRs and reviewer confirmation for architecture-surface changes.

## Traceability
- Foundation issue: #200
- Research issue: #207
- Research title: [foundation-research] What agent-autonomy boundary and ADR escalation policy will govern which architectural decisions agents may make without approval during foundation and feature-generation phases? for #200
- ADR link: Not yet created (to be added when first escalation ADR is recorded)
- Related wiki area: foundation research decisions under `foundation/`