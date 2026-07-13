# Foundation Research #158 - Engine/Runtime and Primary Language Stack

## Summary
For a PC-first rhythm game with future co-op/live ambitions, the recommended standard stack is **Unreal Engine 5** with **C++ for core gameplay/systems** and **Blueprint for designer/content iteration**, with **Epic Online Services (EOS)** readiness for later online features. This balances tight timing and presentation demands with practical team workflow across engineering and design.

## Decision
Standardize on the following foundation stack:

- **Engine/Runtime:** Unreal Engine 5
- **Primary language for core gameplay/systems:** C++
- **Designer-facing scripting/iteration layer:** Blueprint
- **Online readiness baseline:** Epic Online Services integration path for future co-op/live capabilities

Scope and intent:

- Keep latency-critical rhythm gameplay logic in C++ for deterministic control and performance.
- Use Blueprint for rapid content authoring, encounter/event scripting, and non-critical iteration loops.
- Plan online architecture incrementally after core loop stabilization, with an early authoritative multiplayer vertical slice to validate assumptions.

Confidence: **MEDIUM-HIGH**.

## Alternatives Considered
- **Unity (C#-first):** Strong onboarding speed and broad ecosystem; however, this path is less cohesive for the target high-fidelity reactive presentation and may require more third-party assembly for live/co-op scale targets.
- **Godot:** Lightweight and open, but carries higher integration and production risk for advanced co-op/live features and AAA-adjacent quality expectations.
- **Unreal Engine 5 (selected):** Best overall fit for high-fidelity PC-first rhythm requirements, future online expansion path, and mixed team composition when using a C++ + Blueprint hybrid model.

## Evidence
- Research concluded UE5 + C++ core + Blueprint iteration provides the best fit for tight input-timing gameplay and high-fidelity reactive presentation.
- The hybrid workflow aligns with expected team composition: engine/generalist programmers can own C++ systems while designers/content creators iterate in Blueprint.
- EOS provides a practical readiness path for future co-op/live features without forcing premature full online scope during MVP.
- Risks identified are mostly organizational/executional (onboarding, scope control, architecture sequencing) rather than fundamental technical infeasibility.

## Risks and Mitigations
- **Risk: C++ onboarding and build complexity slows delivery.**
  - **Mitigations:** enforce module boundaries, provide coding standards/templates, maintain fast incremental build discipline, and pair senior engine mentorship with onboarding plans.
- **Risk: UE5 feature breadth drives scope creep.**
  - **Mitigations:** strict milestone gates, explicit MVP feature freeze criteria, and ownership-based backlog triage.
- **Risk: Blueprint overuse causes performance/maintainability regressions.**
  - **Mitigations:** define Blueprint governance rules, set performance budgets, and require C++ migration paths for hot/critical code.
- **Risk: Online architecture is mis-scoped too early or too late.**
  - **Mitigations:** deliver an early authoritative multiplayer vertical slice, keep offline-first core loop intact, and stage online service rollout behind validated gameplay milestones.

## Traceability
- Foundation issue: **#156**
- Research issue: **#158** — *[foundation-research] Which engine/runtime and primary language stack should be standardized for a PC-first rhythm game with future co-op and live features, given expected team composition? for #156*
- Related ADR: `docs/adr/adr-00x-standardize-on-unreal-engine-5-with-c-blueprint-hybrid-stack.md`
- Related foundation page: `foundation/skyline-rhythm-foundation-architecture-topology-for-mvp-and-near-term-scale.md`