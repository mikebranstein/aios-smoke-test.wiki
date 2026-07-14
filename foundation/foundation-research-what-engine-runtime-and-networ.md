# Summary
For a PC-first rhythm-action game that needs deterministic-feeling timing and optional two-player co-op sync, the recommended standard is Unreal Engine 5 (C++) for runtime and Epic Online Services (EOS) P2P for networking with a rollback-capable synchronization layer and client-side input delay controls.

# Decision
Standardize on **Unreal Engine 5 (C++)** as the core gameplay/runtime platform and **EOS P2P** as the baseline networking stack for optional co-op sessions. Implement networking with rollback-capable synchronization, fixed simulation boundaries, and configurable client input delay to preserve tight timing feel under variable online conditions.

# Alternatives Considered
1. **Unity + Netcode for GameObjects**: Faster team onboarding and iteration speed, but lower confidence in long-term low-level timing consistency and licensing predictability for this constraint profile.
2. **Godot 4 + custom netcode**: Strong flexibility and cost control, but higher delivery risk due to tooling gaps and additional engineering burden for polished deterministic-feeling rhythm gameplay.

# Evidence
- UE5 offers mature native C++ control, high-performance runtime characteristics, and robust gameplay/audio tooling aligned with precision rhythm-action requirements.
- EOS P2P reduces backend/service overhead for optional two-player co-op while supporting practical session connectivity patterns.
- Combined approach balances precision-focused runtime control with manageable online infrastructure complexity for a small-to-mid team.
- Confidence is **Medium-High** given constraints prioritize timing reliability and polish over fastest prototyping.

# Risks and Mitigations
- **Rollback complexity**: Mitigate with strict fixed-tick simulation boundaries, deterministic state transitions where possible, and early rollback test harnesses.
- **Audio/input desync perception**: Mitigate with explicit input buffering windows, latency-aware input delay controls, and calibration UX.
- **Online variability (jitter/packet loss)**: Mitigate with session quality thresholds, host migration/fallback rules, and graceful degradation to local/offline parity behavior.
- **Team C++ workflow load**: Mitigate with coding standards, profiling/perf budgets, and focused onboarding for engine/networking subsystems.

# Traceability
- Foundation issue: #180
- Research issue: #182
- Research title: [foundation-research] What engine/runtime and networking stack should be standardized for a PC-first rhythm-action game with deterministic-feeling timing and optional two-player co-op sync? for #180
- Source summary: Recommendation and tradeoff analysis provided in issue #182; this page captures the adopted foundation direction and implementation guardrails.