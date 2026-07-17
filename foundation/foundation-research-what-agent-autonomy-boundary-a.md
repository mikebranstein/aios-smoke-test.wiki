# Agent Autonomy Boundary and ADR Escalation Policy

## Summary
Adopt a tiered agent-autonomy policy for foundation and feature-generation phases: agents may self-approve low-blast-radius implementation decisions, while cross-cutting or irreversible architectural decisions require ADR escalation and human approval.

## Decision
Use a **three-tier autonomy boundary with mandatory ADR escalation for Tier 2/3 decisions**.

- **Tier 1 (agent self-approve):** localized implementation details within existing module boundaries, naming choices, test strategy, and non-breaking refactors.
- **Tier 2 (ADR + human approval required):** changes to architecture boundaries, persistence model/schema/migration path, authentication/authorization model, CI baseline, non-production deployment topology, observability baseline, or feature-flag framework.
- **Tier 3 (ADR + explicit governance sign-off required):** irreversible or platform-coupling decisions with long-lived operational impact.

Operating policy:
1. Agents must classify each non-trivial decision against a decision matrix before implementation.
2. If a decision touches Tier 2 or Tier 3 scope, implementation must not begin until ADR review approval is recorded.
3. Provisional decisions are allowed only when explicitly labeled time-sensitive, with mandatory ADR follow-up and review within SLA.
4. Reviewer assignment uses a default approver rotation with a fallback approver to prevent stalls.

## Alternatives Considered
1. **Full agent autonomy for all technical decisions:** improves short-term speed but materially increases architectural drift, rework risk, and audit gaps.
2. **Human approval for nearly all changes:** maximizes control but significantly slows throughput and reduces practical agent leverage during foundation work.

## Evidence
- The project is in foundation stage, where many decisions create long-term coupling and rework cost.
- A tiered boundary preserves delivery speed for reversible/local choices while protecting high-impact architecture surfaces.
- Mandatory ADR checkpoints improve auditability, accountability, and cross-functional alignment for durable decisions.
- Lightweight ADR templates and a 24-hour reviewer SLA reduce process overhead while maintaining governance.
- Confidence is **medium**: recommendation aligns with established software governance practice, though team reviewer capacity/SLA discipline is inferred.

## Risks and Mitigations
- **Risk:** Ambiguous policy interpretation causes inconsistent escalation.  
  **Mitigation:** Maintain a concrete decision matrix with positive/negative examples and enforce classification in PR templates.
- **Risk:** ADR overhead slows implementation.  
  **Mitigation:** Use a lightweight ADR template, strict review SLA, and allow explicitly flagged provisional decisions with follow-up.
- **Risk:** Approval bottlenecks block progress.  
  **Mitigation:** Use explicit approver rotation and a documented fallback approver path.

## Traceability
- Foundation issue: #200
- Research issue: #207
- Research title: "[foundation-research] What agent-autonomy boundary and ADR escalation policy will govern which architectural decisions agents may make without approval during foundation and feature-generation phases? for #200"
- ADR reference: `docs/adr/adr-agent-autonomy-boundary-and-escalation-policy.md`
- Source summary: tiered autonomy recommendation with mandatory ADR escalation for cross-cutting/irreversible decisions, including alternatives and risk mitigations.