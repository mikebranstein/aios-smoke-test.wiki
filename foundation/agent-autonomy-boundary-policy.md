# Agent Autonomy Boundary Policy

## Summary
Define an explicit two-tier autonomy boundary for repository agents: agents may execute localized, reversible, low-blast-radius work within established architecture without prior approval, while architecture-shifting or high-impact decisions require an ADR and human approval before implementation.

## Decision
Adopt a **tiered autonomy policy** for agent-driven work.

**Tier 1: Autonomous (no pre-approval required)**
Agents may proceed unassisted when all conditions are true:
1. Change is reversible and localized (low blast radius).
2. Change stays within existing architectural boundaries and runtime model.
3. Change does not alter public data contracts or externally consumed APIs.
4. Security/privacy posture is unchanged.
5. Dependency changes are patch/minor only and do not shift platform/runtime assumptions.

Examples in scope:
- Bug fixes in existing modules.
- Test additions/updates.
- Documentation updates.
- Localized refactors that preserve behavior/contracts.
- Patch/minor dependency updates with no contract/runtime impact.

**Tier 2: Escalation required (ADR + human approval before merge/implementation)**
Agents must escalate when a change affects any of:
1. Core architecture or subsystem boundaries (including gameplay/system ownership boundaries).
2. Data contracts, persistence contracts, network schemas, or public API shape.
3. Build/deploy/runtime stack, platform assumptions, or engine/runtime strategy.
4. Security/privacy posture, trust boundaries, permissions, data handling, or compliance implications.
5. Introduction/removal of major dependencies, or dependency changes with architectural/runtime impact.

**Operational controls**
- Maintain a concrete allowlist/escalation matrix in contributor guidance.
- Require escalation checklist items in PR templates.
- Use CODEOWNERS gates for ADR-required scopes.
- Review autonomy boundary effectiveness on a regular cadence and adjust examples/triggers.

Confidence: **MEDIUM-HIGH**.

## Alternatives Considered
1. **Permissive autonomy for most decisions**
   - Pros: fastest throughput and low coordination overhead.
   - Cons: elevated architectural drift risk, inconsistent long-term direction, and harder post-hoc governance.

2. **Strict approval-first for most changes**
   - Pros: strongest control and decision consistency.
   - Cons: slower iteration, higher maintainer bottlenecks, and reduced agent leverage for routine delivery.

3. **Tiered guardrail model (selected)**
   - Pros: balances execution speed with governance; preserves day-to-day delivery while protecting high-impact decisions.
   - Cons: requires clear boundary definitions and disciplined escalation practices.

## Evidence
- Research #163 recommends a two-tier boundary: autonomous for reversible, localized work; ADR + human approval for architectural, dependency, contract, security/privacy, and platform shifts.
- The approach aligns with governance patterns that reduce architectural drift while retaining rapid iteration for routine engineering tasks.
- Project context (creative game development) benefits from quick execution loops but needs explicit guardrails to preserve coherence over time.

## Risks and Mitigations
- **Risk: Boundary ambiguity causes inconsistent escalation decisions.**
  - **Mitigation:** Publish and maintain an explicit decision matrix with concrete examples and escalation triggers.

- **Risk: Approval bottlenecks slow delivery.**
  - **Mitigation:** Define lightweight ADR templates, clear ownership via CODEOWNERS, and target review SLAs.

- **Risk: Dependency creep through “small” updates.**
  - **Mitigation:** Enforce dependency policy distinguishing patch/minor from major-impact changes, with mandatory escalation for runtime/contract implications.

- **Risk: Policy drift as architecture evolves.**
  - **Mitigation:** Periodic policy review and updates tied to major foundation decisions.

## Traceability
- Foundation issue: **#156**.
- Research issue: **#163** — *[foundation-research] What is the explicit agent-autonomy boundary for this repository: which architectural and dependency decisions agents may make unassisted, and which changes must be escalated via ADR/human approval? for #156*.
- ADR reference: `docs/adr/adr-agent-autonomy-boundary-and-escalation-rules.md`.
- Source synthesis: Foundation research summary and wiki brief for **Agent Autonomy Boundary Policy**.