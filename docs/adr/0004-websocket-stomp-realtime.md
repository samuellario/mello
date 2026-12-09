# 4. WebSocket with STOMP for real-time messaging

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

A message must reach the agent dashboard in less than one second.

## Decision

Use WebSocket with the STOMP sub-protocol through Spring WebSocket. Clients subscribe to destinations such as `/topic/queue`.

## Consequences

- Low latency, bidirectional communication.
- Publish/subscribe model fits the queue and chats.
- Requires handling reconnections in clients.

## Alternatives considered

- HTTP polling: simple, but wasteful and too slow.
- Server-Sent Events: server-to-client only.
