# Core API

Spring Boot application that holds the business logic, security, persistence and real-time messaging of Mello.

## Architecture: modular monolith, package by feature

Code is organized **by business feature**, not by technical layer. Each feature package contains its own layers, so related code lives together and modules stay loosely coupled:

```
com.mello.api
├── auth/             Login, JWT issuing and validation
├── user/             Agents and admins (admin CRUD)
├── customer/         Widget visitors
├── conversation/     Queue, assignment, status
├── message/          Messages
├── category/         Categories (admin CRUD)
├── classification/   ClassifierService + MlClassifier + HeuristicClassifier
├── suggestion/       SuggestionProvider + LLM implementation
├── stats/            Admin statistics (stored functions)
├── realtime/         WebSocket / STOMP config and event publishing
└── shared/           AuditableEntity, exceptions, global error handler, config
```

Inside a feature package:

```
conversation/
├── ConversationController.java     REST endpoints (MVC controller)
├── ConversationService.java        Business logic
├── ConversationRepository.java     Spring Data JPA repository
├── Conversation.java               JPA entity
├── ConversationStatus.java         Enum
└── dto/                            Request and response DTOs
```

Database migrations live in `src/main/resources/db/migration` (Flyway, `V1__init.sql`, `V2__...`).

## Bootstrapping

Generate the project with [Spring Initializr](https://start.spring.io) into this folder:

- Project: Maven · Language: Java 21
- Group: `com.mello` · Artifact: `api` · Package: `com.mello.api`
- Dependencies: Spring Web, Spring WebSocket, Spring Security, Spring Data JPA, Validation, PostgreSQL Driver, Flyway, Lombok, Testcontainers

## Run

*Coming soon.*
