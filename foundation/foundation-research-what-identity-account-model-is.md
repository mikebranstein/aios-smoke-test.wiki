# Summary
Adopt a platform-linked identity model at MVP (for example, Steam/Epic as canonical online identity), permit optional local guest play that is explicitly non-portable until linked, and define a minimal portable player-data set to balance delivery speed, continuity, and competitive feature support.

# Decision
Use **platform-linked accounts at MVP** as the canonical online identity model.

Decision details:
- Treat PC platform identity (Steam/Epic or equivalent) as the canonical online account.
- Allow local guest play for offline/first-run access, but keep guest state non-portable until explicit account linking.
- Use platform cloud save capabilities for cross-device continuity where available.
- Mark the following data as portable at MVP:
  - Player progression (unlocks, skill tree state, reputation milestones)
  - Customization and loadouts
  - Key settings (controls/accessibility/audio-video where practical)
  - Leaderboard/rival metadata and related progression-facing stats
- Keep the following non-portable/local at MVP unless synchronization is low-cost:
  - Replays and replay media artifacts
  - Temporary challenge/session states
  - Local calibration caches and other ephemeral runtime caches
- Require a stable internal player UUID mapped to provider identifiers from day one, so future identity expansion is possible without rewriting core progression data.

# Alternatives Considered
## Guest-only identity at MVP
- Benefit: fastest implementation with minimal backend/account complexity.
- Not selected: fails cross-device continuity, weakens online rivalry/leaderboard loop durability, and increases migration pain once online identity is introduced.

## First-party account system at MVP
- Benefit: strongest long-term portability and cross-platform flexibility.
- Not selected: introduces substantial early overhead (auth backend, recovery flows, privacy/compliance handling, security hardening, support operations) that is disproportionate to MVP scope.

# Evidence
- Research issue findings recommend platform-linked identity as the best MVP fit under current team capacity and PC-first launch assumptions.
- MVP goals include online leaderboard/asynchronous rival features, which require stable online identity without full first-party account operations.
- Common PC MVP delivery patterns favor leveraging storefront identity and cloud-save primitives before introducing standalone account systems.
- Confidence from the research output is **MEDIUM-HIGH**, with explicit tradeoffs and migration considerations documented.

# Risks and Mitigations
- **Risk: Platform lock-in / fragmented portability across storefronts.**
  - Mitigation: maintain provider-agnostic internal player UUID mapping and storage schema abstractions.
- **Risk: Cloud-save conflicts and edge-case sync failures.**
  - Mitigation: implement clear save conflict UX, deterministic merge precedence for critical progression fields, and audit logs for sync decisions.
- **Risk: Future migration cost if first-party accounts are later required.**
  - Mitigation: design forward-compatible account-linking schema and linking lifecycle states now, even if dormant at MVP.
- **Risk: Player confusion about guest portability limits.**
  - Mitigation: explicit in-product messaging that guest progress is local until linked; prompt linking at first online-capable point.

# Traceability
- Foundation issue: #180
- Research issue: #184
- Research title: "[foundation-research] What identity/account model is required at MVP (guest-only, platform-linked, or first-party accounts), and which player data must be portable across devices? for #180"
- ADR reference: `docs/adr/adr-mvp-identity-model-uses-platform-linked-accoun.md`
- Source summary alignment: platform-linked MVP identity, guest-until-linked fallback, scoped portable data, and migration-safe architecture constraints.