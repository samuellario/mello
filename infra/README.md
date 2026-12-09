# Infrastructure

Everything needed to run Mello locally and in production.

## Planned contents

```
infra/
├── docker-compose.yml        Local development: postgres, api, classifier, dashboard
├── docker-compose.prod.yml   Production overrides
└── nginx/                    Reverse proxy: serves dashboard and widget, routes /api and /ws, HTTPS
```

## Services

| Service | Port | Description |
|---|---|---|
| `postgres` | 5432 | PostgreSQL database |
| `api` | 8080 | Spring Boot core API |
| `classifier` | 8000 | FastAPI classifier |
| `nginx` | 80 / 443 | Reverse proxy and static files |

Configuration comes from environment variables (see [`.env.example`](../.env.example)).
