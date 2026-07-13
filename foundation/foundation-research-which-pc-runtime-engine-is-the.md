# Foundation Research: Primary PC Runtime/Engine Decision

## Summary
Skyline Rhythm should standardize on **Unreal Engine 5 (UE5)** as the primary PC runtime for development and release. UE5 best matches the project’s core needs—tight rhythm feel, expressive animation, reactive environments, and cinematic presentation—while providing mature integrated tooling for animation, sequencing, audio, rendering, and PC shipping workflows.

## Decision
Adopt **Unreal Engine 5** as the primary PC runtime/engine for Skyline Rhythm.

Decision boundaries and constraints:
1. **Scope:** Primary engine/runtime for PC-first development and release.
2. **Team constraint:** Staff at least one experienced Unreal technical lead and define clear Blueprint/C++ ownership boundaries.
3. **Tooling constraint:** Prioritize high-quality state machines, Control Rig/IK, sequencing/cinematics, and music-reactive implementation support.
4. **Delivery constraint:** Keep early milestones scoped to a performance-budgeted vertical slice before broader content expansion.

Confidence: **Medium** — the recommendation is strongly aligned to project requirements and common production practice, with remaining uncertainty tied to final staffing and current team skill inventory.

## Alternatives Considered
### Unity
- **Pros:** Faster iteration for many teams, broad generalist familiarity, mature ecosystem.
- **Cons:** Higher integration overhead to reach comparable high-end animation/cinematic defaults; more pipeline assembly risk for this project’s aspirational presentation.
- **Why not selected:** Viable, but weaker out-of-the-box fit for the specific rhythm-plus-cinematic-plus-reactive target without additional package/pipeline work.

### Godot
- **Pros:** Lightweight, cost-friendly, efficient iteration loop.
- **Cons:** Higher execution risk for this project’s visual/audio reactivity ambition and advanced content pipeline demands at target quality.
- **Why not selected:** Strong for smaller-scope execution, but risk profile is higher against Skyline Rhythm’s intended production goals.

## Evidence
1. The project requires strong animation readability and expressive character/environment response; UE5 provides mature animation systems (state machines, Control Rig/IK) and sequencing support in a unified runtime.
2. The project targets rhythm-coupled cinematic presentation; UE5’s integrated sequencing/cinematics and high-fidelity rendering reduce glue-code and pipeline fragmentation risk.
3. The project needs robust audio and reactive-content workflows; UE5 offers production-proven tooling suitable for music-reactive gameplay and presentation integration.
4. PC-first release workflows are mature in UE5, reducing late-stage release process uncertainty relative to less-integrated alternatives for this specific scope.

## Risks and Mitigations
1. **Risk:** Unreal proficiency gap in current team.
   **Mitigation:** Require one experienced Unreal lead, establish Blueprint/C++ boundaries early, and constrain initial scope to a focused vertical slice.
2. **Risk:** Performance scope creep from high-fidelity ambitions.
   **Mitigation:** Define explicit min-spec PC budgets, gate milestone exit on measured performance targets, and defer expensive fidelity features until budget headroom is proven.
3. **Risk:** Rhythm timing precision degradation under frame variance.
   **Mitigation:** Decouple gameplay timing from render frame, implement deterministic timing windows, and validate input/audio sync in early prototype milestones.

## Traceability
- Foundation issue: **#172**
- Research issue: **#174**
- Research title: **[foundation-research] Which PC runtime/engine is the primary target for development and release (e.g., Unreal, Unity, Godot), and what constraints from team skills and required rhythm/animation tooling drive that choice?**
- Related ADR: `docs/adr/adr-adopt-unreal-engine-5-as-primary-pc-runtime-fo.md`
- Source summary alignment: Recommendation and confidence reflect the research output for #174, including explicit assumptions and mitigation strategy.