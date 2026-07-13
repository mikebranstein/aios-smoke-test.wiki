# Foundation Research #162 - Security and Compliance Launch Baseline

## Summary
Adopt a launch-ready baseline that combines OWASP ASVS L2-aligned application security controls, privacy-by-design requirements, and abuse/reporting operations for Skyline Rhythm player data and user-generated/shared routines. This baseline is intended to materially reduce breach, legal, and player-trust risk before release while remaining feasible for an MVP timeline.

## Decision
Implement the following pre-launch baseline:

1. **Application Security (ASVS L2-aligned)**
- Enforce TLS 1.2+ for all network traffic carrying player or UGC/shared-routine data.
- Encrypt sensitive data at rest for persistent stores and backups.
- Apply least-privilege RBAC for production/admin/moderation systems.
- Require MFA for admin and moderation tools.
- Maintain auditable security logs for authentication, privilege changes, content moderation actions, and sensitive data access.
- Maintain incident response runbooks with clear ownership, escalation paths, and communication templates.

2. **Privacy-by-Design Baseline**
- Implement data minimization by collecting only required player/account and UGC metadata.
- Define retention and deletion policies for player data and shared routine artifacts.
- Implement DSAR workflows (access/export/delete/correct where applicable).
- Provide region-aware privacy notices and consent flows appropriate to launch jurisdictions and age policy.

3. **Abuse/Reporting Operations for Shared Routines**
- Provide in-game report, block, and mute capabilities.
- Require human-in-the-loop moderation for reported shared routines and abuse incidents.
- Define moderation SLAs, triage severities, escalation criteria, and evidence handling.

4. **Delivery Constraint**
- Prioritize practical launch controls over heavyweight certification programs before MVP.

Confidence: **MEDIUM** (strong directional fit under game SaaS norms; jurisdiction-specific legal obligations depend on final launch regions and age policies).

## Alternatives Considered
1. **Minimal “patch-after-launch” baseline**
- Pros: fastest short-term delivery.
- Cons: unacceptable security, privacy, legal, and trust risk at launch.
- Result: rejected.

2. **Pre-launch SOC 2 / ISO 27001 certification requirement**
- Pros: stronger external assurance and process rigor.
- Cons: likely over-scoped for MVP timeline and resource profile.
- Result: rejected for pre-launch requirement; may be revisited post-launch.

## Evidence
- Research synthesis for foundation-research issue #162 recommends ASVS L2-aligned controls, privacy-by-design, and moderation/reporting operations as the best launch baseline.
- The recommendation explicitly addresses player data and shared-routine risk surfaces with concrete controls (encryption, IAM hardening, logging/IR, DSAR, region-aware notices, in-game reporting/moderation).
- Comparative analysis indicates “patch-after-launch” leaves material legal/reputation risk unmitigated, while mandatory pre-launch certification is likely disproportionate to MVP timing.
- Assumptions used in the analysis: online services store account data and UGC/shared routines; launch spans multiple privacy jurisdictions; no dedicated 24/7 trust-and-safety team at day one.

## Risks and Mitigations
- **Risk: moderation load and false negatives at launch.**
  - Mitigation: phased moderation SLAs, severity-based escalation, clear queue ownership, and periodic quality review of moderation outcomes.
- **Risk: regional privacy mismatch (notice/consent/rights handling).**
  - Mitigation: counsel-reviewed jurisdiction matrix, region-aware UX/legal copy, and release gates tied to required regional controls.
- **Risk: IAM misconfiguration in admin/mod tooling.**
  - Mitigation: RBAC role design review, quarterly access reviews, MFA enforcement, and break-glass procedures with auditability.

## Traceability
- Foundation issue: #156
- Research issue: #162
- Research title: "[foundation-research] What security and compliance baseline must be in place before launch for player data, user-generated/shared routines, regional privacy obligations, and abuse/reporting controls? for #156"
- ADR reference: `docs/adr/adr-launch-security-privacy-and-abuse-reporting-baseline-for-player-data-and-shared-routines.md`
- Related foundation pages:
  - `foundation/foundation-decision-160-identity-and-account-model.md`
  - `foundation/foundation-research-161-canonical-state-and-persistence-strategy.md`
  - `foundation/skyline-rhythm-foundation-architecture-topology-for-mvp-and-near-term-scale.md`