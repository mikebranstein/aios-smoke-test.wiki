## Summary
Adopt an offline-first identity model with an optional platform-linked account so Skyline Rhythm preserves frictionless first-session play while still enabling co-op and social features when players opt in.

## Decision
Use a **guest-first local profile** as the default identity for core gameplay, with **optional account linking** to platform providers (for example Steam, Epic, Xbox) when social/co-op capabilities are needed.

Data boundaries are explicitly split into three domains:
1. **Local profile domain (offline-capable):** progression, settings, cosmetics loadout, local gameplay stats, and playable state required for core loop.
2. **Online social domain (opt-in):** friend graph linkage, co-op presence/session coordination, leaderboard identity, and shared-content metadata references.
3. **Boundary contract:** local progression remains usable/exportable without account linkage; when linked, only minimal identifiers and required social metadata synchronize.

Implementation direction for foundation:
- Ship with guest profile creation at first launch and no mandatory sign-in gate.
- Add provider-agnostic account-link abstraction so platform integrations can be added without changing gameplay identity semantics.
- Support guest-to-linked migration with versioned identity mapping and reversible unlink flow.
- Instrument observability for link/unlink and co-op entitlement checks.

## Alternatives Considered
1. **Mandatory online account for all players**
   - Pros: uniform cross-device identity, simpler centralized social mapping.
   - Cons: higher onboarding friction, reduced accessibility for quick-start/offline users, increased privacy/compliance burden, and dependency on external auth uptime.

2. **Offline-only with no linking**
   - Pros: strongest privacy posture, simplest implementation, zero third-party auth dependency.
   - Cons: weak co-op discoverability, poor social retention, and limited leaderboard/community continuity.

## Evidence
- Product constraints prioritize low-friction onboarding and immediate first-session value.
- Co-op/social capabilities are important for retention but not required to deliver initial core play value.
- Offline-first architecture aligns with MVP cost and operational constraints while allowing staged online capability growth.
- A strict domain boundary between local progression and online social data reduces coupling and lowers migration risk.
- Readiness impact is favorable: enables thin auth skeleton (guest + optional link), supports local bootstrap/CI without hard external identity dependency, and preserves non-production paths via mocked social services.
- Confidence is **medium**: directional fit is strong, but provider policy and platform-specific constraints require validation before full rollout.

## Risks and Mitigations
- **Risk: Account-link UX confusion** may cause drop-off or accidental sign-in avoidance.
  - **Mitigation:** explicit first-run choice architecture, clear copy for optional linking benefits, and deferred prompts only when social features are accessed.

- **Risk: Platform policy/API variance** can fragment behavior across providers.
  - **Mitigation:** provider abstraction layer, contract tests per provider, and policy review gates before enabling each integration.

- **Risk: Future migration complexity** from guest to linked identities can cause data integrity issues.
  - **Mitigation:** versioned identity mapping schema, deterministic migration steps, idempotent link/unlink operations, and rollback-safe audit trails.

- **Risk: Over-syncing local data into online systems** can increase privacy exposure.
  - **Mitigation:** minimum-necessary sync contract, explicit field-level allowlist, and regular privacy boundary reviews.

## Traceability
- Foundation issue: #200
- Research issue: #206
- Research title: "[foundation-research] What identity/account model is required (offline profile only, optional platform-linked account, or mandatory account), and what data boundaries are needed for co-op/social features? for #200"
- Related foundation pages:
  - `foundation/foundation-research-what-is-the-core-state-and-per.md`
  - `foundation/foundation-research-what-architecture-topology-sho.md`
- ADR link: Not applicable (none provided)