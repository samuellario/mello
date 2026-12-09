# 3. Java 21 and Spring Boot for the core API

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

The core API needs REST, WebSocket, security and persistence. Java is the language the author knows best.

## Decision

Use Java 21 (LTS) with Spring Boot, Spring Security, Spring Data JPA and Spring WebSocket.

## Consequences

- Mature, well-documented ecosystem widely used in industry.
- Integrated support for every requirement.
- More verbose than some alternatives.

## Alternatives considered

- Node.js + NestJS + Socket.io: good real-time support, but a new backend language would add risk.
