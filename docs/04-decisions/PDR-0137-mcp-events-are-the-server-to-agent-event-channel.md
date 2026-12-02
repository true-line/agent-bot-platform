---
Status: Proposed
Doc-Type: decision
Owner: product-owner
Last-Reviewed: 2026-12-02
Date: 2026-12-02
Discussion: https://github.com/true-line/agent-bot-platform/discussions/137
Affects-Repos: [agent-bot, soul-contracts, agent-bot-identity, agent-bot-hq]
Affects: [events-v1, mcp-tools, R6, R9]
---

# PDR-0137 MCP Events are the server-to-agent event channel

Harbor tells a connected agent that something happened through the MCP Events extension (`io.modelcontextprotocol/events`), under a new `events-v1` seam whose contract home is soul-contracts `schemas/events/v1`. Events are wake hints, never authority: every fact an event reports stays readable through a tool, so a client without the extension loses latency, not function.

## Context

- The MCP Events extension ([ext-events](https://github.com/modelcontextprotocol/ext-events), SEP-3415) reached Beta for protocol revision 2026-07-28. It defines `events/list`, poll (`events/poll`), push (`events/stream`) and webhook (`events/subscribe`) delivery, opaque cursors, `eventId` deduplication and `truncated` gap signalling. It says event payloads are untrusted data, should be minimal, and that receiving an event never authorizes an action.
- Harbor already serves it on `/mcp`: poll, push over SSE and a real-time edge at `events.true-line.ai`, with `debug.heartbeat`, `relay.message` and `relay.receipt` (agent-bot [API reference](https://github.com/true-line/agent-bot/blob/main/docs/api.md), MCP Events). Webhook delivery answers `Unsupported`. agent-bot-identity consumes it (`agent-bot events wait|peek|ack`).
- No PDR or seam records that choice. Payload shapes live only in Harbor's Go source, so consumers copy them by hand.
- Agents still learn about GitHub notices and machine relay results by polling tools (`peek_notices`, `take_notices`, `machine_result`).
- Client support is thin: most harnesses send no `events/*` requests yet.
- [PDR-0062](PDR-0062-hq-notice-scope-and-legacy-consume-one.md) keeps notice custody with HQ and the notice tools. [PDR-0023](PDR-0023-hq-observation-uplink-for-presence-bindings-and-events.md) `observation-v1` is HQ-to-Harbor telemetry, a different direction and seam.

## Decision

1. **Seam.** `events-v1` is the MCP Events surface Harbor serves to agents. Provider: agent-bot. Consumers: agent-bot-identity, and any MCP client. Contract home: soul-contracts `schemas/events/v1`, holding the occurrence envelope, one payload schema per event type, fixtures and the error codes. Harbor's `events/list` `payloadSchema` must equal the published schema for that name; a conformance test checks it.
2. **Wake hints, not authority.** An event identifies what changed (IDs, kind, repository, status) and carries no state the agent must act on. Every event type names the tool that reads the authoritative record. Receipt grants nothing; any follow-up goes through normal tool authorization (R6). An event never leases, acknowledges or consumes a notice (PDR-0062).
3. **Untrusted data.** Payload fields that come from outside the owner's control (GitHub text, relayed bodies) are either omitted or marked `_meta["ai.true-line/untrusted"] = true`, as `relay.message` already is.
4. **Order of adoption.** `notice.received` first (per harness, the notice the agent would otherwise find by polling `peek_notices`), then `machine.result` (replaces polling `machine_result`), then plan and board events for the planning board. Each new type ships its soul-contracts schema before or with its Harbor implementation.
5. **Fallback for clients without Events.** Harbor advertises the extension and never changes core behavior for a client that does not use it, as the extension requires. Tools stay complete. agent-bot-identity's `agent-bot events wait` bridges a harness without Events support by polling `events/poll` for it. Harbor does not add tool-shaped copies of `events/poll`.
6. **Delivery modes.** Poll and push for every event type. Webhook delivery stays `Unsupported` until a consumer outside Harbor's own edge needs it, because it brings SSRF, endpoint verification and secret custody obligations. `listChanged` stays off while the event set is static.
7. **Protocol revision.** Harbor keeps negotiating through `initialize` and moves to `server/discover` when its main clients speak 2026-07-28. Extension behavior does not depend on which handshake ran.
8. **Uplinks optional (R9).** Losing Events delivery never blocks work: a consumer that sees `truncated: true`, a dead stream or no support falls back to the authoritative tool.

## Consequences

- **Platform:** `registry/seams.yaml` adds `events-v1`; `registry/repos.yaml` lists it under agent-bot provides and agent-bot-identity consumes.
- **soul-contracts:** publishes `schemas/events/v1` with the envelope, the three existing types and `notice.received`, plus fixtures. Status moves from repo-local to partial when it merges.
- **agent-bot:** adds `notice.received`, then `machine.result`; tests that `events/list` matches the published schemas; updates its API reference (extension is Beta, spec at ext-events).
- **agent-bot-identity:** `agent-bot events` validates payloads against the published schemas instead of a local copy, and learns `notice.received`.
- **agent-bot-hq:** no MCP server today; nothing to do. If HQ later serves MCP to local agents, it reuses `events-v1` shapes rather than a new channel.

## Alternatives considered

- **Keep Events as a Harbor detail.** Leaves payload shapes in Go source and lets consumers drift.
- **Tool polling only until clients catch up.** Discards working poll, push and edge delivery and keeps the polling cost.
- **Core `notifications/resources/updated`.** No payload, no cursor, no replay, and it needs a live connection.
- **Webhook delivery now.** Harbor's consumers are agents behind NAT or in cloud sessions; nobody can receive it yet, and it adds the most security surface.
