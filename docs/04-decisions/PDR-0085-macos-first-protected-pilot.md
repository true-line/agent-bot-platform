---
Status: Superseded
Doc-Type: decision
Owner: product-owner
Last-Reviewed: 2026-12-12
Date: 2026-11-17
Accepted: 2026-11-17
Discussion: https://github.com/true-line/agent-bot-platform/discussions/85
Affects-Repos: [agent-bot-platform, agent-bot-hq, agent-bot-machine, soul-conformance]
Affects: [R8, scope, quality-bar, trust-model]
Superseded-By: docs/00-governance/owner-statement.md
---

# PDR-0085 Qualify protected macOS first for the operator pilot

The owner chose macOS for the first protected operator pilot on 2026-11-17.
The owner approved the policy on [PR #87](https://github.com/true-line/agent-bot-platform/pull/87#pullrequestreview-5945288923).
This acceptance sets rollout order. Stage exit still requires the host evidence
below. [Discussion #85](https://github.com/true-line/agent-bot-platform/discussions/85)

**Superseded 2026-12-12** by the [owner statement](../00-governance/owner-statement.md). v1 is macOS only. Protected qualification is post-v1. See the [planning review](../00-governance/planning-review.md).

**Custody clarification (2026-11-19).** For the paired Mac in T02, HQ requests
the signature over its paired channel. Machine authorizes the request and
keyd uses the device key under the administrator's account. Read “HQ signer”
in the original decision below in light of the [host custody decision](PDR-0091-host-privileged-custody.md).
The owner recorded a separate [exception for explicitly configured standalone HQ](PDR-0093-standalone-hq-secure-enclave-signing.md).

## Context

S6 put protected Linux first and protected macOS in Stage 4. That order
would require separate hardware before the owner could qualify the system
on its primary operating platform. Existing Linux results are valuable for
their declared cohorts. They cannot establish macOS host behavior.

## Decision

1. Qualify a declared macOS host in Stage 2a. Record its hardware and OS
   build, relevant dependency and adapter versions, definition revision,
   policy digest and observed profile. T01, T02 and T03 must pass under
   protected enforcement. For T02, exercise the HQ signer backed by the
   Mac’s Secure Enclave on the declared physical host, verify a signed
   operation and record the device-key boundary. T21 must demonstrate cooperative labeling and
   refusal of a protected claim on the cooperative configuration. The
   controlled qualification Soul's actual frozen definition revision and
   launch inputs follow the [Stage 2a measurement rule](PDR-0102-protected-adapter-qualification.md#controlled-stage-2a-soul-measurement).
2. Run the Stage 3 operator pilot on qualified protected macOS with real
   approved adapters, measured pilot targets and the usual stage sign-off.
   Report cooperative for configurations providing only cooperative guarantees.
3. Shared contracts describe required behavior across operating systems.
   HQ and Machine select host-specific implementations. Cloud Linux
   development can proceed in parallel throughout delivery.
4. Linux and Windows are secondary targets. Preserve existing Linux tests
   and evidence with their host and scope. Each secondary host needs its
   own qualification before advertising protected support. Their availability
   and qualification are independent of the macOS pilot.
5. [PDR-0053](PDR-0053-soul-life-and-agent-replace-member.md) governs
   OS accounts per harness credential. A shared account alone establishes
   neither separation between agents nor protected status. Qualification
   must prove the required observations on the actual configuration.

## Consequences

HQ and Machine implement and verify the macOS service account, caller
binding, state isolation, egress and key custody. Conformance publishes
independent results, including the T02 key boundary on the declared host.
The [roadmap](../10-program/roadmap.md) owns stage order and the
[support matrix](../09-operations/support.md#host-support-matrix) owns
status by host. Existing operator, adapter, portability and relay gates
keep their evidence requirements. [DRIFT-022](../00-governance/drift-register.md#drift-022-pilot-host-order)
tracks component adoption.

## Alternatives considered

Linux-first would carry forward the original schedule but delay validation
on the pilot platform. A cooperative-only macOS pilot would omit the host
enforcement the owner requires. Requiring all operating systems to qualify
together would tie macOS delivery to independent ports.
