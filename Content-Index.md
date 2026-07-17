# Content-Index

| Wiki Page | Source Issue | Summary |
|---|---|---|
| `foundation/foundation-research-what-are-the-mvp-success-metri.md` | #201 | Sets Skyline Rhythm MVP go/no-go constraints for performance, latency, frame pacing, service cost ceilings, and privacy-by-default telemetry with traceability to issues #200 and #201. |
| `foundation/foundation-research-what-architecture-topology-sho.md` | #203 | Foundation research recommends a modular backend services topology with an API gateway/BFF and domain services for co-op sessions, progression, leaderboards/seasons, and sharing metadata to meet integrity and scalability needs. |
| `foundation/foundation-research-which-engine-runtime-and-prima.md` | #202 | Standardized the project on Unreal Engine 5 with C++ as primary and limited Blueprints, documenting rationale, alternatives, risks, and traceability to issues #200/#202 and the ADR. |
| `foundation/foundation-research-what-is-the-authoritative-mult.md` | #204 | Defined authoritative server simulation as the co-op sync model, with client prediction plus server reconciliation, bounded lag compensation, and explicit MVP risk mitigations tied to foundation issue #200 and research issue #204. |
| `foundation/foundation-research-what-is-the-core-state-and-per.md` | #205 | Defines the foundation decision to use an event-sourced, local-first progression persistence model with snapshots, versioned migrations, and staged dual-write cloud sync. |
| `foundation/foundation-research-what-identity-account-model-is.md` | #206 | Foundation decision: adopt an offline-first guest profile with optional platform account linking and strict local-vs-social data boundaries to enable co-op/social features without mandatory sign-in. |
| `foundation/foundation-research-what-agent-autonomy-boundary-a.md` | #207 | Defines a guardrailed agent-autonomy policy requiring ADR escalation for irreversible or cross-cutting architecture decisions while allowing implementation-local choices within locked foundation constraints. |
