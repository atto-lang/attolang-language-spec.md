# Persistent listener and activation semantics

Status: draft design; no implementation or test evidence claimed.

## Goal
Maintain long-lived TCP/broker connectivity while business workers scale to zero, using existing managed infrastructure or a specialized Atto listener.

## Proposed contract and work
Define a resident listener as a deployment role, not a new keyword. A logical subscription actor owns a queue/channel identity; physical connections may be multiplexed only when protocol, credentials and ordering permit. A dormant worker owns no live socket. A listener can dispatch to a local actor or externally activated function. Distinguish transport receipt, durable admission, invocation acceptance and committed processing. Acknowledge upstream only after durable handoff or committed processing according to the declared contract. At-least-once delivery is the baseline; exactly-once effects require transactional or idempotent sinks. Raw TCP requires application framing and reconnect/resume semantics; a socket cannot survive host loss. No transparent migration of socket handles or borrowed memory across process boundaries. Specify bounded buffering, cancellation, lease fencing and drain behavior.

## Admission gate
Implementation, meaningful failure tests and documented capability limits are required before promotion.
