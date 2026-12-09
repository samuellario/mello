# Contributing

## Branching model

- `main` is always deployable and protected: changes only arrive through pull requests.
- Work happens in short-lived branches named by type:
  - `feature/<short-description>` — new functionality (e.g. `feature/jwt-login`)
  - `fix/<short-description>` — bug fixes
  - `docs/<short-description>` — documentation only
  - `chore/<short-description>` — tooling, dependencies, CI

## Commit messages

Commits follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <summary>
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`.
Scopes: `api`, `classifier`, `ml`, `dashboard`, `widget`, `infra`, `docs`.

Examples:

```
feat(api): add JWT authentication filter
fix(widget): reconnect STOMP client after network loss
docs(adr): record decision on async AI enrichment
```

## Pull requests

- One topic per pull request, linked to its issue.
- CI must pass (build, tests and linters).
- Fill in the pull request template, including how the change was tested.

## Code style

- Code, identifiers and commit messages in **English**.
- Formatting rules are defined in [`.editorconfig`](.editorconfig).
- Secrets never go into the repository: use `.env` (see [`.env.example`](.env.example)).
