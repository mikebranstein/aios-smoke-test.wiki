# Foundation Research: Is an Account/Identity System Required at MVP?

## Summary
A lightweight account/identity system is required at MVP for features that rely on persistence beyond a single local session/device (leaderboards, sharing, and cross-session progression). MVP should support local guest play for onboarding and offline use, while requiring authenticated identity for trusted online actions.

## Decision
Adopt a **hybrid MVP identity model** with explicit identity boundaries and strict data isolation.

1. Require authenticated identity for:
   - leaderboard submission,
   - cloud progression synchronization,
   - publishing shared artifacts.
2. Allow unauthenticated local guest play for onboarding and offline sessions.
3. Use one account identity per progression profile; do not implicitly merge profiles across devices or local users.
4. Require distinct identities for co-op participants when writing trusted online data.
5. Store gameplay/progression under an internal `player_id`; expose only a user-chosen public handle on leaderboards/shares.
6. Keep PII and authentication credentials in a separate protected store from gameplay/progression data.
7. Enforce per-account authorization on all read/write APIs.

## Alternatives Considered
1. **No account system at MVP**: Rejected; cannot reliably support anti-abuse leaderboard trust, ownership of shared content, or cross-session continuity across devices.
2. **Full mandatory authentication for all play**: Rejected; harms onboarding and offline usability.
3. **Platform-only identity with no first-party fallback**: Rejected; creates portability and dependency risk where platform identity is unavailable or insufficient.

## Evidence
- Leaderboards and public sharing require accountable identity to preserve integrity and ownership.
- Cross-session/cross-device progression continuity requires stable account linkage.
- Separating public profile data from sensitive identity/auth data reduces privacy and compliance scope at MVP.
- Internal `player_id` plus per-account API authorization aligns with least-privilege and predictable data ownership boundaries.

## Risks and Mitigations
- **Risk:** Guest-to-account transition confusion or data loss.
  **Mitigation:** Provide explicit upgrade/link flow and clear UX for what data is local-only vs cloud-linked.
- **Risk:** Privacy exposure through social surfaces.
  **Mitigation:** Expose only public handle; keep PII and auth data in a protected, separate store.
- **Risk:** Account friction reduces early retention.
  **Mitigation:** Keep guest onboarding/offline play available; gate only trust-sensitive online features.
- **Risk:** Authorization mistakes could leak or corrupt account-scoped data.
  **Mitigation:** Enforce server-side per-account checks on every read/write endpoint and keep strict resource scoping by `player_id`.

## Traceability
- Foundation issue: #172
- Research issue: #178
- Research title: "[foundation-research] Is an account/identity system required at MVP for leaderboards, sharing, and cross-session progression, and if so what identity boundaries and data isolation rules apply? for #172"
- ADR link: `docs/adr/adr-mvp-identity-boundaries-and-data-isolation.md`