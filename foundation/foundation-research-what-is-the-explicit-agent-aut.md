# Summary
Establish a two-tier agent autonomy boundary that preserves execution speed for implementation and gameplay-adjacent tuning within fixed guardrails, while requiring ADR escalation before merge for any change that alters product-defining constraints.

# Decision
Adopt and enforce a **two-tier autonomy boundary** for agent-authored decisions:

## 1) Autonomous tier (no ADR required)
Agents may decide and implement changes when all of the following are true:
- The change is an implementation detail, refactor, tooling/process adjustment, or gameplay-adjacent tuning.
- Core experience pillars and player promise remain unchanged.
- Progression economy structure and reward integrity remain unchanged.
- Multiplayer fairness/integrity posture remains unchanged.
- Data/privacy/security/compliance posture remains unchanged.
- Existing architecture contracts and approved mode boundaries are respected.

## 2) Escalation tier (ADR required before merge)
Agents must escalate through ADR when a change would:
- Shift core experience pillars, target fantasy, or player promise.
- Alter progression economy structure, monetization-sensitive balance, or season integrity assumptions.
- Change multiplayer fairness model, authority boundaries, anti-cheat posture, or trust assumptions.
- Modify data handling scope, privacy posture, security model, or compliance obligations.
- Redefine cross-team architecture contracts, foundational module boundaries, or long-lived platform commitments.
- Introduce irreversible decisions that materially constrain future product direction.

## Operating rules
- Treat `FOUNDATION.md` and accepted ADRs as canonical constraints.
- Use a mandatory ADR trigger checklist in PR workflow for escalation-tier indicators.
- Block merge for escalation-tier changes until ADR approval is recorded.
- Keep rationale and scope explicit in ADRs to prevent boundary drift.

# Alternatives Considered
## Broad autonomy with post-hoc review
Not selected. It increases risk of silent drift in core experience, economy, and fairness decisions before alignment is restored.

## ADR required for nearly all gameplay and architecture changes
Not selected. It over-constrains iteration speed and creates unnecessary process overhead for routine implementation and safe tuning.

## Human-only decisions for gameplay-adjacent tuning
Not selected. It reduces throughput without proportional risk reduction when guardrails and escalation triggers are explicit.

# Evidence
- Research conclusion for #188 recommends a two-tier boundary: autonomous execution for non-foundational tuning and mandatory ADR escalation for product-defining constraint changes.
- Existing foundation decisions already emphasize protected quality gates, architecture boundaries, authoritative state/fairness controls, and compliance baseline, which require explicit preservation under autonomous changes.
- The ADR at `docs/adr/adr-agent-autonomy-boundary-and-mandatory-escalati.md` provides the formal escalation anchor for boundary-triggering decisions.

# Risks and Mitigations
- **Risk:** Boundary ambiguity causes inconsistent escalation behavior.
  **Mitigation:** Maintain a concrete trigger checklist tied to pillars, economy, fairness, and compliance dimensions.

- **Risk:** Over-escalation slows delivery.
  **Mitigation:** Explicitly allow autonomous implementation/tuning when no product-defining constraint changes are triggered.

- **Risk:** Under-escalation introduces foundational drift.
  **Mitigation:** Enforce PR gating that requires declaring whether ADR triggers are present and blocks merge when unresolved.

- **Risk:** Rules become stale as product scope evolves.
  **Mitigation:** Review boundary criteria at major milestone changes and update ADR/FOUNDATION documentation together.

# Traceability
- Foundation issue: #180
- Research issue: #188 — "[foundation-research] What is the explicit agent autonomy boundary for architecture and gameplay-adjacent decisions versus mandatory ADR escalation? for #180"
- ADR: `docs/adr/adr-agent-autonomy-boundary-and-mandatory-escalati.md`
- Related foundation pages: CI/CD and branch protection policy, architecture model, authoritative state model, multiplayer authority model, and security/privacy/compliance baseline under `foundation/`.