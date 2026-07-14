# Content-Index

| Wiki Page | Source Issue | Summary |
|---|---|---|
| `foundation/foundation-research-should-skyline-rhythm-ship-as.md` | #181 | Skyline Rhythm runtime architecture decision updated to modular monolith for PC v1 with explicit module boundaries, extraction triggers, and integrity-focused mitigations. |
| `foundation/foundation-research-what-engine-runtime-and-networ.md` | #182 | Standardized Skyline Rhythm on Godot 4.x (C# gameplay) with deterministic fixed-timestep simulation and rollback/prediction co-op networking over ENet/WebSocket for PC-first delivery. |
| `foundation/foundation-research-what-is-the-authoritative-stat.md` | #183 | Updated authoritative state model to a server-canonical event-sourced progression ledger with signed offline/co-op reconciliation and season-scoped anti-cheat-gated leaderboard projections. |
| `foundation/foundation-research-what-multiplayer-model-should.md` | #185 | Co-op Sync multiplayer architecture is set to hosted authoritative client-server as the default to maximize timing fairness, cheat resistance, and consistent session quality with acceptable operating cost. |
| `foundation/foundation-research-what-identity-account-model-is.md` | #184 | Updated MVP identity decision to confirm platform-linked canonical accounts with guest-until-linked fallback, scoped portable player data, and forward-compatible migration safeguards tied to issues #180/#184. |
| `foundation/ci-cd-and-branch-protection-for-agent-authored-cha.md` | #186 | Defines a trunk-based CI/CD and protected-main policy for agent-authored changes with required deterministic gameplay checks, code owner approval, and smoke validation to prevent regressions and integration drift. |
| `foundation/foundation-research-which-security-privacy-complia.md` | #187 | Foundation research decision: launch with a combined COPPA-aligned, GDPR/UK-GDPR, and ISO 27001/SOC 2–mapped security/privacy baseline, with mandatory age, UGC moderation, data rights, and regional transfer controls before release. |
| `foundation/foundation-research-what-is-the-explicit-agent-aut.md` | #188 | Established a two-tier agent autonomy policy: routine implementation and in-bounds tuning are autonomous, while high-impact product, architecture, security, and irreversible platform decisions require ADR escalation. |
