---
Status: Draft
Doc-Type: strategy
Owner: verification-lead
Last-Reviewed: 2026-12-12
Sources: S6 §13, §14; S7 §4
---

# Test strategy

How the platform proves it meets its requirements, from contract fixtures to the operator pilot. The strategy is platform-wide; each component repository keeps its own unit and integration tests and maps them to T-series IDs where they implement one.

## Test levels

| Level | Proves | Owned by | Runs in |
|---|---|---|---|
| Contract | Records validate against schemas; canonicalization is stable; N and N-1 both parse | soul-contracts | soul-contracts CI |
| Component | A repository's behavior, including its share of a T-series test | each component | its own CI |
| Conformance | The T-series tests, end to end across components | soul-conformance | soul-conformance CI and the reference hosts |
| Adversarial | A hostile member cannot obtain authority (T01 to T03 and the hostile-member suite) | soul-conformance | the declared macOS pilot host under the protected profile |
| Evaluation | A candidate revision beats its baseline on held-out tasks per eval cell | soul-conformance eval harness | dream runs and release candidates |
| Pilot | Functional and operational targets with real adapters | verification-lead with the pilot cohort | the declared pilot hosts |

## Entry and exit

The [roadmap](../10-program/roadmap.md) has three tracks. Machine and HQ milestones exit when their "done when" holds on the owner's Macs: first on a fresh VM, then on one physical Mac. No T-series test gates those two tracks.

The runtime track uses the T series. The table maps the earlier stage gates to it. Each test is run on the configuration actually installed, and the result reports the profile that was observed.

| Earlier gate | Tests | Now |
|---|---|---|
| 0 Contract baseline | T14 | Passed. History. |
| 1 Local vertical slice | T04, T05, T20 | Passed under `managed-cooperative`. Cooperative evidence only, not a protected claim. |
| 2a Member isolation | T01, T02, T03, T21 | Post-v1: the protected qualification. |
| 2b Brokered adapters | T06 to T11, T17 to T19, T23, T25, T26 | Runtime 2 and Runtime 3, as the track needs them. |
| 3 Operator pilot | T16, T22, T24, T27 to T30 | Runtime track, after Runtime 2. |
| 4 Portability and relay | T12, T13, T15 | Runtime 3 and post-v1 federation. |

A blocked, skipped or unenforced observation is not a pass. A cooperative result never supports a protected claim. [DRIFT-018](../00-governance/drift-register.md#drift-018-profile-values-say-managed-for-souls-hq-does-not-start) still tracks the `managed-*` naming conflict.

The full specification of each test is in the [conformance catalog](conformance-catalog.md); its requirement coverage is in the [traceability matrix](../02-requirements/traceability-matrix.md).

## Independence

The verification-lead (WP7) is independent of the implementers. Implementers propose changes to tests; the verification-lead merges them in soul-conformance (S7 section 3.9). A failing security requirement is recorded as a release blocker, never rewritten as success under the same profile name (S6 section 13).

## Evidence

Every result names the definition revision, policy digest, dependency versions, enforcement profile, host and adapter versions (S6 section 14). Results are published as a [release conformance report](../08-release/release-conformance-report.md). A defect links to the requirement or test it violates, and its fix re-runs the failing test.

## Environments

v1 is macOS only, per the [owner statement](../00-governance/owner-statement.md). Linux and then Windows follow after v1. Each result applies to its declared host and configuration. Runtime milestones may use deterministic simulators for providers and services (S6 section 2); a pilot with users must use approved real adapters.
