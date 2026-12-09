# 2. Monorepo with a modular monolith core

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

Mello has several components (API, classifier, dashboard, widget) developed by one person. They change together and must stay consistent.

## Decision

Use a single repository (monorepo) with `apps/`, `services/`, `ml/` and `infra/`. The core API is a modular monolith organized by business feature. Only the classifier runs as a separate service, because it is written in Python.

## Consequences

- One place for code, docs and CI; atomic changes across components.
- Simple to deploy and reason about.
- Modules can be extracted into services later if needed.

## Alternatives considered

- Microservices with a message broker: too much operational complexity for the scope.
- One repository per component: harder to keep in sync.
