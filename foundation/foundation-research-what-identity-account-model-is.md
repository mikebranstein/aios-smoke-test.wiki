## Summary
Adopt an offline-first identity model with optional platform-linked accounts: local profiles are the default for solo play and local co-op, and account linking is required only when players enter online co-op/social features.

## Decision
Use a **guest-first local profile** as the baseline identity model, with **optional platform account linking** for online social surfaces.

Decision details:
- Default identity is a local offline profile with no mandatory sign-in gate.
- Platform-linked identity is required only for online features (friends, invites, cloud/shared progression, leaderboards, online co-op presence/session surfaces).
- Core gameplay progression must remain available without providing personal data.
- Data boundaries are split clearly:
  1. **Local gameplay domain:** gameplay performance data, local progression, cosmetic unlock state, and settings remain local by default.
  2. **Account/PII domain:** minimal account identifiers and account-link metadata for linked users only.
  3. **Social/online artifact domain:** opted-in social graph references, invites/presence artifacts, leaderboard identity, and cloud/shared progression metadata.
- Account/PII data must be isolated from gameplay event telemetry with explicit consent gates.
- MVP assumption: no cross-platform federation requirement; online social/co-op is post-bootstrap.

## Alternatives Considered
1. **Offline-only profile model**
   - Pros: lowest implementation complexity and zero backend auth dependency.
   - Cons: weak identity continuity for social/co-op, weaker anti-abuse controls, harder migration to online features.
2. **Mandatory account for all players**
   - Pros: strong identity consistency and cleaner online telemetry/account linkage.
   - Cons: onboarding friction, reduced first-session conversion, higher infrastructure/compliance burden too early.

## Evidence
- Aligns with current foundation constraints for an early-stage PC title: fast local bootstrap, low-friction onboarding, and no hard backend dependency for core loop.
- Preserves local-first operation for development and CI by avoiding mandatory auth-service availability.
- Provides a clear migration path from local IDs to linked IDs through an optional token/account-link path.
- Supports staged online rollout by scoping account services to social endpoints rather than core gameplay.
- Confidence is **Medium**: strategic fit is strong, with remaining uncertainty tied to final social scope and backend timing.

## Risks and Mitigations
- **Risk:** Fragmented progression between offline and linked states.
  - **Mitigation:** Define explicit one-way merge UX and deterministic conflict policy before rollout.
- **Risk:** Account-link drop-off reduces online co-op/social conversion.
  - **Mitigation:** Trigger deferred linking prompts only at social entry points (invites/friends/leaderboards), not at first launch.
- **Risk:** Privacy/regulatory drift as social capabilities expand.
  - **Mitigation:** Require a data-classification and retention-policy ADR before implementing social data expansion.

## Traceability
- Foundation issue: #200
- Research issue: #206 — [foundation-research] What identity/account model is required (offline profile only, optional platform-linked account, or mandatory account), and what data boundaries are needed for co-op/social features?
- ADR reference: `docs/adr/adr-offline-first-identity-with-optional-platform.md`
- Related foundation wiki topic: architecture topology and profile/progression service boundaries in `foundation/foundation-research-what-architecture-topology-sho.md`