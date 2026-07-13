# Foundation Research: Explicit Agent-Autonomy Boundary

## Summary
Define and enforce a two-tier agent-autonomy boundary: agents may make low-risk, reversible, convention-preserving implementation changes without prior approval, while architecture, scope, interface, data, security, dependency, CI/release, and other cross-cutting decisions require an ADR and explicit human sign-off before merge.

## Decision
Adopt the following policy for this repository.

1. **Agent-autonomous changes (no prior approval required):**
   - Bug fixes within existing modules that do not change architecture or product intent.
   - Test additions/updates aligned to current intended behavior.
   - Documentation updates directly tied to implemented code or clarified behavior.
   - Non-breaking refactors confined to existing architecture and public contracts.

2. **ADR + human sign-off required before merge:**
   - Architecture/topology changes (subsystem boundaries, authority model, deployment shape).
   - Gameplay/design-intent shifts or scope-changing product decisions.
   - Public interface or data contract changes (APIs, file formats, integration contracts).
   - Persistence/networking model changes.
   - Security/privacy posture changes.
   - Dependency stack/toolchain changes with material project impact.
   - CI/release/governance policy changes.
   - Cross-cutting project-structure changes that alter ownership or development flow.

3. **Operational guardrails:**
   - Every PR includes a **change-classification checklist** (autonomous vs ADR-required).
   - ADR trigger conditions are explicit and reviewed during PR triage.
   - Boundary policy is re-reviewed periodically and adjusted based on delivery outcomes.

## Alternatives Considered
1. **Full agent autonomy:** highest throughput, but high risk of design drift, inconsistent foundations, and difficult-to-reverse decisions.
2. **Approval for all non-trivial changes:** maximum control and consistency, but excessive process drag for a foundation-stage repository.
3. **Selected approach (two-tier boundary):** balances momentum and safety by allowing routine implementation work while reserving strategic and irreversible decisions for ADR + human sign-off.

## Evidence
- Research conclusion recommends a two-tier boundary as best fit for foundation-stage progress with governance.
- Existing foundation decisions in this wiki already establish intentional boundaries (architecture, persistence, networking, stack), which are high-impact and should remain ADR-governed.
- Assumptions used in analysis: small core team, GitHub PR workflow, and agents operating on code/docs rather than live production systems.
- Confidence level: **Medium** (principle-driven and stage-appropriate, pending validation against real cadence and review load).

## Risks and Mitigations
- **Risk: Boundary ambiguity** leading to inconsistent PR decisions.  
  **Mitigation:** Required PR classification checklist with concrete examples and ADR triggers.
- **Risk: Approval bottlenecks** slowing delivery.  
  **Mitigation:** Keep autonomous scope broad for low-risk changes; define lightweight ADR review SLA.
- **Risk: Silent scope creep** via cumulative “small” changes.  
  **Mitigation:** Periodic policy review and retrospective sampling of merged autonomous PRs.
- **Risk: Overly strict interpretation discourages useful agent contribution.**  
  **Mitigation:** Publish positive examples of allowed autonomous work and maintain escalation path for borderline cases.

## Traceability
- Foundation issue: #172
- Research issue: #179
- Research title: **[foundation-research] What is the explicit agent-autonomy boundary for this repository: which architectural/code-change decisions can agents make without approval, and which require ADR/human sign-off? for #172**
- Related ADR: `docs/adr/adr-agent-autonomy-and-approval-boundaries.md`
- Related wiki page updated: `foundation/foundation-research-what-is-the-explicit-agent-aut.md`