# Foundation Research: Standard Language and Core Framework Stack

## Summary
Standardize on **C# + Unity** as the single primary stack for gameplay and game-adjacent tooling, and use backend services only by exception, implemented in **C#/.NET** when required. This minimizes split-stack maintenance debt, supports fast iteration for a small-to-mid team, and aligns with a PC-first launch scope.

## Decision
Adopt **C# + Unity** as the default and preferred stack across gameplay code and toolchain work. Treat backend as optional and constrained: only introduce services when a concrete requirement cannot be met in-engine or with local/offline workflows, and keep those services in **C#/.NET**.

Decision boundaries:
- Gameplay runtime: Unity + C#.
- Game-adjacent tools and content pipeline utilities: C# first.
- Backend services: defer by default; if needed, implement in C#/.NET.
- Avoid introducing additional primary languages/frameworks unless a documented exception is approved.

## Alternatives Considered
1. **Unreal + C++**: Strong performance and visuals, but higher complexity and slower iteration for a small team; increased maintenance and onboarding burden.
2. **Godot + GDScript (with optional C#)**: Lightweight and flexible, but weaker fit for high-fidelity rhythm-reactive production pipelines and greater long-term integration risk for this project shape.
3. **Mixed stack (e.g., C# gameplay + Node/Python tooling/backend)**: Short-term convenience but directly increases cognitive load, hiring surface, operational drift, and long-term maintenance debt.

## Evidence
- The primary goal is reducing split-stack maintenance debt across gameplay, tooling, and potential services.
- Team and product assumptions (small-to-mid team, PC-first launch, no immediate hard real-time multiplayer) favor fast iteration and operational simplicity over maximal stack optionality.
- C# + Unity provides a unified language ecosystem for runtime and many tooling paths, reducing context switching and integration seams.
- Confidence level from research: **Medium-High**, with uncertainty concentrated in future backend scope rather than core gameplay/tooling direction.

## Risks and Mitigations
- **Risk:** Unity licensing/runtime policy changes.
  **Mitigation:** Pin engine versions per milestone, maintain periodic policy review checkpoints, and preserve contingency criteria for reevaluation.
- **Risk:** Performance hotspots during rhythm/physics-heavy moments.
  **Mitigation:** Enforce profiling budgets early; apply DOTS/Burst selectively to validated hotspots rather than broad premature optimization.
- **Risk:** Backend overbuild before concrete need.
  **Mitigation:** Backend-by-exception policy with explicit scope gates and architecture reviews before any service introduction.

## Traceability
- Foundation issue: #172
- Research issue: #175
- Research title: "[foundation-research] What language and core framework stack will be standard across gameplay code, tooling, and backend services (if any), to avoid split-stack maintenance debt? for #172"
- Source summary: Recommendation to standardize on C# + Unity, with C#/.NET-only backend by exception, based on maintenance-debt minimization and indie-friendly iteration constraints.