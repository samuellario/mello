# 8. Publish messages before AI enrichment

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

The LLM can take several seconds to respond, but messages must reach agents in under one second, and the chat must keep working if the AI fails.

## Decision

Store the message and push it to the dashboard immediately. Run classification and suggestion **in parallel and asynchronously** (`CompletableFuture`), then publish an update. If the classifier is down, `HeuristicClassifier` is used as a fallback.

## Consequences

- Latency target met regardless of AI response time.
- Graceful degradation when AI services fail.
- The dashboard must handle a second update per message.

## Alternatives considered

- Waiting for the AI before publishing: simpler, but slow and fragile.
