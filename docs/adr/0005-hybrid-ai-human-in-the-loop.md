# 5. Hybrid AI with a human in the loop

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

The platform needs to classify messages and draft replies. Training a generative model is not feasible for this project.

## Decision

Train an **own classifier** (TF-IDF + logistic regression with scikit-learn) for urgency and category, and use an **external LLM API** only to draft replies. Agents always approve replies; nothing is sent automatically.

## Consequences

- Own, measurable and explainable ML work.
- Lower risk: wrong AI output never reaches customers directly.
- Dependency and cost of an external LLM provider, mitigated by the `SuggestionProvider` abstraction.

## Alternatives considered

- Fully automatic bot replies: higher risk of wrong answers.
- Transformer classifier from the start: heavier and harder to explain; kept as a future improvement.
