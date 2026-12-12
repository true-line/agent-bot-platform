---
Status: Proposed
Doc-Type: plan
Owner: product-owner
Last-Reviewed: 2026-12-12
Sources: owner statement
---

# Roadmap

The [owner statement](../00-governance/owner-statement.md) sets the build order. This page cuts it into three independent tracks: Machine, HQ and the runtime. No track waits for another to be useful. The [planning review](../00-governance/planning-review.md) records how the earlier stages, PDRs and gates map onto these tracks.

## How a milestone exits

- A milestone is done when it works on the owner's Macs. Check it first on a fresh clone of the base tart VM, then on one physical Mac.
- A milestone is sized to finish in about two weeks. If it can't, split it, or move the control that blocks it to [v1](#v1) or [post-v1](#post-v1) and name it there.
- Steps 1 and 2 are the pilot release (0.x) on the owner's own Macs. v1 is the complete product that follows. Both are macOS only.
- Builds, caches and temporary files on the owner's machines go on the external drive, never the internal disk.

## Machine track (pilot step 1)

| Milestone | Done when |
|---|---|
| Machine 1: install and shim | Machine installs on one Mac as a daemon, and its user-space shim reaches it. |
| Machine 2: secrets | Through the shim, Machine stores a secret and returns it three ways: as a 0600 file, in the keychain and with a Secure Enclave key. |
| Machine 3: maintain | Through the shim, Machine performs one Homebrew install on request. Step 1 is done. |

How much of this already exists has not been checked. Start with a clean install on the VM. Machine 3 fetches from Homebrew's sources directly ([PDR-0141](../04-decisions/PDR-0141-machine-homebrew-network-access.md)). After step 1, Machine creates harness service accounts ([PDR-0098](../04-decisions/PDR-0098-owner-approval-for-harness-accounts-on-macos.md)) when the runtime track needs them.

## HQ track (pilot step 2)

| Milestone | Done when |
|---|---|
| HQ 1: pair | HQ pairs with Machine over the signed local channel and asks it for the Machine 3 install. |
| HQ 2: Harbor | The machine shows in Harbor, and HQ syncs the exposed settings. |
| HQ 3: local UI | The Harbor UI, limited by feature tags, runs locally with Devices, Harnesses, Vault, Apps, Settings and Events. It changes Agent-Bot settings, macOS settings and other apps' settings through `defaults`. Step 2 is done. |
| HQ 4: without Machine | With Machine absent, HQ holds secrets in memory or a 0600 file, says that agents in the same user context can reach them, and shows what it can't do. |
| HQ 5: fleet | Machine and HQ run on the owner's other Macs, and Harbor lists and manages them. |

HQ 4 does not depend on the earlier HQ milestones. With Machine installed, HQ runs in its own service account, which Machine creates at install. An install that Harbor relays still needs the owner's device presence on that Mac in the pilot.

## Runtime track (step 3)

The runtime is its own project ([PDR-0135](../04-decisions/PDR-0135-independent-soul-runtime.md)). It starts no later than step 2 and does not wait for HQ to make progress.

| Milestone | Done when |
|---|---|
| Runtime 1: Souls alone | A Soul starts without HQ or Harbor and completes a bounded task in one terminal conversation (R11). Stage 1's evidence counts towards it. |
| Runtime 2: HQ starts a Soul | HQ starts a Soul across the account boundary. CLI harnesses run in their service accounts. A desktop-app harness runs in the owner's account and is labelled that way. Needs HQ 1. |
| Runtime 3: relay | HQ carries a Soul's communications through Harbor to another of the owner's Macs. The [Agent Comms run #133](https://github.com/true-line/agent-bot-platform/issues/133) belongs here. |

The runtime track chooses which T-series tests to run at each milestone. The [test strategy](../07-verification/test-strategy.md#entry-and-exit) describes the mapping. None of those tests gates the Machine or HQ track.

## v1

v1 is a deliverable, complete product. The [owner statement](../00-governance/owner-statement.md#v1) lists what it adds to the pilot so far:

- Owner-presence approval for pairing a new HQ with Machine.
- Machine-held Harbor device signing through keyd and the Secure Enclave, from a signed keyd release.

## Post-v1

- Protected qualification: T01 to T03 under protected enforcement and the T21 honesty check ([PDR-0085](../04-decisions/PDR-0085-macos-first-protected-pilot.md), [PDR-0102](../04-decisions/PDR-0102-protected-adapter-qualification.md)).
- Harness egress isolation ([PDR-0052](../04-decisions/PDR-0052-process-isolation-for-harness-egress.md)).
- Linux, then Windows.
- Fuller HQ without Machine, for example a separate OS account for HQ.
- Federation between owners.

## History

| Stage | Outcome |
|---|---|
| 0 Contract baseline | Exited. The owner approved [closeout PR #79](https://github.com/true-line/agent-bot-platform/pull/79). See the [Stage 0 evidence](stage-0-evidence.md). |
| 1 Local vertical slice | Exited 2026-11-17 under `managed-cooperative`: T04, T05 and T20 passed ([soul-conformance PR #7](https://github.com/true-line/soul-conformance/pull/7), [PR #10](https://github.com/true-line/soul-conformance/pull/10)). This is cooperative evidence only. |
| 2a Member isolation | Closed without exit at 0 of 4 physical tests ([#68](https://github.com/true-line/agent-bot-platform/issues/68)). Its gate is post-v1. |
| 2b, 3 and 4 | Not started. These became runtime milestones. |
