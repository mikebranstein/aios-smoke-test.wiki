# Wiki Index

_Auto-generated navigation index. It lists every page in this wiki and is updated automatically as pages are added, updated, or reorganized._

## foundation

| Page | Description |
|---|---|
| [Foundation Research: Is an Account/Identity System Required at MVP?](foundation/foundation-research-is-an-account-identity-system) | A lightweight account/identity system is required at MVP for features that rely on persistence beyond a single local session/device (leaderboards, sharing, and cross-session progression). MVP should s… |
| [Foundation Research: Authoritative State and Persistence Model for Progression, Routines, Replays, and Seasonal Rankings](foundation/foundation-research-what-is-the-authoritative-stat) | Adopt a **hybrid persistence model**: cloud authority for competitive and account-critical state, with local-first cached progression/routine state and replay files for responsive play and offline con… |
| [Foundation Research: Explicit Agent-Autonomy Boundary](foundation/foundation-research-what-is-the-explicit-agent-aut) | Adopt an explicit autonomy policy that allows agents to make bounded, low-risk implementation changes without prior approval, while requiring an ADR and human sign-off for architecture-level, scope-sh… |
| [Foundation Research: Standard Language and Core Framework Stack](foundation/foundation-research-what-language-and-core-framewo) | Standardize on a **C#-first stack** across gameplay, tooling, and backend/services to minimize split-stack maintenance debt. Use **Unity (LTS) + C#** for gameplay/client runtime, **ASP.NET Core minima… |
| [Foundation Research: Networking Model for Co-op Sync](foundation/foundation-research-what-networking-model-should-c) | Adopt a **host-authoritative co-op sync model** for Skyline Rhythm: one player hosts the authoritative session simulation while the peer sends timestamped inputs, with short local prediction/correctio… |
| [Foundation Decision: MVP Architecture Topology for Skyline Rhythm](foundation/foundation-research-which-architecture-topology-sh) | Adopt a client-centric modular monolith for MVP: keep the PC game as a single deployable executable for latency-sensitive gameplay while introducing a thin, separate online service layer for account/p… |
| [Foundation Research: Primary PC Runtime/Engine Decision](foundation/foundation-research-which-pc-runtime-engine-is-the) | Skyline Rhythm should standardize on **Unreal Engine 5 (UE5)** as the primary PC runtime for development and release. UE5 best matches the project’s core needs—tight rhythm feel, expressive animation,… |
