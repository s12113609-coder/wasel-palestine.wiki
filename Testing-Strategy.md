# Testing Strategy

## k6 Load Tests — 5 Scenarios

| # | File | Type | Config | Thresholds |
|---|------|------|--------|------------|
| 1 | `01-read-heavy.js` | Read-heavy | 50→100→0 VUs, 2min | p95 < 500ms, errors < 5% |
| 2 | `02-write-heavy.js` | Write-heavy | 20→50→0 VUs, 2min | p95 < 1000ms, errors < 10% |
| 3 | `03-mixed.js` | Mixed | 30 readers + 15 writers, 2min | p95 < 800ms, errors < 8% |
| 4 | `04-spike.js` | Spike | 5→200→5 VUs, spike 30s | p95 < 2000ms, errors < 15% |
| 5 | `05-soak.js` | Soak | 30 VUs sustained 24min | p95 < 600ms, errors < 5% |

## What Each Test Covers

**Read-heavy (01):** Hits `/checkpoints`, `/incidents`, `/reports`, `/routes/estimate` — tests Redis cache effectiveness under concurrent load.

**Write-heavy (02):** Hammers `POST /reports` with geo-randomized locations — tests DB write throughput and duplicate detection under load.

**Mixed (03):** 30 concurrent readers + 15 writers simultaneously using k6 scenarios executor — simulates realistic production traffic.

**Spike (04):** Sudden burst to 200 VUs on `/incidents` — tests rate limiter behavior and connection pool under extreme pressure. High error rate is expected and correct — rate limiter (429) protects the system.

**Soak (05):** 30 VUs sustained for 24 minutes — detects memory leaks, connection pool exhaustion, and cache degradation over time.

## Running Tests

```cmd
k6 run tests/01-read-heavy.js
k6 run tests/02-write-heavy.js
k6 run tests/03-mixed.js
k6 run tests/04-spike.js
k6 run tests/05-soak.js
```