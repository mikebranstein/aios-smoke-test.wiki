# Content-Index

| Wiki Page | Source Issue | Summary |
|---|---|---|
| `foundation/foundation-research-which-pc-runtime-engine-is-the.md` | #174 | Updated foundation engine decision: Skyline Rhythm standardizes on Unreal Engine 5 for PC-first development based on strongest animation/cinematic/reactive fit, with explicit staffing, performance, and timing-risk mitigations. |
| `foundation/foundation-research-which-architecture-topology-sh.md` | #173 | Foundation research recommends a modular monolith MVP for Skyline Rhythm: client-authoritative core gameplay plus minimal online services for identity/sessions, leaderboards, and UGC indexing. |
| `foundation/foundation-research-what-language-and-core-framewo.md` | #175 | Foundation decision: standardize on C# + Unity for gameplay and tooling, with backend services deferred by default and implemented in C#/.NET only when strictly necessary. |
| `foundation/foundation-research-what-is-the-authoritative-stat.md` | #176 | Foundation research recommends a hybrid persistence model with local-first authority for progression/routines/replays and cloud-backed sync plus validated seasonal ranking submissions for trust and cross-device continuity. |
| `foundation/foundation-research-what-networking-model-should-c.md` | #177 | Foundation research decision: adopt host-authoritative co-op sync for initial implementation, with server-validated ranked metadata/scores to balance rhythm latency tolerance, delivery cost, and anti-cheat needs. |
| `foundation/foundation-research-is-an-account-identity-system.md` | #178 | Foundation research decision: MVP requires a lightweight canonical identity system with guest-first onboarding and strict player-scoped data isolation, gating leaderboard submission, public sharing, and cloud progression sync behind authentication. |
| `foundation/foundation-research-what-is-the-explicit-agent-aut.md` | #179 | Defines the explicit agent-autonomy boundary: agents may ship bounded low-risk implementation changes autonomously, while architecture, scope, player-facing design, economy/progression, networking, data/privacy, and toolchain/governance decisions require ADR and human sign-off. |
