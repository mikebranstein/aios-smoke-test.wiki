# Foundation Decision 160 - Identity and Account Model

## Summary
Adopt an offline-first identity approach where local profiles are the required baseline for all players, and platform-linked accounts are optional and only needed when players use online features such as asynchronous rival rankings, routine sharing, and cross-device identity continuity.

## Decision
Use a **hybrid identity model**:
- **Required:** offline local profiles available immediately at first launch with no account gate.
- **Optional:** platform-linked account connection for online/social/competitive capabilities.
- **Feature gating:** online-dependent features (asynchronous rival rankings, routine sharing, cross-device continuity) require account linking; core local play and progression remain available without linking.
- **UX policy:** prompt for linking progressively at the point of feature use, not during initial onboarding.

This preserves instant-play accessibility while enabling durable online identity where needed.

## Alternatives Considered
1. **Offline-only profiles**
   - Pros: maximum privacy, lowest implementation complexity, no account UX friction.
   - Cons: cannot reliably support cross-device rival rankings, portable identity continuity, or robust routine sharing tied to durable identity.
2. **Required platform-linked accounts**
   - Pros: single unified identity model, simpler backend assumptions for online systems.
   - Cons: adds onboarding friction, blocks immediate solo/local play for account-averse or offline players, conflicts with feel-first accessibility goals.

## Evidence
- Research issue #160 concludes the hybrid model best balances accessibility with online feature requirements.
- Foundation scope emphasizes local-first gameplay and non-essential online dependencies for first session viability.
- Assumptions used in analysis:
  - PC release supports local save profiles.
  - Online features are non-essential for first-session play.
  - Platform account APIs are available for optional linking.
- Confidence is **Medium** due to remaining platform integration/compliance detail uncertainty.

## Risks and Mitigations
- **Risk: Fragmented social graph between offline-only and linked users.**
  - **Mitigation:** clear labeling of which features require linked identity; preserve local identity continuity and encourage linking only when users enter online flows.
- **Risk: Account-linking UX confusion and drop-off.**
  - **Mitigation:** progressive prompts at feature entry, concise benefit messaging, and reversible/deferred linking paths.
- **Risk: Moderation and abuse burden for routine sharing.**
  - **Mitigation:** baseline reporting controls, content moderation policy hooks, and account-scoped enforcement for shared content surfaces.

## Traceability
- Foundation issue: #156
- Research issue: #160
- Research title: "[foundation-research] What identity and account model is required (offline-only profiles vs optional/required platform-linked accounts) for co-op, asynchronous rival rankings, and routine sharing? for #156"
- ADR reference: `docs/adr/adr-offline-first-identity-with-optional-platform-account-linking.md`
- Related foundation page: `foundation/skyline-rhythm-foundation-architecture-topology-for-mvp-and-near-term-scale.md`