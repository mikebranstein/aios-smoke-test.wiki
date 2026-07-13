# Foundation Research: Standard Language and Core Framework Stack

## Summary
Standardize on a **C#-first stack** across gameplay, tooling, and backend/services to minimize split-stack maintenance debt. Use **Unity (LTS) + C#** for gameplay/client runtime, **ASP.NET Core minimal APIs + .NET worker services** for backend/services, and **.NET-first internal tooling** where practical. This direction optimizes maintainability and delivery speed for a PC-first rhythm-action game with a small-to-mid team.

## Decision
Adopt a **single primary language strategy (C#)** with aligned framework defaults across delivery surfaces.

Decision boundaries:
1. Gameplay/client runtime: **Unity LTS + C#**.
2. Backend/services (when required): **.NET** using **ASP.NET Core minimal APIs** and **worker services**.
3. Internal tooling and pipeline utilities: **.NET/C# by default**.
4. Exceptions to non-C# stacks are allowed only when integration constraints materially require them and are documented via ADR addendum with scope, owner, and sunset/review criteria.

Operational policy:
- Pin Unity and .NET to supported LTS baselines.
- Share domain models, validation rules, and coding standards across gameplay, services, and tools where appropriate.
- Isolate engine-dependent code behind clear boundaries so service/tool code remains portable and testable.

Confidence: **Medium-High**.

## Alternatives Considered
1. **Unreal Engine + C++ with mixed backend stack**
   - Pros: strong runtime performance profile and mature high-end rendering/animation capabilities.
   - Cons: higher onboarding/iteration complexity for small-to-mid teams and increased split-stack risk when backend/tooling diverge.

2. **Godot + GDScript with separate backend language**
   - Pros: lightweight engine and fast prototyping.
   - Cons: weaker single-language unification, likely tooling fragmentation, and higher long-term maintenance overhead across stacks.

3. **C# gameplay with non-.NET backend/tooling**
   - Pros: potential access to specialized ecosystems.
   - Cons: reintroduces split-stack debt, duplicated validation/business logic, and broader operational/tooling burden.

## Evidence
- Foundation constraints emphasize maintainability and delivery speed under PC-first scope and limited team size.
- A single-language approach reduces context switching, duplicate libraries, and cross-stack integration friction.
- Unity + C# supports rapid gameplay iteration and broad hiring/onboarding familiarity.
- .NET backend/services and tooling enable reuse of language expertise, shared CI conventions, and common validation/domain primitives.
- Recommendation assumptions: no hard requirement at launch for ultra-low-latency fully authoritative simulation.

## Risks and Mitigations
1. **Unity/platform policy or ecosystem volatility**
   - Mitigations: pin to LTS, maintain upgrade playbooks, isolate engine-specific dependencies behind explicit interfaces.

2. **Real-time backend scalability assumptions prove optimistic**
   - Mitigations: define latency/error SLOs early, load-test critical paths, and keep service boundaries extractable for targeted scaling.

3. **Team skill variance across gameplay vs backend/service work**
   - Mitigations: enforce shared coding standards/templates, provide cross-surface onboarding guides, and rotate ownership to reduce silos.

4. **Exception creep introducing stealth split-stack debt**
   - Mitigations: require ADR addendum for exceptions, time-box exceptions with review dates, and track exception inventory in architecture governance.

## Traceability
- Foundation issue: **#172**.
- Research issue: **#175** — "[foundation-research] What language and core framework stack will be standard across gameplay code, tooling, and backend services (if any), to avoid split-stack maintenance debt? for #172".
- ADR reference: `docs/adr/adr-00x-standardize-on-c-unity-net-core-stack.md`.
- Supersedes prior wording on this page where backend usage was framed as deferred-by-default; current decision clarifies standardized .NET backend/services when needed while preserving C#-first unification.