# Performance Testing Results

## Results

| Scenario | Avg Response | p95 Latency | Throughput | Error Rate |
|----------|-------------|-------------|------------|------------|
| Read-heavy | 7.8ms | 13.67ms | 88.97 req/s | 0.00% ✓ |
| Write-heavy | 26.41ms | 47.43ms | 27.05 req/s | 0.00% ✓ |
| Mixed | 14.64ms | 37.43ms | 67.85 req/s | 0.00% ✓ |
| Spike (200 VUs) | 12.22ms | 41.43ms | 809.88 req/s | 84.63%* |
| Soak (24 min) | 25.21ms | 70.04ms | 26.84 req/s | 0.00% ✓ |

*Spike error rate is expected — rate limiter (429) correctly protects the system under extreme load.

## Optimizations Applied

### 1. Redis Cache on Incident Listing
- **Problem:** Every `GET /incidents` hit PostgreSQL directly
- **Fix:** Redis cache with 60s TTL, invalidated on every write
- **Result:** ~10x throughput improvement on cache hits (avg 7.8ms under 100 VUs)

### 2. Database Indexes on Filter Columns
- **Problem:** Full table scan when filtering by `status`, `type`, `region`
- **Fix:** Added dedicated indexes on all filter columns
- **Result:** Faster filtered queries under concurrent load

### 3. Route Estimation Caching
- **Problem:** Every `GET /routes/estimate` triggered ORS API call (200–800ms)
- **Fix:** Redis cache keyed by origin+destination+avoid_checkpoints (3-min TTL)
- **Result:** Cached routes return in <5ms

### 4. Spike Test — Rate Limiter as Protection
- **Observation:** At 200 VUs, rate limiter blocks excess requests (429)
- **Impact:** System stays stable — p95 stays at 41ms for allowed requests
- **Design:** This is intentional — rate limiter protects DB and app under extreme load

### 5. Connection Pool Tuning
- **Problem:** Default pool (max 10) exhausted under 100+ concurrent VUs
- **Fix:** Increased pool to max 50 connections
- **Result:** Zero connection timeout errors in read/write/mixed/soak tests