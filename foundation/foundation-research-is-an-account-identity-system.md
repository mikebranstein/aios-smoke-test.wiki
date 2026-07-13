# Foundation Research: Is an Account/Identity System Required at MVP?

## Summary
A lightweight account/identity system is required at MVP to preserve leaderboard integrity, establish ownership for sharing, and enable reliable cross-session progression continuity. MVP should support offline guest play, but global leaderboard submission, public sharing, and cloud progression sync must require authenticated identity.

## Decision
Adopt a **lightweight MVP identity model** with strict boundaries and data isolation.

1. Use a platform-backed account as the canonical identity when available; otherwise use a first-party account system.
2. Assign one immutable canonical `player_id` per account.
3. Permit guest/offline play, but gate online trust-sensitive features behind authentication:
   - global leaderboard submission,
   - public sharing/publishing,
   - cloud progression synchronization.
4. Enforce identity boundaries and isolation rules:
   - progression, cosmetics, and personal stats are private-by-default and scoped to `player_id`,
   - shared artifacts expose only explicitly published metadata,
   - leaderboard records keep only minimal public profile fields plus anti-abuse telemetry,
   - co-op session data is partitioned per participant identity, with explicit consent required for shared outputs.

This approach fits MVP scope while preserving forward compatibility and reducing migration risk.

## Alternatives Considered
### 1. No accounts at MVP
- Pros: fastest initial implementation and lowest immediate onboarding friction.
- Cons: weak leaderboard trust, unreliable cross-device progression continuity, unclear ownership of shared artifacts, and high-risk migration/refactor later.

### 2. Fully featured social account system at MVP
- Pros: richer capabilities from day one (social graph, broader profile features, advanced account tooling).
- Cons: over-scoped for MVP, higher delivery and operational risk, and unnecessary complexity for current objectives.

## Evidence
- MVP target features (leaderboards, sharing, and cross-session progression) inherently require durable ownership and anti-abuse controls.
- Deferring identity increases migration complexity and trust risk once online features are already live.
- Common game-service patterns support a guest-first flow with authenticated gating for trust-sensitive online actions.
- Confidence: **Medium** due to likely alignment with standard practice, with some platform/legal constraints not fully specified in the available context.

## Risks and Mitigations
- **Risk: onboarding friction reduces conversion.**
  - Mitigation: guest-first onboarding; prompt for account only at first online action requiring trust.
- **Risk: privacy/compliance exposure.**
  - Mitigation: data minimization, explicit consent boundaries, and defined deletion/export paths.
- **Risk: abuse/cheat degrades leaderboard quality.**
  - Mitigation: signed submissions, rate limiting, moderation workflow, and minimal but sufficient anti-abuse telemetry.
- **Risk: platform identity availability varies.**
  - Mitigation: fallback to first-party account while preserving canonical `player_id` semantics.

## Traceability
- Foundation issue: #172
- Research issue: #178
- Research title: "[foundation-research] Is an account/identity system required at MVP for leaderboards, sharing, and cross-session progression, and if so what identity boundaries and data isolation rules apply? for #172"
- Related architecture context: `foundation/foundation-research-which-architecture-topology-sh.md` (notes minimal identity/session orchestration services at MVP).