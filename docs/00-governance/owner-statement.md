---
Status: Accepted
Doc-Type: governance
Owner: product-owner
Last-Reviewed: 2026-12-12
---

# Owner statement of intent

This statement is the owner's intent for the platform and outranks every other planning record. The owner approved its text on 2026-12-12.

- The papers in `docs/papers` and `docs/archive` are reference material. They were written by AI agents and are not requirements.
- The [roadmap](../10-program/roadmap.md) stages, the conformance gates T01 to T30 and the PDRs derived from those papers are under review against this statement. Where one conflicts with it, this statement wins. [DRIFT-029](drift-register.md#drift-029-planning-records-derived-from-the-papers) tracks the review.
- Decisions the owner made directly stay in force.

## The pieces

There are three separate products plus a hosted service, and each has one job.

| Piece | Role | What it does |
|---|---|---|
| Agent-Bot Machine | The local Warden | The privileged daemon. It guards secrets, and maintains and updates the machine, for example installing software with Homebrew. It has no UI of its own. At most it has a shim executable in the user account, for when nothing else such as HQ is installed. |
| Agent-Bot HQ | The machine manager | Talks securely to Machine when it needs access or a change made. Connects the machine to Harbor. Can start Souls. Has a local UI, reused from Harbor with feature tags limiting the features, and MCP. |
| Agent-Bot runtime (Souls) | Its own complete project | Runs the agents. Integrates with HQ, which knows how to start Souls and carries their communications through Harbor. |
| Agent-Bot Harbor | The hosted service at agents.true-line.ai | The point HQ connects to, and the path for communications between machines. |

HQ is a pass-through more than a cop. Its most important job is the connection to Harbor, not policing what agents do.

GeniusBar is a UI layer on top of these and is delayed.

## Independence

The pieces do not depend on each other to be useful.

- Machine works on its own.
- HQ works without Machine installed. It is limited in what it can do, and it says so.
- Machine and HQ together are useful without the runtime. They manage the owner's 15 or more computers.
- The runtime is its own project. HQ integration is how Souls get started by HQ and reach Harbor, and is not a precondition for the runtime to exist.

## Build order

Each step ends with something that works on the owner's machines.

1. **Machine.** Get Agent-Bot Machine working with a shim executable in user space, and verify it.
2. **HQ with Machine.** Get Agent-Bot HQ working against Machine, again through a shim, and verify the pair.
3. **Runtime integration.** Integrate the runtime with HQ: HQ starts Souls and carries their communications through Harbor.

## Security and process limits

Security and privacy are required, and they are bounded by delivery. The platform must not become a research project that never ships a working product.

- No stage, test or phase runs for weeks on end.
- No requirement is set that cannot be attained with the hardware and time available.
- A security control that blocks a working pilot is moved to the v1 list or the post-v1 list and named there.
- Development on the owner's machines keeps every cache and build artifact on an external drive. Nothing of that kind is written to the internal disk.

## Pilot scope and acceptance

Steps 1 and 2 make up the pilot release (0.x), which runs on the owner's own Macs. It is not v1. The pilot is macOS only. Each step is done when the bar below is met on one Mac.

| Step | Done when |
|---|---|
| 1. Machine | Machine installs on one Mac. It holds secrets three ways: as a file, in the keychain and with the Secure Enclave. It performs one Homebrew install on request. |
| 2. HQ with Machine | HQ asks Machine for that install over the secure channel. The machine shows in Harbor. The HQ UI adjusts Agent-Bot settings, macOS settings, and other apps' settings that live on the machine where that is possible through `defaults`, without writing plugins for those apps. |

### HQ without Machine

What HQ does without Machine is controlled by settings. In the pilot it does the following.

- Holds secrets in memory or in a 0600 file, and states plainly that agents running in the same user context can reach them.
- Syncs the exposed settings with Harbor when the user connects to Harbor.
- Carries a subset of Machine and Harbor features locally for a user who does not connect to Harbor. It does not bring in every feature, because it may run in the same user context as the agents.

### UI

The local UI is in the pilot. It is the Harbor UI reused, with feature tags limiting what each install shows. Machine gets no UI. HQ shows these pages locally: Devices (this machine only), Harnesses, Vault, Apps, Settings (Agent-Bot, macOS and `defaults`-backed app settings) and Events. Board, Governance, Issuances, Data and Timeline stay Harbor-only.

### Security decisions that stay

- Machine alone holds and uses privileged keys ([PDR-0091](../04-decisions/PDR-0091-host-privileged-custody.md)).
- The standalone Secure Enclave signing exception stands as written ([PDR-0093](../04-decisions/PDR-0093-standalone-hq-secure-enclave-signing.md)).
- One OS account per harness credential ([PDR-0053](../04-decisions/PDR-0053-soul-life-and-agent-replace-member.md)). These are service accounts.

### Harness accounts

CLI harnesses run under their service accounts. Desktop-app harnesses run in the owner's account in the pilot and are labelled that way. A macOS service account is an ordinary user record with no GUI session of its own, and a test on 2026-12-12 showed both sandboxed and non-sandboxed apps crashing at launch when started as one inside the logged-in user's session. Running an app's backend headless under the service account is a later option.

## v1

v1 is the first release that is a deliverable, complete product. It is macOS only. Beyond the pilot it includes the following, and the owner sets the rest of its scope after the pilot.

- Pairing a new HQ with Machine needs the owner's presence on that Mac. The pilot pairs with one command run by the Mac's admin.
- Machine holds HQ's Harbor device key and signs with it through keyd and the Secure Enclave ([PDR-0091](../04-decisions/PDR-0091-host-privileged-custody.md)), from a signed keyd release. In the pilot the device key is a file in HQ's own service account, and the Machine-held signing code is kept behind a flag.

## Post-v1

These are out of v1 and must be labelled post-v1 wherever they appear.

- Linux, then Windows.
- Giving HQ fuller capability when Machine is not installed, for example by creating a separate OS account for it.
