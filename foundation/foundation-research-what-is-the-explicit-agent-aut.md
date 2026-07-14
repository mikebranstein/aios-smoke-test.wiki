# Summary
Define a two-tier autonomy boundary so agents can move quickly on implementation and gameplay tuning inside approved constraints, while decisions with product, architectural, security, or long-lived platform impact must be escalated through an ADR.

# Decision
Adopt a **two-tier decision boundary** for agent autonomy:

- **Autonomous tier (no ADR required):** agents may decide implementation details, refactors, and gameplay-tuning changes that remain within locked foundation pillars, approved mode scope, and documented guardrails.
- **Escalation tier (ADR required):** agents must escalate any change that alters core loop/pillars, player promise, progression economy structure, mode definitions, cross-team architecture contracts, data/privacy/security posture, or introduces irreversible platform/tooling commitments.

Operational guardrails:
- Maintain a written trigger checklist for ADR-required changes.
- Treat `FOUNDATION.md` as the canonical constraint source.
- Require explicit human decision records for all escalated items.

# Alternatives Considered
1. **Broad agent autonomy with post-hoc review**
   - Benefit: fastest short-term throughput.
   - Rejected because it increases drift, rework, and risk of silent product/architecture divergence.
2. **ADR for most decisions**
   - Benefit: high consistency and governance clarity.
   - Rejected because it slows iteration and reduces experimentation velocity for routine execution decisions.

# Evidence
- The research conclusion for issue #188 recommends this boundary as the best speed/coherence tradeoff for a small-to-mid team with fast iteration.
- Governance practice in software/game delivery supports lightweight autonomy for local decisions and mandatory formal review for high-blast-radius decisions.
- The boundary aligns with existing foundation pages that already lock key constraints (runtime/networking, multiplayer authority, identity, and authoritative state), indicating these areas should remain in ADR-required scope when materially changed.
- Confidence is **MEDIUM-HIGH**: pattern is well-established; exact thresholds should be calibrated after early sprint usage.

# Risks and Mitigations
- **Risk: Boundary ambiguity causes inconsistent escalation.**
  - **Mitigation:** publish and version a concrete ADR trigger checklist with examples and anti-examples.
- **Risk: ADR process becomes a bottleneck.**
  - **Mitigation:** define ADR SLA targets, rotate owners/reviewers, and use a lightweight template for rapid turnaround.
- **Risk: Teams bypass governance under delivery pressure.**
  - **Mitigation:** add periodic governance audits and enforce escalation checks in planning/review workflows.
- **Risk: Over-conservative escalation reduces experimentation speed.**
  - **Mitigation:** keep autonomous tier broad for reversible, local changes and revisit trigger thresholds after sprint retrospectives.

# Traceability
- Foundation issue: #180
- Research issue: #188
- Research title: "[foundation-research] What is the explicit agent autonomy boundary for architecture and gameplay-adjacent decisions versus mandatory ADR escalation?"
- Canonical constraints reference: `FOUNDATION.md`
- Related foundation governance/architecture context:
  - `foundation/ci-cd-and-branch-protection-for-agent-authored-cha.md`
  - `foundation/foundation-research-what-engine-runtime-and-networ.md`
  - `foundation/foundation-research-what-multiplayer-model-should.md`
  - `foundation/foundation-research-what-identity-account-model-is.md`
  - `foundation/foundation-research-what-is-the-authoritative-stat.md`