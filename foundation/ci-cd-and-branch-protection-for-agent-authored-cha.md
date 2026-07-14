# Summary
Adopt a trunk-based CI/CD and branch protection policy for all agent-authored changes so gameplay correctness remains stable and integration drift is minimized in an early-stage PC rhythm-action project.

# Decision
Use a protected `main` branch with mandatory pull requests for every agent-authored change, require all configured status checks to pass before merge, and enforce at least one human code owner approval for gameplay-impacting paths.

Required merge gates:
- Deterministic gameplay correctness checks covering timing windows, scoring, combo/flow-state behavior, stamina systems, and replay determinism.
- Unit and integration tests for gameplay-critical logic.
- Content and schema validation for gameplay data/config.
- A short smoke run on the target PC configuration.

This policy is the default for agent-authored work and applies uniformly to preserve gameplay feel while keeping delivery flow fast.

# Alternatives Considered
## Looser policy (optional PR checks, weak branch protection)
Not selected. It increases risk of gameplay regressions and integration drift, especially when many agent-authored changes land quickly.

## Heavyweight release-style governance for every change
Not selected. It would reduce throughput and create process overhead disproportionate to an early-stage team.

## Fully manual review with minimal automation
Not selected. It does not scale reliably and can miss deterministic correctness issues that automated gates are designed to catch.

# Evidence
- Research recommends trunk-based development with protected `main`, mandatory PRs, and required green checks as the best fit for the project stage.
- Deterministic gameplay checks directly target core failure modes in rhythm-action systems (timing correctness, scoring integrity, combo/flow continuity, stamina balance, replay consistency).
- Required human code owner approval for gameplay-impacting files adds contextual judgment where automated checks are insufficient.
- A short target-PC smoke run provides pragmatic confidence against environment-specific drift without introducing long pipeline delays.

# Risks and Mitigations
- Risk: CI duration grows and slows iteration.
  Mitigation: Keep the mandatory gate suite focused on high-signal deterministic and gameplay-critical checks; move non-critical checks to advisory jobs.

- Risk: Flaky tests create merge friction.
  Mitigation: Enforce determinism standards for gameplay tests, quarantine flaky cases quickly, and treat persistent flakiness as a reliability bug.

- Risk: Approval bottlenecks from limited code owners.
  Mitigation: Define gameplay-impacting ownership clearly and maintain at least one available reviewer rotation.

- Risk: False confidence if smoke coverage is too narrow.
  Mitigation: Periodically review smoke scope against recent regressions and update scenarios for highest-risk gameplay paths.

# Traceability
- Foundation issue: #180
- Research issue: #186
- Research title: [foundation-research] What CI/CD and branch protection policy should gate agent-authored changes to preserve gameplay correctness and avoid integration drift? for #180
- ADR: `docs/adr/adr-ci-cd-and-branch-protection-gates-for-agent-co.md`
- Source summary: Trunk-based CI/CD with protected `main`, required PR checks, deterministic gameplay correctness gates, and human code owner review for gameplay-impacting paths.