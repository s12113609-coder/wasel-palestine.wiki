# System Overview

Wasel Palestine is a backend-only RESTful API platform that aggregates real-time mobility intelligence for Palestinians navigating daily movement challenges under occupation.

## What the System Does

### Feature 1 & 2 & 3 — Checkpoint & Incident Management
Centralized registry of military/police checkpoints across the West Bank. Each checkpoint maintains a full timestamped status history (open/closed/restricted/delayed). Incidents are categorized by type (closure, delay, accident, weather_hazard, military_operation, road_damage) and severity (low/medium/high/critical). All changes logged in immutable audit trail.

### Feature 6, 7 & 8 — Crowdsourced Reporting
Citizens submit geo-tagged disruption reports. System auto-detects duplicates using Haversine distance formula (0.5km radius, 30-min window). Community votes (+1/−1) dynamically update a confidence score per report. Moderators verify/reject with full audit logging. Verified reports boost submitter reputation.

### Feature 9 — Route Estimation & Mobility Intelligence
Estimates driving routes between two coordinates. Primary source: OpenRouteService API. Fallback: Haversine heuristic with incident-based delay penalties (critical=+60min, high=+30min, medium=+15min, low=+5min). Weather from OpenWeatherMap adds +20% duration for rain/snow. Results cached in Redis for 3 minutes.

### Feature 10 & 11 — Alerts & Notifications
Users subscribe by region name, geographic radius (lat/lng + km), or incident category. When a moderator verifies an incident, the system automatically matches all active subscriptions and inserts alert records. Designed for future WebSocket/push integration.

### Feature 12 — Platform Stats (Knex ORM)
Aggregated statistics endpoints built entirely using Knex.js query builder (ORM layer). Provides totals, breakdowns by severity/type/category, and top contributors. Demonstrates dual Raw SQL + ORM approach.

## Security Model

| Layer | Implementation |
|-------|---------------|
| Authentication | JWT access tokens (15-min) + refresh tokens (7-day, stored as SHA-256 hash) |
| Token Rotation | Every refresh invalidates old token, issues new pair |
| Password Storage | bcrypt with cost factor 12 |
| Authorization | Role hierarchy: citizen → moderator → admin |
| Rate Limiting | 100 req/15min global · 20 req/15min auth · 5 reports/hour per user |
| Input Validation | express-validator on every endpoint |
| HTTP Security | Helmet (11 security headers) + CORS |