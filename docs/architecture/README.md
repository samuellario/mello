# Architecture overview

![Architecture](architecture.png)

| Component | Responsibility |
|---|---|
| **Widget** | Customer-facing chat embedded in the company website. Talks to the API over WebSocket (STOMP). |
| **Dashboard** | Agent and admin UI. REST for data, WebSocket for real-time updates. |
| **Core API** | Business logic, security, persistence and real-time messaging. The only component that talks to the database, the classifier and the LLM. |
| **Classifier** | Stateless inference service: text in, urgency + category + confidence out. |
| **PostgreSQL** | Source of truth. Schema versioned with Flyway. |
| **LLM provider** | External API that drafts reply suggestions. |

## Message flow

![Message flow](message-flow.png)

The message is pushed to the dashboard **as soon as it is stored**, before any AI work. Classification and suggestion run **in parallel** and arrive later as an update. This keeps latency under one second and the chat keeps working if the AI fails. See [ADR 0008](../adr/0008-async-ai-enrichment.md).

## Data model

![Data model](data-model.png)

`conversations.urgency` is the **current** value the agent works with (it can be corrected), while `ai_classifications.predicted_urgency` is what the **model predicted**. Storing both lets us measure model accuracy in production.

## Main classes

![Class diagram](class-diagram.png)

## Use cases

![Use cases](use-cases.png)
