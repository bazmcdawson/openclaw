---
summary: "Khorus channel adapter design and MVP rollout"
read_when:
  - You are implementing or operating OpenClaw↔Khorus real-time messaging
  - You need loop prevention and idempotency requirements for channel bridging
title: "Khorus"
---

# Khorus

`khorus` is a native OpenClaw channel adapter for near-real-time, two-way conversation bridging.

Status: _MVP in progress._

## Why a native channel

Tool calls are useful, but not sufficient for continuous, thread-native conversation.
The adapter model gives us:

- consistent routing with other channels
- session/thread continuity
- standard channel controls (pairing, policy, observability)

## MVP scope

- Outbound bridge: OpenClaw message -> Khorus send API
- Inbound bridge: Khorus event -> OpenClaw inbound envelope
- Identity mapping: OpenClaw actor IDs <-> Khorus teammate IDs
- Thread mapping: OpenClaw chat/thread IDs <-> Khorus conversation IDs
- Loop prevention: `origin` marker + `hops` ceiling + reflection drop
- Idempotency and dedup cache
- Retry policy and delivery records
- Feature flagging for safe rollout

Out of scope (MVP): typing, reactions, edits/deletes, rich attachment parity, presence.

## Event envelope requirements

All bridge events should include:

- stable `eventId`
- `source` and `origin`
- integer `hops`
- canonical thread identifiers
- canonical actor identifiers
- provider message IDs (when available)
- idempotency key

## Loop guard rules

1. Drop events with `hops > 1` for MVP.
2. Mark outbound OpenClaw events with `origin=openclaw`, `hops=0`.
3. Reject reflected inbound events with matching origin/event identity.
4. Dedup on provider message ID and idempotency key (TTL 24h).

## Reliability + safety

- Verify webhook signatures and request freshness.
- Apply exponential retry with bounded attempts.
- Persist delivery status + terminal failure reason.
- Provide baseline counters/logging for sent, received, dropped-loop, dropped-duplicate, retried, failed.

## Implementation slices

1. Channel/plugin scaffold + config schema
2. Inbound webhook endpoint + signature/replay guard
3. Outbound sender + idempotency
4. Mapping stores and lookup adapters
5. E2E test coverage (happy path, duplicate, reflection, retry)

## Open dependency

Final Khorus-side contract still required:

- webhook signature format
- inbound event schema
- outbound send API shape
- error taxonomy (retryable vs permanent)
