# External API Integrations

## 1. OpenRouteService — Routing

| Property | Value |
|----------|-------|
| Purpose | Real driving directions between two coordinates |
| Endpoint | `POST https://api.openrouteservice.org/v2/directions/driving-car/json` |
| Auth | `Authorization: <API_KEY>` header |
| Timeout | 5 seconds |
| Cache | Redis 3-min TTL per origin+destination+options key |
| Fallback | Haversine heuristic with incident delay penalties |

**Avoid-checkpoint feature:** When `avoid_checkpoints=true`, closed checkpoints are converted to polygon avoid-zones sent to ORS.

**Fallback when ORS unavailable:**
1. Straight-line distance via Haversine
2. × 1.3 road factor
3. + delay penalties: critical +60min · high +30min · medium +15min · low +5min
4. Response includes `source: "heuristic"` flag

## 2. OpenWeatherMap — Weather Context

| Property | Value |
|----------|-------|
| Purpose | Adjust route duration for adverse weather |
| Endpoint | `GET https://api.openweathermap.org/data/2.5/weather` |
| Auth | `appid` query parameter |
| Timeout | 3 seconds |
| Effect | +20% duration penalty for Rain or Snow |
| Failure | Silently skipped — weather is optional enrichment |

## Error Handling Pattern

Both integrations follow the same resilient pattern:
- Explicit timeout on every call
- On failure: log warning, continue with fallback or skip
- No external API failure causes a 500 to the client
- Rate limit (429) triggers graceful fallback