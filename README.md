# Personalized Recommendation Engine

Hybrid **collaborative filtering** (Surprise SVD) + **content-based filtering** (TF-IDF + cosine similarity) recommendation service with a real-time FastAPI, Redis (or in-memory) caching, and a feedback loop that retrains when enough new interactions arrive.

## Features

- Hybrid scoring (configurable CF / CB weights)
- Real-time recommendations API
- Interaction / feedback recording that feeds the retrain loop
- JWT authentication
- Rate limiting (slowapi)
- Cache invalidation on new feedback
- Cold-start handling via content features

## Security Controls (Audit Focus)

| Risk | Mitigation |
|------|------------|
| **IDOR** on user behavior data | `user_id` is **never** accepted from path, query, or body for recommendations or interactions. It is taken exclusively from the validated JWT (`get_current_user_id`). |
| **Broken Access Control** on interaction history | `/interactions/me` returns only the caller's records. There is no `/users/{id}/interactions` endpoint. |
| **Rate Limit Bypass** | Rate limiter keys on authenticated `user_id` when a Bearer token is present, otherwise falls back to IP. Limits are applied per-route. |

Additional hardening notes:

- Short-lived JWTs (30 min default)
- Passwords hashed with bcrypt
- Input validation via Pydantic
- No sensitive data leakage in error messages

## Quick Start

```bash
# Install
pip install -r requirements.txt

# (Optional) Start Redis
# redis-server

# Run
cd /path/to/recommendation_engine
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open http://localhost:8000/docs for the interactive OpenAPI UI.

### Demo accounts (seeded)

| Username | Password    |
|----------|-------------|
| alice    | password123 |
| bob      | password123 |
| carol    | password123 |
| dave     | password123 |
| eve      | password123 |

## Example Flow

```bash
# 1. Login
TOKEN=$(curl -s -X POST http://localhost:8000/auth/token \
  -d "username=alice&password=password123" | jq -r .access_token)

# 2. Get recommendations
curl -s -X POST http://localhost:8000/recommendations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"n": 5}' | jq

# 3. Record feedback (rating)
curl -s -X POST http://localhost:8000/interactions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"item_id": 11, "interaction_type": "rating", "rating": 5.0}' | jq

# 4. View own history only
curl -s http://localhost:8000/interactions/me \
  -H "Authorization: Bearer $TOKEN" | jq
```

## Architecture

```
Client
  │  JWT
  ▼
FastAPI ──► Rate Limiter (user-keyed)
  │
  ├─ Auth (JWT / bcrypt)
  ├─ Cache (Redis → memory fallback)
  ├─ Recommender
  │     ├─ Collaborative (Surprise SVD)
  │     └─ Content-based (TF-IDF)
  └─ Feedback loop → pending interactions → retrain threshold
```

## Configuration

Environment variables / `.env`:

- `SECRET_KEY` – JWT signing key (required in production)
- `REDIS_URL` – default `redis://localhost:6379/0`
- `CACHE_TTL_SECONDS` – default 300
- `RATE_LIMIT` – default `60/minute`
- `RETRAIN_THRESHOLD` – default 50 new interactions
- `CF_WEIGHT` / `CB_WEIGHT` – hybrid blend (0.6 / 0.4)

## Production Considerations

- Replace in-memory store with PostgreSQL + SQLAlchemy
- Add role-based access (admin-only item creation / force retrain)
- Run Redis with authentication and TLS
- Use a proper secret manager for `SECRET_KEY`
- Horizontal scaling: share Redis; train models offline and publish artifacts
- Monitor model drift and recommendation quality metrics
