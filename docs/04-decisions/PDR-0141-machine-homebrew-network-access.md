---
Status: Accepted
Doc-Type: decision
Owner: product-owner
Date: 2026-12-12
Accepted: 2026-12-12
Last-Reviewed: 2026-12-12
Discussion: https://github.com/true-line/agent-bot-platform/discussions/141
Amends: PDR-0091
Affects-Repos: [agent-bot-platform, agent-bot-machine, agent-bot-hq]
Affects: [daemon-machine-channel, trust-model, scope]
---

# PDR-0141 Let Machine's Homebrew operation reach Homebrew's sources

Machine's Homebrew operation may reach Homebrew's own sources directly. This is one exception to the network boundary in [PDR-0091](PDR-0091-host-privileged-custody.md), and the owner approved it on 2026-12-12 as owner call 4 of the [planning review](../00-governance/planning-review.md). [Decision discussion](https://github.com/true-line/agent-bot-platform/discussions/141).

## Why

The [owner statement](../00-governance/owner-statement.md) makes step 1 done when Machine, working on its own, performs one Homebrew install on request. Without HQ there is nothing to download on Machine's behalf.

## Decision

1. Machine's fixed Homebrew install and upgrade operation, and only that operation, may connect to Homebrew's formula and cask APIs, its bottle hosts and the download URLs named by the formula or cask being installed.
2. Only the account that Machine runs Homebrew as gets this access, and only while the operation runs.
3. Key custody, keyd, signing and every other Machine operation keep no direct network access. PDR-0091 is otherwise unchanged.
4. Machine accepts the operation only as the fixed, typed request from an authenticated caller. It is not a general network path.

## Consequences

A compromised Homebrew source or download URL can deliver code that runs with that account's rights. This is the same trust that a manual `brew install` places in Homebrew. [DRIFT-026](../00-governance/drift-register.md#drift-026-machine-admin-network-providers) still applies to every other Machine network path. Broadening this exception needs the approval and justification that PDR-0091's change control requires.
