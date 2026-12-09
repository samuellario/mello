# Classifier service

FastAPI service that loads the trained scikit-learn models and classifies a message by **urgency** and **category**. It only does inference: training lives in [`/ml`](../../ml).

## API

| Method | Path | Description |
|---|---|---|
| `POST` | `/classify` | Body `{ "text": "..." }` → `{ "urgency": "HIGH", "category": "BILLING", "confidence": 0.87 }` |
| `GET` | `/health` | Health check used by Docker and the core API |

## Layout

```
classifier/
├── app/
│   ├── main.py          FastAPI app and routes
│   ├── schemas.py       Pydantic request/response models
│   ├── model.py         Model loading and prediction
│   └── config.py        Settings from environment variables
├── models/              Versioned model artifacts (*.joblib) exported from /ml
├── tests/               Pytest
├── requirements.txt
└── Dockerfile
```
