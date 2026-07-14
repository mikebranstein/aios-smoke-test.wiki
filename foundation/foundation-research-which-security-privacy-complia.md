# Summary
Adopt a launch compliance baseline that defaults to child-safe privacy controls for all users, applies GDPR/UK-GDPR regional obligations, and enforces a least-data security control set aligned to ISO 27001/SOC 2 operational practices for Freestyle Studio UGC and core game services.

# Decision
Use a combined pre-launch baseline composed of:

- **COPPA-aligned child privacy controls by default** across the product because user age range is not constrained and Freestyle Studio supports UGC sharing.
- **GDPR/UK-GDPR core controls** for lawful processing, transparency, user rights handling, and region-aware disclosures/transfers.
- **Least-data security baseline** mapped to ISO 27001/SOC 2 style controls for access, encryption, auditability, incident response, and vendor governance.

Mandatory controls before launch:

1. Age-gating and age-state enforcement across onboarding and account/session flows.
2. Privacy-by-default profiles, including no public sharing for child accounts.
3. Parent/guardian consent workflow where jurisdictionally required.
4. UGC safety controls: automated moderation, human escalation, user reporting, and appeal handling.
5. Data minimization and purpose limitation by feature.
6. Encryption in transit and at rest for relevant data stores and service paths.
7. RBAC and MFA for admin/moderation/operations tooling.
8. Auditable security and moderation logs.
9. Retention and deletion flows, including account deletion and UGC deletion.
10. DSAR handling workflows.
11. Incident response runbook with breach-notification decision triggers.
12. Third-party processor due diligence and DPAs.
13. Region-aware privacy disclosures and transfer mapping.

# Alternatives Considered
1. **GDPR-only baseline**
   - Rejected because it under-covers child-specific obligations and UGC child-safety risk.
2. **Adults-only policy with no minor support**
   - Rejected because it constrains accessibility and product reach for the rhythm-game audience.
3. **Defer UGC sharing to post-launch**
   - Rejected because it reduces initial compliance risk but undermines a core Freestyle Studio value proposition.

# Evidence
- Research conclusion recommends a combined baseline (COPPA-aligned + GDPR/UK-GDPR + least-data security controls) for launch.
- Product context includes UGC sharing in Freestyle Studio, increasing privacy and moderation obligations.
- Risk analysis identifies key failure modes: age misclassification, moderation misses, and regional transfer misconfiguration.
- Confidence level is **medium**: direction is strong under common game-platform norms, but exact obligations depend on final launch geographies and legal interpretation.

# Risks and Mitigations
- **Risk:** Misclassified age causes unlawful processing.
  **Mitigation:** Conservative age defaults, strict age-state enforcement, and consent gating where required.
- **Risk:** Moderation false negatives expose harmful UGC.
  **Mitigation:** Layered moderation (automated + human review), SLA-backed escalation, and robust report/appeal process.
- **Risk:** Cross-region transfer/disclosure misconfiguration.
  **Mitigation:** Explicit regional data mapping, transfer controls, and legal/privacy review before launch.
- **Risk:** Scope creep delays launch compliance completion.
  **Mitigation:** Treat mandatory controls above as launch gates with clear owners and acceptance criteria.

# Traceability
- Foundation decision source: **#180**.
- Research input: **#187** — "[foundation-research] Which security/privacy compliance baseline applies (age-related data, UGC sharing in Freestyle Studio, regional data handling), and what controls are mandatory before launch? for #180".
- Related references captured in research synthesis: COPPA-aligned child privacy obligations, GDPR/UK-GDPR core obligations, and ISO 27001/SOC 2 style security control mapping for operational baseline design.