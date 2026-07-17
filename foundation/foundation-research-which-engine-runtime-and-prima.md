# Engine/Runtime and Primary Language Stack Standardization

## Summary
For a PC-first co-op rhythm game, standardize on Unreal Engine 5 with C++ as the primary runtime/language stack, and constrain Blueprints to designer-facing scripting and rapid iteration workflows.

## Decision
Adopt **Unreal Engine 5 + C++** as the project standard. Use **Blueprints selectively** for gameplay tuning, designer-authored behaviors, and prototyping, while keeping core runtime systems, networking, performance-critical timing logic, and long-term architecture in C++.

## Alternatives Considered
1. **Unity + C#**: Faster onboarding and iteration, but higher long-term uncertainty around platform/tooling governance and a less native fit for high-end audiovisual goals.
2. **Godot + GDScript/C#**: Open and cost-effective, but higher execution risk for advanced co-op netcode, tooling scale, and mature content pipeline needs at this ambition level.

## Evidence
The recommendation aligns with key constraints: low-latency rendering/input control for rhythm gameplay, robust networking primitives for synchronized co-op timing, and maintainability via a mature engine ecosystem plus explicit source-level control in C++. Research confidence is **MEDIUM-HIGH** given fit to PC-first scope and known operational tradeoffs.

## Risks and Mitigations
- **C++ complexity and onboarding cost**: Mitigate with coding standards, mentorship, and CI quality gates.
- **Blueprint/C++ boundary sprawl**: Mitigate with strict module boundaries and explicit Blueprint usage policy.
- **Engine upgrade churn**: Mitigate by pinning engine version and scheduling controlled upgrade windows.
- **Staffing dependency on Unreal/C++ expertise**: Mitigate by ensuring at least one experienced Unreal/C++ lead and structured knowledge transfer.

## Traceability
- Foundation issue: #200
- Research issue: #202
- Research title: [foundation-research] Which engine/runtime and primary language stack should the project standardize on for a PC-first rhythm game with co-op, considering team skill fit and long-term maintainability? for #200
- ADR: `docs/adr/adr-standardize-on-unreal-engine-5-c-blueprints-as.md`
- Source summary: Foundation research output for issue #202 recommending Unreal Engine 5 + C++ with controlled Blueprint usage.