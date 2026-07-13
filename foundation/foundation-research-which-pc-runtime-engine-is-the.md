# Primary PC Runtime/Engine for Skyline Rhythm

## Summary
Skyline Rhythm should use **Unreal Engine 5 (UE5)** as the primary PC runtime/engine for development and release. This aligns best with the project’s stated ambition for reactive environments, cinematic presentation, dynamic music layering hooks, and high-fidelity animation/physics readability while keeping critical production systems in one integrated ecosystem.

## Decision
Adopt **Unreal Engine 5** as the primary engine target for PC-first development and release.

Decision scope and constraints:
- Scope: Core runtime/engine choice for the project’s PC release path.
- Team constraint (inferred): Small-to-mid team benefits from integrated tooling and reduced custom glue.
- Production constraint (inferred): Need a practical path to rhythm/animation prototypes with mature ecosystem support.

Confidence: **Medium** (strong product-fit, but explicit team skill and budget details are incomplete).

## Alternatives Considered
### Unity
- Pros: Faster onboarding for many teams, large talent pool.
- Cons: Package fragmentation and additional integration effort for high-end animation/cinematic pipelines increase coordination and delivery risk for this specific vision.

### Godot
- Pros: Lightweight, cost-effective, rapid iteration.
- Cons: Weaker out-of-box support for AAA-grade animation/cinematic workflows and large-project content pipelines raises execution risk for the intended visual/audio spectacle.

## Evidence
- Research indicates project goals emphasize cinematic, reactive, and high-fidelity presentation on PC.
- UE5 offers a consolidated toolchain for:
  - Animation state control
  - Sequencing/cinematic workflows
  - Audio integration points
  - Profiling/performance tooling
- Marketplace/plugin maturity is likely to accelerate early rhythm + animation prototyping for a small-to-mid team.
- Assumptions noted in source research:
  - Team can recruit or upskill at least one experienced UE technical owner.
  - PC baseline includes discrete-GPU capability suitable for modern 3D rendering.
  - Co-op networking scope remains limited for MVP.

## Risks and Mitigations
1. Risk: UE5 performance overhead on mid-range PCs.
   - Mitigation: Set strict frame-time budgets early, define scalability tiers, and profile from the first vertical slice.
2. Risk: Team skill mismatch if UE experience is limited.
   - Mitigation: Run a short onboarding sprint and lock coding/content conventions early.
3. Risk: Feature creep enabled by engine breadth.
   - Mitigation: Enforce a narrow MVP feature gate tied to rhythm-feel and animation readability milestones.

## Traceability
- Foundation issue: #172
- Research issue: #174
- Research title: "[foundation-research] Which PC runtime/engine is the primary target for development and release (e.g., Unreal, Unity, Godot), and what constraints from team skills and required rhythm/animation tooling drive that choice? for #172"
- Source summary: Foundation research output recommending UE5 with Unity/Godot alternatives, risk analysis, assumptions, and medium confidence.