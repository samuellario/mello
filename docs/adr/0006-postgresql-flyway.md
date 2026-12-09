# 6. PostgreSQL with Flyway migrations

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

The data is relational and the project requires advanced SQL, including stored procedures.

## Decision

Use PostgreSQL, with the schema versioned through Flyway migration scripts.

## Consequences

- Strong SQL features and PL/pgSQL stored functions.
- Reproducible schema in every environment.

## Alternatives considered

- MySQL: also valid; PostgreSQL chosen for its procedural language and features.
- Hibernate auto DDL: not suitable for production.
