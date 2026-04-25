  # Architecture

## Technology Stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| Runtime | Node.js 20 | Non-blocking async I/O for concurrent external API calls |
| Framework | Express.js | Minimal, flexible, fine-grained middleware control |
| Database | PostgreSQL 16 | ACID compliance, relational integrity, geospatial indexes |
| ORM | Knex.js | Query builder for stats/simple CRUD alongside raw SQL |
| Cache | Redis 7 | Incidents (60s), checkpoints (120s), routes (3min) |
| Auth | JWT | Stateless access tokens + secure refresh rotation |
| Containers | Docker + Compose | Reproducible: app + DB + cache in isolated network |
| Validation | express-validator | Declarative validation with detailed error messages |
| Security | Helmet + CORS + rate-limit | Industry-standard HTTP hardening |

## Request Flow
Client Request
│
▼
[Rate Limiter] — 100 req/15min global
│
▼
[JWT Middleware] — authenticate / optionalAuth
│
▼
[Input Validation] — express-validator
│
▼
[Controller]
│
├──► Redis Cache HIT → return immediately
│
▼ Cache MISS
│
├──► Raw SQL (pg) — complex joins, pagination
├──► Knex ORM — stats, aggregations
├──► External API — ORS / OpenWeatherMap
│
└──► Redis Cache SET (TTL)
│
▼
JSON Response

## Docker Architecture
┌─────────────────────────────────────────┐
│         wasel-palestine_wasel_net       │
│                                         │
│  wasel_app (Node.js :3000)              │
│       │              │                  │
│  wasel-postgres    wasel_redis          │
│  (PostgreSQL:5432) (Redis:6379)         │
└─────────────────────────────────────────┘
│
▼ outbound
OpenRouteService API
OpenWeatherMap API

## ORM Strategy — Dual Approach

**Raw SQL** via `pg` driver:
- Complex multi-join queries (incidents + checkpoint + user)
- Dynamic WHERE with pagination
- Performance-critical read paths

**Knex.js ORM**:
- `/api/v1/stats/*` all aggregations
- Readable chainable queries
- Demonstrates ORM proficiency alongside raw SQL