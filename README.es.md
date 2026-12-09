<div align="center">

# Mello

**Copiloto de IA para atención al cliente** · Plataforma de soporte en tiempo real para pymes

*Mello* viene de *mellow* («tranquilo»): convierte el caos de la atención al cliente en calma ordenando cada conversación por urgencia.

[English version](README.md)

</div>

---

> **Estado:** fase de diseño. El análisis, la arquitectura y la planificación están en [`docs/`](docs). El desarrollo empieza en enero de 2027.

## El problema

Una pyme con uno o dos agentes de soporte recibe mensajes de todo tipo mezclados, desde preguntas triviales hasta urgencias reales. El agente pierde tiempo decidiendo qué atender primero y escribiendo cada respuesta desde cero.

## La solución

| Para el cliente | Para el agente de soporte |
|---|---|
| Un **widget de chat embebible** que se añade a cualquier web con una etiqueta `<script>`. Para el cliente es un chat normal. | Un **panel en tiempo real** donde las conversaciones llegan **ordenadas por urgencia**, **etiquetadas por categoría** y con una **respuesta sugerida por IA** que el agente puede aceptar, editar o descartar. |

**Principio de diseño: la IA asiste, las personas deciden.** Ninguna respuesta generada por IA se envía al cliente sin la aprobación de un agente.

## Arquitectura

![Arquitectura](docs/architecture/architecture.png)

Mello es un **monorepo** cuyo núcleo es una API construida como **monolito modular**, más un servicio en Python para el aprendizaje automático. El código está en inglés, como es habitual en la industria; la documentación académica está en español.

Consulta la [descripción de la arquitectura](docs/architecture/README.md) y los [registros de decisiones (ADR)](docs/adr).

| Componente | Ruta | Tecnología |
|---|---|---|
| API principal (REST + WebSocket) | [`services/api`](services/api) | Java 21, Spring Boot, Spring Security + JWT, Spring Data JPA, Flyway, STOMP |
| Servicio de clasificación | [`services/classifier`](services/classifier) | Python, FastAPI, scikit-learn |
| Entrenamiento del modelo | [`ml`](ml) | Python, scikit-learn, Jupyter |
| Panel del agente | [`apps/dashboard`](apps/dashboard) | React (Vite) |
| Widget de chat | [`apps/widget`](apps/widget) | JavaScript vanilla |
| Base de datos | — | PostgreSQL |
| Infraestructura | [`infra`](infra) | Docker, Docker Compose, Nginx |
| Integración continua | [`.github/workflows`](.github/workflows) | GitHub Actions |

## Planificación

| Fase | Contenido | Semanas (2027) |
|---|---|---|
| F1 | Diseño detallado, entorno y prueba de concepto de tiempo real | S1–S2 |
| F2 | API principal (auth, conversaciones, mensajes, administración) | S2–S5 |
| F3 | Tiempo real y widget | S5–S7 |
| F4 | Módulo de IA (dataset, entrenamiento, FastAPI, LLM) | S3–S9 |
| F5 | Panel en React | S7–S11 |
| F6 | Integración, Docker y despliegue | S11–S13 |
| F7 | Memoria y defensa | S1–S16 |

## Autor

**Samuel Lario Batanás** · Proyecto Intermodular, 2º DAM · CESUR Cartuja · Tutora: Lidia Gonzalez Rodríguez · 2026/2027
