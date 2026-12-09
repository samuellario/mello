<div align="center">

# Mello

**AI copilot for customer support** · Real-time support platform for small businesses

*Mello* comes from *mellow*: it turns the chaos of customer support into calm by ranking every conversation by urgency.

[Versión en español](README.es.md)

</div>

---

> **Status:** design phase. Analysis, architecture and planning are documented in [`docs/`](docs). Development starts in January 2027.

## The problem

Small businesses with one or two support agents receive every kind of message mixed together, from trivial questions to real emergencies. Agents waste time deciding what to handle first and writing every reply from scratch.

## The solution

| For the customer | For the support agent |
|---|---|
| An **embeddable chat widget**, added to any website with a single `<script>` tag. It feels like a normal chat. | A **real-time dashboard** where conversations arrive **ranked by urgency**, **tagged by category** and with an **AI-drafted reply** the agent can accept, edit or discard. |

**Design principle: AI assists, humans decide.** No AI-generated reply is ever sent to a customer without an agent approving it.

## Architecture

![Architecture](docs/architecture/architecture.png)

Mello is a **monorepo** with a **modular monolith** as its core API, plus a separate Python service for machine learning. See the [architecture overview](docs/architecture/README.md) and the [architecture decision records](docs/adr).

| Component | Path | Tech |
|---|---|---|
| Core API (REST + WebSocket) | [`services/api`](services/api) | Java 21, Spring Boot, Spring Security + JWT, Spring Data JPA, Flyway, STOMP |
| Classifier service | [`services/classifier`](services/classifier) | Python, FastAPI, scikit-learn |
| ML training pipeline | [`ml`](ml) | Python, scikit-learn, Jupyter |
| Agent dashboard | [`apps/dashboard`](apps/dashboard) | React (Vite) |
| Chat widget | [`apps/widget`](apps/widget) | Vanilla JavaScript |
| Database | — | PostgreSQL |
| Infrastructure | [`infra`](infra) | Docker, Docker Compose, Nginx |
| CI | [`.github/workflows`](.github/workflows) | GitHub Actions |

## Repository structure

```
mello/
├── apps/
│   ├── dashboard/        React agent dashboard
│   └── widget/           Embeddable chat widget (vanilla JS)
├── services/
│   ├── api/              Spring Boot core API (modular monolith)
│   └── classifier/       FastAPI inference service
├── ml/                   Datasets, notebooks and training pipeline
├── infra/                Docker Compose, Nginx and deployment
├── docs/
│   ├── architecture/     Diagrams and architecture overview
│   ├── adr/              Architecture Decision Records
│   └── api/              REST and WebSocket contracts
├── .github/              CI workflows, PR and issue templates
├── .editorconfig
├── .env.example
└── README.md
```

## Roadmap (MVP)

- [ ] Login with roles (admin, agent) using JWT
- [ ] Embeddable chat widget
- [ ] Real-time messaging customer ⇄ agent (WebSocket + STOMP)
- [ ] Automatic urgency (low, medium, high, critical) and category classification
- [ ] AI-drafted reply suggestions with an LLM
- [ ] Real-time conversation queue ranked by urgency
- [ ] Manual conversation assignment
- [ ] Persistent conversation history
- [ ] Admin panel: agents and categories CRUD, statistics
- [ ] Public deployment with Docker Compose

## Getting started

*Coming soon.* Once implemented, the whole platform will start with:

```bash
cp .env.example .env
docker compose -f infra/docker-compose.yml up --build
```

## Contributing

Branching model, commit conventions and pull request rules are described in [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

**Samuel Lario Batanás** · Final project, Multiplatform Application Development (DAM) · CESUR Cartuja · 2026/2027
