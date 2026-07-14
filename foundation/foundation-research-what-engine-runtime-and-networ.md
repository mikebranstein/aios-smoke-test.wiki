# Summary
Standardize the PC-first Skyline Rhythm stack on Godot 4.x with C# for gameplay and a deterministic fixed-timestep simulation core, with optional two-player co-op implemented via rollback/prediction over ENet/WebSocket transport.

# Decision
Adopt **Godot 4.x** as the engine/runtime standard for Skyline Rhythm, using **C# for gameplay code** and reserving **GDExtension/GDNative** only for profiling-proven hot paths.

Adopt a **hybrid networking model** for optional 2-player co-op:
- Deterministic local simulation for timing-critical gameplay behavior.
- Rollback/prediction for shared co-op state under network jitter.
- ENet/WebSocket transport support, with host-authoritative fallback and latency/region quality gates.

Implementation constraints:
- Fixed simulation boundaries and strict tick ownership.
- Determinism discipline (fixed-point or constrained float usage, deterministic replay validation).
- Keep rollback surface limited to gameplay-critical state; keep VFX/audio event-driven where possible.

This decision optimizes rhythm timing feel, iteration speed, and delivery risk for a small-to-mid team targeting Windows first (with optional Linux handheld support later), while keeping online co-op optional rather than launch-critical.

# Alternatives Considered
1. **Unity + Netcode for GameObjects (NGO)**
   - Pros: broad ecosystem, mature tooling, faster onboarding for many teams.
   - Cons: higher long-term licensing/platform risk and more engineering effort to ensure deterministic-feeling timing under jitter.
   - Decision: Not selected.

2. **Unreal Engine + EOS/Replication**
   - Pros: strong networking primitives, high-end rendering and tooling.
   - Cons: heavier engine/runtime overhead than needed for a timing-centric stylized indie scope, with slower iteration cadence.
   - Decision: Not selected.

# Evidence
- Research conclusion for this decision space recommends Godot 4.x + C# with deterministic simulation and rollback/prediction for optional co-op.
- Rhythm-action gameplay places primary value on low-latency input response and fixed-timestep consistency.
- Scope assumptions (PC-first, small-to-mid team, optional co-op) favor a lower-overhead engine and faster iteration loop.
- Confidence level for the recommendation is **MEDIUM-HIGH** given strong fit to constraints, with uncertainty concentrated in determinism/rollback implementation discipline.

# Risks and Mitigations
1. **Determinism drift across machines**
   - Mitigations: fixed-point or constrained float strategy, deterministic replay tests in CI, strict simulation ownership rules.

2. **Rollback complexity for choreography-heavy co-op state**
   - Mitigations: limit rollback state surface to gameplay-critical data, keep presentation systems (VFX/audio) event-driven and reconstructable.

3. **Transport/relay reliability variance by region**
   - Mitigations: host-authoritative fallback path, region/latency quality gates, explicit session quality thresholds before ranked/progression-connected outcomes.

# Traceability
- Foundation issue: #180
- Research issue: #182
- Research title: "[foundation-research] What engine/runtime and networking stack should be standardized for a PC-first rhythm-action game with deterministic-feeling timing and optional two-player co-op sync?"
- ADR reference: `docs/adr/adr-standardize-on-godot-4-deterministic-simulatio.md`