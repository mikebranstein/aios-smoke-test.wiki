# Summary
For the MVP of a PC-first rhythm game, use platform-linked identity (for example, Steam/Epic) as the canonical player account, with a limited local guest mode only for offline first run; synchronize a defined set of player data across devices to deliver continuity without first-party account overhead.

# Decision
Adopt **platform-linked accounts at MVP** as the primary and canonical identity model.

Decision details:
- Canonical account identity is the platform account (for example, Steam/Epic).
- Allow a local guest profile only as an offline-first-run fallback.
- Require a one-time guest-to-platform linking flow once online/platform auth is available.
- Treat the following as portable MVP data across devices:
  - Core progression (career unlocks, skill tree state, reputation)
  - Cosmetics/style loadouts
  - Controls/accessibility/audio-video settings
  - High scores and leaderboard submissions
  - Key gameplay stats and challenge completion
- Keep non-essential large artifacts device-local at MVP (for example, full replay media and local caches).
- Implement identity and persistence behind provider interfaces and a stable internal player-data schema to reduce lock-in risk.

# Alternatives Considered
1. **Guest-only identity at MVP**
   - Pros: fastest initial implementation, no account backend complexity.
   - Cons: weak identity continuity, poor multi-device portability, weaker accountability/anti-tamper hooks.
   - Outcome: not selected.
2. **First-party accounts at MVP**
   - Pros: strongest long-term cross-platform control and portability.
   - Cons: highest delivery risk and operations burden at MVP (security, recovery, compliance, support).
   - Outcome: not selected.

# Evidence
- MVP constraints prioritize shipping speed and reduced backend/security scope.
- Platform-linked identity provides low-friction sign-in and practical cloud persistence with less implementation complexity than first-party auth.
- Required portable data set supports core player continuity (progression, personalization, competitive records) while deferring heavy non-essential payloads.
- This approach preserves future flexibility if cross-platform expansion is needed by defining provider abstractions and internal data contracts now.
- Confidence is **medium**, contingent on storefront mix and any pre-committed identity decisions outside this context.

# Risks and Mitigations
- **Risk: Platform lock-in and harder future cross-platform portability.**
  - Mitigation: define a stable internal player-data schema and identity/storage provider interfaces at MVP.
- **Risk: Fragmented saves if guest mode is overused.**
  - Mitigation: constrain guest mode to offline first run and provide clear one-time linking UX.
- **Risk: Dependency on platform cloud-save behavior and limits.**
  - Mitigation: explicitly scope portable data, validate platform constraints early, and keep large artifacts local.
- **Risk: Ambiguity across multiple storefront identities later.**
  - Mitigation: plan for account-linking primitives and canonical internal player identifiers from the outset.

# Traceability
- Foundation issue: #180
- Research issue: #184
- Research title: "[foundation-research] What identity/account model is required at MVP (guest-only, platform-linked, or first-party accounts), and which player data must be portable across devices? for #180"
- Source summary: Recommends platform-linked MVP identity with guest fallback and defined portable player data, with medium confidence under PC-first MVP assumptions.