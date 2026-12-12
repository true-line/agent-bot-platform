---
Status: Proposed
Doc-Type: governance
Owner: product-owner
Last-Reviewed: 2026-12-12
---

# Planning review against the owner statement

This page is the [DRIFT-029](drift-register.md#drift-029-planning-records-derived-from-the-papers) review. It classifies every PDR, roadmap stage, requirement and test gate against the [owner statement](owner-statement.md), and the [roadmap](../10-program/roadmap.md) carries the result as three tracks. The owner settled the open questions on 2026-12-12.

| Class | Meaning |
|---|---|
| Keep | Stays in force as written. |
| Amend | Stays, with the change named here and a dated note in the record. |
| Supersede | Replaced by the owner statement. The record is marked Superseded. |
| Drop | No longer needed. The record is marked Retired. |

## Owner decisions (2026-12-12)

The owner approved all four recommendations on 2026-12-12.

1. **Installs requested from Harbor.** [PDR-0047](../04-decisions/PDR-0047-harbor-is-the-control-plane-of-a-linked-machine.md) stands for the pilot: an install that Harbor relays carries the owner's device presence signature from that Mac. Step 2 only needs a local request. Revisit when fleet management starts.
2. **HQ's account when Machine is installed.** HQ runs in its own service account, as agent-bot-daemon D6 says. Machine creates it at install, and pairing is the only ceremony. [PDR-0089](../04-decisions/PDR-0089-owner-approval-for-the-first-hq-account-on-macos.md)'s signed-plan transfer is gone. This also meets PDR-0093's dedicated-account condition.
3. **Contracts before code.** A contract ships with the first release that uses it. Implementation merges no longer wait for soul-contracts schemas and negative fixtures. R7 and PDR-0047 point 12 change to match.
4. **Machine's network access for Homebrew.** Machine's Homebrew operation may reach Homebrew's own sources, and nothing else changes in [PDR-0091](../04-decisions/PDR-0091-host-privileged-custody.md). [PDR-0141](../04-decisions/PDR-0141-machine-homebrew-network-access.md) records it under PDR-0091's change control.

## Decisions

| PDR | Class | Track | Reason |
|---|---|---|---|
| 0001 | Keep | All | Source of truth, below the owner statement. |
| 0002 | Keep | All | Topology unchanged. Machine's executor role reads as the Warden. |
| 0020 | Keep | All | Process only. |
| 0023 | Keep | HQ | HQ pushes observations to Harbor, which is its main job. |
| 0024 | Keep | Runtime | Comms codecs. No effect on Machine or HQ. |
| 0027 | Amend | HQ | Enrollment and grants stay in HQ. Device keys and signing move to Machine (PDR-0091), except PDR-0093. |
| 0037 | Amend | All | Keep one executable per component and the `agent-bot` shim. A package is not required to be an HQ plugin: Machine and Souls run without HQ. |
| 0040 | Keep | All | Done. |
| 0047 | Amend | HQ | Keep local-only as a full product, no remote execution channel and deny-only local override. HQ is not the sole enforcement host, and point 14's full-suite parity is not a gate. Relayed installs keep presence, and point 12 no longer blocks merges. |
| 0048 | Keep | Runtime | Notes storage inside Souls. |
| 0052 | Amend | Post-v1 | Harness egress isolation is a target, not a gate. |
| 0053 | Keep | Runtime | Kept by the statement, which adds the harness-account rule. |
| 0055 | Keep | Runtime | HQ can start Souls. |
| 0062 | Keep | Runtime | Notice delivery contract, outside v1. |
| 0075 | Keep | Runtime | T14 rule. Stage 0's exit stands. |
| 0085 | Supersede | Post-v1 | macOS-only v1 comes from the statement. Protected qualification moves to post-v1. |
| 0089 | Supersede | HQ | Machine creates HQ's service account at install. Pairing replaces the ceremony. |
| 0091 | Keep | Machine | Kept by the statement. PDR-0141 lets Homebrew reach its sources. |
| 0093 | Keep | HQ | Kept by the statement. |
| 0098 | Keep | Machine | Machine creates harness service accounts with owner approval, when the runtime track needs them. |
| 0102 | Supersede | Post-v1 | Protected adapter qualification. |
| 0121 | Drop | None | Stage 2a snapshot custody. |
| 0130 | Drop | None | A one-off plan for one disposable VM. |
| 0135 | Keep | Runtime | Independent runtime, as the statement says. Ready to accept. |
| 0141 | Keep | Machine | New. Owner decision 4: Homebrew reaches its own sources. |

## Stages and work packages

| Item | Class | Now |
|---|---|---|
| Stage 0 and Stage 1 | Keep | History. Their exits stand as runtime evidence. |
| Stage 2a | Drop | Closed at 0 of 4. Its protected gate is post-v1. |
| Stages 2b, 3, 4 and the delayed Comms run | Amend | Runtime milestones, checked on the owner's Macs, with no physical-cohort gate. |
| WP1 to WP7 | Supersede | The Machine, HQ and runtime tracks. |

## Requirements and tests

- **Keep:** R1, R3 to R6 and R10 to R12 on the runtime track. R8, because a limited HQ and a desktop-app harness say what they are. R9, because the pieces are independent. QA-A11Y-01 covers HQ's local UI in the pilot.
- **Amended R2:** Machine performs privileged operations, HQ requests them and connects to Harbor, a relayed install carries device presence, and no remote tier gets an execution channel.
- **Amended R7:** a versioned contract ships with the first release that depends on it. N and N-1 stay.
- **`first-gate` values** keep their stage numbers. Stages 0 and 1 are history, 2a is post-v1, and 2b to 4 are runtime milestones.
- **T01 to T03 and T21** as the protected gate: post-v1. T04, T05, T14 and T20 passed. The other tests serve the runtime track. No T test gates the Machine or HQ track.

## Other records

| Record | Class | Change |
|---|---|---|
| agent-bot-daemon D1 | Amend | HQ is agent-bot-hq. "Machine stays the provisioner" gives way to the Warden role. |
| agent-bot-daemon D6 | Keep | Machine creates the account at install. Pairing is the only ceremony. |
| agent-bot-daemon D7 | Supersede | Already replaced by PDR-0053. |
| RISK-005 | Amend | The protected label is post-v1. Report the actual profile. |
| RISK-007 | Amend | Standalone is a supported mode that states its limits. |
