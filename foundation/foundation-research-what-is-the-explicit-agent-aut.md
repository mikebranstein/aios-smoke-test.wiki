# Foundation Research: Explicit Agent-Autonomy Boundary

## Summary
Adopt an explicit autonomy policy that allows agents to make bounded, low-risk implementation changes without prior approval, while requiring an ADR and human sign-off for architecture-level, scope-shifting, player-facing design, economy/progression, multiplayer/networking, data/privacy, or toolchain/governance decisions. This preserves engineering velocity for routine work and protects game vision coherence and irreversible choices.

## Decision
Establish a two-tier decision boundary for agent-driven changes.

1. **Agent-autonomous (no prior approval required):**
   - Bug fixes inside existing modules that do not change product scope.
   - Test additions/updates that validate intended behavior.
   - Documentation improvements and clarifications.
   - Refactors that preserve externally observable behavior and interfaces.

2. **ADR + human sign-off required before merge:**
   - Architecture-level changes (core topology, subsystem boundaries, authority model shifts).
   - Scope-shifting product decisions.
   - Player-facing design changes affecting experience expectations.
   - Economy/progression design or reward-balance policy changes.
   - Multiplayer/networking authority or trust-boundary changes.
   - Data/privacy handling, retention, or exposure changes.
   - Toolchain/governance policy changes that alter team operating rules.

3. **Operational enforcement:**
   - Use a decision matrix/checklist in PR templates.
   - Require ADR linkage for gated categories.
   - Apply CI/PR policy checks to enforce required approvals.

## Alternatives Considered
1. **Full agent autonomy for all code changes**
   - Pros: Maximum throughput and minimal approval latency.
   - Cons: High risk of design drift, inconsistent systems, and irreversible misalignment with project vision.

2. **Approval required for nearly all changes**
   - Pros: Strong governance and lower chance of unintended direction changes.
   - Cons: Excessive process drag, slower iteration, and reduced value from agent assistance.

## Evidence
- Research conclusion recommends bounded autonomy for low-risk implementation work and mandatory ADR/human review for high-impact decision classes.
- Governance pattern aligns with common software decision-rights frameworks that separate routine execution from strategic/irreversible choices.
- Context assumptions: small-to-mid team, repository as source of truth for game direction, and PR-centric agent workflows.
- Confidence assessed as **Medium-High** given mature governance precedent, with repository-specific process codification still needed.

## Risks and Mitigations
- **Risk: Boundary ambiguity leads to inconsistent classification.**
  - Mitigation: Publish a concrete decision matrix with examples and edge-case guidance.

- **Risk: Approval bottlenecks for gated changes.**
  - Mitigation: Define ADR reviewer ownership and turnaround SLAs.

- **Risk: Inconsistent enforcement across contributors and time.**
  - Mitigation: Add PR template gates and CI policy checks that fail when required ADR/sign-off is missing.

## Traceability
- Foundation issue: #172
- Research issue: #179
- Research title: "[foundation-research] What is the explicit agent-autonomy boundary for this repository: which architectural/code-change decisions can agents make without approval, and which require ADR/human sign-off? for #172"
- ADR link: Not applicable (to be created when a gated decision is proposed)
- Source artifact: Foundation research summary for explicit agent-autonomy boundary policy