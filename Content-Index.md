# Content-Index

| Wiki Page | Source Issue | Summary |
|---|---|---|
| `foundation/foundation-research-should-skyline-rhythm-ship-as.md` | #181 | Foundation research #181 recommends a modular monolith for Skyline Rhythm’s initial PC release, with explicit domain boundaries and a planned path for later service extraction if scale demands it. |
| `foundation/foundation-research-what-engine-runtime-and-networ.md` | #182 | Standardized runtime/network stack decision: use Unreal Engine 5 (C++) with EOS P2P plus rollback-capable sync and input-delay controls for deterministic-feeling PC-first rhythm-action co-op. |
| `foundation/foundation-research-what-is-the-authoritative-stat.md` | #183 | Hybrid authoritative state model selected: deterministic local event-sourcing for offline/co-op runtime state with server-authoritative validation and canonical ledger writes for seasonal leaderboards and async rivalry outcomes. |
| `foundation/foundation-research-what-multiplayer-model-should.md` | #185 | Co-op Sync should use hosted authoritative client-server match authority to maximize timing fairness, anti-cheat integrity, and reliable shared-session outcomes while managing cost via lightweight regional instances. |
| `foundation/foundation-research-what-identity-account-model-is.md` | #184 | Platform-linked accounts are selected as the MVP canonical identity model with offline guest fallback and a scoped set of portable player data across devices. |
| `foundation/ci-cd-and-branch-protection-for-agent-authored-cha.md` | #186 | Defines a trunk-based CI/CD and protected-main policy for agent-authored changes with required deterministic gameplay checks, code owner approval, and smoke validation to prevent regressions and integration drift. |
| `foundation/foundation-research-which-security-privacy-complia.md` | #187 | Foundation research decision: launch with a combined COPPA-aligned, GDPR/UK-GDPR, and ISO 27001/SOC 2–mapped security/privacy baseline, with mandatory age, UGC moderation, data rights, and regional transfer controls before release. |
| `foundation/foundation-research-what-is-the-explicit-agent-aut.md` | #188 | Established a two-tier agent autonomy policy: routine implementation and in-bounds tuning are autonomous, while high-impact product, architecture, security, and irreversible platform decisions require ADR escalation. |
