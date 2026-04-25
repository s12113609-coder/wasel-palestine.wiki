# System Overview

Wasel Palestine is a backend-only RESTful API platform that aggregates real-time mobility intelligence for Palestinians navigating daily movement challenges.

## What the System Does

### Features 1 — Authentication
JWT-based authentication with access tokens (15-min expiry) and refresh tokens (7-day, stored as SHA-256 hash). Token rotation on every refresh. Role hierarchy: citizen → moderator → admin.

### Features 2 & 3 — Checkpoint Management
Centralized registry of military/police checkpoints across the West Bank. Each checkpoint maintains a full timestamped status history (open/closed/restricted/delayed). All changes are logged with the reporting user.

### Features 4 & 5 — Incident Management
Incidents categorized by type (closure, delay, accident, weather_hazard, military_operation, road_damage) and severity (low/medium/high/critical). Full CRUD for moderators. Every create/update appends an immutable audit log row.

### Features 6, 7 & 8 — Crowdsourced Reporting
Citizens submit geo-tagged disruption reports. System auto-detects duplicates using Haversine distance (0.5km radius, 30-min window). Community votes (+1/−1) update a confidence score per report. Moderators verify/reject with full audit logging.

### Feature 9 — Route Estimation
Estimates driving routes between two coordinates. Primary: OpenRouteService API. Fallback: Haversine heuristic with incident-based delay penalties. Weather from OpenWeatherMap adds +20% duration for rain/snow. Results cached in Redis 3 minutes.

### Features 10 & 11 — Alerts & Notifications
Users subscribe by region name, geographic radius, or incident category. When a moderator verifies an incident, the system automatically matches subscriptions and inserts alert records.

### Feature 12 — Platform Stats (Knex ORM)
Aggregated statistics endpoints built entirely with Knex.js query builder. Provides totals, breakdowns by severity/type/category, top contributors. Demonstrates dual Raw SQL + ORM approach.

## Security Model

| Layer | Implementation |
|-------|---------------|
| Authentication | JWT access (15-min) + refresh tokens (7-day, SHA-256 hash) |
| Token Rotation | Every refresh invalidates old token |
| Password Storage | bcrypt cost factor 12 |
| Authorization | citizen → moderator → admin |
| Rate Limiting | 100 req/15min global · 20 req/15min auth · 5 reports/hour |
| Input Validation | express-validator on every endpoint |
| HTTP Security | Helmet (11 headers) + CORS |