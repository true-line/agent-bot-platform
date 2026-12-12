---
Status: Proposed
Doc-Type: index
Owner: product-owner
Last-Reviewed: 2026-12-12
---

# Decisions

Platform decision records (PDRs) are the decisions that bind more than one repository: requirements and scope, trust model, seams and repository topology. Everything else is decided, and recorded, in the one repository it affects. The [owner statement](../00-governance/owner-statement.md) outranks every PDR. The [planning review](../00-governance/planning-review.md) classifies each one against it.

## Platform decision records

| PDR | Title | Status |
|---|---|---|
| [PDR-0001](PDR-0001-platform-repository-is-the-product-source-of-truth.md) | The platform repository is the product source of truth | Accepted 2026-11-07 |
| [PDR-0002](PDR-0002-repository-topology-and-admission.md) | Repository topology and admission | Accepted 2026-11-07 |
| [PDR-0020](PDR-0020-components-read-the-platform-at-main.md) | Components read the platform at main | Accepted 2026-11-07; amends PDR-0001 |
| [PDR-0023](PDR-0023-hq-observation-uplink-for-presence-bindings-and-events.md) | HQ observation uplink for presence, bindings and events | Accepted 2026-11-08 |
| [PDR-0024](PDR-0024-comms-mirrors-task-v1-and-frames-wire-v1.md) | agent-comms mirrors task-v1 and frames wire-v1 | Accepted 2026-11-07 |
| [PDR-0027](PDR-0027-hq-identity-authority-lives-in-agent-bot-daemon.md) | HQ identity authority lives in agent-bot-daemon | Accepted 2026-11-08; amended 2026-12-12 |
| [PDR-0037](PDR-0037-agent-bot-executables-are-daemon-plugins-behind-a-shim.md) | agent-bot executables are daemon plugins behind a shim | Accepted 2026-11-08; amended 2026-12-12 |
| [PDR-0040](PDR-0040-repository-renames-and-transfers-to-true-line.md) | Repository renames and transfers to true-line | Accepted 2026-11-08 |
| [PDR-0047](PDR-0047-harbor-is-the-control-plane-of-a-linked-machine.md) | Harbor is the control plane of a linked machine; HQ alone stays a complete deployment | Accepted 2026-11-11; rewords R2, amends PDR-0002; amended 2026-12-12 |
| [PDR-0048](PDR-0048-notes-live-in-dreams-inputs-held-in-memory-and-synced-in-batches.md) | Notes live in dreams/inputs, held in memory and synced to the Soul in batches | Accepted 2026-11-11 |
| [PDR-0052](PDR-0052-process-isolation-for-harness-egress.md) | Isolate network access at harness launch | Proposed; amended 2026-12-12 to a post-v1 target |
| [PDR-0053](PDR-0053-soul-life-and-agent-replace-member.md) | Soul, Life and agent replace member | Accepted 2026-11-12 |
| [PDR-0055](PDR-0055-a-soul-is-managed-when-hq-starts-it.md) | A Soul is managed when HQ starts it | Accepted 2026-11-12 |
| [PDR-0062](PDR-0062-hq-notice-scope-and-legacy-consume-one.md) | HQ binds notice scope; the legacy alias consumes one | Accepted 2026-11-14 |
| [PDR-0075](PDR-0075-t14-supported-major-inventory-and-profile-evidence.md) | T14 uses supported-major inventory and asserted profile evidence | Accepted 2026-11-16 |
| [PDR-0085](PDR-0085-macos-first-protected-pilot.md) | Qualify protected macOS first for the operator pilot | Superseded 2026-12-12 by the owner statement |
| [PDR-0089](PDR-0089-owner-approval-for-the-first-hq-account-on-macos.md) | Owner approval for the first HQ account on macOS | Superseded 2026-12-12 by the owner statement |
| [PDR-0098](PDR-0098-owner-approval-for-harness-accounts-on-macos.md) | Owner approval to provision macOS harness accounts | Proposed |
| [PDR-0102](PDR-0102-protected-adapter-qualification.md) | Verify protected adapter qualification offline | Superseded 2026-12-12 by the owner statement |
| [PDR-0121](PDR-0121-machine-admin-custody-for-stage-2a-snapshots.md) | Keep Stage 2a snapshots in Machine admin custody | Retired 2026-12-12 |
| [PDR-0130](PDR-0130-one-disposable-guest-owner-review.md) | Review one disposable Stage 2a guest plan from the owner Mac | Retired 2026-12-12 |
| [PDR-0135](PDR-0135-independent-soul-runtime.md) | Keep Souls independent of HQ and defer IDE integration | Proposed |

## How a decision is made

1. Check the [platform test](../00-governance/change-control.md#is-it-a-platform-decision). If exactly one repository would change, stop and record it there.
2. Open a discussion in [Decisions](https://github.com/true-line/agent-bot-platform/discussions/categories/decisions). Its number is the PDR number.
3. Deliberate in the discussion; the owner marks the chosen answer.
4. Record it as `PDR-NNNN-slug.md` from the PDR template, Proposed, then Accepted when the owner approves the PR.

## Host custody decisions (2026-11-19)

| PDR | Title | Status |
|---|---|---|
| [PDR-0091](PDR-0091-host-privileged-custody.md) | Administrative custody of privileged host keys and operations across all paths | Proposed record of owner clarification |
| [PDR-0093](PDR-0093-standalone-hq-secure-enclave-signing.md) | Allow explicit standalone HQ Secure Enclave signing in its dedicated account when Machine is not installed | Owner approved exception; PR pending |
| [PDR-0141](PDR-0141-machine-homebrew-network-access.md) | Let Machine's Homebrew operation reach Homebrew's sources | Accepted 2026-12-12; amends PDR-0091 |

## Related pages

- [Decision log](decision-log.md): decisions made before this repository existed, and the open decisions the whitepaper already names.
- [Repository ADRs that constrain a seam](cross-repo-adr-index.md).
